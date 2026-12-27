# PRD & Especificação Arquitetural — AIP-CASCADE (Galpão Captura)

**Versão:** 1.0
**Status:** Núcleo sólido (outbox, idempotência, auditoria). 4 bloqueios críticos em aberto para produção (drain/cron, validação de formulário, Cell Check Go×TS, tratamento 401/409).
**Domínio:** Comércio local / e-commerce — captura de peças em galpão e publicação de anúncios no Mercado Livre via Google Sheets.
**Módulo Go:** `galpao/captura`.

---

## 1. Visão Geral & Escopo

### 1.1 Objetivo do Produto
O **AIP-CASCADE** é um PWA **offline-first** para capturar foto e dados de peças (ex.: autopeças) no galpão e transformá-los em linhas de uma planilha mestre do Google Sheets, alimentando anúncios no Mercado Livre. O sistema prioriza **nunca perder uma captura** (fila local + outbox transacional) e **nunca duplicar** (idempotência em duas camadas), mesmo com rede instável no chão de galpão.

### 1.2 Consolidação dos Módulos Herdados
| Módulo | Local | Função | Evolução |
|---|---|---|---|
| **API (Go)** | `cmd/api`, `internal/gateway`, `internal/service` | Recebe capturas, valida, grava em `capturas` + `outbox_tasks` na mesma transação. | Corrigir validação de locação/estado que rejeita dados reais (X4). |
| **Worker/Drain (Go)** | `cmd/worker`, `internal/drain` | Consome o outbox (`FOR UPDATE SKIP LOCKED`, lease, backoff, DEAD após 8) e escreve no Sheets. | Garantir disparo do drain (cron real) — hoje nada o aciona (X3). |
| **Sheets (Go)** | `internal/sheets`, `internal/spreadsheetconfig` | Detecção dos 23 layouts, allowlist de abas, escrita `RAW`. | Unificar `nextRow` (Go) e `findFirstCleanRow` (TS) — hoje divergem (X2). |
| **PWA (Next.js)** | `web/src`, `web/app/api/upload` | Câmera, fila IndexedDB, upload de foto (Upstash Blob). | Tratar 401/409 no presign (X5); exportação local sem corromper o arquivo (X9/X10). |

### 1.3 Escopo Atual (MVP v1.0) vs. Futuro
* **MVP (v1.0):**
  * Captura de foto + dados no PWA, com fila IndexedDB resiliente (`AUTH_REQUIRED`, `REJECTED`, `PENDING`, `RETRY_EXHAUSTED`).
  * Upload de foto via `/api/upload` (Upstash Blob) limitado a 1 MiB, `image/jpeg`/`png`; backend aceita só URLs `*.blob.upstash.io/captures/`.
  * Gravação transacional em `capturas` + `outbox_tasks`; worker drena para o Google Sheets (escrita `RAW`, append-only, auditoria por trigger).
  * Idempotência: `captureId` no Postgres + URL da foto 1 na coluna H antes de escrever.
* **Futuro (v2.0+):**
  * Integração direta com a API do Mercado Livre (hoje a ponte é a planilha).
  * Edição em lote e reconciliação de preços.
  * Multi-galpão com cotas e papéis adicionais.

---

## 2. Arquitetura Modular & Catálogo de Apps

### 2.1 Catálogo de Apps (Monorepo Desacoplado)
```text
aip-cascade/
├── cmd/
│   ├── api/          # Go: API HTTP (captura, presign) — ListenAndServe
│   ├── worker/       # Go: drain do outbox → Google Sheets
│   ├── migrate/      # Go: aplica migrations 001–007
│   └── mint-token/   # Go: emite JWT de operador
├── internal/
│   ├── domain/       # dqs_contract.go, fields.go (contrato de dados e campos)
│   ├── gateway/      # entrada HTTP, CORS allowlist, rate limit por X-Forwarded-For
│   ├── service/      # regras de captura e idempotência
│   ├── drain/        # claim do outbox (FOR UPDATE SKIP LOCKED, lease, backoff, DEAD@8)
│   ├── repository/   # acesso a Postgres
│   ├── sheets/ + spreadsheetconfig/  # detecção de 23 layouts, allowlist de abas, escrita RAW
│   ├── storage/      # fila/persistência local e blobs
│   └── database/     # pool e migrations
├── web/              # Next.js PWA (câmera, IndexedDB, /api/upload via Upstash Blob)
└── migrations/       # 001_capturas, 002_outbox, 003_audit, 004_sheet_tabs,
                      # 005_optimize_outbox_indexes, 006_sheet_tabs_per_mode, 007_google_sheet_config
```

