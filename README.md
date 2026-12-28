# Raast Payment SDK — Research & Development

An experimental, non-custodial payment integration for Pakistan: generate amount-bearing QR codes locally, let the customer authorize a transfer in their banking app, and reconcile incoming payments through authorized payment records.

**Status: research prototype, not production-ready.** QR parsing has been tested, but successful settlement, merchant onboarding, reference propagation, and automated verification have not been independently demonstrated. This is not an official SBP or bank SDK. Do not use personal accounts for business payments without checking provider terms.

## 1. Findings from live QR tests

| Test | Outcome |
|---|---|
| Original Easypaisa custom QR for PKR 19 | Decoded locally. Amount and expiry present. |
| Generated PKR 12 Easypaisa-destination QR | Correct amount recognized, reported by tester; screenshot shows NayaPay confirmation screen via Raast and zero fees. |
| Generated PKR 350 Easypaisa-destination QR | Correctly recognized, reported by tester. |
| Generated PKR 12 NayaPay-destination QR | Tester ultimately reported successful recognition; no settlement evidence supplied. |
| JazzCash and other banks | Not tested. |
| Automatic settlement confirmation | Not tested. |

No personal IBANs, banking IDs, live QR images, notifications or transaction identifiers are included here. The test evidence established recognition, not payment completion or universal interoperability.

## 2. Observed P2P QR representation

The observed Pakistan-specific format is a compact tag-length-value (TLV) layout, distinct from the EMV merchant-presented P2M example. Each observed tag and length uses two decimal characters. The working prototype reused the Easypaisa dynamic template and replaced only the destination (in the NayaPay test), amount, and checksum. The meanings below are derived from the observed samples, not a complete specification.

| Tag | Observed meaning | Example |
|---|---|---|
| 00 | Format indicator | 02 |
| 01 | Initiation indicator | 11 static / 12 dynamic |
| 02 | Additional format/scheme field (meaning unverified) | 00 |
| 04 | Recipient IBAN | 24-character Pakistan IBAN |
| 05 | Amount | 12 or 350 |
| 07 | Expiry field | 12 digits, apparently DDMMYYYYHHmm |
| 10 | CRC | Four uppercase hexadecimal digits |
| 11 | Additional NayaPay static QR data (meaning unverified) | Omitted from the generated dynamic test |

CRC verification matched CRC-16/CCITT-FALSE: poly 0x1021, initial 0xFFFF, no reflection, XOR-out zero. Compute over all fields up to and including the checksum tag/length `1004`, excluding its four-character value. A checksum detects accidental corruption; it is not authentication or proof of payment.

### TypeScript prototype

Use only a provider-authorized template for the intended account and purpose. The code is an experimental payload transformer, not a claim that arbitrary payment requests will be accepted.

```ts
type Field = { tag: string; value: string };

export function crc16(input: string): string {
  let crc = 0xffff;
  for (const b of new TextEncoder().encode(input)) {
    crc ^= b << 8;
    for (let i = 0; i < 8; i++) {
      crc = ((crc << 1) ^ ((crc & 0x8000) ? 0x1021 : 0)) & 0xffff;
    }
  }
  return crc.toString(16).toUpperCase().padStart(4, "0");
}

export function parseTlv(input: string): Field[] {
  if (!/^[\\x20-\\x7e]+$/.test(input)) throw new Error("ASCII only");
  const fields: Field[] = [];
  let offset = 0;
  while (offset < input.length) {
    const tag = input.slice(offset, offset + 2);
    const size = input.slice(offset + 2, offset + 4);
    if (!/^\\d{2}$/.test(tag) || !/^\\d{2}$/.test(size)) {
      throw new Error("Invalid TLV header");
    }
    const len = Number(size);
    const end = offset + 4 + len;
    if (end > input.length) throw new Error("Truncated TLV");
    if (fields.some(f => f.tag === tag)) throw new Error("Duplicate tag");
    fields.push({ tag, value: input.slice(offset + 4, end) });
    offset = end;
  }
  return fields;
}

function tlv(tag: string, value: string): string {
  if (!/^\\d{2}$/.test(tag) || value.length > 99 || !/^[\\x20-\\x7e]+$/.test(value)) {
    throw new Error("Invalid TLV");
  }
  return tag + String(value.length).padStart(2, "0") + value;
}

export function withAmount(authorizedTemplate: string, rupees: number): string {
  if (!Number.isSafeInteger(rupees) || rupees <= 0) {
    throw new Error("Positive integer PKR required in the current prototype");
  }
  const fields = parseTlv(authorizedTemplate);
  const last = fields.at(-1);
  if (last?.tag !== "10" || last.value.length !== 4 ||
      crc16(authorizedTemplate.slice(0, -4)) !== last.value.toUpperCase()) {
    throw new Error("Invalid template checksum");
  }
  if (fields.find(f => f.tag === "00")?.value !== "02" ||
      fields.find(f => f.tag === "01")?.value !== "12" ||
      !fields.some(f => f.tag === "04") || !fields.some(f => f.tag === "05")) {
    throw new Error("Unsupported template");
  }
  const body = fields.slice(0, -1).map(f =>
    tlv(f.tag, f.tag === "05" ? String(rupees) : f.value)
  ).join("") + "1004";
  return body + crc16(body);
}
```

