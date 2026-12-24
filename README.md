Read this in other languages: [Português (Brasil)](./README.pt-BR.md)

# hook-kit

[![Status](https://img.shields.io/badge/status-design%20%2F%20RFC-yellow.svg)](#project-status)
[![Zero dependencies](https://img.shields.io/badge/core%20dependencies-0-brightgreen.svg)](#why-hook-kit)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6.svg)](#planned-api)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A **lightweight**, **zero-dependency** webhook verification and idempotency toolkit for Node.js and TypeScript. Built for payment gateways and event-driven APIs, `hook-kit` standardizes cryptographic signature verification, replay protection, deduplication, and safe idempotency locking across providers like **Stripe, Mercado Pago, Asaas, Efí (Pix), and Resend**.

> **Project status:** Early design and specification (`pre-v0.1`). This repository documents the architecture, invariants, and planned API before the initial release. Feedback and design discussions are welcome via Issues.

---

## 💡 Why hook-kit?

Payment providers guarantee **at-least-once** delivery, not exactly-once. The same `payment.approved` webhook can arrive twice in the same millisecond, arrive out of order, or be retried aggressively after a timeout. Meanwhile, every provider uses a different signature header, HMAC format, and timestamp scheme.

Most codebases end up rewriting fragile signature checks and ad-hoc `if (alreadyProcessed)` queries that still fail under race conditions. `hook-kit` turns webhook ingestion and idempotency into a single, predictable, well-tested pipeline.

- **⚡ Zero-dependency core:** Uses native `node:crypto` with constant-time comparisons (`timingSafeEqual`). No bloated SDKs required just to verify a webhook.
- **🔐 Unified signature verification:** Built-in verifiers for **Stripe**, **Mercado Pago**, **Asaas**, **Efí**, **Resend**, plus a generic HMAC-SHA256 verifier for custom providers.
- **🛡️ Race-condition safe idempotency:** Acquires an atomic lock per event key (`processing` → `completed` / `failed`), preventing concurrent duplicate deliveries from executing twice.
- **⏱️ Replay attack protection:** Validates webhook timestamps against a configurable tolerance window.
- **🔌 Pluggable stores:** Ships with an in-memory store for unit tests and official adapters for **Redis** and **PostgreSQL**.
- **🧩 Framework adapters:** Drop-in integrations for **Fastify**, **Express**, and **Next.js Route Handlers**, enforcing raw body access so signatures never silently break.
- **🎧 Built-in observability:** Emits typed lifecycle events (`verified`, `duplicate`, `locked`, `completed`, `failed`, `signature_invalid`) via `EventEmitter` — the same pattern used in [`surge-kit`](https://github.com/Dev-Etto/surge-kit).
- **🎯 Strict TypeScript:** Fully typed payloads, errors with stable machine-readable codes, and zero `any`.

---

## 🧭 How it works

```
raw request → verify signature & timestamp → resolve event key → acquire lock → run handler → commit / release
```

1. **Raw request capture:** Reads the exact raw bytes sent by the provider before JSON parsing alters whitespace or key ordering.
2. **Signature & timestamp verification:** Validates the provider signature in constant time and rejects stale events outside the replay tolerance window.
3. **Event key resolution:** Extracts a deterministic idempotency key (provider event ID or custom key extractor) and computes a payload fingerprint.
4. **Atomic lock acquisition:** Claims the key in the configured store. Concurrent deliveries receive a deterministic status instead of racing through business logic.
5. **Handler execution:** Runs your domain logic once, with a typed verified event.
6. **Commit or release:** Marks the key as `completed` on success, or releases/marks as retryable on transient errors so the provider can safely retry.

---

## 🔄 Idempotency State Machine

Every incoming event key transitions through explicit states so your HTTP endpoint always returns the right status code to the provider:

| State | Meaning | Default behavior | Suggested HTTP status |
| :--- | :--- | :--- | :--- |
| `new` | First time seeing this event key | Acquire lock and execute handler | `200 OK` |
| `in_progress` | Another worker is currently processing this exact key | Skip duplicate execution | `409 Conflict` or `202 Accepted` |
| `completed` | Event already finished successfully | Return cached result without re-running handler | `200 OK` |
| `failed_retryable` | Previous attempt threw a transient error | Lock released; allow provider retry | `500 Internal Server Error` |
| `payload_mismatch` | Same idempotency key reused with a different payload hash | Reject immediately as a conflict | `422 Unprocessable Entity` |

---

## 🚀 Planned API

> The snippets below illustrate the target v0.1 developer experience and may evolve before release.

### Core usage with Fastify & Stripe

```ts
import Fastify from "fastify";
import {
  HookKit,
  InvalidSignatureError,
  PayloadMismatchError,
  type VerifiedEvent,
} from "hook-kit";
import { stripeProvider } from "hook-kit/providers/stripe";
import { postgresStore } from "hook-kit/stores/postgres";
import { fastifyWebhook } from "hook-kit/adapters/fastify";

interface PaymentSucceededPayload {
  id: string;
  type: "payment_intent.succeeded";
  data: {
    object: {
      id: string;
      amount: number;
      currency: string;
    };
  };
}

const hooks = new HookKit({
  store: postgresStore({ connectionString: process.env.DATABASE_URL ?? "" }),
  lockTtlMs: 30_000,
  idempotencyTtlSeconds: 60 * 60 * 24 * 7,
  timestampToleranceSeconds: 300,
});

const app = Fastify();

app.post(
  "/webhooks/stripe",
  fastifyWebhook<PaymentSucceededPayload>({
    hookKit: hooks,
    provider: stripeProvider({
      signingSecret: process.env.STRIPE_WEBHOOK_SECRET ?? "",
    }),
    onEvent: async (event: VerifiedEvent<PaymentSucceededPayload>) => {
      if (event.payload.type !== "payment_intent.succeeded") {
        return;
      }

      await creditCustomerOrder(event.payload.data.object);
    },
    onError: (error) => {
      if (error instanceof InvalidSignatureError) {
        return { statusCode: 401, body: { code: error.code } };
      }
      if (error instanceof PayloadMismatchError) {
        return { statusCode: 422, body: { code: error.code } };
      }
      return { statusCode: 500, body: { code: "WEBHOOK_HANDLER_FAILED" } };
    },
  }),
);
```

### Standalone idempotency guard for outgoing or API endpoints

`hook-kit` also protects your own `POST /payments` routes when clients send an `Idempotency-Key` header:

```ts
import { IdempotencyGuard, MemoryStore, PayloadMismatchError } from "hook-kit";

interface ChargeInput {
  orderId: string;
  amountCents: number;
}

interface ChargeResult {
  chargeId: string;
  status: "authorized" | "captured";
}

const guard = new IdempotencyGuard({
  store: new MemoryStore(),
  lockTtlMs: 15_000,
  ttlSeconds: 86_400,
});

export async function createCharge(
  idempotencyKey: string,
  input: ChargeInput,
): Promise<ChargeResult> {
  try {
    const outcome = await guard.execute<ChargeResult>({
      key: `charge:${idempotencyKey}`,
      payload: input,
      handler: async () => processGatewayCharge(input),
    });

    return outcome.result;
  } catch (error) {
    if (error instanceof PayloadMismatchError) {
      throw new Error(`Key ${idempotencyKey} was already used with a different payload.`);
    }
    throw error;
  }
}
```

---

## 📦 Planned Package Structure

```text
hook-kit
├── hook-kit                    # Core engine, IdempotencyGuard, MemoryStore, typed errors, EventEmitter
├── hook-kit/providers/stripe   # Stripe HMAC + timestamp verifier
├── hook-kit/providers/mercadopago # Mercado Pago x-signature verifier
├── hook-kit/providers/asaas    # Asaas webhook token/header verifier
├── hook-kit/providers/efi      # Efí (Pix) webhook verifier
├── hook-kit/providers/resend   # Resend / Svix signature verifier
├── hook-kit/providers/hmac     # Generic configurable HMAC verifier
├── hook-kit/stores/redis       # Redis atomic lock + TTL store
├── hook-kit/stores/postgres    # PostgreSQL transactional store + SQL migration
├── hook-kit/adapters/fastify   # Fastify plugin & route helper (rawBody safe)
├── hook-kit/adapters/express   # Express middleware
└── hook-kit/adapters/next      # Next.js App Router handler
```

---

## 🔗 Ecosystem

`hook-kit` is designed to work cleanly alongside the rest of the toolkit:

- **[`surge-kit`](https://github.com/Dev-Etto/surge-kit):** Outbound resilience (circuit breaker, retry, bulkhead, rate limit, fallback) for calling external APIs safely.
- **[`ledger-kit`](https://github.com/Dev-Etto/ledger-kit):** Auditable double-entry financial ledger for recording balances and transactions in integer minor units.
- **[`confere`](https://github.com/Dev-Etto/confere):** Deterministic, explainable financial reconciliation engine comparing internal records against bank and PSP statements.

Together: **`hook-kit`** guards incoming payment events → **`ledger-kit`** records immutable money movement → **`confere`** proves every cent matches the bank.

---

## 🗺️ Roadmap

- **v0.1 — Core & First Providers**
  - Zero-dependency core (`HookKit`, `IdempotencyGuard`, `MemoryStore`, typed errors, `EventEmitter`)
  - Constant-time HMAC verification and timestamp replay window
  - Providers: `stripe`, `mercadopago`, `asaas`, generic `hmac`
  - Fastify adapter with safe raw-body handling
  - Unit and concurrency race-condition test suite
- **v0.2 — Production Stores & More Adapters**
  - `postgres` store (with official SQL migration) and `redis` store
  - Providers: `efi` (Pix) and `resend`
  - Adapters: Express and Next.js Route Handlers
- **v1.0 — Production Hardening**
  - Local CLI to sign and replay test webhooks against `localhost`
  - Benchmarks, full documentation, and 100% core test coverage

---

## 🤝 Project Status & Contributing

This repository is currently in the **RFC / Design phase**. If you have suggestions on provider quirks (especially Brazilian PSPs), edge cases in idempotency locking, or adapter ergonomics, feel free to open an Issue.

---

## 📄 License

MIT © [João Neto (Dev-Etto)](./LICENSE)
