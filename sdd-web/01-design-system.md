# 01 — Design System e Tokens

> Documento 01 do SDD do frontend. Implementa, em React + Tailwind + shadcn/ui, o design system normativo do **BP doc 05**: a shell de 5 áreas (UI-03..08), a arquitetura de tokens em 3 camadas (UI-09/RQ-TOK), o catálogo de componentes compostos (UI-10..14), a linguagem de estados (UI-14/RQ-UI) e os gates de acessibilidade (RQ-A11Y) e de CSS (RQ-CSS). O BP doc 05 é **canônico**; este doc detalha o **como**.

---

## 1. Pipeline de tokens (UI-09 / RQ-TOK — ADR-W-005)

### 1.1 Três camadas DTCG

Fonte única em `src/design-system/tokens/`, no formato **DTCG** (Design Tokens Community Group), compilada por **Style Dictionary** para (a) CSS custom properties em `theme.css` e (b) o `theme.extend` do `tailwind.config.ts`. Hierarquia obrigatória **primitive → semantic → component** (UI-09):

1. **`primitive/`** — valores crus, sem significado de uso: rampas de cor (neutros + estados em 11 passos), escala tipográfica, espaçamento (grade base **4px**), raios, sombras, _motion_ (durações/curvas), breakpoints (≤6, tokenizados — RQ-CSS). Nenhum componente referencia primitivo diretamente.
2. **`semantic/`** — papéis de interface que **referenciam** primitivos: `bg`, `surface`, `surface-muted`, `border`, `text`, `text-muted`, `link`, `accent`; estados `success`/`danger`/`warning`/`info` (com par fundo-claro/texto-escuro — UI-14). Inclui os **tokens semânticos de domínio escolar** (RQ-TOK-04), tabela §1.3.
3. **`component/`** — tokens por componente shadcn (ex.: `button.primary.bg = {semantic.accent}`); é a única camada que os componentes leem.

Regras (RQ-TOK):
- **Nomenclatura honesta** (RQ-TOK-03): o nome descreve o papel, nunca mente sobre o valor; `info` e `action` não são duplicados.
- **Zero hex literal** em componente (invariante 2 do BP doc 05): toda cor referencia token; Stylelint bloqueia hex em `.tsx`/`.css` de componente (§5).
- **Dark mode completo** desde a v1 (RQ-TOK-02): cada token semântico tem valor claro/escuro; a troca é por `data-theme` no `<html>` (sem recarregar), alternada no AppHeader (UI-05).

### 1.2 White-label por tenant (PLT-09 / UI-09)

A cor de marca da escola é injetada na **camada primitiva em runtime**: a app lê o tema do tenant de `GET /api/v1/tenant/tema` (ou do _bootstrap_ de sessão) e define as CSS vars de marca; as rampas semânticas derivam dela por funções de cor (claro/escuro/contraste). Logomarca e favicon são por tenant. A **validação de contraste** (WCAG 1.4.3) é responsabilidade da API ao salvar a paleta (BP doc 05 UI-09) — o frontend exibe o resultado e impede salvar uma marca reprovada (tela de white-label, doc 10). O frontend nunca _hardcoda_ a cor de uma escola.

### 1.3 Tokens semânticos de domínio escolar (RQ-TOK-04) — normativo

Badges/alertas de status **consomem o token de domínio, nunca a cor crua** (invariante 3 do BP doc 05). Catálogo mínimo (mapeado a UI-14 — verde/vermelho/âmbar/azul):

| Token | Uso | Estado-base |
|---|---|---|
| `status.matricula.ativa` / `.inativa` / `.pendente` / `.cancelada` | Situação da enturmação (PIL-04) | success / muted / warning / danger |
| `status.financeiro.adimplente` / `.inadimplente` / `.negociado` | Situação financeira do aluno (FIN) | success / danger / info |
| `status.boleto.pago` / `.aberto` / `.vencido` / `.cancelado` | Situação do título | success / info / danger / muted |
| `status.foto.pendente` / `.aprovada` / `.recusada` | Dupla aprovação de fotos (COM/DF-3) | warning / success / danger |
| `status.academico.aprovado` / `.recuperacao` / `.reprovado` | Resultado por fase (AVA) | success / warning / danger |
| `status.requerimento.em_analise` / `.aprovado` / `.assinatura` / `.implementado` | Workflow de requerimento (DF-2) | info / success / warning / success |
| `status.job.inserido` / `.processando` / `.concluido` / `.erro` | Fila/lote (PLT-12) | muted / info / success / danger |
| `status.impedimento.ativo` / `.com_override` | Impedimento por canal (PIL-06) | danger / warning |

