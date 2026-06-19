# Linear — norma de integração do desenvolvimento do frontend

> Como as sessões de Claude Code do **frontend** (`prompts/README.md`) se integram ao **Linear.app**, de modo que **cada tarefa do plano** (`sdd-web/plano/FM0–FM…`) vire uma **issue** rastreável e o **andamento** dos milestones do frontend fique visível, **conectado ao GitHub**. Espelha a norma da API (`refs/sdd/dev/linear.md`); aqui ficam só as diferenças do frontend.
>
> Workspace: **SIGE** (<https://linear.app/sige-saas/>). Time/prefixo de issue: **`SIG`** (mesmo do backend — a magic word `SIG-123` liga commits/PRs do repo `sige_web` às issues).

---

## 1. Mapeamento (plano ↔ Linear)

| Conceito do plano | Primitivo no Linear | Observação |
|---|---|---|
| Frontend v1 inteiro (FM0–FM…) | **Initiative** `SIGE v1` (compartilhada) ou label `area:web` | Convive com os Projects da API sob a mesma Initiative; a label `area:web` separa o recorte do frontend. |
| Milestone do frontend (FM0…FMn) | **Project** (um por milestone do frontend) | Barra de progresso do Project = andamento do milestone do frontend. Datas em `plano/README.md`. |
| Tarefa do plano (`FM0.1`…) | **Issue** | **Unidade de execução = unidade de sessão.** Título = título da tarefa (ex.: `FM0.1 — Esqueleto do app Vite`). |
| Domínio/feature (pessoas, financeiro…) | **Label** | Ex.: `mod:financeiro`, comum à API. |
| ID do BP entregue (`UI-10`, `FIN-05`, `TELA-…`) | **Label** | `bp:UI-10`, `tela:TELA-205` — liga a issue à capacidade/tela do SDD. |
| Prioridade | Campo **Priority** | Conforme convenção do workspace. |

> Recomendação: prefixe os Projects do frontend (ex.: `Web · FM0 Fundações`) para distingui-los dos Projects da API na mesma Initiative; ou use uma Initiative `SIGE Web v1` à parte se preferir visão separada. Decisão de organização do workspace (não bloqueia desenvolvimento).

### Estados
`Backlog → Todo → Em andamento → Em revisão → Concluído` (+ `Cancelado`). A sessão usa o mínimo: **Em andamento** ao iniciar, **Concluído** ao passar os aceites. Conduzido pelo Claude Code via **Linear MCP**.

## 2. Conexão (uma vez, manual)
1. **Linear ↔ GitHub** (Linear → Settings → Integrations → GitHub): habilite o repositório **`sige_web`** no org `sigeiaapp` (além de `sige_api`). Liga commits/PRs às issues por magic word.
2. **Automações de estado**: como o repo usa branches de ambiente (`dev`/`stg`/`main`, sem branch por issue), o estado é conduzido por **MCP** — deixe a automação "PR→estado" desligada (ou só confirmando).
3. **Linear MCP no Claude Code** (na máquina de dev): `claude mcp add --transport http linear https://mcp.linear.app/mcp` e autorize o workspace SIGE. Se a API já foi configurada nesta máquina, o MCP já existe — reaproveite.

## 3. GitHub ↔ Linear (rastreabilidade por magic word)
- **Mensagem de commit** (`… (SIG-123)`) — vínculo principal: cada tarefa commita direto na `dev` do `sige_web`.
- **Título/descrição do PR** (`dev → stg`) — lista as issues entregues no fechamento do milestone.

## 4. Ritual da sessão (lifecycle da issue)
1. **Início** — primeira tarefa não concluída com dependências `[x]`; garanta a issue (crie via MCP no Project do milestone do frontend, com labels `area:web`/`mod:*`/`bp:*`/`tela:*` e Priority); mova para **Em andamento**.
2. **Implementação** — conforme o `CLAUDE.md` do `sige_web` e as specs da tarefa.
3. **Commit** — cita a issue: ex. `FM0.1 — esqueleto do app Vite (SIG-123)`.
4. **Pronto** — aceites + `pnpm check` + telas navegáveis no mock: mova para **Concluído** com comentário de evidência (aceites + testes verdes + a11y sem critical/serious); marque `[x]` no plano.
5. **Fechamento de milestone** — PR `dev → stg` lista as issues; o Project do milestone fecha.

> Pendência `produto` aberta (`PENDENCIAS.md`): a sessão **para e pergunta**; deixe a issue em **Em andamento** e registre o bloqueio em comentário (label `blocked`). Endpoint ausente no contrato: registre `[LACUNA]`, siga com mock provisório, mantenha a issue andando.

## 5. Definição de pronto (acréscimo do frontend)
Além dos aceites + `pnpm check` + `[x]` no plano:
- Issue em **Concluído** com evidência (incl. **telas navegáveis no modo mock** e **a11y sem critical/serious**).
- Commit(s) citam o ID da issue (`SIG-…`).

## 6. Fora de escopo
- O Linear não substitui o plano (`sdd-web/plano/`) — definição normativa da tarefa. O Linear espelha status e histórico.
- Esta norma governa o repo `sige_web`. A API tem a sua (`refs/sdd/dev/linear.md`).
