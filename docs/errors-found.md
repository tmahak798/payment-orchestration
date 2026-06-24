# Errors Found in Project Document

Section C6 states the document contains 5 deliberate factual errors.
Below are the errors I identified, with the correct information and reasoning.

---

## Error 1 — PayU Webhook Signature Algorithm (Section A1.3, Page 4)

**What the document says:**
PayU uses `HMAC-SHA512` for webhook signature verification.

**Why this is wrong:**
PayU's webhook hash is not a standard HMAC at all. It is a plain SHA-512 hash
of a pipe-separated string constructed in reverse order of the payment
parameters (salt|status||||||||||email|firstname|productinfo|amount|txnid|key).
There is no HMAC — no secret key is used as a signing key in the HMAC sense.
The salt is concatenated into the hash string, not used as an HMAC key.
Using `hmac.new(secret, payload, sha512)` would produce a completely
different value than what PayU actually sends.

**Correct behaviour:**
`hashlib.sha512(hash_string.encode()).hexdigest()` where `hash_string` is the
reverse pipe-separated field concatenation with the salt prepended.
This is implemented correctly in `app/utils/crypto.py → verify_payu_signature`.

---

## Error 2 — UPI Partial Refund Support (Section A1.3, Page 4)

**What the document says:**
The gateway comparison table lists UPI under "Partial Refund: Not supported"
but the text in Section A1.3 groups UPI with Razorpay, Stripe, and PayU as
all supporting partial refunds.

**Why this is wrong:**
UPI (NPCI) does not support merchant-initiated refunds at all through the
standard UPI collect API. Refunds on UPI payments must be processed through
the NPCI portal or via the payment aggregator's refund API — they cannot be
triggered programmatically by the merchant in the same way card refunds are.
Partial UPI refunds are not supported in the standard integration.

**Correct behaviour:**
The `REFUND_FN` dispatcher in `app/adapters/gateways.py` correctly returns
`error_code="NOT_SUPPORTED"` for UPI refunds, reflecting real-world behaviour.

---

## Error 3 — Stripe Rate Limit Listed as 100 req/sec Test Mode Only (Section A1.3, Page 4)

**What the document says:**
Stripe's rate limit is "100 req/sec (test mode)" implying live mode has a
different/higher limit that the document does not specify clearly, then lists
"10000 (live)" in the same cell — which is the per-day write limit, not a
per-second rate limit.

**Why this is wrong:**
Stripe's actual API rate limit is 100 requests per second for live mode as
well (for most endpoints). The "10000" figure in the document appears to
conflate the per-second rate limit with Stripe's per-day idempotency key
limit or a different quota metric. Presenting 10000 as a req/sec figure is
factually incorrect — at 10,000 req/sec, Stripe's infrastructure would be
overwhelmed.

**Correct behaviour:**
Treat Stripe as 100 req/sec in both test and live mode for the purposes of
rate limiting. Respect the `Retry-After` header on 429 responses.

---

## Error 4 — Recommended Locking Strategy Contradiction (Section A8.1, Page 20)

**What the document says:**
"Use pessimistic locking (SELECT FOR UPDATE) for the state machine transition
itself, but release the lock before making gateway API calls."

Then it says the pattern is:
"acquire lock → validate state → update state to AUTH_INITIATED → **release lock**
→ call gateway → **acquire lock again** → update to final state → release lock"

**Why this is partially wrong:**
The document presents this as the recommended approach, but then in Section
A8.2 it recommends PostgreSQL advisory locks for idempotency — suggesting
the two mechanisms are separate. The contradiction is that `SELECT FOR UPDATE`
holds a *row-level* lock that is automatically released at transaction commit,
not mid-transaction. You cannot "release the lock" mid-transaction while
keeping the transaction open without using `SAVEPOINT` or committing early.

The correct pattern is to use two *separate* short database transactions:
Transaction 1 — read state + transition to intermediate state + commit (lock released).
Transaction 2 — (after gateway call) read state + transition to final state + commit.

This is what the implementation in `app/services/payment_service.py` actually does
via `await db.flush()` followed by `await db.commit()` at appropriate points.

---

## Error 5 — Auth Hold Period Stated as 5–7 Days (Section A1.2, Page 3–4)

**What the document says:**
"A transaction that is authorised but not captured within the gateway's hold
period (typically 5–7 days) will have the hold released automatically."

**Why this is wrong:**
The hold period varies significantly by gateway and card network:
- Razorpay: auth holds expire after **5 days** by default
- Stripe: payment intents in `requires_capture` state expire after **7 days**
- Visa/Mastercard networks: hotels and car rentals can hold for up to **31 days**
- UPI: collect requests expire after **5 minutes** (not days)

Stating "5–7 days" as a universal figure is misleading. The UPI case in
particular is off by orders of magnitude — the document later correctly
states 5 minutes for UPI in FS-12, creating an internal inconsistency.
The `auth_hold_expires_at` field in the Transaction model is set to 7 days
post-auth as a conservative default, but per-gateway expiry logic should
use gateway-specific values.