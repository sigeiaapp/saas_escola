# 00 — Arquitetura do Frontend

> Documento 00 do SDD do frontend. Fixa a stack (decisão que o BP doc 07/TEC-06 delega a esta etapa), o estilo arquitetural, a organização do código e as decisões estruturantes do frontend (ADR-W-001..007). Todo constrangimento do BP que toca a borda web (TEC-06, TEC-11, TEC-12, TEC-13, RQ-SEG, RQ-A11Y, RQ-UI, RQ-CSS, RQ-TOK) tem solução técnica mapeada em §7.

---

## 1. Stack vinculante

| Camada | Tecnologia | Versão mínima | Observação |
|---|---|---|---|
| Linguagem | **TypeScript** | 5.5+ | `strict: true`; nenhum `any` implícito; `noUncheckedIndexedAccess` |
| Biblioteca de UI | **React** | 19 | Function components + hooks; sem class components |
| Build/dev server | **Vite** | 5+ | SPA estática (ADR-W-001); HMR; build com tree-shaking e _code splitting_ por rota |
| Biblioteca-base de componentes | **shadcn/ui** | atual | Componentes copiados para `src/components/ui` (UI-01); **única** stack de UI (RQ-CSS-06) |
| Primitivos acessíveis | **Radix UI** | atual | Dependência transitiva do shadcn; WAI-ARIA APG (RQ-A11Y-02) |
| Estilização | **Tailwind CSS** | 3.4+ | Utilities sobre tokens; sem CSS-in-JS concorrente (RQ-CSS-06) |
| Tokens de design | **Style Dictionary** | 4+ | Tokens DTCG em 3 camadas → CSS vars + tema Tailwind (ADR-W-005, doc 01) |
| Estado de servidor | **TanStack Query** | 5+ | Cache, revalidação, estados de carregamento/erro padronizados |
| Cliente HTTP/tipos | **orval** + **axios** | atual | Hooks tipados + handlers MSW gerados do OpenAPI (ADR-W-004, doc 02) |
| Estado de UI | **Zustand** | 4+ | Estado efêmero/transversal de UI (tema, colapsos, perfil ativo) — não duplica estado de servidor |
| Roteamento | **React Router** | 6+ | Rotas com _lazy_ por feature; guardas por _loader_/wrapper (doc 03) |
| Formulários | **React Hook Form** + **Zod** | atual | Validação por schema; `zodResolver`; schemas espelham as regras do contrato |
| Datas | **date-fns** + **date-fns-tz** | atual | Exibição localizada pt-BR / America/Sao_Paulo (RQ-LOC) |
| Mocks | **MSW** | 2+ | _Service worker_ que serve o contrato inteiro (ADR-W-002, doc 02) |
| Testes | **Vitest** + **Testing Library** + **Playwright** + **axe-core** | atual | Pirâmide e gate de a11y no doc 11 |
| Lint/format | **ESLint** + **Prettier** + **Stylelint** | atual | Stylelint cobra os orçamentos de CSS (RQ-CSS, doc 01) |
| Gestor de pacotes | **pnpm** | 9+ | Lockfile versionado; workspaces não necessários (repo único de app) |

Ferramentas de desenvolvimento (recomendadas, não-vinculantes): `lefthook`/`husky` + `lint-staged` (pre-commit), `knip` (código morto), `vite-bundle-visualizer`.

**Proibições herdadas do BP** (cobradas no CI — doc 11): nenhum segredo no código/configuração versionada (RQ-SEG-02; o frontend não guarda segredo — toda credencial vive no servidor da API); nenhuma cor _hex_ literal em componente (RQ-CSS, toda cor referencia token); nenhum framework de UI concorrente do shadcn (RQ-CSS-06); nenhum `!important` além do orçamento (RQ-CSS-02); nenhuma data/ano/ID de negócio fixado em código (RQ-PAR-01); nenhum PII em log de browser/telemetria (RQ-SEG-06).