### 2.2 Controles de runtime
* **CORS:** somente origens HTTPS exatas em `CORS_ALLOWED_ORIGINS` (sem wildcard; vazio desabilita cross-origin).
* **Limites de corpo:** 16 KiB em capturas, 8 KiB em presign.
* **Proxy/rate limit:** `TRUSTED_PROXIES` precisa listar os proxies reais para `X-Forwarded-For` ser considerado.
* **Upload:** `UPSTASH_BLOB_TOKEN` só no servidor Vercel; backend aceita somente URLs `*.blob.upstash.io/captures/`.
* **Drain:** claim com `FOR UPDATE SKIP LOCKED`, lease, backoff com jitter, DEAD após 8 tentativas.
* **⚠️ Em aberto (X3):** nada dispara o drain hoje (`onCreated` nil, sem `crons` no `vercel.json`); o plano Hobby da Vercel só aceita cron 1×/dia. Configurar um acionador de drain confiável é bloqueador de produção.

### 2.3 Portal Web — Implementação e Contrato de Integração
* **PWA offline-first:** fila **IndexedDB** gravada antes do sync, com ID, Web Locks e single-flight; URLs públicas das fotos já enviadas são persistidas para que um retry do POST não refaça uploads.
* **Estados da fila:** `AUTH_REQUIRED` (401 aguarda token), `REJECTED` (4xx não reenvia), `PENDING`, `RETRY_EXHAUSTED` (backoff até 8).
* **Contrato de API:**
  * `POST /api/upload` (Vercel, Upstash Blob) → URL pública da foto.
  * `POST /captura` (Go) → grava captura + outbox (mesma transação); valida URL de foto e campos.
  * `POST /presign` (Go) → credencial de upload (corpo ≤ 8 KiB).
* **⚠️ Em aberto (X4/X5):** a validação rejeita locações reais com espaço/parênteses; o presign trata 401/409 como "network" e entra em retry infinito. Corrigir antes do go-live.

---

## 3. Diagramas Arquiteturais & Lógica de Fluxo

### 3.1 Flowchart Ponta a Ponta (Captura → Sheets)
```mermaid
flowchart TD
    CAM["PWA: foto + dados da peça"] --> QUEUE["Fila IndexedDB (Web Locks, single-flight)"]
    QUEUE --> UPLOAD["POST /api/upload (Upstash Blob, ≤1MiB, jpg/png)"]
    UPLOAD --> POST["POST /captura (Go)"]
    POST --> VAL{"Validação de campos\n(locação, estado, preço)"}
    VAL -- "inválido" --> REJECT["REJECTED (não reenvia)"]
    VAL -- "ok" --> TX["TX única: capturas + outbox_tasks"]
    TX --> IDEMP{"captureId já existe\nou foto1 na coluna H?"}
    IDEMP -- "sim" --> SKIP["Idempotente: não duplica"]
    IDEMP -- "não" --> ENQ["outbox PENDING"]
    ENQ --> DRAIN["Worker drena (FOR UPDATE SKIP LOCKED, lease)"]
    DRAIN --> SHEET["Escrita RAW no Google Sheets (aba canônica)"]
    SHEET --> AUDIT["Auditoria append-only (trigger)"]
    DRAIN -- "falha 8x" --> DEAD["DEAD"]
```

