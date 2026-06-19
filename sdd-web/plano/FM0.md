# FM0 — Fundações do app

> Milestone 0 do frontend: o esqueleto navegável e os gates desde o primeiro dia. Ao fim de FM0, a app sobe em modo `mock`, exibe a shell de 5 áreas com rotas vazias, tem cliente/sessão/tokens/CI prontos, e `pnpm check` + `pnpm e2e` rodam verdes. Specs: [00](../00-arquitetura.md), [01](../01-design-system.md), [02](../02-fundacoes.md), [11](../11-qualidade-e-operacao.md), [dev/contrato.md](../dev/contrato.md), [dev/CLAUDE-web.md](../dev/CLAUDE-web.md).

Pré-condição (setup manual, uma vez): repo `sige_web` inicializado em `/Users/jonathan/Projetos/SIGE/web`, `CLAUDE.md` copiado de `../refs/sdd-web/dev/CLAUDE-web.md`, branches `dev/stg/main`, Linear MCP conectado (`../dev/linear.md` §2). `../refs` acessível como diretório irmão.

---

## [ ] FM0.1 — Esqueleto Vite + TypeScript + pnpm
- **Specs**: doc 00 §1, §2.2 (layout). 
- **Entregáveis**: projeto Vite React+TS (`strict`, `noUncheckedIndexedAccess`), pnpm, estrutura de pastas do doc 00 §2.2 (vazia), ESLint + Prettier + Stylelint configurados com os gates do doc 11 §2 (boundaries de feature, jsx-a11y, orçamentos de CSS), `index.html` com `lang="pt-BR"`. Scripts `dev/gen/test/e2e/check` no `package.json` (alvos exatos do CLAUDE-web.md).
- **Aceite**: `pnpm check` verde no esqueleto; `pnpm dev` sobe; lint falha se importar arquivo interno de outra feature (teste com import proibido).

## [ ] FM0.2 — Tailwind + shadcn/ui + pipeline de tokens (Style Dictionary)
- **Specs**: doc 00 ADR-W-005; doc 01 §1, §5.2.
- **Entregáveis**: Tailwind 3.4 + shadcn/ui inicializado (`components/ui`), tokens DTCG em 3 camadas (`design-system/tokens/`) com Style Dictionary gerando `theme.css` (CSS vars) e o `theme.extend` do Tailwind; dark mode por `data-theme`; tokens semânticos de domínio (doc 01 §1.3) declarados; Stylelint cobrando orçamentos (sem hex literal, `!important` ≤ orçamento, z-index ≤ 999).
- **Aceite**: trocar `data-theme` alterna claro/escuro sem reload; `pnpm gen` (tokens) sem diff; Stylelint barra um hex literal de teste.

## [ ] FM0.3 — Cliente de API gerado (orval) + envelope + erros
- **Specs**: doc 00 ADR-W-004; doc 02 §2; dev/contrato.md.
- **Entregáveis**: `contracts/openapi.v1.json` (cópia fixada — usar o OpenAPI disponível da API ou um mínimo do doc 06 §3.1 enquanto não houver), `orval.config.ts` (`react-query`, `mock: true`, `tags-split`, mutator), `core/api/mutator.ts` (axios: auth/CSRF, desembrulho do envelope `{sucesso,dados,erros}`, paginação), `core/api/erros.ts` (mapa `codigo`→pt-BR). Geração em `core/api/gen/`.
- **Aceite**: um endpoint (`/conta/sessao`) gera hook + tipo + handler MSW; teste unitário do mutator (sucesso→dados; erro→ErroApi); `pnpm gen` sem diff.

## [ ] FM0.4 — MSW e modos de transport (mock-first)
- **Specs**: doc 00 ADR-W-002; doc 02 §9; dev/contrato.md §4–5.
- **Entregáveis**: MSW (`browser.ts`/`server.ts`), `VITE_API_MODE` (`mock|hybrid|live`), `src/test/mocks/` (handlers gerados + `store.ts` em memória + `cenarios/`), `pendentes.ts` para `hybrid`. `main.tsx` inicia o worker condicionalmente.
- **Aceite**: app sobe em `mock` sem rede; cenário `vazio`/`erro_regra` selecionável em teste; nenhum PII nos mocks (grep).

## [ ] FM0.5 — Sessão: cookie httpOnly + access em memória + CSRF
- **Specs**: doc 00 ADR-W-003; doc 02 §1.
- **Entregáveis**: `core/auth/sessionStore` (access em memória), interceptor 401→refresh+replay, fluxo de bootstrap, CSRF header em escritas, `core/tenancy/tenantAtual()` por subdomínio, `core/api/binario.ts` (fetch autenticado→`blob:`). Tudo exercível via MSW (mock do `login`/`refresh`).
- **Aceite**: testes — bootstrap restaura sessão via refresh mockado; 401 dispara um refresh e replay; reuso de refresh revogado (mock) → logout; nenhum token em localStorage (grep).