---

## 2. Estilo arquitetural: _feature-first_ com camadas explícitas

Organização por **feature de domínio**, espelhando os módulos do BP/API (`plataforma`, `pessoas`, `academico`, `matricula`, `rotina`, `pedagogico`, `financeiro`, `comunicacao`, `portais`, `relatorios`). Cada feature é autocontida (rotas, telas, componentes, hooks de dados, schemas de formulário, traduções) e só fala com outra feature por contratos explícitos — o paralelo, na borda, da regra de "fronteiras de módulo" da API.

- **Núcleo compartilhado** vive em `src/core/` e `src/components/`: design system, cliente de API gerado, sessão/auth, providers, roteador, formatação, primitivas de estado de página (empty/erro/carregando). É a materialização das fundações do doc 02.
- **Fronteiras de feature**: uma feature importa de outra **apenas** o que estiver exportado no `index.ts` da feature (barrel público); proibido importar arquivos internos de outra feature. Cobrado por ESLint (`import/no-internal-modules` + `boundaries`), análogo ao import-linter da API.
- **Sem lógica de negócio nos componentes de tela**: a tela compõe componentes do design system e consome _hooks_ de dados (gerados pelo orval, encapsulados por feature). Regra de exibição (formatação, máscara, badge de status) vive em utilitários do core; regra de negócio é da API.

### 2.1 Camadas dentro de cada feature

```
route (React Router) → page (composição + estados de página) → ui (componentes de domínio)
                                   ↓
                       hooks de dados (TanStack Query via orval) → cliente HTTP → API/MSW
                                   ↓
                       schema (Zod) + form (React Hook Form)
```

| Camada | Responsabilidade | Regra |
|---|---|---|
| `route` | Registro da rota, _lazy import_, guarda (perfil/autorização), _loader_ leve | Sem JSX de conteúdo; sem chamada de dados direta |
| `page` | Layout da tela, orquestração de estados empty/erro/carregando, composição | Nenhuma chamada `fetch`/`axios` direta — só hooks de dados |
| `ui` (componentes de domínio) | Apresentação de entidades do domínio (cards, tabelas, formulários) | Recebe dados por props; consome só tokens/componentes do design system |
| `data` (hooks) | `useQuery`/`useMutation` gerados (orval), _query keys_, invalidação | Única camada que conhece paths/endpoints; envelopa o envelope `{sucesso,dados,erros}` |
| `schema` | Zod de entrada de formulário + tipos derivados | Espelha as validações do contrato; mensagens em pt-BR |

### 2.2 Layout do projeto

