# Plano de implementação do frontend — tarefas por sessão

> Desdobramento do SDD do frontend em tarefas do tamanho de **uma sessão de Claude Code** (~1–3h, leitura ≤400 linhas). Cada tarefa é autossuficiente: objetivo, referências exatas de spec, entregáveis, dependências e testes de aceite. Este plano é a **definição normativa** da tarefa; cada tarefa também vira uma **issue no Linear** (`SIG-…`), gerida pela própria sessão, que registra o histórico e o andamento conectados ao GitHub — norma em [../dev/linear.md](../dev/linear.md).
>
> Construído para ser executado por **outro programador** dirigindo o Claude Code, com a API ainda em desenvolvimento: o desenvolvimento é **mock-first** (ADR-W-002) — toda tela é criada e navegada contra MSW antes de qualquer integração `live`.

## Como usar (sessão de desenvolvimento)

1. Abra o arquivo do milestone corrente e pegue a **primeira tarefa não concluída** cujas dependências estejam `[x]`.
2. Garanta a issue da tarefa no Linear e mova-a para **Em andamento** (cria via MCP se não existir — `../dev/linear.md` §4).
3. Leia somente as specs citadas na tarefa. Em divergência, siga a precedência do [README do SDD](../README.md): contrato = SDD-API doc 06; design = BP doc 05; arquitetura do front = ADRs do doc 00.
4. Se esbarrar em pendência `produto` aberta (`../PENDENCIAS.md`), **pare e pergunte**. Se faltar endpoint no contrato, registre `[LACUNA]` e siga com handler mock provisório.
5. Definição de pronto: aceites da tarefa + `pnpm check` verde + telas navegáveis no modo mock com os 3 estados + a11y sem critical/serious nas telas tocadas + issue Linear **Concluído** com evidência (`../dev/CLAUDE-web.md`).
6. Marque `[x]` no título da tarefa, registre desvios em 1–2 linhas e commite citando o ID da issue (`SIG-…`).

## Milestones

| Arquivo | Milestone | Conteúdo | Depende de |
|---|---|---|---|
| [FM0.md](FM0.md) | Fundações do app | Esqueleto Vite+TS, shadcn/Tailwind, tokens/Style Dictionary, orval+OpenAPI, MSW, cliente/envelope/sessão, providers, router, shell de 5 áreas, estados de página, format/i18n, CI, Linear | — |
| [FM1.md](FM1.md) | Conta, navegação e design system | Login/recuperação/convite/senha, bootstrap de sessão, seletor de perfil, NavSidebar por persona, AppHeader (busca/notificações/tema), guardas, componentes compostos base (DataTable, Form, Wizard, GridEditavel, TreeView, RichText, Calendário, HubAbas, BadgeStatus, KpiCard) | FM0 |
| [FM2.md](FM2.md) | Pessoas e acesso | Telas do doc 04 (TELA-040..0497) | FM1 |
| [FM3.md](FM3.md) | Acadêmico e hub do aluno | Telas do doc 05 (TELA-050..0596) | FM1 |
| [FM4.md](FM4.md) | Matrícula e contratos | Telas do doc 06 (TELA-060..0690) | FM3 |
| [FM5.md](FM5.md) | Rotina e pedagógico | Telas do doc 07 (TELA-070..0792) | FM3 |
| [FM6.md](FM6.md) | Financeiro | Telas do doc 08 (TELA-080..0899) | FM3 |
| [FM7.md](FM7.md) | Comunicação e portais | Telas do doc 09 (TELA-090..0997) | FM3 (portais após FM4–FM6 dos respectivos recursos) |
| [FM8.md](FM8.md) | Plataforma, backoffice, config, relatórios | Telas do doc 10 (TELA-100..138) | FM1 (paralelizável) |
| [FM9.md](FM9.md) | Hardening e go-live | Varredura de a11y/visual/perf, integração `hybrid`→`live`, deploy stg/prod, Educacenso, smoke E2E | FM2–FM8 |

Convenção de status: título da tarefa começa com `[ ]`/`[x]`. Tarefas marcadas "paralelizável" podem rodar em sessões/worktrees simultâneas — uma feature por sessão para evitar conflito. FM2..FM8 são amplamente paralelizáveis entre si após FM1 (cada uma é uma feature distinta), respeitando as dependências de recurso (ex.: a aba financeira do hub depende de FM6).

## Ordem recomendada

FM0 → FM1 → (FM2, FM3, FM8 em paralelo) → (FM4, FM5, FM6 após FM3) → FM7 (portais, após os recursos que agregam) → FM9 (por último). O modo `hybrid`/`live` de cada feature é ativado quando a API publicar o contrato correspondente — até lá, `mock`.