> A lista completa e definitiva acompanha cada domínio nos docs 04–10; novos status nascem aqui (token), nunca como cor solta na tela.

---

## 2. App Shell de 5 áreas (UI-03..08)

Componente `app/shell/AppShell.tsx`, base de cálculo viewport 1600px, percentuais proporcionais. Layout (UI-03):

```
┌──────┬────────────────────────────────────┐
│      │            2 — AppHeader            │
│      ├────────────────────────────────────┤
│  1   │      3 — ContextBar (condicional)   │
│ Nav  ├──────────────────────┬─────────────┤
│Side  │   5 — MainContent    │  4 — Painel  │
│ bar  │   (1–3 colunas)      │   lateral    │
└──────┴──────────────────────┴─────────────┘
```

| Área | Componente | Especificação (UI-) |
|---|---|---|
| 1 — NavSidebar | `shell/NavSidebar.tsx` | Full-height (100vh), colapsável: expandido **290px** (ícones+labels+sub-itens), colapsado **80px** (só ícones). Botão de colapsar na borda direita. Navegação **por persona** com categorias, sub-itens, indicadores de status. Estado de colapso em Zustand, persistido por usuário. Conteúdo por persona no doc 03. (UI-04) |
| 2 — AppHeader | `shell/AppHeader.tsx` | Topo fixo **64px**. Da esquerda p/ direita: colapsar menu · **seletor de perfil/visão** (alterna perfis acumulados — doc 02 §3) · breadcrumb · **busca global** · alternador claro/escuro · **notificações** (centro) · perfil/conta. (UI-05) |
| 3 — ContextBar | `shell/ContextBar.tsx` | Condicional (~50px), abaixo do header: filtros de contexto, seletor de período/ano letivo, tabs locais, ações da página. Quando presente, empurra MainContent e painel p/ baixo. Declarada por cada `page` via _slot_. (UI-06) |
| 4 — Painel lateral direito | `shell/PainelLateral.tsx` | Colapsável (290px↔80px), começa abaixo das barras (nunca toca o topo). **Na v1 é área reservada** (placeholder); v2 hospeda a SIGE Intelligence. Sempre presente, recolhível, indicador discreto quando recolhido. (UI-07) |
| 5 — MainContent | `shell/MainContent.tsx` | Espaço fluido, 1–3 colunas auto-ajustáveis; larguras redistribuem ao colapsar laterais (tudo expandido → ~64%; ambos colapsados → ~90%). Hospeda os padrões de página. (UI-08) |

**Padrões de página (UI-10) hospedados no MainContent**, normativos como _layouts_ reutilizáveis em `design-system/compostos/layouts/`: `PaginaLista` (data table + filtros), `PaginaDetalhe`/`HubAbas` (UI-13), `PaginaWizard` (stepper), `PaginaFormulario`, `PaginaDashboard` (KPI cards).

---

## 3. Catálogo de componentes compostos (UI-10..14)

Cada item é um componente em `design-system/compostos/`, construído sobre primitivas shadcn/Radix, tokenizado, acessível (APG) e exercitado por teste (Vitest + axe; _snapshot_ visual no Playwright — doc 11). **Sem Storybook** (ADR-W-005): a documentação de cada componente é a tabela abaixo + o _test file_ que demonstra variantes e estados.

### 3.1 Estruturais e de dados (UI-10)