```
web/                                  # /Users/jonathan/Projetos/SIGE/web (docs em ../refs)
├── public/                           # favicon padrão, manifest, mockServiceWorker.js (MSW)
├── index.html                        # <html lang="pt-BR"> (RQ-A11Y-05)
├── src/
│   ├── main.tsx                      # bootstrap: providers, router, MSW (condicional), tema
│   ├── app/
│   │   ├── router.tsx                # árvore de rotas (lazy por feature) — doc 03
│   │   ├── providers.tsx             # QueryClient, ThemeProvider, AuthProvider, Toaster, ErrorBoundary
│   │   └── shell/                    # App Shell de 5 áreas (UI-03): NavSidebar, AppHeader, ContextBar, PainelLateral, MainContent
│   ├── core/
│   │   ├── api/                      # cliente gerado (orval) + axios instance + interceptors (refresh, envelope, erro)
│   │   ├── auth/                     # sessão (cookie+memória), seletor de perfil, guardas, contexto de autorização (POR-01)
│   │   ├── config/                   # leitura de env público (VITE_*), nunca segredo
│   │   ├── format/                   # centavos↔Real, datas DD/MM/AAAA, máscaras CPF/CNPJ, telefone
│   │   ├── i18n/                     # dicionário pt-BR, formatação de números/moeda (Intl)
│   │   ├── states/                   # <EstadoVazio>, <EstadoErro>, <EstadoCarregando> (RQ-UI)
│   │   ├── impedimentos/             # leitura de impedimentos e badges por canal (PIL-06)
│   │   └── tela/                     # registro TELA-xxx → rota/persona/IDs (alimenta rastreabilidade)
│   ├── components/
│   │   └── ui/                       # componentes shadcn/ui copiados (botão, tabela, dialog, …)
│   ├── design-system/
│   │   ├── tokens/                   # fontes DTCG (primitive/semantic/component) — Style Dictionary
│   │   ├── theme.css                 # CSS vars geradas (não editar à mão)
│   │   └── compostos/               # componentes compostos do catálogo (UI-10..14): DataTable, GridEditavel, TreeView, Wizard, KpiCard, RichText, Calendario, HubAbas, BadgeStatus…
│   ├── features/
│   │   ├── plataforma/               # backoffice do SaaS, onboarding, white-label, flags, impersonação
│   │   ├── pessoas/                  # pessoa, parentes/atribuições, colaboradores, prospect, usuários/convites
│   │   ├── academico/                # estrutura, turmas, enturmação, disciplinas/grade, hub do aluno
│   │   ├── matricula/                # captação, ficha pública, matrícula online, requerimentos, contratos, renovação
│   │   ├── rotina/                   # diário de rotina infantil, frequência
│   │   ├── pedagogico/               # avaliação, diário de classe, notas/faltas, boletim, histórico
│   │   ├── financeiro/               # títulos, regra de cobrança, régua, CNAB/PIX, caixa, contábil, NFS-e, impedimentos
│   │   ├── comunicacao/              # comunicados, circulares, ocorrências, fotos, caixa de saída, notificações
│   │   ├── portais/                  # portais responsável/aluno/professor (consomem o contrato "do app")
│   │   ├── relatorios/               # central de relatórios, KPIs, Educacenso
│   │   └── conta/                    # login, recuperação, perfil/conta, troca de perfil
│   │       └── (cada feature: routes.tsx index.ts pages/ ui/ data/ schema/ i18n/)
│   └── test/                         # setup Vitest, render util, MSW server, fixtures sintéticas
├── e2e/                              # Playwright (fluxos + axe) — doc 11
├── orval.config.ts                   # geração do cliente + mocks a partir do OpenAPI (doc 02 / dev/contrato.md)
├── tailwind.config.ts                # consome o tema gerado pelos tokens
├── style-dictionary.config.ts        # build dos tokens DTCG
└── vite.config.ts
```

---

## 3. ADR-W-001 — SPA estática sem BFF/SSR *(status: Aceita)*

**Contexto.** TEC-06 fixa frontend React/shadcn. O BP doc 07 (TEC-20) deixa "SPA ou server-rendered conforme o SSD avaliar para SEO das páginas públicas". A API é um serviço FastAPI totalmente separado (SDD-API ADR-005: VPS, nginx, sem containers).

**Decisão (do usuário): SPA pura com Vite**, servida como _assets_ estáticos pelo nginx, sem camada Node de runtime (sem Next.js/BFF/SSR). As páginas públicas (matrícula online, ficha de inscrição, visita) são rotas da mesma SPA; o SEO dessas páginas é endereçado por _meta tags_ estáticas e pré-render opcional de marketing fora do escopo deste produto.

**Consequências.** (+) Operação trivial (só estáticos atrás do nginx, o mesmo host com TLS wildcard dos subdomínios — PLT-02); zero runtime de servidor para manter; _deploy_ é publicação de _bundle_; casa com a infra ADR-005 da API. (+) Sem dupla renderização, o modelo mental é único (cliente). (−) SEO das páginas públicas limitado ao que _meta tags_ + conteúdo client-side entregam; se uma escola exigir SEO forte de página pública, trata-se como item à parte (não bloqueia a v1). (−) Como não há BFF guardando o token, a sessão depende de **cookie httpOnly emitido pela API** (ADR-W-003) — exige cooperação da API (CORS com credenciais + CSRF).

