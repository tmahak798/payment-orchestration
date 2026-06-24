# OrchPay — Payment Orchestration Layer

A production-grade payment backend built in Python/FastAPI that routes transactions across multiple payment gateways with intelligent failover, idempotency, webhook deduplication, and automated reconciliation.

Built as part of an internship assessment — but designed like something you'd actually want to run in production.

---

## What it does

Most payment backends are just a wrapper around a single gateway. This one isn't.

OrchPay sits above Razorpay, Stripe, PayU, and UPI and makes real-time decisions about which gateway to use for each transaction — based on live success rates, latency, cost, and health scores. If a gateway fails mid-transaction, it fails over to the next best option automatically, within 2 seconds.

The system handles the parts that most tutorials skip:
- What happens when a gateway times out?
- What if the customer clicks Pay twice?
- What if the same webhook arrives 3 times?
- What if the gateway says captured but our DB says initiated?

Every one of these is handled explicitly, not ignored.

---

## Architecture

```
Request → Auth Middleware → Idempotency Check → Gateway Router
                                                      ↓
                                            Circuit Breaker Check
                                                      ↓
                                            Gateway Adapter (mock)
                                                      ↓
                                            State Machine Transition
                                                      ↓
                                            Audit Log → Response
```

**Core components:**

- **State Machine** — 22 explicit transaction states. Every transition is validated before the DB is touched. Invalid transitions are rejected and logged.
- **Gateway Router** — Weighted scoring across 5 factors (success rate 35%, latency 20%, cost 20%, health 15%, method fit 10%). Weights are configurable via API without redeployment.
- **Circuit Breaker** — Three-state (CLOSED/OPEN/HALF_OPEN) per gateway, persisted in DB. Automatically trips after 5 consecutive failures, recovers after 30 seconds.
- **Idempotency Layer** — Every payment carries an `Idempotency-Key` header. Duplicate requests return the cached response — no second gateway charge.
- **Webhook Pipeline** — Signature verification → deduplication → amount cross-check → state machine transition. Handles out-of-order delivery gracefully.
- **Reconciliation Engine** — Runs every 15 minutes. Finds transactions stuck in intermediate states and polls the gateway for actual status. Flags critical anomalies for manual review.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | FastAPI |
| Database | SQLite (dev) / PostgreSQL (prod) |
| ORM | SQLAlchemy (async) |
| Validation | Pydantic v2 |
| Background Jobs | APScheduler |
| Testing | pytest + pytest-asyncio + httpx |
| Containerisation | Docker + Docker Compose |

---

## Getting Started

**Clone and set up:**

```bash
git clone https://github.com/tmahak798/payment-orchestration.git
cd payment-orchestration
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux
pip install -r requirements.txt
```

**Run the server:**

```bash
uvicorn app.main:app --reload
```

The server starts at `http://localhost:8000`. Database is created automatically on first run and seeded with historical gateway performance data.

**API docs:** `http://localhost:8000/docs`

---

## Quick API Reference

All endpoints (except `/api/v1/health` and webhook receivers) require:
```
X-API-Key: test-api-key-12345
```

**Create a payment:**
```bash
curl -X POST http://localhost:8000/api/v1/payments \
  -H "X-API-Key: test-api-key-12345" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "merchant_order_id": "ORDER-001",
    "amount": 100000,
    "currency": "INR",
    "payment_method": "card",
    "customer": {
      "id": "CUST-001",
      "email": "customer@example.com",
      "phone": "9999999999"
    }
  }'
```

Note: `amount` is in **paise** — ₹1000 = `100000`

**Simulate gateway failures using mock headers:**
```
X-Mock-Response: success       # normal success
X-Mock-Response: timeout       # gateway timeout (triggers failover)
X-Mock-Response: server-error  # 502 from gateway
X-Mock-Response: decline       # card declined
X-Mock-Response: rate-limit    # 429 rate limited
X-Mock-Delay-Ms: 2000          # add 2 second delay
X-Mock-Gateway: stripe         # force a specific gateway
```

**Other endpoints:**
```
GET  /api/v1/payments/{id}              # get payment
GET  /api/v1/payments/{id}/timeline     # full state transition history
POST /api/v1/payments/{id}/capture      # capture authorised payment
POST /api/v1/payments/{id}/refund       # refund
POST /api/v1/payments/{id}/void         # void auth hold
GET  /api/v1/gateways                   # gateway list + circuit breaker states
GET  /api/v1/gateways/{name}/health     # per-gateway health
PUT  /api/v1/routing/config             # update routing weights
POST /api/v1/reconciliation/trigger     # manual reconciliation run
GET  /api/v1/analytics/success-rate     # gateway analytics
GET  /api/v1/health                     # system health check
```

---

## Running Tests

```bash
pytest
```

The test suite covers:
- All valid and invalid state machine transitions (35+ cases)
- Cryptographic signature verification for all 4 gateways
- Money utility edge cases (no float rounding errors)
- 15 end-to-end failure scenarios (gateway timeout, duplicate webhooks, replay attacks, etc.)

---

## Docker

```bash
docker-compose up --build
```

Starts the API on port 8000. SQLite is used by default — no external DB needed for local testing.

---

## Key Design Decisions

**Why paise instead of rupees?**
Floating-point arithmetic is not safe for money. `0.1 + 0.2 = 0.30000000000000004` in Python. All amounts are stored as integer paise in a `BIGINT` column. ₹100.50 is stored as `10050`. The display layer converts back.

**Why pessimistic locking for state transitions?**
`SELECT FOR UPDATE` ensures that two concurrent operations (a webhook and an API response arriving simultaneously) cannot both read the same state and both attempt a transition. The lock is released before gateway API calls to avoid holding DB connections during slow external requests.

**Why SQLite for development?**
Zero setup. The async SQLite driver (`aiosqlite`) means the same async SQLAlchemy code runs against PostgreSQL in production without changes — just swap the `DATABASE_URL`.

---

## Project Structure

```
app/
├── adapters/       # Mock gateway implementations (Razorpay, Stripe, PayU, UPI)
├── config/         # Settings, constants, database setup
├── middleware/     # API key auth, request logging
├── models/         # SQLAlchemy ORM models (10 tables)
├── routes/         # FastAPI routers
├── services/       # Core business logic
│   ├── state_machine.py
│   ├── gateway_router.py
│   ├── circuit_breaker.py
│   ├── idempotency.py
│   ├── payment_service.py
│   ├── webhook_service.py
│   └── reconciliation_service.py
├── utils/          # Crypto (HMAC verification), money (paise conversion)
├── workers/        # APScheduler background jobs
└── main.py
docs/
├── state-machine.md    # Full state diagram + transition table
└── errors-found.md     # Deliberate errors identified in project spec
tests/
├── unit/           # State machine + utility tests
└── e2e/            # 15 failure scenario tests
```

---

## What I learned building this

The routing algorithm was the most interesting part — it's essentially a real-time multi-criteria decision problem. The tricky bit was that the weights need to be normalised before scoring, otherwise a gateway with 99% success rate would always win regardless of latency or cost. Getting the normalisation right took a few iterations.

The hardest bug I hit was webhook out-of-order delivery (FS-06) — where Stripe sends a `payment_intent.succeeded` webhook before the synchronous API response returns. The state machine needs to accept `AUTH_INITIATED → CAPTURED` as a valid transition for exactly this reason, while still rejecting it as invalid in every other context.

---

Built by **Mahak Tyagi**