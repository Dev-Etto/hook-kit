Leia em outros idiomas: [English](./README.md)

# hook-kit

[![Status](https://img.shields.io/badge/status-design%20%2F%20RFC-yellow.svg)](#status-do-projeto)
[![Zero dependências](https://img.shields.io/badge/depend%C3%AAncias%20no%20core-0-brightgreen.svg)](#por-que-usar-o-hook-kit)
[![TypeScript](https://img.shields.io/badge/TypeScript-estrito-3178C6.svg)](#api-planejada)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

Um kit **leve** e **zero-dependency** de verificação de webhooks e idempotência para Node.js e TypeScript. Projetado para gateways de pagamento e APIs orientadas a eventos, o `hook-kit` padroniza validação criptográfica de assinatura, proteção contra replay, deduplicação e bloqueio seguro de idempotência para provedores como **Stripe, Mercado Pago, Asaas, Efí (Pix) e Resend**.

> **Status do projeto:** Fase inicial de especificação e design (`pre-v0.1`). Este repositório documenta a arquitetura, as garantias e a API planejada antes da primeira release. Sugestões e discussões de design são bem-vindas via Issues.

---

## 💡 Por que usar o hook-kit?

Gateways de pagamento garantem entrega **at-least-once** (pelo menos uma vez), nunca exatamente uma vez. O mesmo webhook `payment.approved` pode chegar duas vezes no mesmo milissegundo, fora de ordem ou ser reenviado em sequência após um timeout. Além disso, cada provedor usa um header diferente, formato de assinatura HMAC próprio e regras distintas de timestamp.

Na prática, times acabam reescrevendo validações frágeis e consultas `if (jaProcessado)` que falham em condições de corrida (*race conditions*). O `hook-kit` transforma o recebimento de webhooks e a idempotência em um pipeline único, previsível e fácil de testar.

- **⚡ Core sem dependências:** Usa `node:crypto` nativo com comparação em tempo constante (`timingSafeEqual`). Sem instalar SDKs pesados apenas para validar webhooks.
- **🔐 Verificação unificada de assinaturas:** Verificadores prontos para **Stripe**, **Mercado Pago**, **Asaas**, **Efí**, **Resend** e HMAC-SHA256 genérico para integrações próprias.
- **🛡️ Idempotência segura contra concorrência:** Faz lock atômico por chave de evento (`processing` → `completed` / `failed`), impedindo que duas entregas simultâneas executem sua regra de negócio em dobro.
- **⏱️ Proteção contra replay attacks:** Valida o timestamp do webhook dentro de uma janela de tolerância configurável.
- **🔌 Armazenamento plugável:** Inclui `MemoryStore` para testes unitários e adapters oficiais para **Redis** e **PostgreSQL**.
- **🧩 Adapters de framework:** Integração direta com **Fastify**, **Express** e **Next.js Route Handlers**, garantindo leitura do `rawBody` sem quebrar a assinatura.
- **🎧 Observabilidade nativa:** Emite eventos tipados (`verified`, `duplicate`, `locked`, `completed`, `failed`, `signature_invalid`) via `EventEmitter` — mesmo padrão adotado no [`surge-kit`](https://github.com/Dev-Etto/surge-kit).
- **🎯 TypeScript estrito:** Payloads tipados, erros com códigos estáveis e zero uso de `any`.

---

## 🧭 Como funciona

```
raw request → validar assinatura e timestamp → resolver chave do evento → adquirir lock → executar handler → confirmar / liberar
```

1. **Captura do corpo bruto (`rawBody`):** Lê os bytes exatos enviados pelo provedor antes que o parser JSON altere espaços ou ordem das chaves.
2. **Validação de assinatura e timestamp:** Confere a assinatura em tempo constante e rejeita eventos antigos fora da janela de tolerância.
3. **Resolução da chave do evento:** Extrai uma chave determinística (ID do evento no provedor ou função customizada) e calcula o hash do payload.
4. **Aquisição atômica de lock:** Reserva a chave no storage configurado. Entregas simultâneas recebem resposta determinística sem competir pela mesma regra de negócio.
5. **Execução do handler:** Executa sua lógica de domínio exatamente uma vez com o evento já validado e tipado.
6. **Commit ou liberação:** Marca o evento como `completed` em caso de sucesso, ou libera/marca como retentável em falhas transitórias para que o provedor tente novamente com segurança.

---

## 🔄 Máquina de estados de idempotência

Cada chave de evento passa por estados explícitos para que seu endpoint sempre responda com o status HTTP adequado ao provedor:

| Estado | Significado | Comportamento padrão | Status HTTP sugerido |
| :--- | :--- | :--- | :--- |
| `new` | Primeira vez recebendo esta chave | Adquire lock e executa o handler | `200 OK` |
| `in_progress` | Outro worker já está processando esta mesma chave | Ignora a execução duplicada | `409 Conflict` ou `202 Accepted` |
| `completed` | Evento já processado com sucesso | Retorna o resultado salvo sem reexecutar o handler | `200 OK` |
| `failed_retryable` | Tentativa anterior falhou por erro transitório | Lock liberado; permite retry do provedor | `500 Internal Server Error` |
| `payload_mismatch` | Mesma chave reutilizada com payload diferente | Rejeita imediatamente como conflito | `422 Unprocessable Entity` |

---

## 🚀 API planejada

> Os exemplos abaixo ilustram a experiência de uso planejada para a v0.1 e podem evoluir antes da release inicial.

### Uso com Fastify e Stripe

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

### Proteção de idempotência para suas próprias rotas de pagamento

O `hook-kit` também protege endpoints como `POST /payments` quando o cliente envia um header `Idempotency-Key`:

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
      throw new Error(`A chave ${idempotencyKey} já foi usada com outro payload.`);
    }
    throw error;
  }
}
```

---

## 📦 Estrutura planejada de módulos

```text
hook-kit
├── hook-kit                       # Core, IdempotencyGuard, MemoryStore, erros tipados, EventEmitter
├── hook-kit/providers/stripe      # Verificador Stripe (HMAC + timestamp)
├── hook-kit/providers/mercadopago # Verificador Mercado Pago (x-signature)
├── hook-kit/providers/asaas       # Verificador Asaas (token/header)
├── hook-kit/providers/efi         # Verificador Efí (Pix)
├── hook-kit/providers/resend      # Verificador Resend / Svix
├── hook-kit/providers/hmac        # Verificador HMAC genérico configurável
├── hook-kit/stores/redis          # Storage com lock atômico e TTL em Redis
├── hook-kit/stores/postgres       # Storage transacional em PostgreSQL + migration SQL
├── hook-kit/adapters/fastify      # Plugin/helper para Fastify com rawBody seguro
├── hook-kit/adapters/express      # Middleware para Express
└── hook-kit/adapters/next         # Handler para Next.js App Router
```

---

## 🔗 Ecossistema

O `hook-kit` foi pensado para se integrar de forma natural ao restante da suíte:

- **[`surge-kit`](https://github.com/Dev-Etto/surge-kit):** Resiliência para chamadas externas (circuit breaker, retry, bulkhead, rate limit e fallback).
- **[`ledger-kit`](https://github.com/Dev-Etto/ledger-kit):** Motor de livro-razão financeiro de partidas dobradas (double-entry) imutável e auditável em centavos.
- **[`confere`](https://github.com/Dev-Etto/confere):** Motor determinístico e explicável de conciliação financeira comparando registros internos com extratos bancários e de PSPs.

Juntos: o **`hook-kit`** protege a entrada de eventos de pagamento → o **`ledger-kit`** registra cada centavo de forma imutável → o **`confere`** audita e prova que os valores batem com o banco.

---

## 🗺️ Roadmap

- **v0.1 — Core e primeiros provedores**
  - Core zero-dependency (`HookKit`, `IdempotencyGuard`, `MemoryStore`, erros tipados, `EventEmitter`)
  - Validação HMAC em tempo constante e janela de proteção contra replay
  - Provedores: `stripe`, `mercadopago`, `asaas` e `hmac` genérico
  - Adapter para Fastify com captura segura de `rawBody`
  - Suíte de testes unitários e de concorrência (*race conditions*)
- **v0.2 — Storages de produção e novos adapters**
  - Storage `postgres` (com migration SQL oficial) e `redis`
  - Provedores: `efi` (Pix) e `resend`
  - Adapters: Express e Next.js Route Handlers
- **v1.0 — Maturidade em produção**
  - CLI local para assinar e disparar webhooks de teste contra `localhost`
  - Benchmarks, documentação completa e 100% de cobertura no core

---

## 🤝 Status do projeto e contribuições

Este repositório está em fase de **RFC / Design**. Sugestões sobre particularidades de gateways (especialmente PSPs brasileiros), cenários de borda em locks de idempotência ou ergonomia dos adapters são bem-vindas via Issues.

---

## 📄 Licença

MIT © [João Neto (Dev-Etto)](./LICENSE)