---

## 4. ADR-W-002 — Mock-first: navegabilidade total sem a API *(status: Aceita)*

**Contexto.** A API segue em desenvolvimento (hoje em M1/M2); o frontend é construído **em paralelo por outro programador** e **não pode ficar limitado ao que a API já entregou** (decisão do usuário, 2026-06-19). É preciso criar e navegar **todas** as telas e só depois conectar à API real.

**Decisão: o contrato — não a implementação — é a fronteira.** O frontend desenvolve contra o **OpenAPI** do doc 06 (a especificação existe antes do código da API). O **orval** gera, do OpenAPI, (a) os _hooks_ TanStack Query tipados e (b) os _handlers_ **MSW** com respostas sintéticas. A app roda em **três modos de _transport_**, selecionados por env (`VITE_API_MODE`):

1. **`mock`** — MSW intercepta tudo; a app é 100% navegável sem rede. Modo padrão de desenvolvimento de tela e dos testes.
2. **`hybrid`** — endpoints já implementados na API real passam direto; os demais caem no MSW. Permite integrar domínio a domínio conforme a API entrega.
3. **`live`** — sem MSW; tudo na API real. Modo de _staging_/produção.

Regras (vinculantes):
- Toda tela tem **critério de pronto de navegabilidade** atendido no modo `mock` (fluxo percorrível, estados empty/erro/carregando demonstráveis) **antes** de qualquer integração `live`.
- Os _mocks_ vivem em `src/test/mocks/` (handlers gerados + _overrides_ de cenário: lista vazia, erro 422 de regra, item com impedimento). Cenários são dados sintéticos — **nunca PII real** (RQ-SEG-04).
- Quando um endpoint necessário **não existe** no doc 06, registra-se `[LACUNA]` em PENDENCIAS.md; o frontend prossegue com um _handler_ mock provisório marcado `// LACUNA: SIG-…` até a API publicar o contrato.

**Consequências.** (+) Frontend e API destravados um do outro; outro programador entrega telas sem esperar a API. (+) A mesma camada de mock alimenta os testes (Vitest/Playwright). (−) Há o risco de o mock divergir do contrato — mitigado porque ambos derivam do **mesmo OpenAPI** (regeneração no CI; gate de _drift_ no doc 11).

---

## 5. ADR-W-003 — Sessão no browser: cookie httpOnly + access em memória *(status: Aceita)*

**Contexto.** A API emite **JWT de acesso curto + refresh opaco rotativo** com revogação por família (SDD-API doc 00 §5, doc 06 §3.1). SPA pura, sem BFF. RQ-SEG-01/04: token validado antes de efeito, zero PII/segredo exposto.

**Decisão (do usuário): refresh em cookie `httpOnly; Secure; SameSite=Strict` escopado ao subdomínio do tenant; access token apenas em memória.** A app nunca lê o refresh (imune a XSS-exfiltração); o access fica em memória de módulo (perdido no _reload_, reemitido por `/auth/refresh` no _bootstrap_ silencioso). Proteção CSRF por _double-submit token_ (cabeçalho `X-CSRF-Token` lido de cookie não-httpOnly) nas escritas. **Nada em `localStorage`/`sessionStorage`.**

Mecânica (doc 02 detalha):
1. **Login** → API seta o cookie de refresh e devolve o access no corpo; a app guarda o access em memória e agenda renovação antes da expiração.
2. **Bootstrap** (carga da app) → tenta `POST /auth/refresh` (envia o cookie); sucesso ⇒ sessão restaurada sem novo login; falha ⇒ rota pública/login.
3. **Interceptor 401** → uma única tentativa de `refresh` e _replay_; reuso de refresh revogado ⇒ a API derruba a família ⇒ a app limpa o estado e leva ao login.
4. **Tenant** = subdomínio do `window.location.host`; o claim de tenant do token deve concordar (a API rejeita divergência — RQ-SEG-04). O frontend nunca põe tenant em path.
5. **Recursos binários** (PDF de boleto/circular, fotos) são buscados por `fetch` autenticado (cookie + access) e exibidos via `blob:` URL — nunca `<img src>` por ID público (RQ-SEG-04).

