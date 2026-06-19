# Playbook de prompts — construção do frontend com Claude Code

> Um prompt pronto por tarefa do plano (`sdd-web/plano/FM0–FM9`), em sequência. Cada sessão de Claude Code executa **um** prompt. Os prompts assumem que a sessão roda **dentro do repo do frontend** (`/Users/jonathan/Projetos/SIGE/web`) com o `CLAUDE.md` na raiz (cópia de `../refs/sdd-web/dev/CLAUDE-web.md`) e a documentação acessível como diretório irmão (`/Users/jonathan/Projetos/SIGE/refs` → `../refs`).

## Antes da primeira sessão (uma vez, manual)

```bash
mkdir -p /Users/jonathan/Projetos/SIGE/web && cd /Users/jonathan/Projetos/SIGE/web
git init -b main
cp ../refs/sdd-web/dev/CLAUDE-web.md CLAUDE.md   # remover o cabeçalho-instrução; manter só o bloco markdown
git add CLAUDE.md && git commit -m "Adiciona CLAUDE.md"
git branch stg && git checkout -b dev            # dev (trabalho) → stg (staging) → main (produção)
claude   # abrir o Claude Code neste diretório (sempre na branch dev)
```

> Ao criar o repositório `sige_web` no GitHub (org `sigeiaapp`): proteja `stg` e `main` (merge só por PR com `ci.yml` verde) e crie os environments `staging`/`producao` (este com aprovação) para os segredos de deploy estático. **Linear (uma vez)**: habilite o repo `sige_web` na integração GitHub↔Linear e use o Linear MCP (já configurado se a API o instalou) — `../refs/sdd-web/dev/linear.md` §2.

> Dica: adicione `../refs` como diretório adicional da sessão; toda spec é lida de lá.

## Ritual de toda sessão (já embutido nos prompts — não precisa repetir)

Cada prompt instrui a sessão a: (1) ler a tarefa no plano e **somente** as specs citadas; (2) garantir a issue no Linear e movê-la para **Em andamento** (cria via MCP se não existir — `../refs/sdd-web/dev/linear.md` §4); (3) implementar conforme o `CLAUDE.md`; (4) rodar `pnpm check` e os testes de aceite até verde, com as telas **navegáveis no modo `mock`** e a11y sem critical/serious; (5) marcar `[x]` em `../refs/sdd-web/plano/FMx.md` e mover a issue para **Concluído** com evidência; (6) commitar citando o ID da issue (`SIG-…`). Pendência `produto` aberta (`PENDENCIAS.md`) → **para e pergunta**. Endpoint ausente no contrato → `[LACUNA]` + handler mock provisório, segue.

## Regras de operação

- **Um prompt por sessão.** Se travar/degradar, abra sessão nova e repita — a tarefa só é `[x]` quando os aceites passam.
- **Ordem**: FM0 → FM1 → FM2/FM3/FM8 (paralelo) → FM4/FM5/FM6 (após FM3) → FM7 → FM9. Tarefas "paralelizável" rodam em sessões/worktrees simultâneas (uma feature por sessão).
- **Branches (ADR-W-006)**: trabalhe e commite na `dev`. Fechou milestone com verificação verde → PR `dev → stg` (deploy estático no staging); validado → PR `stg → main`. Nunca commite direto em `stg`/`main`.
- **Mock-first**: nenhuma tarefa depende da API estar pronta; integra-se `hybrid`/`live` quando o contrato for publicado. A spec vence (precedência no `README.md` do SDD).

## Sequência

| Arquivo | Prompts | Quando |
|---|---|---|
| [FM0.md](FM0.md) | 13 + verificação | Primeiro — fundações |
| [FM1.md](FM1.md) | + verificação | Após FM0 |
| [FM2.md](FM2.md) | + verificação | Após FM1 |
| [FM3.md](FM3.md) | + verificação | Após FM1 |
| [FM4.md](FM4.md) | + verificação | Após FM3 |
| [FM5.md](FM5.md) | + verificação | Após FM3 (paralelizável) |
| [FM6.md](FM6.md) | + verificação | Após FM3 (paralelizável) |
| [FM7.md](FM7.md) | + verificação | Após os recursos dos portais |
| [FM8.md](FM8.md) | + verificação | Após FM1 (paralelizável) |
| [FM9.md](FM9.md) | + verificação | Por último |