| Componente | Arquivo | Notas normativas |
|---|---|---|
| **App Shell** | `layouts/AppShell` | §2. |
| **NavSidebar hierárquica** | `NavSidebar` | Árvore por persona; item ativo, sub-itens, badges de status; teclado completo (APG _tree_/_disclosure_). |
| **Breadcrumbs** | `Breadcrumbs` | Derivado da rota; último item é a página corrente (sem link). |
| **Tabs** | `Tabs` | Variante "modo de exibição" (tabela/cards) e abas roláveis; APG _tabs_. |
| **DataTable** | `DataTable` | **Componente mais crítico** (UI-10). Busca, filtros (incl. por status na **URL**), **paginação server-side** (`?pagina=&tamanho=` — doc 06 §1.3), ordenação por query, linha clicável, **ações em lote** (seleção multi + barra de ação). Estados empty/erro/carregando próprios. Colunas declarativas; densidade tokenizada. Construído sobre TanStack Table. |
| **GridEditavel (planilha)** | `GridEditavel` | Edição inline, navegação por teclado (setas/Tab/Enter), colar de planilha; usado em notas/faltas e frequência em lote. Validação por célula; _dirty state_ e salvar consolidado (idempotente). |
| **TreeView com checkboxes** | `TreeView` | Tri-state (pai/indeterminado/filho); plano de contas, grade curricular, perfis de permissão. APG _tree_ + `aria-checked`. |
| **KpiCard** | `KpiCard` | Valor + variação + **link para a lista-alvo** (PLT-16); estados de carregamento/erro. |

### 3.2 Entrada e fluxo (UI-11)

| Componente | Arquivo | Notas |
|---|---|---|
| **Formulário composto** | `Form/*` | RHF + Zod; `Field` com label/description/error (RQ-A11Y-01 — Input não renderiza sem rótulo). **Máscaras**: CPF/CNPJ, moeda em **centavos**, data DD/MM/AAAA, telefone (`core/format`). Select com busca (Combobox APG), DatePicker, Switch/Checkbox/Radio, **ColorPicker** (tema da escola). |
| **Wizard com Stepper** | `Wizard` | Matrícula online, procedimentos de matrícula, cadastro de turma e **todo o framework de lote** (filtrar→editar→**simular**→processar — PLT-11). Passos navegáveis, validação por passo, _draft_ recuperável, resumo final; passo de **simulação** obrigatório nos lotes (sem simulação → não processa). |
| **Editor rich-text com merge-fields** | `RichText` | Comunicados, circulares, contratos, termos, templates de e-mail. Editor moderno (Tiptap/ProseMirror — substitui o CKEditor 4 EOL da referência); inserção de _merge-fields_ do contexto; saída sanitizada. |
| **Calendário escolar** | `Calendario` | Visão mensal com eventos, feriados e horários; navegação por teclado; usado em calendário/feriados e agenda. |

### 3.3 Feedback e overlay (UI-12)

| Componente | Arquivo | Notas |
|---|---|---|
| **Modal / Drawer / Dialog** | `Dialog`/`Drawer` | Tokenizados, via **portal** + gerenciador de _stacking_ (z-index ≤ 999 — RQ-CSS); **nunca** modal por iframe. Foco preso, ESC, retorno de foco (APG _dialog_). |
| **Toast + Alert** | `Toaster`/`Alert` | Por estado semântico (UI-14); **centro de notificações** (AppHeader) lista as notificações do sujeito (doc 06 §3.2). |
| **BadgeStatus / Pill / Chip** | `BadgeStatus` | Mapeado aos **tokens de domínio** (§1.3) — situação de matrícula/financeira/boleto/foto; recebe a chave de status, resolve token + rótulo pt-BR. |
| **Progress + Loader + Indicator** | `Progress`/`Loader` | Fila de processamento (PLT-12), uploads; `aria` de progresso (RQ-A11Y-03). |
| **Avatar + Timeline** | `Avatar`/`Timeline` | Foto de aluno/colaborador (binário autorizado, §1.2 do doc 00); Timeline p/ histórico e auditoria (PIL-07). |

### 3.4 Hub 360° (padrão-chave, UI-13)

`compostos/HubAbas` — detalhe com **abas persistentes na URL**: para o **aluno** (cadastro, ficha médica, turmas/atendimento, ocorrências, histórico, descontos, cobranças, diário) e o **mesmo padrão** para colaborador e responsável. Aba preserva contexto (período/ano) na ContextBar; carrega dados por aba (lazy); estados próprios. É o padrão de navegação mais valioso da base — elevado a requisito (doc 05 e doc 12 rastreiam cada aba a IDs).

---

## 4. Linguagem de estados (UI-14 / RQ-UI)