### 3.2 UML — Diagrama de Classes do Domínio
```mermaid
classDiagram
    class Captura {
      +string captureId
      +string sku
      +string locacao
      +string estado
      +decimal preco
      +string fotoUrl1
      +string status
    }
    class OutboxTask {
      +UUID id
      +string captureId
      +string aba
      +string payloadJSON
      +int attempts
      +string state  // PENDING|PROCESSING|DEAD
      +time leaseUntil
    }
    class SheetTab {
      +string nomeCanonico
      +int layoutId   // 1..23
      +string mode
    }
    class AuditEntry {
      +UUID id
      +string captureId
      +string action
      +time at
    }
    Captura "1" --> "1" OutboxTask
    OutboxTask "*" --> "1" SheetTab
    Captura "1" --> "*" AuditEntry
```

### 3.3 Fluxo executável atual do editorial (não confundir com os serviços planejados)
O runtime real usa `cmd/api`, `cmd/worker`, `cmd/migrate` e `cmd/mint-token`. Não há serviço de publicação direta no Mercado Livre: a **planilha é a ponte**. A escrita é sempre `RAW` (sem interpretar fórmula) e append-only. Os bloqueios X1–X14 do plano de deploy (linha de teste nas 23 abas, divergência `nextRow`×`findFirstCleanRow`, ausência de drain, validação, 401/409) precisam ser resolvidos antes de produção.

---

## 4. Segurança, RBAC & Persistência (RLS)

### 4.1 Matriz RBAC Completa
Modelo **operador autenticado por JWT** (emitido por `cmd/mint-token`), com auditoria append-only e permissões mínimas no banco.

| Papel | Autenticação | Capturar | Upload de foto | Ver/editar planilha | Administração |
|---|---|---|---|---|---|
| **operador** | JWT (mint-token) | ✅ | ✅ (via presign) | ❌ (escrita indireta via outbox) | ❌ |
| **serviço/worker** | credencial de serviço | ❌ | ❌ | ✅ (escrita RAW no Sheets) | ❌ |
| **admin** | JWT + escopo admin | ✅ | ✅ | ✅ | ✅ (config de abas) |
| **anônimo** | — | ❌ | ❌ | ❌ | ❌ |

**Controles adicionais:**
* **Idempotência dupla:** `captureId` no Postgres + URL da foto 1 na coluna H antes de escrever.
* **Auditoria:** tabela append-only com **trigger** e permissões mínimas.
* **Segredos:** `UPSTASH_BLOB_TOKEN`, credenciais do Google e `JWT_*` só no servidor; nunca no cliente nem versionados.
* **Persistência/RLS:** PostgreSQL com auditoria append-only. O lock de sessão **não é confiável atrás de pooler em modo transaction** (Neon/Supabase porta 6543) — X14. RLS por `operador_id` nas tabelas `capturas`/`outbox_tasks` é recomendada ao abrir multi-galpão — **Planejado (não implementado)**.

### 4.2 Row Level Security (RLS) no PostgreSQL
No MVP, o isolamento é por **aplicação + privilégio mínimo**, não por RLS. A integridade vem de constraints: `outbox_events.status CHECK (...)`, `audit_log.action CHECK ('CAPTURA_APPEND')`, e `google_sheet_config` que só guarda credencial **cifrada** (`ciphertext BYTEA`, com CHECK de coerência `enabled ⇔ ciphertext`).

> **Atenção (X14):** o lock de sessão do Postgres **não é confiável atrás de pooler em modo transaction** (Neon porta 6543). Para concorrência entre a aplicação e edições manuais da planilha, o lock é global e serializa as abas.

**Planejado:** RLS por `user_id`/`galpao_id` nas tabelas `capturas` e `outbox_events`:
```sql
ALTER TABLE capturas ENABLE ROW LEVEL SECURITY;
CREATE POLICY captura_owner ON capturas
  USING (payload->>'user_id' = current_setting('app.user_id'));
```

