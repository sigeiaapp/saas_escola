# Prompts — FM0 (Fundações do app)

> Pré-condição: repo `sige_web` inicializado em `/Users/jonathan/Projetos/SIGE/web` conforme o [README](README.md) (git init, `CLAUDE.md` na raiz, `../refs` acessível). Um prompt por sessão, na ordem.

## FM0.1 — Esqueleto Vite + TypeScript + pnpm

```
Implemente a tarefa FM0.1 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs citadas (doc 00 §1, §2.2) antes de codar.
O CLAUDE.md já existe na raiz (setup manual) — confira e não recrie. Crie o esqueleto Vite React+TS com strict total e a estrutura de pastas do doc 00 §2.2 (pastas podem nascer vazias). ESLint + Prettier + Stylelint já com os gates do doc 11 §2: boundaries de feature (importar de outra feature só pelo index.ts), jsx-a11y, e os orçamentos de CSS (sem hex literal, !important ≤ orçamento, z-index ≤ 999). index.html com <html lang="pt-BR">.
Use os nomes EXATOS de scripts do package.json que o CLAUDE.md declara (dev/gen/test/e2e/check) — os prompts seguintes dependem deles.
Ao final: aceites verdes + pnpm check; mova a issue no Linear para Concluído com evidência, marque [x] no plano e commite citando o ID da issue (SIG-…).
```

## FM0.2 — Tailwind + shadcn/ui + tokens (Style Dictionary)

```
Implemente a tarefa FM0.2 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 00 ADR-W-005; doc 01 §1, §5.2) antes de codar.
Tokens DTCG em TRÊS camadas (primitive→semantic→component) como fonte única; Style Dictionary gera theme.css (CSS vars consumidas pelo shadcn) e o theme.extend do Tailwind — nunca edite a saída à mão. Dark mode por data-theme no <html>, completo desde já. Declare os tokens semânticos de domínio do doc 01 §1.3 (status de matrícula/financeiro/boleto/foto/job/impedimento). Stylelint cobra os orçamentos.
Ao final: aceites verdes + pnpm check; Linear Concluído com evidência; [x] no plano; commit citando SIG-….
```

## FM0.3 — Cliente de API gerado (orval) + envelope + erros

```
Implemente a tarefa FM0.3 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 00 ADR-W-004; doc 02 §2; dev/contrato.md) antes de codar.
O cliente e os mocks são GERADOS por orval do OpenAPI (contracts/openapi.v1.json) — nunca editados à mão. Se a API ainda não publicou o OpenAPI, monte um mínimo a partir do doc 06 §3.1 (auth/conta) e marque os demais como pendentes. O mutator axios desembrulha o envelope {sucesso,mensagem,dados,erros[]}: sucesso→dados, erro→ErroApi tipado por codigo; expõe paginacao. Mapa codigo→pt-BR em core/api/erros.ts espelhando o catálogo da API (PW-004 em aberto).
Ao final: aceites verdes + pnpm check (incl. pnpm gen sem diff); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.4 — MSW e modos de transport (mock-first)

```
Implemente a tarefa FM0.4 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 00 ADR-W-002; doc 02 §9; dev/contrato.md §4–5) antes de codar.
Três modos por VITE_API_MODE: mock (MSW intercepta tudo — padrão), hybrid (só endpoints de pendentes.ts no MSW), live (sem MSW). Handlers gerados + store em memória (coerência cross-tela: criar reflete na lista) + cenarios/ (vazio, erro_regra 422, com_impedimento). Dados SINTÉTICOS sempre — zero PII (grep de CI cobra).
Ao final: aceites verdes + pnpm check; app sobe em mock sem rede; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.5 — Sessão: cookie httpOnly + access em memória + CSRF

```
Implemente a tarefa FM0.5 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 00 ADR-W-003; doc 02 §1) antes de codar.
Access SÓ em memória (sessionStore de módulo, nunca localStorage); refresh é cookie httpOnly emitido pela API (no mock, simule o set-cookie/refresh). Bootstrap tenta /auth/refresh; interceptor 401 faz UMA tentativa de refresh + replay; reuso de refresh revogado → logout. X-CSRF-Token nas escritas. Tenant pelo subdomínio (nunca path). Binário por fetch autenticado → blob: (nunca <img src> por id).
Ao final: aceites verdes + pnpm check (incl. grep: nenhum token em localStorage); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.6 — Providers, QueryClient e ErrorBoundary

```
Implemente a tarefa FM0.6 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e a spec (doc 02 §10) antes de codar.
Ordem dos providers exatamente como o doc 02 §10: ErrorBoundary→QueryClient→Theme→Auth→Tooltip/Toaster→Router. QueryClient: retry só em GET, staleTime por tipo, onError global encaminha ErroApi ao Toaster quando não tratado localmente.
Ao final: aceites verdes + pnpm check; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.7 — Estados de página e formatação