- **Semântica de cor**: sucesso/recebido → verde; erro/inadimplência → vermelho; pendência/atenção → âmbar (filas, aprovações pendentes); informação/ação → azul. Convenção de contraste: fundo claro do estado + texto escuro do estado (via tokens §1.3).
- **Estados de página explícitos e distintos** (RQ-UI), obrigatórios em toda `page` via `core/states`:
  - `<EstadoVazio>` — _empty state_ com ilustração/explicação + ação primária. **Nunca** renderizado como alerta de aviso (anti-padrão da referência — cobrado por lint).
  - `<EstadoCarregando>` — _skeleton_ correspondente ao layout-alvo (não _spinner_ genérico onde houver estrutura conhecida).
  - `<EstadoErro>` — mensagem do `codigo` de erro do catálogo + ação de _retry_; distinto de vazio.
- Toda `DataTable`/`HubAbas`/`PaginaLista` declara os três estados; teste de tela cobre os três (doc 11).

---

## 5. Gates de qualidade — acessibilidade (RQ-A11Y) e CSS (RQ-CSS)

### 5.1 Acessibilidade — gate de release (RQ-A11Y)

| ID | Requisito | Como o frontend cumpre |
|---|---|---|
| RQ-A11Y-01 | Todo campo tem rótulo acessível | `Field` do design system exige `label` (ou `aria-label`); ESLint (`jsx-a11y`) + teste unitário do `Field` falham sem rótulo. |
| RQ-A11Y-02 | Componentes compostos seguem WAI-ARIA APG | Base Radix (APG); componentes compostos têm teste de teclado/roles. |
| RQ-A11Y-03 | Controle icon-only com `aria-label`; ícone decorativo `aria-hidden`; progress/toggle com nome | Convenção do `IconButton`; `jsx-a11y` no lint. |
| RQ-A11Y-04 | Markup semântico válido (sem wrapper de layout dentro de lista) | Lint estrutural + revisão; listas usam `ul/li`/`table`. |
| RQ-A11Y-05 | `<html lang="pt-BR">`; evitar iframe | Fixo no `index.html`; iframes proibidos (sem modal-iframe — UI-12). |
| RQ-A11Y-06 | **axe-core em browser real no CI; zero violações critical/serious por tela como gate de release** | Playwright + `@axe-core/playwright` percorre cada `TELA-xxx`; violação critical/serious **quebra o build** (doc 11). |

### 5.2 Orçamentos de saúde de CSS (RQ-CSS) — gates de Stylelint/ESLint

| Métrica | Orçamento | Como o frontend cumpre |
|---|---|---|
| `!important` | ≤ 20 (só utilities geradas) | Stylelint `declaration-no-important` (com _allowlist_ mínima); especificidade resolvida por camadas Tailwind. |
| Buckets de cor | ~15 (rampas semânticas + neutros + marca) | Toda cor é token; Stylelint proíbe hex literal em componente. |
| Breakpoints | ≤ 6, tokenizados | Breakpoints só do tema (tokens); proibido literal em media query. |
| z-index | escala ~6 camadas, **máx ≤ 999** | Overlays via portal + tokens de z-index; Stylelint limita o valor. |
| Especificidade máx | ≤ (0,3,0) | Utilities/`data-attrs`; sem seletores aninhados profundos. |
| Stack única | só shadcn/ui | CI proíbe dependência de outro framework de UI (RQ-CSS-06; verificação no `package.json`). |

---

## 6. Invariantes do design system (BP doc 05 §7 — herdadas, verificadas no frontend)

1. Stack de UI única (shadcn/ui); proibido empilhar frameworks concorrentes.
2. Toda cor referencia um token; zero hex literal em código de componente.
3. Badges/alertas de status consomem token semântico de domínio, nunca cor crua.
4. White-label: cor de marca por tenant injetada na camada primitiva, com contraste validado (pela API).
5. Dark mode completo desde a v1.
6. Gate de release de a11y: zero violações critical/serious por tela.
7. Estados vazio/carregando/erro distintos e explícitos em toda tela.
8. Nenhum `!important` além do orçamento; nenhum z-index "nuclear".

> Cada invariante vira teste/gate de CI nomeado no doc 11; o doc 12 rastreia UI-01..14 e RQ-A11Y/CSS/TOK a componentes/telas deste SDD.
