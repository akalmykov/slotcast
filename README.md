# Slotcast — Raiku-powered x402 Facilitator

> Slotcast reserves Solana slots for x402 payments and makes them land on time.
> Keep x402 clients simple. Move all Raiku logic into the facilitator.

---

## Why

**x402** is a web-native paywall using HTTP 402. The server says “pay, then retry this exact request.”
Today providers struggle with:

* Uncertain inclusion time under load
* JIT fee spikes that break micropay economics
* Weak observability for SLAs and dispute resolution

**Raiku** brings deterministic execution to Solana with **Ahead-of-Time** and **tight JIT** slot reservations plus **Ackermann** supervised retries.

**Slotcast** sits between provider apps and the chain. It books windows with Raiku, supervises inclusion, verifies settlement, and tells the provider when to serve. Clients keep the standard x402 header. No SDK change.

---

## High level architecture

```mermaid
flowchart LR
  Client["x402 Client\nunchanged"] -- GET /api --> Provider["API Server"]
  Provider -- 402 + X-PAYMENT --> Client
  Provider -- Plan + Verify + Settle --> Slotcast["Slotcast Facilitator"]
  Slotcast -- AOT/JIT bookings --> Raiku["Raiku Planner + Ackermann"]
  Slotcast -- USDC tx + observe --> Solana["Solana"]
  Solana -- landed slot --> Slotcast
  Slotcast -- webhook: settled --> Provider
  Provider -- 200 OK --> Client
```

**What changes**

* Client: nothing new. Sends the usual `X-PAYMENT` b64 payload and pays USDC
* Provider: calls Slotcast to mint a plan and to verify settlement
* Slotcast: handles reservations, retries, batching, verification, and webhooks

---

## Sequence

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant P as Provider
  participant S as Slotcast
  participant R as Raiku
  participant L as Solana

  C->>P: GET /resource
  P->>S: POST /v1/plans {amount, recipient, qos}
  S->>R: Book AOT or tight JIT window
  R-->>S: Reserved {slot_start..slot_end}
  S-->>P: x402_payload_b64 + reservation_id
  P-->>C: 402 Payment Required + X-PAYMENT
  C->>L: Pay USDC with memo{reservation_id, idem_key}
  S->>R: Ackermann supervise inclusion
  L-->>S: tx landed at slot S+Δ
  S-->>P: webhook {status=settled, landed_slot}
  P-->>C: 200 OK serve result
```

---

## Detailed technical description

### 1) Planning

`POST /v1/plans`

Inputs

* `amount` `currency`
* `mint` `recipient`
* `idem_key`
* `resource` `{method, path}` used to bind receipts
* `qos` `{deadline_s, max_jitter_s, tier, commitment}`
* `window_pref` `{mode: aot|jit, earliest_ms, latest_ms}`
* `batching` `{allow_batch, max_batch_delay_ms}`
* `webhook_url`

Behavior

* Capacity check against Raiku windows
* Price window premium and batch discount
* Pre-book a concrete window `{slot_start, slot_end}` on the target cluster
* Build a payment memo that binds `reservation_id + idem_key + resource_hash`
* Return `x402_payload_b64` ready for the standard `X-PAYMENT` header

Output

```json
{
  "reservation_id": "rsv_0K9A",
  "planned_window": { "cluster": "mainnet-beta", "slot_start": 298765401, "slot_end": 298765409 },
  "x402_payload_b64": "...",
  "expiry_at": "2025-10-30T12:05:00Z",
  "fees": { "base": 0.0002, "window_premium": 0.0001 }
}
```

### 2) Payment

Client submits a normal USDC transfer to the provider treasury

* Memo carries `reservation_id` and `idem_key` and a hash of the HTTP resource
* Wallet may use Slotcast **Ackermann RPC** for supervised retries inside the window
* Legacy wallets work too. Slotcast still verifies settlement by watching the chain

### 3) Verification and settlement

`POST /v1/settle` or webhook callback from Slotcast

* Slotcast validates signature, mint, recipient, memo binding, and **landed slot** in window
* If landed inside `[slot_start, slot_end]` it emits a webhook and marks the plan **settled**
* If late or outside the window it emits **late** or **missed** with a recovery suggestion

Webhook payload

```json
{
  "reservation_id": "rsv_0K9A",
  "status": "settled",
  "planned_window": { "slot_start": 298765401, "slot_end": 298765409 },
  "landed_slot": 298765405,
  "tx_sig": "5gq...XhR"
}
```

Provider rule

* Serve only when `status = settled` and `landed_slot` is inside the planned window
* Otherwise return 402 with a fresh plan or `425 Too Early` while still pending

---

## x402 compatibility

* Keep the standard `X-PAYMENT: <b64>` header
* No new headers required for clients
* Server side adds Slotcast only on the provider path
* Optional response header `X402-Raiku-Served: reservation_id=..., planned_slot=..., landed_slot=...` for analytics

---

## Security model

* **Binding**
  On-chain memo must include `reservation_id` and `idem_key` and a hash of `{method, path}`
  Prevents replay across endpoints

* **Expiry**
  Plans carry `expiry_at` to reclaim capacity if a client goes silent

* **Allowlist**
  Provider profile pins `recipient` and `mint`. Unknown destinations are rejected at plan time

* **Signed webhooks**
  HMAC over payload with provider secret. Prevents spoofing

* **Least privilege**
  Clients may use session keys with spend caps and provider allowlists

---

## Economics

* Use **AOT** for high value and spiky workloads. Quote an all-in fee
* Keep a thin **JIT** lane for elastic traffic
* **Batching** lets many micro payments share a window and cut unit cost
* Deterministic timing reduces refunds and support time which improves margins

---

## Observability

Slotcast dashboard

* Planned vs landed slot
* Fill rate per window and per tier
* Batch savings in dollar terms
* Late and missed reasons with Raiku diagnostics
* Exportable fairness report for public launches

---

## Example provider integration

```bash
# Plan
curl -X POST https://slotcast.xyz/v1/plans \
  -d '{ "amount":0.92, "currency":"USD",
        "mint":"EPjFW...Dt1v", "recipient":"7Y9...abc",
        "idem_key":"8e5f6f44...", "resource": {"method":"POST","path":"/inference"},
        "qos":{"deadline_s":2,"max_jitter_s":0.5,"tier":"standard","commitment":"confirmed"},
        "window_pref":{"mode":"aot","earliest_ms":650,"latest_ms":2500},
        "webhook_url":"https://api.provider.com/x402/settlement" }'
```

Server response to the client

```http
HTTP/1.1 402 Payment Required
X-PAYMENT: <x402_payload_b64>
```

Provider webhook handler pseudo

```js
if (body.status === "settled" &&
    body.landed_slot >= body.planned_window.slot_start &&
    body.landed_slot <= body.planned_window.slot_end) {
  serve();
} else if (body.status === "late") {
  return planNewWindow();
}
```

---

## Roadmap

* **Devnet PoC**
  End to end with Raiku windows, supervised retries, and settlement webhooks
* **Mainnet MVP**
  AI inference provider demo that shows reliable x402 on Solana
* **GTM**
  Design Partner Program with 8 to 12 teams and public fairness reports

---

## License

MIT for the SDKs. Facilitator service under a simple usage agreement.
