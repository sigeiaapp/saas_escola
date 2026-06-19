# CLAUDE.md do repositório do frontend — copiar para `/Users/jonathan/Projetos/SIGE/web/CLAUDE.md`

> Este arquivo é o **conteúdo pronto** do `CLAUDE.md` do repositório do frontend (`sige_web`, repo separado). Estrutura local: documentação em `/Users/jonathan/Projetos/SIGE/refs` e código em `/Users/jonathan/Projetos/SIGE/web` — irmãos, por isso as referências `../refs/...` abaixo. Copie o bloco para `web/CLAUDE.md` (sem este cabeçalho).

---

```markdown
# SIGE Web

Frontend web do SaaS multi-escola SIGE. React 19 · Vite · TypeScript strict · shadcn/ui · Tailwind · TanStack Query · React Router · React Hook Form + Zod · Zustand · orval · MSW. SPA estática (sem BFF/SSR), banco/sessão na API. Constrói-se **mock-first**: navegável de ponta a ponta sem a API.

## Specs (normativas — fora deste repo)
As especificações vivem em `../refs/` (adicione como diretório adicional da sessão se precisar):
- `../refs/sdd-web/` — SDD do frontend (arquitetura 00, design system 01, fundações 02, navegação 03, telas por domínio 04–10, qualidade 11, rastreabilidade 12).
- `../refs/sdd-web/plano/` — plano de trabalho fatiado. **Implemente UMA tarefa por sessão, na ordem; marque-a concluída ao final.**
- `../refs/sdd-web/PENDENCIAS.md` — pendências. Tarefa esbarrou em pendência `produto` ABERTA → **pare e pergunte**. Endpoint necessário ausente no contrato → registre `[LACUNA]` e siga com handler mock provisório.
- `../refs/sdd/06-contrato-api.md` — **contrato canônico** dos endpoints (path, método, autorização, envelope). O frontend NUNCA inventa endpoint.
- `../refs/bp/bp_sige_novo/05-interface-e-design-system.md` — design system canônico (shell, tokens, a11y, CSS).
- Precedência em divergência: contrato (SDD-API 06) para endpoints; BP 05 para design/a11y; ADRs do `sdd-web/00` para arquitetura do front; PENDENCIAS.md > marcador no texto.

## Inegociáveis (o CI cobra)
- **Mock-first**: toda tela navegável no modo `VITE_API_MODE=mock` (MSW), com estados vazio/erro/carregando demonstráveis, ANTES de integrar `live`. Cliente e mocks são GERADOS do OpenAPI por orval — nunca editados à mão.
- **Tokens**: toda cor referencia token (3 camadas DTCG → Style Dictionary); ZERO hex literal em componente. Badges de status consomem token de domínio, nunca cor crua. Dark mode + white-label desde já.
- **a11y é gate de release**: axe-core no Playwright, ZERO violações critical/serious por tela. Todo campo com rótulo; controle icon-only com `aria-label`; `<html lang="pt-BR">`.
- **CSS budgets** (Stylelint): `!important` ≤ 20; z-index ≤ 999; sem framework de UI concorrente do shadcn; breakpoints só por token.
- **Sessão**: refresh em cookie httpOnly (a API emite) + access SÓ em memória + `X-CSRF-Token` nas escritas. NADA de token em localStorage. Tenant pelo subdomínio, NUNCA em path. Binário (PDF/foto) por fetch autenticado + `blob:`, nunca `<img src>` por ID.
- **Dinheiro**: contrato em `valor_centavos` (inteiro); converte só na borda de exibição. NUNCA float. Datas: ISO-8601 UTC → exibe pt-BR/America/Sao_Paulo.
- **Camadas**: `route → page → ui` + hooks de dados (TanStack Query) + schema (Zod). `page` não chama axios direto. Sem regra de negócio na tela (é da API).
- **Fronteiras de feature**: importar de outra feature SÓ pelo `index.ts` (barrel). ESLint boundaries falha o build.
- **Estado**: dado de servidor é do TanStack Query; UI efêmera no Zustand; filtros/paginação/aba na URL. Proibido copiar dado de servidor para Zustand.
- **Sem segredo, sem PII**: toda env é `VITE_*` (pública); nenhum segredo no front. Nenhum PII em log/telemetria/URL/mock. Nenhuma data/ano/ID de negócio hardcoded (grep do CI).
- **Git**: trabalhe e commite SEMPRE na branch `dev`; `stg`/`main` protegidas, deploy automático — promoção só por PR com CI verde. Toda mensagem de commit cita o ID da issue (`SIG-…`) para vincular ao Linear (../refs/sdd-web/dev/linear.md).
- **Linear**: cada tarefa do plano = uma issue (`SIG-…`). No início, mova para **Em andamento** (crie via Linear MCP se não existir); ao terminar, mova para **Concluído** com evidência (aceites + testes verdes + telas navegáveis no mock).

## Comandos
- `pnpm dev` — Vite com MSW (modo mock por padrão)
- `pnpm gen` — regenera cliente + mocks do OpenAPI (orval) e os tokens (Style Dictionary)
- `pnpm test` — Vitest (unit + componente, Testing Library, axe)
- `pnpm e2e` — Playwright (fluxos de tela + axe em browser real + snapshots visuais)
- `pnpm check` — tsc --noEmit + eslint + stylelint + `gen` sem diff (drift de contrato/tokens) + greps proibitivos (hex/ano/segredo) + build
- Novo componente do design system: siga `src/design-system/compostos/` e adicione teste (variantes/estados/axe). Nova tela: registre `TELA-xxx` em `src/core/tela/` e atende ao critério de navegabilidade mock.

## Definição de pronto (toda tarefa)
1. Aceites da tarefa do plano passam; 2. `pnpm check` verde; 3. telas tocadas navegáveis no modo mock com os 3 estados; 4. a11y sem critical/serious nas telas tocadas (axe); 5. endpoints consumidos conferem com o doc 06 (path/método/envelope); 6. tarefa marcada `[x]` no plano; 7. issue do Linear em **Concluído** com evidência e commit citando `SIG-…`.
```
