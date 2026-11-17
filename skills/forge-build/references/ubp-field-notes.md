# UnionBank (UBP) API field notes

What the sandbox and the first live integration taught us that the published spec does not say. Every line here was
verified by a real call against `https://api-uat.unionbankph.com/partners/sb` on 2026-10-31 (Ice Lang Pay, BBVI),
unless marked INFERRED or UNKNOWN. Re-verify in UAT: the sandbox is a snapshot and UAT runs on the real core.

Reference implementation (read it before designing a new one): Ice-Lang repo `vending-system/payments/` —
`UBP-API-MANUAL.md` (endpoint manual), `ubp-edge/index.ts` (Supabase edge function: login, QR Ph generate, report
poll, apply payment), `ubp-uat-request-email.md` (onboarding email that follows UBP's own checklist), and
`vending-system/migrations/20261031_ubp_qrph_rail.sql` (tables, Vault-backed config, pg_net sweep).

## 1. Auth: scopes are per product and the error is misleading

| Scope (password grant, `POST /partners/v1/oauth2/token`) | Unlocks |
|---|---|
| `qrph_instapay` | QR Ph P2M generate + report |
| `upay_payments` | UPay |
| `transfers` | UB-to-UB transfer v3, Partner Disbursement v1 |
| `instapay` | InstaPay transfer v3, bank list |
| `disbursement` | Partner Disbursement (per the spec's scope table) |
| `account_inquiry` | partner transaction history |

- A token with the wrong scope gets **`403 Forbidden`** with no further text. It looks like a subscription or
  entitlement problem. It is not. We lost an hour subscribing products because of this. Check the scope first.
- The scope names are only in the spec's product tag descriptions ("Scope path for …"). `qrph`, `p2m`, `payments`
  and other guesses return `invalid_scope` or a token that is useless for QR Ph.
- Keys are **per subscribed app**. An app that is not subscribed to a product gets `401 Not registered to plan`
  (or `403`). `x-partner-id` must match the key set, otherwise `404 We could not recognize the partner id`.
- `invalid_client` on login means the app is not subscribed to **UnionBank Identity / Partner Authentication**,
  not that the secret is wrong.
- Token: 3600 s. Refresh token about 31 days. Login answers in 0.25–0.9 s.
- The developer portal shows an app's **Client Secret only once** (at creation or after the reset button).
  The eye icon reveals the Client ID only. Tell the client to copy the secret at creation.

## 2. Input rules the docs do not mention

- **No hyphens** in `senderRefId`, `cashierCode` or `callbackUrl` ("… has invalid character(s)"). References like
  `IL9CB3888A0042` (caps + digits) pass. Hosts with hyphens (`ice-lang-pay.vercel.app`) are refused as callbacks;
  a Supabase or other hyphen-free host works.
- `tranRequestDate` format `YYYY-MM-DDTHH:MM:SS.sss`, Manila time accepted.
- `paymentMethod` values are case-sensitive: `instapay`, `paygate`, `UB Online`.

## 3. QR Ph P2M (the collection product for a merchant QR)

- Generate: `POST /qrph/p2m/v1/instapay/nonmsme/qr/generate` with `billerCode`, `storeName`, `cashierCode`,
  `amount` ("58.00"), `mobileNumber`. `storeName` is what the payer's wallet shows as the merchant.
- The response field `response` is a **bracketed string, not JSON**: `"[qrIdentifier:6262,qrString:000201…]"`.
  Parse it with a regex. The `qrString` is a genuine merchant QR Ph (EMVCo, `ph.ppmi.p2m`); GCash reads it as a
  merchant payment.
- No callback, no expiry, no merchant reference field. **Our reference rides in `cashierCode`** and the report
  filters on it [INFERRED that this holds in UAT/prod; confirmed only in sandbox].
- Report: `GET /qrph/p2m/v1/reports/nonmsme` **requires `billerId` (numeric, not the billerCode) and `asc`**
  or it returns 400. Useful filters: `storeId`, `cashierCode`, `senderReferenceNo`, `page`. Rows carry
  `referenceNo`, `transactionId`, `status` (`PAID`), `settlementStatus` (`POSTED`), `grossAmount`,
  `transactionfee`, `percentageFee`, `amountSettled`, `paymentMethod` (`INSTAPAY P2M`), `ubTranId`.
- Confirmation is **polling only**. Whether the report updates in seconds or after settlement is the deciding
  UNKNOWN for any pay-then-dispense use case. Ask UBP before promising a latency.
- `billerId`, `storeId` and `billerCode` are issued by UBP at merchant enrolment. Sandbox samples: billerCode
  9871, billerId 3853, storeId 1061.

## 4. The sandbox is canned

- Generate returns the **same QR every time** (₱50.10, qrIdentifier 6262, merchant "NMB-Sample3") whatever amount
  or store you send.
- The report returns the **same single PAID row** every time, with the same `transactionId` and `referenceNo`.
- Consequences for a build: (a) the sandbox cannot test amounts, references or latency; (b) an idempotent
  `apply_payment` keyed on (provider, transactionId) will accept the first order and refuse every later one as a
  duplicate, so sandbox mode needs per-order suffixes on the ids; (c) never auto-apply the canned PAID row, or every
  order pays itself the moment the QR appears. Gate it behind an explicit test action, and disable the backstop
  sweep in sandbox.
- Scanning a sandbox QR with a **live** GCash shows a real payment screen for the sample merchant. Do not let the
  tester pay it; it is not clear where that money goes or how it comes back.

## 5. UPay is not a merchant QR

- UPay `instapay` on the InstaPay-enabled sample biller (`02C16F6A-8329-D696-FEA1-7E51304B8A2E`) returns a QR
  starting `com.p2pqrpay`: a **person-to-person InstaPay QR**, not QR Ph P2M. Fine for a hosted "pay us" page,
  wrong for an unattended machine that needs merchant QR Ph.
- The sample biller in the spec's cURL (`38470A84-…`) has InstaPay disabled ("Invalid payment method"). The scope
  table in the spec lists which sample biller supports which method.
- UPay is the only product with `callbackUrl`. UB Online returns a hosted redirect page; paygate returns no QR.

## 6. Refunds: transfers, not a refund endpoint

(Ice Lang decided against cash refunds altogether and issues store credit codes redeemable on the POS instead; the notes
below are what the transfer rail looked like when it was built and probed.)

- There is no QR Ph refund. Refund = a transfer to the payer: `POST /partners/v3/instapay/transfers/single`
  (GCash = bank code **161414**, Maya/PayMaya = **161439**, 59 banks via `/partners/v3/instapay/banks`), or
  `POST /partners/v3/transfers/single` for UB-to-UB. Both credited in under a second in sandbox, status by
  `senderRefId`. InstaPay cap ₱50,000.
- Partner Disbursement v1 (`/v1/disbursement/single`) needs its own product subscription; v3 transfers worked
  without it.
- InstaPay v3 needs the app subscribed to **Partner Instapay Fund Transfer 3.0.0**; otherwise `401 Not registered to
  plan` (the QR Ph subscription does not cover it).
- The transfer validates addresses: `sender.address.line1` + `city` together **≤ 19 characters**, else 400
  "Max combined character limit = 19". Numeric `province`/`zipCode`/`country` codes as in UBP's sample (142 / 1900 / 204).
- `POST` answers `201 SP` ("Sent for processing"), not the final state. Read `GET …/transfers/single/{senderRefId}`:
  `record.code` `TS` = credited, `TF` = "Failed to credit Beneficiary Account". The sandbox returns TF for any account
  it does not know and credits only its sample accounts (e.g. `109594480001`); a real mobile number fails there.
  Decide the refund's outcome from the status read, never from the 201.
- The payer's wallet number is not in UBP's data; collect it from the customer (a claim step with a photo of the
  receipt and staff approval worked for Ice Lang).

## 7. Onboarding, as UBP actually runs it

- **Sandbox**: self-serve. Portal account → "Add App" (title, description, OAuth redirect URL, which can be any
  hyphen-free HTTPS URL for a partner integration) → copy Client ID + Secret once → subscribe the app to each
  product (QR Ph P2M, UnionBank Identity, UPay, Partner Disbursement as needed). Sandbox partner login is the public
  sample `partner_sb` / `p@ssw0rd`, `x-partner-id 5dff2cdf-ef15-48fb-a87b-375ebff415bb`. UBP may also email a key set
  (we received UPay and Disbursement sandbox keys with their own partner id); those keys are product-bound too.
- **UAT**: email `Onboarding_API@unionbankph.com`, subject "Request for UAT credentials - <Company>", with the
  checklist from the portal's Get Started page: legal name, registered address, background, product and technical
  point persons (name, position, email, mobile), relationship with UBP (corporate account number helps), products
  with a use case each, optional redirect URI. UBP replies with an API License Agreement, then UAT client id/secret,
  partner id, partner username/password and base path. UAT is the real core without real money; the canned sandbox
  ends here. Lead time UNKNOWN.
- **Production**: a second email ("Request for PROD credentials - <Company>") naming the recipient, products,
  target launch date and redirect URI. No new agreement.
- Put the open questions in the UAT email so the answers arrive with the agreement: confirmation latency, per-QR
  reference and expiry, fees and minimums at the client's ticket size, eligibility and lead time, UAT test payer,
  whether the no-hyphen rule holds in UAT/prod.

## 8. Design patterns that held up

- Secrets in a vault read by one server-side function only; the browser never sees client id/secret/token.
- `pos.apply_payment(provider, event_id, provider_ref, order, amount)` with unique (provider, event_id) and
  (provider, provider_ref) made repeated polls and the backstop sweep harmless.
- Poll from the customer's page every 2–3 s while the order is awaiting payment, plus a once-a-minute server
  sweep for closed pages. Enforce your own QR expiry; UBP has none.
- Switch environments with one setting (`ubp_env` = sb | uat | prod) that selects the base path and the vault key
  names; strict reference + amount matching applies outside the sandbox.
- Store the merchant QR as SVG server-side and return it to the page; no QR library in the browser.