**Dependência da API (registrar como requisito cruzado):** CORS com `Access-Control-Allow-Credentials: true` e origem do subdomínio; endpoints `login`/`refresh`/`logout` operando o cookie; emissão do cookie CSRF. Itens listados em PENDENCIAS.md como requisitos que a API precisa atender para o modo `live`.

**Consequências.** (+) Postura de segurança forte (refresh inacessível a JS; sem token persistido). (−) Reload exige _round-trip_ de refresh (UX: _splash_ breve). (−) Acopla a um requisito da API (cookie+CSRF) — por isso o modo `mock`/`hybrid` permite desenvolver a UI antes de a API oferecer o cookie.

---

## 6. ADR-W-004 — Cliente e mocks gerados do OpenAPI (orval) *(status: Aceita)*

**Decisão (do usuário): orval gera o cliente e os mocks a partir do OpenAPI da API.** Saída: _hooks_ `useQuery`/`useMutation` tipados por endpoint (agrupados por _tag_ = domínio), modelos TypeScript dos schemas e _handlers_ MSW com `faker` sintético. Configuração em `orval.config.ts` (detalhe em [dev/contrato.md](dev/contrato.md)). O envelope `{sucesso, mensagem, dados, erros[]}` é desembrulhado por um _mutator_ axios compartilhado: sucesso ⇒ `dados`; `erros[]` ⇒ erro tipado por `codigo` do catálogo. Tipos e _query keys_ nunca são escritos à mão.

**Consequências.** (+) Tipos e mocks sempre derivados do contrato; refatorar a API quebra o _build_ do front (sinal cedo). (+) Menos código de cola. (−) Geração precisa de um OpenAPI estável; enquanto um trecho do contrato não existir, usa-se _handler_ mock provisório (ADR-W-002).

---

## 6-bis. ADR-W-005 — Tokens via Style Dictionary (DTCG, 3 camadas) *(status: Aceita)*

**Decisão (do usuário): tokens DTCG em 3 camadas (primitive → semantic → component) como fonte única, compilados por Style Dictionary** para CSS custom properties (consumidas pelo shadcn) e para o tema do Tailwind. White-label e dark mode são temas derivados na camada primitiva. **Sem Storybook** — o catálogo de componentes é documentado no doc 01 e exercitado por testes (Vitest/Playwright + axe) e _snapshots_ visuais. Detalhe no doc 01.

---

## 6-ter. ADR-W-006 — Repositório separado e branches espelhando ambientes *(status: Aceita)*

**Decisão (do usuário): código do frontend em repositório próprio `sige_web`** em `/Users/jonathan/Projetos/SIGE/web`, irmão de `api/` e `refs/` (specs lidas de `../refs`). Adota o **mesmo modelo de branches da API (ADR-006): `dev → stg → main`**, promoção só por PR com CI verde; _deploy_ estático automático em `stg` e em `main` (com aprovação). Cada tarefa do plano vira issue Linear `SIG-…` (mesmo workspace SIGE), com a mesma magic-word de commit/PR — norma em [dev/linear.md](dev/linear.md).

---

## 6-quater. ADR-W-007 — Estado: servidor (TanStack Query) × UI (Zustand) *(status: Aceita)*