Use a standard QR rendering package such as `qrcode` to encode the resulting string. Do not publish raw account payloads. Do not support unknown tags, expired templates or decimal fields without provider validation. Use official P2M dynamic QR creation for commercial integrations where available.

## 3. Payment verification architecture

1. Backend creates a payment intent with expected recipient, amount in integer paisa, expiry, and unique order ID.
2. Backend generates a QR or requests an official merchant QR.
3. Customer scans and authorizes a transfer in their own bank app.
4. Merchant receives an official bank credit event, or an authorized Android collector detects a bank notification as a candidate.
5. Backend reconciles the candidate to a reliable transaction record and the expected order.
6. Only confirmed credited transactions transition the order to paid.
7. Backend emits signed, retryable webhooks and updates checkout through SSE or WebSocket.

**Never mark paid just because a QR was created, scanned, or shown on a confirmation screen. Never trust screenshots or amount alone.**

### Android prototype

- Kotlin, NotificationListenerService, explicit user-granted notification access.
- Read only approved bank app notifications and validate app signing certificates when possible.
- Verify incoming-credit language rather than debit/OTP messages; reject unknown or ambiguous templates.
- Extract minimal necessary amount, currency, reference, timestamp, provider, direction and destination account alias.
- Queue encrypted candidate events locally and retry TLS delivery on reconnect.
- Use per-device authentication, revocation, replay protection and heartbeat.
- Do not collect OTPs, credentials, unrelated notifications, or unnecessary account information.
- No silent permissions, accessibility scraping, or authentication bypass.
- Review Google Play policy before any SMS permissions; notification processing is not a means to bypass SMS restrictions.

Example candidate event (synthetic):

```json
{
  "eventId": "evt_demo",
  "provider": "example_bank",
  "direction": "credit",
  "amountMinor": 1200,
  "currency": "PKR",
  "reference": "demo_reference",
  "receivedAt": "2026-12-29T00:00:00Z",
  "source": "bank_notification",
  "status": "unverified"
}
```

### Official verification options

- Direct merchant/acquiring bank transaction or statement API (preferred).
- Official signed callback or payment status API (preferred).
- Bank-provided statement with trusted reconciliation mechanism.
- Android notification/email/SMS as candidate signals only. Provider-specific coverage, authenticity, delays and duplication remain to be tested.
- Merchant review for unmatched, partial, duplicate, late, overpaid or ambiguous transfers.

NayaPay Business documents that direct transfers are not automatically linked to its invoice Payment ID. Design order matching accordingly. No unrestricted public P2P transaction verification API was found for arbitrary personal Easypaisa/NayaPay accounts.

## 4. Backend design

Recommended stack: Next.js App Router, TypeScript, PostgreSQL, Prisma, Kotlin Android, SSE/WebSocket, durable job queue.

| Entity | Core fields |
|---|---|
| Merchant | ID, business onboarding status, owner |
| ReceivingAccount | merchant ID, provider, encrypted account identifier |
| Device | merchant ID, token hash, health, revocation |
| PaymentIntent | ID, external order ID, account ID, amountMinor, currency, expiry, status |
| PaymentCandidate | event ID, provider, amountMinor, encrypted reference, source, observed time |
| BankTransaction | account ID, unique authoritative reference, amountMinor, credited time, status |
| Match | intent ID, transaction ID, decision and audit data |
| WebhookDelivery | event ID, endpoint, attempt, status, next retry |

