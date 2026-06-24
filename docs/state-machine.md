# Transaction State Machine

OrchPay enforces a strict finite-state machine (FSM) on every transaction.
No code path can move a transaction to an arbitrary state — every transition
is validated before the database is touched. Invalid transitions raise
`InvalidStateTransitionError` and are logged to the audit trail as
`REJECTED_TRANSITION` events.

---

## States

| State | Description |
|---|---|
| `CREATED` | Transaction record initialised, no gateway interaction yet |
| `ROUTE_SELECTED` | Gateway chosen by the routing algorithm |
| `AUTH_INITIATED` | Authorisation request sent to gateway |
| `AUTHORISED` | Gateway confirmed authorisation hold |
| `AUTH_FAILED` | Gateway declined the authorisation |
| `AUTH_TIMEOUT` | Gateway did not respond within the timeout window |
| `AUTH_EXPIRED` | Auth hold period elapsed (7 days for card, 5 min for UPI) |
| `CAPTURE_INITIATED` | Capture request sent to gateway |
| `CAPTURED` | Funds successfully transferred |
| `PARTIALLY_CAPTURED` | Partial amount captured; remaining hold still active |
| `CAPTURE_FAILED` | Capture attempt failed after successful auth |
| `VOID_INITIATED` | Void request sent to release auth hold |
| `VOIDED` | Auth hold successfully released — **terminal** |
| `REFUND_INITIATED` | Refund request submitted to gateway |
| `REFUNDED` | Full refund processed — **terminal** |
| `PARTIALLY_REFUNDED` | Partial refund processed; remainder still capturable |
| `REFUND_FAILED` | Refund attempt failed |
| `SETTLED` | Settlement confirmed by gateway |
| `ABANDONED` | Customer dropped off before gateway interaction — **terminal** |
| `FAILED` | Terminal failure; no recovery possible — **terminal** |
| `DISPUTE_OPENED` | Chargeback initiated by customer |
| `DISPUTE_RESOLVED` | Chargeback resolved — **terminal** |
| `RECONCILIATION_MISMATCH` | Internal state differs from gateway state; flagged for review |

**Terminal states** (no outgoing transitions): `VOIDED`, `REFUNDED`, `ABANDONED`, `FAILED`, `DISPUTE_RESOLVED`

**Refundable states**: `CAPTURED`, `PARTIALLY_CAPTURED`, `SETTLED`

---

## Valid Transitions

```
CREATED            → ROUTE_SELECTED, ABANDONED
ROUTE_SELECTED     → AUTH_INITIATED, FAILED
AUTH_INITIATED     → AUTHORISED, AUTH_FAILED, AUTH_TIMEOUT, CAPTURED*, AUTH_EXPIRED
AUTHORISED         → CAPTURE_INITIATED, VOID_INITIATED, AUTH_EXPIRED, CAPTURED
AUTH_FAILED        → ROUTE_SELECTED (failover), FAILED
AUTH_TIMEOUT       → ROUTE_SELECTED (failover), AUTHORISED, FAILED
AUTH_EXPIRED       → FAILED
CAPTURE_INITIATED  → CAPTURED, PARTIALLY_CAPTURED, CAPTURE_FAILED
CAPTURED           → REFUND_INITIATED, SETTLED, DISPUTE_OPENED, RECONCILIATION_MISMATCH
PARTIALLY_CAPTURED → CAPTURE_INITIATED, REFUND_INITIATED, VOID_INITIATED, SETTLED
CAPTURE_FAILED     → CAPTURE_INITIATED (retry), VOID_INITIATED, FAILED
VOID_INITIATED     → VOIDED, FAILED
REFUND_INITIATED   → REFUNDED, PARTIALLY_REFUNDED, REFUND_FAILED
PARTIALLY_REFUNDED → REFUND_INITIATED, SETTLED
REFUND_FAILED      → REFUND_INITIATED (retry), FAILED
SETTLED            → REFUND_INITIATED, DISPUTE_OPENED, RECONCILIATION_MISMATCH
DISPUTE_OPENED     → DISPUTE_RESOLVED, REFUNDED
RECONCILIATION_MISMATCH → CAPTURED, FAILED, REFUNDED
```

\* `AUTH_INITIATED → CAPTURED` is valid for UPI (instant payment) and for
webhooks that arrive before the synchronous API response (FS-06).

---