## [ ] FM0.6 — Providers, QueryClient e ErrorBoundary
- **Specs**: doc 02 §10.
- **Entregáveis**: `app/providers.tsx` na ordem do doc 02 §10 (ErrorBoundary→QueryClient→Theme→Auth→Tooltip/Toaster→Router); config do QueryClient (retry só GET, staleTime por tipo, onError global ao Toaster).
- **Aceite**: erro de render cai no `<EstadoErro>` de app; toast aparece para erro não tratado.

## [ ] FM0.7 — Estados de página (vazio/carregando/erro) e formatação
- **Specs**: doc 01 §4; doc 02 §8.
- **Entregáveis**: `core/states/` (`EstadoVazio`/`EstadoCarregando`/`EstadoErro`), `core/format/` (centavos↔Real, datas pt-BR/America/Sao_Paulo, máscaras CPF/CNPJ/telefone/CEP, CPF mascarado), `core/i18n/` (dicionário pt-BR base).
- **Aceite**: testes de `core/format` (centavos, datas, máscaras); lint impede `EstadoVazio` renderizado como `Alert` (regra/anti-padrão); axe sem violação nos três estados.

## [ ] FM0.8 — App Shell de 5 áreas (estrutura)
- **Specs**: doc 01 §2; doc 00 §2.2 (`app/shell`).
- **Entregáveis**: `AppShell` com NavSidebar (colapsável 290↔80), AppHeader (64px, slots), ContextBar (slot condicional), PainelLateral (reservado v1), MainContent (1–3 colunas auto). Estado de colapso em Zustand (`core/ui/store`), persistido.
- **Aceite**: colapsos funcionam e redistribuem larguras; axe sem violação na shell; snapshot visual claro/escuro.

## [ ] FM0.9 — Router e guardas (esqueleto)
- **Specs**: doc 02 §6; doc 03 §2.
- **Entregáveis**: `app/router.tsx` com a árvore do doc 03 §2 (rotas lazy, páginas placeholder por feature), `<RotaPrivada>`, `<RotaPorPerfil>`, rotas públicas; `core/auth/useAutorizacao` (lê `/conta/permissoes` mockado).
- **Aceite**: navegação entre áreas; rota privada sem sessão → `/login`; rota sem permissão → `<EstadoErro>` 403.

## [ ] FM0.10 — Registro de telas (TELA-xxx) e nav declarativa
- **Specs**: doc 03 §3, §5; doc 12.
- **Entregáveis**: `core/tela/` (registro `TELA-xxx`→rota/persona/IDs) e `core/nav` (agrega `features/*/nav.ts`, filtra por perfil/permissão).
- **Aceite**: NavSidebar montada do registro; item sem permissão não aparece; teste do filtro por perfil.

## [ ] FM0.11 — Catálogo de componentes compostos (parte 1: dados)
- **Specs**: doc 01 §3.1.
- **Entregáveis**: `DataTable` (busca, filtros/status na URL, paginação server-side, ordenação, linha clicável, ações em lote, 3 estados), `KpiCard`, `BadgeStatus` (tokens de domínio), `Breadcrumbs`, `Tabs`.
- **Aceite**: testes de componente (variantes/estados/teclado/axe); `DataTable` lê/escreve query string; snapshot.

## [ ] FM0.12 — Pipeline de CI e gates
- **Specs**: doc 11 §2; doc 00 ADR-W-006.
- **Entregáveis**: `ci.yml` (push em `dev`, PR para `stg`/`main`) com todos os gates do doc 11 §2 (type-check, lint, stylelint, drift de contrato/tokens, greps, unit/componente, a11y Playwright+axe, visual, build); `deploy-stg.yml`/`deploy-prod.yml` como esqueletos desativados.
- **Aceite**: CI verde no esqueleto; um PR com hex literal/violação axe falha o gate correspondente (verificado).

## [ ] FM0.13 — Verificação de FM0
- Rode `pnpm check` + `pnpm e2e`; confirme app navegável em `mock` com shell e rotas placeholder; abra PR `dev→stg` listando as issues (`SIG-…`) e feche o Project do milestone no Linear.

> Ao concluir cada tarefa: aceites + `pnpm check` verdes; issue para **Concluído** com evidência; `[x]` aqui; commit citando `SIG-…`.
