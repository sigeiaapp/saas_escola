# Setup do ambiente de desenvolvimento do frontend (Mac)

> Passo a passo para preparar uma máquina (Mac mini) a desenvolver o `sige_web`. Complementa o [setup da API](../../sdd/dev/setup-mac.md) — se a máquina já roda a API, só os passos 3–5 são novos.

## 1. Ferramentas base
- **Homebrew** (se ainda não houver).
- **Node LTS** (≥ 20) e **pnpm 9**: `brew install node && npm i -g pnpm` (ou `corepack enable && corepack prepare pnpm@latest --activate`).
- **Git** e **gh** (GitHub CLI) — para PRs.

## 2. Repositórios irmãos
Estrutura local esperada (irmãos):
```
/Users/jonathan/Projetos/SIGE/
├── refs/   (specs — este repositório)
├── api/    (backend FastAPI)
└── web/    (frontend — sige_web)
```
A sessão do Claude Code roda em `web/` e lê specs de `../refs`.

## 3. Bootstrap do repo `sige_web`
Ver [../prompts/README.md](../prompts/README.md) ("Antes da primeira sessão"): `git init`, copiar `CLAUDE.md` de `../refs/sdd-web/dev/CLAUDE-web.md`, criar branches `dev/stg/main`. Depois `pnpm install`.

## 4. Variáveis de ambiente locais (`.env.local` — nunca versionar segredo)
```
VITE_API_MODE=mock              # mock | hybrid | live
VITE_API_BASE_URL=http://localhost:8000
VITE_TENANT_DEV=escola-demo     # subdomínio de tenant para dev local
```
Para testar `hybrid`/`live` com a API local, suba a API (ver setup da API) e ajuste `VITE_API_MODE` e a base URL.

## 5. Subdomínios de dev (white-label/tenant por subdomínio)
A resolução de tenant é por subdomínio (doc 02 §1.3). Para simular `escola-demo.sige.local`, adicione ao `/etc/hosts`:
```
127.0.0.1 escola-demo.sige.local
```
e use `VITE_TENANT_DEV=escola-demo`. (No modo `mock` não é estritamente necessário, mas reproduz o comportamento real.)

## 6. Linear MCP
Se a API já configurou o Linear MCP nesta máquina, reaproveite. Senão: `claude mcp add --transport http linear https://mcp.linear.app/mcp` e autorize o workspace SIGE — [../dev/linear.md](linear.md) §2.

## 7. Verificação
`pnpm install && pnpm dev` deve subir a app em modo mock; `pnpm check` e `pnpm e2e` devem rodar (verdes no esqueleto após FM0).