## State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> ROUTE_SELECTED
    CREATED --> ABANDONED

    ROUTE_SELECTED --> AUTH_INITIATED
    ROUTE_SELECTED --> FAILED

    AUTH_INITIATED --> AUTHORISED
    AUTH_INITIATED --> AUTH_FAILED
    AUTH_INITIATED --> AUTH_TIMEOUT
    AUTH_INITIATED --> CAPTURED
    AUTH_INITIATED --> AUTH_EXPIRED

    AUTHORISED --> CAPTURE_INITIATED
    AUTHORISED --> VOID_INITIATED
    AUTHORISED --> AUTH_EXPIRED
    AUTHORISED --> CAPTURED

    AUTH_FAILED --> ROUTE_SELECTED
    AUTH_FAILED --> FAILED

    AUTH_TIMEOUT --> ROUTE_SELECTED
    AUTH_TIMEOUT --> AUTHORISED
    AUTH_TIMEOUT --> FAILED

    AUTH_EXPIRED --> FAILED

    CAPTURE_INITIATED --> CAPTURED
    CAPTURE_INITIATED --> PARTIALLY_CAPTURED
    CAPTURE_INITIATED --> CAPTURE_FAILED

    CAPTURED --> REFUND_INITIATED
    CAPTURED --> SETTLED
    CAPTURED --> DISPUTE_OPENED
    CAPTURED --> RECONCILIATION_MISMATCH

    PARTIALLY_CAPTURED --> CAPTURE_INITIATED
    PARTIALLY_CAPTURED --> REFUND_INITIATED
    PARTIALLY_CAPTURED --> VOID_INITIATED
    PARTIALLY_CAPTURED --> SETTLED

    CAPTURE_FAILED --> CAPTURE_INITIATED
    CAPTURE_FAILED --> VOID_INITIATED
    CAPTURE_FAILED --> FAILED

    VOID_INITIATED --> VOIDED
    VOID_INITIATED --> FAILED

    REFUND_INITIATED --> REFUNDED
    REFUND_INITIATED --> PARTIALLY_REFUNDED
    REFUND_INITIATED --> REFUND_FAILED

    PARTIALLY_REFUNDED --> REFUND_INITIATED
    PARTIALLY_REFUNDED --> SETTLED

    REFUND_FAILED --> REFUND_INITIATED
    REFUND_FAILED --> FAILED

    SETTLED --> REFUND_INITIATED
    SETTLED --> DISPUTE_OPENED
    SETTLED --> RECONCILIATION_MISMATCH

    DISPUTE_OPENED --> DISPUTE_RESOLVED
    DISPUTE_OPENED --> REFUNDED

    RECONCILIATION_MISMATCH --> CAPTURED
    RECONCILIATION_MISMATCH --> FAILED
    RECONCILIATION_MISMATCH --> REFUNDED

    VOIDED --> [*]
    REFUNDED --> [*]
    ABANDONED --> [*]
    FAILED --> [*]
    DISPUTE_RESOLVED --> [*]
```

---

## Audit Trail

Every transition — including rejected ones — is written to `transaction_state_log`
(immutable, no updates, no deletes). Fields captured:

- `from_state`, `to_state`, `event`
- `gateway_reference`, `gateway_response` (PII redacted — card numbers, CVV, VPA stripped)
- `trace_id` (propagated from the original payment request through all components)
- `created_by` (`payment_service`, `webhook_processor`, `reconciliation_engine`, etc.)
- `created_at` (timezone-aware UTC)

Rejected transitions log `event = REJECTED_TRANSITION` so that corruption
attempts are permanently visible.

---

## Key Design Decisions

**Why pessimistic locking (`SELECT FOR UPDATE`)?**
The state machine acquires a row-level lock on the transaction before reading
its current state. This prevents two concurrent operations (e.g., a webhook
and an API call) from both seeing the same state and both attempting a
transition. The lock is released before gateway API calls to avoid holding
connections during slow external requests.

**Why store amounts as `BIGINT` paise?**
Floating-point arithmetic (`0.1 + 0.2 ≠ 0.3`) is unsuitable for money.
All amounts are stored as integer paise (₹100.50 → `10050`). The display
layer converts back: `paise // 100`.`{paise % 100:02d}`.

**Why is `AUTH_INITIATED → CAPTURED` a valid transition?**
UPI payments are instant — there is no separate capture phase. Also, Stripe
webhooks sometimes arrive before the synchronous authorisation response
returns (FS-06). The state machine must accept this to avoid rejecting
legitimate gateway confirmations.