# Contrato — geração do cliente e dos mocks a partir do OpenAPI

> Norma de como o `sige_web` consome o **contrato** da API (`/api/v1` e `/api/publica/v1`) sem depender da implementação da API — base da estratégia _mock-first_ (ADR-W-002) e do cliente gerado (ADR-W-004). O contrato canônico é o **SDD-API doc 06**; a forma serializável é o **OpenAPI** que o FastAPI gera por versão.

---

## 1. Fonte do OpenAPI

A API expõe `openapi.json` por versão (SDD-API doc 06 §1.5). O `sige_web` versiona uma **cópia fixada** do schema em `contracts/openapi.v1.json` (atualizada por PR quando a API publica mudança de contrato). Isso garante _build_ reprodutível e desacopla o frontend de a API estar no ar.

- Atualizar o contrato: baixar o `openapi.json` da API (do repo `sige_api` ou do ambiente), substituir `contracts/openapi.v1.json`, rodar `pnpm gen`, resolver _diffs_ de tipo, commitar citando a issue.
- Enquanto um trecho do contrato **não existe** no OpenAPI: o frontend trabalha com um _handler_ MSW provisório em `src/test/mocks/pendentes.ts`, marcado `// LACUNA: SIG-…`, e registra a `[LACUNA]` em `../PENDENCIAS.md`. Quando a API publicar, troca-se pelo gerado.

## 2. orval (`orval.config.ts`)

Gera, em `src/core/api/gen/`, agrupado por _tag_ do OpenAPI (= domínio):
- **hooks** TanStack Query por endpoint (`useQuery`/`useMutation`), com _query keys_ e tipos;
- **modelos** TypeScript dos schemas;
- **handlers MSW** com respostas sintéticas (`faker`) — base dos cenários.

Configuração-chave:
- `client: 'react-query'`, `mock: true` (MSW), `mode: 'tags-split'`.
- `override.mutator` → `src/core/api/mutator.ts` (axios único: injeta auth/CSRF, desembrulha o **envelope** `{sucesso,mensagem,dados,erros[]}`, trata 401/refresh — doc 02 §2).
- `override.query` → `staleTime`/`retry` padrão por tipo.
- Saída **gerada**: nunca editar; o CI roda `pnpm gen` e falha se houver _diff_ (drift).

## 3. Envelope e erros

O `mutator` traduz o envelope:
- `sucesso:true` → retorna `dados` (e expõe `paginacao` quando presente);
- `sucesso:false` → lança `ErroApi` com `erros[]` (cada `{codigo, mensagem, campo}`);
- mapa `codigo → mensagem pt-BR` em `src/core/api/erros.ts`, espelhando o catálogo de erros da API (`core/http/erros.py`). Código novo na API → adicionar aqui (senão cai no genérico).

## 4. MSW — handlers, cenários e store

- `src/test/mocks/handlers.ts` — compõe os handlers gerados + overrides.
- `src/test/mocks/cenarios/` — por endpoint: `vazio`, `erro_regra` (422 com `codigo`), `com_impedimento`, etc., selecionáveis em teste e por _dev panel_.
- `src/test/mocks/store.ts` — _store_ em memória para coerência cross-tela (criar numa tela reflete na lista). Dados **sintéticos**, sem PII real (RQ-SEG-04).
- `src/test/mocks/browser.ts` (worker) e `server.ts` (node/teste).

## 5. Modos de transport

`VITE_API_MODE`: `mock` (MSW intercepta tudo), `hybrid` (só endpoints de `pendentes.ts` no MSW; resto na API), `live` (sem MSW). Default de dev/teste: `mock`.

## 6. Idempotência e binários

- Escritas sensíveis enviam `Idempotency-Key` (uuid por submit) — TEC-13; o handler mock também respeita (repetição = no-op com mesma resposta) para o comportamento ser fiel.
- Binários (PDF/foto) não têm envelope: o gerado para esses paths usa `responseType: 'blob'` via `core/api/binario.ts`; mocks devolvem um blob sintético.

## 7. Gate de CI
`pnpm check` inclui `pnpm gen` + verificação de _diff_ zero (contrato e tokens em dia) e a varredura de PII no `contracts/openapi.v1.json` herdada do princípio da API (sem CPF/e-mail/telefone reais nos exemplos).