Enforce unique bank transaction per account and one successful match per transaction. Use transactional state changes and an outbox for webhook dispatch. Never finalize solely by amount; if a unique reference is unavailable, use time/account/amount to narrow candidates and require reconciliation or merchant review. Decimal amount suffixes are a proposed experiment, not confirmed bank support, and must be shown transparently to customers.

### Proposed endpoints

- POST /v1/payment-intents — create
- GET /v1/payment-intents/:id — status
- POST /v1/device-events — authenticated candidate ingestion
- POST /v1/provider-events — authenticate and verify official provider callbacks
- POST /v1/reconciliation — authorized transaction match/review
- GET /v1/checkout/:id/events — SSE status
- POST /v1/webhook-endpoints — configure endpoint

Webhook events: payment.pending, payment.review_required, payment.confirmed, payment.expired, payment.failed. Sign raw payload with HMAC-SHA256 and timestamp; verify constant-time comparison, enforce time window, use event IDs for idempotency, separate test/production credentials, and retry with exponential backoff. Apply SSRF protections to merchant-supplied endpoints.

## 5. Research and alternatives

Provider claims are not independent validation or endorsements.

- [DPay](https://dpay.com.pk/) advertises direct account transfers with a flat subscription and a notification-based Android collector. [Pricing and description](https://dpay.com.pk/payment-gateway-pakistan) and [privacy policy](https://dpay.com.pk/privacy). Published price at research time was PKR 4,999 per 30 days; subject to change.
- [PipraPay](https://github.com/PipraPay/PipraPay) is an AGPL-3.0 payment automation project listing Easypaisa/JazzCash and SMS verification. Review licensing carefully before reuse.
- [Android payment collector example](https://github.com/rudrolab/android-notification-listener-main) demonstrates notification extraction and Firebase synchronization.
- [Safepay API](https://apidocs.getsafepay.com/) documents merchant-enabled Raast payment intents and QR flows; [webhook discussion](https://safepay.pk/blog/content/safepay-raast).
- [Easypaisa merchant portal](https://merchantportal.easypaisa.com.pk/) offers merchant QR integration and online payments.
- [NayaPay Business](https://www.nayapay.com/business) supports QR, bank transfer, invoices and payment status; [invoice matching](https://help.nayapay.com/article/155-can-i-check-the-invoice-against-each-transaction).
- [MCB merchant QR](https://www.mcb.com.pk/raast-p2m) supports static and dynamic QR with bill number and amount.
- [SBP QR standardization circular](https://www.sbp.org.pk/circulars/disd-circular-letter-no-01-of-2022).
- [SBP P2P transfer confirmation requirements](https://www.sbp.org.pk/circulars/disd-circular-no-1-of-2022).
- [SBP P2M launch and confirmation requirements](https://www.sbp.org.pk/circulars/pspod-circular-no-04-of-2023).
- [Android NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService).
- [Google Play SMS permissions policy](https://support.google.com/googleplay/android-developer/answer/10208820).

## 6. Roadmap and acceptance gates

- [x] Decode two user-supplied samples locally.
- [x] Verify checksum against observed payloads.
- [x] Test locally rendered QR decoding.
- [x] User reports recognition of PKR 12 and 350 Easypaisa QR and PKR 12 NayaPay QR.
- [ ] Confirm bank-specific QR specification and merchant usage authorization.
- [ ] Test actual authorized low-value payment and receiving-side credit record.
- [ ] Test JazzCash, other banks, static/dynamic P2M, expiry and decimal amount handling.
- [ ] Determine reference propagation in actual bank records.
- [ ] Build consent-based Android collector and collect redacted test fixtures.
- [ ] Implement durable backend ingestion, reconciliation and idempotency.
- [ ] Integrate an authoritative verification method before automatic fulfillment.
- [ ] Add security tests: spoofed notifications, duplicates, replay, wrong account, wrong amount, delayed credits, expired intents, device offline, refund and reconciliation cases.
- [ ] Build dashboard, checkout, signed webhooks and developer SDK.
- [ ] Review provider terms, privacy, SBP requirements and Google Play rules before commercial release.

## 7. Non-custodial scope and security

Funds travel directly from payer to recipient. This project does not hold, move or settle user funds. Non-custodial design is not proof of regulatory exemption. Obtain appropriate legal and provider guidance before offering services commercially. A valid QR checksum does not authenticate the payee; customers must verify the recipient name and amount in the bank app before authorization.

Research date: 29 December 2026 (Pakistan time).