### 4.3 Segurança de Rede, Cabeçalhos HTTP e Mitigações OWASP Top 10
* **A01:** operador autenticado por **JWT** (`JWT_SECRET`, emitido por `cmd/mint-token`); `audit_log` registra `user_id` por ação.
* **A02:** credencial do Google **cifrada em repouso** (`google_sheet_config.ciphertext`); `GOOGLE_SA_JSON_B64` só no servidor.
* **A03:** escrita no Sheets é **RAW** (nunca interpreta fórmula); SQL por prepared statements.
* **A04/A05:** CORS apenas HTTPS exato (`CORS_ALLOWED_ORIGINS`, sem wildcard); corpo ≤ 16 KiB (captura) e 8 KiB (presign); `TRUSTED_PROXIES` obrigatório para considerar `X-Forwarded-For`.
* **A08 (Integrity):** idempotência dupla (`request_id` UNIQUE + URL da foto 1 na coluna H) e `payload_hash` no audit.
* **A10 (SSRF):** backend só aceita URL de foto em `*.blob.upstash.io/captures/`.
* **Upload:** `/api/upload` (Vercel/Upstash) limita 1 MiB e `image/jpeg`/`png`; `UPSTASH_BLOB_TOKEN` só no servidor.

---

## 5. Resiliência, Error Reporting & Observabilidade

### 5.1 Error Boundaries (Frontend PWA / Next.js)
A PWA isola falhas por etapa (câmera, fila, upload, POST). A fila **IndexedDB** classifica cada item: `AUTH_REQUIRED`, `REJECTED`, `PENDING`, `RETRY_EXHAUSTED`, evitando que um erro trave a captura seguinte.

### 5.2 Logging Estruturado em JSON & Trace IDs
`request_id` (UUID) acompanha a captura do cliente → API → outbox → Sheets, e é a chave do `audit_log`. Logs em JSON permitem rastrear uma peça ponta a ponta.

### 5.3 Métricas & Resiliência de Integrações
* **Outbox:** claim `FOR UPDATE SKIP LOCKED`, `retry_count`, `next_retry_at` (backoff com jitter), `DEAD` após 8 tentativas; índices `idx_outbox_status`/`idx_outbox_next_retry_at`.
* **Idempotência:** reexecução após falha em `MarkProcessed` não duplica.
* **Google Sheets:** detecção dos 23 layouts; allowlist de abas com nome canônico; escrita `RAW`.

---

## 6. Operação & Canal Principal
> Este produto **não usa Telegram**. O canal é a **PWA + Google Sheets**, com um **drain** disparado por cron.

### 6.1 Acionamento do Drain
O worker consome o outbox; o disparo é protegido por `CRON_SECRET`. **Pendência (X3):** garantir um cron confiável (o plano Hobby da Vercel limita a 1×/dia) ou um scheduler no Railway.

### 6.2 Fluxo de Captura & Escrita Auditada
Operador captura → POST idempotente → outbox → drain escreve RAW na aba canônica → `audit_log` append-only registra `payload_hash` e `target_row`.

---

## 7. DDL vigente
```sql
CREATE TABLE capturas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id UUID UNIQUE NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    capture_id UUID NOT NULL REFERENCES capturas (id) ON DELETE CASCADE,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING'
      CHECK (status IN ('PENDING','PROCESSING','PROCESSED','DEAD')),
    retry_count INTEGER NOT NULL DEFAULT 0,
    next_retry_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id UUID NOT NULL,
    user_id UUID NOT NULL,
    action VARCHAR(64) NOT NULL CHECK (action IN ('CAPTURA_APPEND')),
    payload_hash BYTEA NOT NULL,
    target_row JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);  -- append-only
CREATE TABLE sheet_tabs (
    name TEXT PRIMARY KEY,
    ordinal INTEGER NOT NULL UNIQUE,
    refreshed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE google_sheet_config (
    id SMALLINT PRIMARY KEY CHECK (id = 1),
    enabled BOOLEAN NOT NULL,
    ciphertext BYTEA,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK ((enabled AND ciphertext IS NOT NULL) OR (NOT enabled AND ciphertext IS NULL))
);
```
*(migrations 005/006 otimizam índices do outbox e tornam a chave de `sheet_tabs` composta por `source_mode`.)*

