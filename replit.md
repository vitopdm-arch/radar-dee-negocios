# Radar de Negócio IA

Uma plataforma de prospecção inteligente que analisa os hábitos da rede de contatos para recomendar oportunidades de negócio com IA (Gemini).

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — roda o servidor API (porta 8080)
- `pnpm --filter @workspace/radar-negocio run dev` — roda o frontend (porta dinâmica)
- `pnpm run typecheck` — typecheck completo em todos os pacotes
- `pnpm run build` — typecheck + build todos os pacotes
- `pnpm --filter @workspace/api-spec run codegen` — regera hooks e schemas Zod do OpenAPI
- `pnpm --filter @workspace/db run push` — push das mudanças no schema (apenas dev)
- Variáveis obrigatórias: `DATABASE_URL`, `JWT_SECRET`, `SESSION_SECRET`
- Variáveis opcionais: `GEMINI_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + shadcn/ui + Tailwind CSS + wouter + TanStack Query + Recharts
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validação: Zod (`zod/v4`), `drizzle-zod`
- Codegen API: Orval (a partir do OpenAPI spec)
- Auth: JWT no localStorage, Bearer token em todas as requisições autenticadas
- IA: Google Gemini (com fallback mockado se sem chave)
- Pagamento: Stripe R$27 one-time (com mock se sem chave)

## Where things live

- `lib/api-spec/openapi.yaml` — contrato OpenAPI (fonte da verdade)
- `lib/db/src/schema/` — schema do banco (Drizzle ORM)
- `lib/api-client-react/src/` — hooks React Query gerados pelo Orval
- `artifacts/api-server/src/routes/` — rotas Express
- `artifacts/api-server/src/middlewares/auth.ts` — middleware JWT
- `artifacts/radar-negocio/src/` — frontend React
- `artifacts/radar-negocio/src/hooks/use-auth.tsx` — contexto de autenticação

## Architecture decisions

- **Contract-first API**: OpenAPI spec define o contrato; Orval gera hooks e schemas automaticamente
- **JWT no localStorage**: frontend envia `Authorization: Bearer <token>` via `setAuthTokenGetter` do custom-fetch
- **Social tracking via Referer**: GET `/api/invites/:token` detecta Facebook/Instagram/WhatsApp pelo header Referer
- **Admin oculto em `/x-admin`**: rota não listada no nav, separada do fluxo principal
- **Fallback sem chaves externas**: Gemini e Stripe têm mock responses quando as chaves não estão configuradas

## Product

- Cadastro/login de usuários
- Criação de links de convite rastreáveis (com ?ref=facebook/instagram/whatsapp)
- Formulário público em `/f/:token` — hábitos de consumo + habilidades/hobbies em 2 passos
- Dashboard com banco de contatos, banco de interesses, estatísticas sociais por fonte
- Gerador de estratégia de negócio com IA (Gemini)
- Paywall Stripe R$27 one-time para acesso às funcionalidades premium
- Painel admin oculto em `/x-admin`
- Exportação PDF do relatório de estratégia

## User preferences

- Interface em português (pt-BR)
- Tema escuro azul profundo
- Sem emojis na interface

## Gotchas

- `setAuthTokenGetter` é exportado do root `@workspace/api-client-react`, NÃO de `@workspace/api-client-react/src/custom-fetch`
- Após mudanças em `lib/*`, rodar `pnpm run typecheck:libs` antes do typecheck dos artifacts
- `String(req.params.token)` necessário para satisfazer o tipo do Drizzle `eq()` (params é `string | string[]`)
- Webhook do Stripe precisa de raw body — middleware configurado em `app.ts` antes do json parser

## Pointers

- Ver skill `pnpm-workspace` para estrutura do workspace, TypeScript e detalhes dos pacotes
- Admin credentials: env vars `ADMIN_EMAIL` e `ADMIN_PASSWORD`
