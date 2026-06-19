# 11 — Qualidade e Operação

> Documento 11 do SDD do frontend. Define a pirâmide de testes, os gates de CI (a11y como gate de release, orçamentos de CSS, type-check, lint, _drift_ de contrato/tokens, build), a estratégia MSW nos testes, o _deploy_ estático (branches ADR-006/ADR-W-006) e a observabilidade no browser. Espelha, na borda, o doc 08 do SDD da API.

---

## 1. Pirâmide de testes

| Nível | Ferramenta | Cobre | Quando |
|---|---|---|---|
| **Unidade** | Vitest | `core/format` (centavos/datas/máscaras), `core/api` (desembrulho de envelope, mapa de erro, refresh), guardas de autorização, schemas Zod | Toda função pura/utilitário; rápido, sem DOM |
| **Componente** | Vitest + Testing Library + `jest-axe` | Componentes do design system (`compostos/`): variantes, estados (vazio/erro/carregando), teclado, **axe sem violação** | Todo componente compartilhado; substitui o Storybook (ADR-W-005) como documentação executável |
| **Tela/integração** | Vitest + Testing Library + **MSW** | Cada `page`: render, fluxo, os 3 estados (via cenários MSW), submissão de formulário, invalidação de cache | Toda `TELA-xxx` — é o que prova a **navegabilidade mock** (ADR-W-002) |
| **E2E + a11y** | Playwright + `@axe-core/playwright` | Jornadas críticas ponta a ponta no modo `mock` (login→hub→ação; matrícula online; geração de cobrança com simulação) e **axe em browser real por tela** | Gate de release; roda no CI |
| **Visual** | Playwright _screenshots_ | _Snapshots_ de componentes/telas-chave (claro/escuro, colapsos da shell) | Detecta regressão visual; sem Storybook/Chromatic |

Convenções: testes ao lado do código (`*.test.tsx`) ou em `e2e/`; _fixtures_ sintéticas (sem PII — RQ-SEG-04); seletores por _role_/_label_ (reforça a a11y). Cada `TELA-xxx` tem ao menos um teste de tela que exercita os três estados.

---

## 2. Gates de CI (`pnpm check` + jobs do pipeline)

Pipeline em GitHub Actions (`ci.yml`), espelhando ADR-006: roda em push na `dev` e em PRs para `stg`/`main`. Um PR só promove com tudo verde.

| Gate | Cobra | Falha se |
|---|---|---|
| **type-check** | `tsc --noEmit` (strict) | Qualquer erro de tipo |
| **lint** | ESLint (+ `jsx-a11y`, _boundaries_ de feature) | Erro de lint; import de arquivo interno de outra feature; violação a11y estática |
| **stylelint** | Orçamentos de CSS (doc 01 §5.2) | `!important` acima do orçamento; hex literal em componente; z-index > 999; breakpoint literal; dependência de framework de UI concorrente |
| **drift de contrato** | `pnpm gen` (orval) sem _diff_ | Cliente/mocks fora de sincronia com `contracts/openapi.v1.json` |
| **drift de tokens** | Style Dictionary _build_ sem _diff_ | `theme.css`/tema Tailwind fora de sincronia com os tokens DTCG |
| **greps proibitivos** | Sem segredo, sem PII, sem data/ano/ID hardcoded | Literal de ano/data de negócio em `src/`; padrão de CPF/e-mail/telefone real em mock/exemplo; segredo |
| **unit + componente** | Vitest | Qualquer teste vermelho; axe com violação em componente |
| **a11y (gate de release)** | Playwright + axe em browser real | **≥1 violação critical/serious em qualquer `TELA-xxx`** (RQ-A11Y-06) |
| **visual** | Playwright _snapshots_ | Regressão visual não aprovada |
| **build** | `vite build` | Build quebrado; _bundle_ acima do orçamento de tamanho (alerta) |

> O gate de a11y é **de release**: zero violações critical/serious por tela. É a correção direta da dívida da referência (318 telas reprovadas — BP doc 05).

---

## 3. MSW nos testes (mock-first)

- `src/test/server.ts` (node) injeta o MSW em Vitest; `e2e` usa o _worker_ no browser (modo `mock`).
- Cada teste seleciona o **cenário** por endpoint (`vazio`, `erro_regra` 422, `com_impedimento`…) sobrepondo o handler padrão (doc 02 §9 / dev/contrato.md §4).
- O mesmo _store_ em memória dá coerência cross-tela nas jornadas E2E (criar → aparece na lista).
- _Drift_: como handlers e tipos derivam do mesmo OpenAPI, o gate de contrato impede o mock de divergir do contrato real.

---

## 4. Deploy estático (ADR-W-006 / ADR-006)

- **Branches espelham ambientes**: `dev` (trabalho/local, modo `mock`/`hybrid`) → `stg` (staging, modo `live` contra a API de staging, _deploy_ automático) → `main` (produção, _deploy_ com aprovação). Promoção só por PR com CI verde. Nunca commitar direto em `stg`/`main`.
- **Build por ambiente**: `vite build` com `VITE_API_MODE` e `VITE_API_BASE_URL` do ambiente. Saída = _assets_ estáticos publicados no nginx (mesmo host/TLS wildcard dos subdomínios — ADR-005 da API). `deploy-stg.yml`/`deploy-prod.yml` nascem como esqueletos desativados e são ativados no milestone de go-live.
- **Cache/versionamento**: _assets_ com _hash_; `index.html` sem cache; _service worker_ do MSW **não** vai para `live`.
- **SPA fallback**: nginx serve `index.html` para rotas desconhecidas (client-side routing).

---

## 5. Observabilidade no browser (RQ-SEG-06)

- **Erros**: `ErrorBoundary` de app + captador global; envio a um coletor de erros **sem PII** (mensagens sanitizadas), com consentimento. **Sem session-replay** em telas com PII de menores.
- **Telemetria**: anonimizada, _opt-in_, base legal explícita (RQ-SEG-06). Eventos de produto sem identificadores pessoais.
- **Performance**: orçamento de _bundle_ por rota (code splitting); métricas Web Vitals coletadas anonimamente; prioridade de disponibilidade para a rotina de sala em horário letivo (RQ-LOC) — telas de chamada/planilha com _retry_/_save parcial_ resilientes (doc 07).

---

## 6. Definição de pronto (resumo operacional)

Toda tarefa (ver `dev/CLAUDE-web.md`): aceites do plano + `pnpm check` verde + telas tocadas **navegáveis no modo mock com os 3 estados** + **a11y sem critical/serious** nas telas tocadas + endpoints conferem com o doc 06 + `[x]` no plano + issue Linear **Concluído** com evidência + commit citando `SIG-…`.