## Planejado (não implementado)
- Integração direta com a API do Mercado Livre (hoje via planilha).
- RLS por operador/galpão; multi-galpão.
- Cron de drain robusto (resolver X3) e exportação local sem corromper o arquivo (X9/X10).

---

## 8. Estratégia de Testes & Qualidade (TDD / AAA)
* **Go:** `go test -race ./...` (unit + integração); `TestNextRowPreservesBlankRowPositions` guarda a regra do Cell Check.
* **Web:** `vitest` (31 testes), `npm run build`, `npm audit` sem vuln de produção. **Gate de cobertura web 80%** (hoje 68,7% — X8).
* **Padrão AAA**; achados X1–X14 corrigidos por teste vermelho→verde.

---

## Deploy & Operação

### 1. Topologia de Deploy
| Peça | Tecnologia | Plataforma |
|---|---|---|
| PWA + `/api/upload` | Next.js + Upstash Blob | Vercel |
| API | Go (`cmd/api`) | Railway |
| Worker/Drain | Go (`cmd/worker`) | Railway (+ cron) |
| Banco | PostgreSQL | Neon |
| Fotos | Upstash Blob | Upstash |
| Destino | Google Sheets | Google |

### 2. Configuração por Plataforma
* **2.1 Neon:** migrations 001–007; usuário de app com privilégio mínimo; cuidado com pooler (X14).
* **2.2 Vercel:** `/api/upload` com `UPSTASH_BLOB_TOKEN` (server-only); `CORS_ALLOWED_ORIGINS` HTTPS exatos.
* **2.3 Railway:** `cmd/api` + `cmd/worker`; cron para o drain (`CRON_SECRET`); `TRUSTED_PROXIES`.
* **2.4 Telegram:** **não se aplica**.

### 3. Matriz de Variáveis de Ambiente (resumo)
`DATABASE_URL`, `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`, `TRUSTED_PROXIES`, `CRON_SECRET`, `GOOGLE_SA_JSON_B64`, `GOOGLE_SPREADSHEET_ID`, `GOOGLE_SHEET_NAMES`, `UPSTASH_BLOB_TOKEN` (Vercel), `DEV_MODE`, `SHEET_SEED_PATH`, `SMOKE_API_BASE_URL`, `SMOKE_PHOTO_BASE_URL`, `MIGRATE_TEST_DATABASE_URL`.

### 4. Ordem Recomendada de Provisionamento
1. Neon + migrations → 2. Upstash Blob (token) → 3. Railway API → 4. Railway Worker + cron → 5. Vercel (PWA) → 6. smoke (`SMOKE_API_BASE_URL`/`SMOKE_PHOTO_BASE_URL`).

---

## 9. Plano de Deploy, Pendências & Critérios de Aceite

### 9.1 Topologia de Deploy & CI/CD
CI: `go test -race`, `vitest`, build e `npm audit`; golangci-lint alinhado ao `go.mod`.

### 9.2 Pendências Priorizadas (Backlog MVP) — bloqueadores críticos
- [ ] **X3:** cron/drain confiável (eventos não ficam PENDING).
- [ ] **X2:** unificar `nextRow` (Go) × `findFirstCleanRow` (TS).
- [ ] **X4:** validação aceitar locações reais (espaço/parênteses).
- [ ] **X5:** presign tratar 401→`AUTH_REQUIRED` e 409→idempotente.
- [ ] **X1/X6:** remover linha de teste das 23 abas; corrigir aba com espaço final.
- [ ] **X8:** cobertura web ≥ 80%.

### 9.3 Critérios de Aceite da Próxima Release (v1.0.0)
- [AC-01] Captura offline enfileira e sincroniza sem perder nem duplicar.
- [AC-02] Drain dispara automaticamente e esvazia o outbox.
- [AC-03] Escrita RAW cai na primeira linha limpa correta das 23 abas.
- [AC-04] Validação aceita os dados reais do cadastro.
- [AC-05] Credencial do Google cifrada; nada sensível no cliente.
- [AC-06] Suítes Go/Web verdes; cobertura web ≥ 80%.