**Decisão:** estado **de servidor** (qualquer dado vindo da API) é propriedade exclusiva do **TanStack Query** (cache, _staleness_, invalidação). Estado **de UI** efêmero e transversal (tema claro/escuro, colapso de NavSidebar/painel, perfil ativo selecionado, _draft_ não persistido) fica em **Zustand**. **Proibido** copiar dado de servidor para Zustand/Context (fonte dupla de verdade). Estado de formulário é do React Hook Form. Estado de URL (filtros, paginação, aba, status) vive na _query string_ (UI-10: filtro por status na URL).

---

## 7. Mapeamento dos constrangimentos do BP que tocam a borda web

| ID | Constrangimento | Solução neste SDD |
|---|---|---|
| TEC-06 | Frontend React/shadcn, tokens 3 camadas, a11y como gate de CI | §1 stack; ADR-W-005 tokens; doc 01; gate axe no doc 11 |
| TEC-11 | Dinheiro em centavos | `core/format` converte `valor_centavos`↔Real só na borda de exibição; inputs de moeda operam centavos (doc 02) |
| TEC-12 | Parametrização em camadas | A UI nunca decide regra: lê opções/efeitos resolvidos do contrato; telas de parametrização editam camadas (doc 10) |
| TEC-13 | Idempotência em escritas sensíveis | _mutations_ sensíveis enviam `Idempotency-Key` (uuid por tentativa de submit); _retry_ seguro (doc 02) |
| RQ-SEG-01/04 | Token validado antes de efeito; zero PII em URL; binários autorizados | ADR-W-003; binários por fetch autenticado + `blob:`; nenhum PII em rota/query/log |
| RQ-SEG-03 | Convite + senha definida pelo usuário; política moderna | Telas de convite/definição de senha (doc 04); medidor de força sem teto curto |
| RQ-SEG-05 | Dados sensíveis segregados; CPF mascarado em consulta | `core/format/cpfMascarado`; telas de consulta mascaram; revelar exige ação auditada (doc 04) |
| RQ-SEG-06 | Analytics só com consentimento; sem session-replay com PII de menores | Sem session-replay no produto; telemetria anonimizada e _opt-in_ (doc 11) |
| RQ-PAR-01 | Sem data/ano/ID de negócio em código | Tudo vem do contrato/parametrização; grep de CI proíbe literais de ano/data (doc 11) |
| RQ-UI | Estados empty/erro/carregando distintos | `core/states` obrigatório em toda `page`; lint impede _empty_ renderizado como alerta (doc 01/11) |
| RQ-A11Y-01..06 | a11y como gate de release | shadcn/Radix (APG) + axe no CI em browser real, zero critical/serious por tela (doc 11) |
| RQ-CSS-01..06 | Orçamentos de CSS; stack única | Stylelint cobra `!important`, hex literal, especificidade, z-index; uma só stack (doc 01) |
| RQ-TOK-01..04 | Tokens 3 camadas, dark mode, nomenclatura honesta, tokens de domínio | Style Dictionary; tokens de status de domínio escolar (doc 01) |
| TEC-07 (app) | App Flutter adaptado ao contrato | **Fora do escopo** (decisão 2026-06-19); os endpoints "do app" alimentam os portais web (feature `portais`) |

---

## 8. Decisões registradas

| ADR | Decisão | Status |
|---|---|---|
| ADR-W-001 | **SPA estática Vite, sem BFF/SSR**; nginx serve _assets_ | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-002 | **Mock-first**: navegabilidade total via MSW derivado do OpenAPI; 3 modos de transport | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-003 | **Sessão**: refresh em cookie httpOnly + access em memória + CSRF | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-004 | **orval** gera cliente (hooks TanStack Query) + mocks MSW do OpenAPI | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-005 | **Style Dictionary** (tokens DTCG 3 camadas → CSS vars + Tailwind); sem Storybook | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-006 | **Repo `sige_web` separado**; branches `dev→stg→main` (espelha API ADR-006) | Aceita (decisão do usuário, 2026-06-19) |
| ADR-W-007 | **Estado**: servidor no TanStack Query, UI no Zustand, URL para filtros | Aceita |