```
Implemente a tarefa FM0.7 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 01 §4; doc 02 §8) antes de codar.
Os três estados (EstadoVazio/EstadoCarregando/EstadoErro) são distintos e explícitos — EstadoVazio NUNCA renderizado como Alert (anti-padrão; lint cobra). core/format: centavos↔Real (nunca float), datas ISO-UTC→DD/MM/AAAA HH:MM America/Sao_Paulo, máscaras CPF/CNPJ/telefone/CEP, CPF mascarado em consulta.
Ao final: aceites verdes + pnpm check (incl. testes de format); axe sem violação nos 3 estados; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.8 — App Shell de 5 áreas

```
Implemente a tarefa FM0.8 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 01 §2; doc 00 §2.2) antes de codar.
NavSidebar colapsável 290↔80, AppHeader 64px com slots, ContextBar slot condicional, PainelLateral reservado v1 (placeholder), MainContent 1–3 colunas que redistribuem ao colapsar laterais (tudo expandido ~64%, ambos colapsados ~90%). Estado de colapso em Zustand persistido por usuário. Nada de z-index nuclear (overlays por portal, ≤ 999).
Ao final: aceites verdes + pnpm check; axe sem violação na shell; snapshot claro/escuro; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.9 — Router e guardas (esqueleto)

```
Implemente a tarefa FM0.9 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 02 §6; doc 03 §2) antes de codar.
Árvore de rotas do doc 03 §2 com lazy por feature e páginas placeholder; <RotaPrivada> (sessão) e <RotaPorPerfil perfis acao> (autorização via /conta/permissoes mockado); rotas públicas resolvem tenant pelo subdomínio. A barreira real é a API (403/404) — a UI só reflete; sem sessão→/login, sem permissão→EstadoErro 403 (não vaza existência).
Ao final: aceites verdes + pnpm check; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.10 — Registro de telas (TELA-xxx) e nav declarativa

```
Implemente a tarefa FM0.10 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 03 §3, §5; doc 12) antes de codar.
core/tela registra cada TELA-xxx→rota/persona/IDs do BP (alimenta a rastreabilidade do doc 12). core/nav agrega features/*/nav.ts e filtra por perfil ativo + permissões (useAutorizacao). Item sem permissão não aparece na NavSidebar.
Ao final: aceites verdes + pnpm check; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.11 — Componentes compostos (parte 1: dados)

```
Implemente a tarefa FM0.11 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e a spec (doc 01 §3.1) antes de codar.
DataTable é o componente mais crítico: busca, filtros e status NA URL, paginação server-side (?pagina=&tamanho=), ordenação por query, linha clicável, ações em lote, e os 3 estados próprios. Mais KpiCard (variação + link para a lista-alvo), BadgeStatus (resolve token de domínio + rótulo pt-BR, nunca cor crua), Breadcrumbs, Tabs (com variante tabela/cards). Cada um com teste de componente (variantes/estados/teclado/axe) e snapshot.
Ao final: aceites verdes + pnpm check; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.12 — Pipeline de CI e gates

```
Implemente a tarefa FM0.12 do plano (../refs/sdd-web/plano/FM0.md), lendo a tarefa e as specs (doc 11 §2; doc 00 ADR-W-006) antes de codar.
ci.yml roda em push na dev e PRs para stg/main, com TODOS os gates do doc 11 §2: type-check, lint, stylelint (orçamentos), drift de contrato (pnpm gen sem diff) e de tokens, greps proibitivos (hex/ano/segredo/PII), unit+componente, a11y Playwright+axe em browser real (ZERO critical/serious por tela = gate de release), visual, build. deploy-stg.yml e deploy-prod.yml nascem como esqueletos DESATIVADOS (ativação em FM9).
Ao final: aceites verdes + pnpm check; um PR de teste com hex literal e com violação axe falha os gates corretos; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM0.13 — Verificação de FM0

```
Rode a verificação de fim de FM0 (../refs/sdd-web/plano/FM0.md, tarefa FM0.13): pnpm check + pnpm e2e verdes; confirme a app navegável em modo mock com a shell de 5 áreas e as rotas placeholder; considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM0 no Linear. Não commite direto em stg/main.
```
