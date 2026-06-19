# FM9 — Hardening e go-live

> Milestone de fechamento do frontend: depois que FM2–FM8 entregaram todas as telas em modo `mock`, FM9 endurece a app (a11y/visual/perf/observabilidade), faz a virada `hybrid`→`live` por domínio conforme a API publica, ativa o deploy estático (stg/prod) e leva a app à produção por PR `stg→main` com aprovação. Ao fim, os gates do doc 11 §2 estão verdes em browser real, o smoke E2E das jornadas críticas passa em staging e a app sobe em `live`. Specs: [11](../11-qualidade-e-operacao.md), [00](../00-arquitetura.md) (ADR-W-002, ADR-W-003, ADR-W-006), [02](../02-fundacoes.md), [PENDENCIAS](../PENDENCIAS.md).

Pré-condição: FM2–FM8 concluídos (todas as `TELA-xxx` navegáveis em `mock` com os 3 estados); `ci.yml` e os esqueletos `deploy-stg.yml`/`deploy-prod.yml` (FM0.12) presentes; ambiente de staging da API disponível para as features cujo contrato já foi publicado.

---

## [ ] FM9.1 — Varredura de a11y final por tela (gate de release)
- **Specs**: doc 11 §1 (E2E+a11y), §2 (gate de a11y); RQ-A11Y-06.
- **Entregáveis**: suíte Playwright + `@axe-core/playwright` que percorre **todas** as `TELA-xxx` em browser real (modo `mock`), por persona, nos 3 estados (cenários MSW `vazio`/`erro_regra`/`com_impedimento`); relatório consolidado de violações por tela; correção das violações encontradas; o job de a11y vira **gate bloqueante** do CI (≥1 critical/serious em qualquer tela reprova).
- **Aceite**: `pnpm e2e` (a11y) **zero critical/serious** em toda tela; um PR de teste com violação axe injetada reprova o gate; evidência (relatório axe) anexada à issue.

## [ ] FM9.2 — Snapshots visuais claro/escuro e revisão de regressão
- **Specs**: doc 11 §1 (visual); doc 01 §2 (shell/colapsos).
- **Entregáveis**: snapshots Playwright das telas-chave de cada área e dos componentes compostos críticos, em **claro e escuro** e nos colapsos da shell (290↔80, laterais); baseline aprovada e versionada; revisão das diferenças de regressão; doc curto de como aprovar/atualizar baseline.
- **Aceite**: `pnpm e2e` (visual) verde com baseline aprovada; uma mudança de cor/spacing de teste produz diff detectado e revisável; sem flutuação de fonte/scroll/animação no snapshot.

## [ ] FM9.3 — Orçamentos de bundle/performance por rota e Web Vitals
- **Specs**: doc 11 §2 (build/orçamento), §5 (performance, Web Vitals, code splitting); RQ-LOC (rotina de sala).
- **Entregáveis**: code splitting por rota/feature conferido; orçamento de tamanho de bundle por rota no `vite build` (alerta/erro acima do limite, no CI); coleta de **Web Vitals anônima** (LCP/INP/CLS) opt-in, sem identificadores; prioridade de disponibilidade às telas de chamada/planilha (retry/save parcial já resilientes — doc 07) verificada.
- **Aceite**: `pnpm check`/build verdes dentro do orçamento; relatório de bundle por rota anexado; Web Vitals coletados sem PII (grep) e desligáveis; rota crítica de sala carrega isolada (chunk próprio).

## [ ] FM9.4 — Observabilidade no browser sem PII
- **Specs**: doc 11 §5 (RQ-SEG-06); doc 00 ADR-W-003; doc 02 §10 (ErrorBoundary).
- **Entregáveis**: captador global de erros + `ErrorBoundary` de app enviando a um coletor **com mensagens sanitizadas** (sem PII, sem token, sem URL com identificador), com **consentimento/opt-in**; telemetria de produto anonimizada e opt-in com base legal explícita; **sem session-replay** em telas com PII de menores; chaves/coletores por ambiente em variáveis de build.
- **Aceite**: `pnpm check` verde; grep não acha PII/token nas cargas de telemetria; erro de render é capturado e enviado sanitizado; telemetria desligada por padrão até consentimento (teste).

## [ ] FM9.5 — Virada hybrid→live por domínio (sessão, CSRF, CORS, tema, erros)
- **Specs**: doc 00 ADR-W-002 (modos), ADR-W-003 (sessão); doc 02 §1, §2, §9; PENDENCIAS PW-001/PW-002/PW-003/PW-004.
- **Entregáveis**: para cada domínio cujo contrato a API publicou, retirar o handler de `pendentes.ts` e ligar o endpoint real (`hybrid`→`live`); resolver **PW-001/PW-002** (refresh em cookie httpOnly+Secure+SameSite, `X-CSRF-Token` nas escritas, **CORS `Allow-Credentials`** para o subdomínio do tenant) contra a API de staging; **PW-003** (tema/white-label do tenant: `GET /tenant/tema`, contraste validado); **PW-004** (catálogo de `codigo` de erro pt-BR espelhando a API); regenerar o cliente orval do OpenAPI publicado (sem edição à mão). Pendências `contrato` ainda abertas permanecem em `mock` provisório marcado `// LACUNA: SIG-…`.
- **Aceite**: `pnpm check` (incl. `pnpm gen` sem diff) verde; login/refresh/logout funcionam por cookie em `live` contra staging; escrita sem CSRF é rejeitada; tema do tenant aplicado; mapa de erro casa com o catálogo da API; domínios sem contrato seguem em `mock`/`hybrid` sem regressão. PW-001..004 atualizadas em PENDENCIAS.

## [ ] FM9.6 — Educacenso (exportação/conferência) end-to-end
- **Specs**: telas doc 10 TELA-135 (Educacenso); BP doc 00 §1 (compliance); PIL-04 (domínio Educacenso da situação).
- **Entregáveis**: fluxo de **conferência item a item** das inconsistências e **exportação** end-to-end (job + download por `core/api/binario.ts`); ligar ao endpoint real se publicado, senão `mock` provisório marcado `// LACUNA: SIG-…` e pendência registrada; teste de tela com cenário "com inconsistências" e "pronto para exportar".
- **Aceite**: `pnpm check` verde; jornada de conferir→exportar passa no teste de tela; download por fetch autenticado→`blob:` (nunca id em URL); sem PII em log/URL.

## [ ] FM9.7 — Ativar deploy-stg.yml / deploy-prod.yml (nginx estático)
- **Specs**: doc 11 §4 (deploy estático); doc 00 ADR-W-006.
- **Entregáveis**: ativar `deploy-stg.yml` (auto em `stg`, `VITE_API_MODE=live` + `VITE_API_BASE_URL` de staging) e `deploy-prod.yml` (em `main`, **com aprovação manual**); build estático publicado no nginx (mesmo host/TLS wildcard dos subdomínios); **SPA fallback** (nginx serve `index.html` em rota desconhecida); **cache/hash** nos assets e `index.html` sem cache; garantir que o **service worker do MSW não vai para `live`**.
- **Aceite**: deploy de `stg` publica e a app sobe em `live` contra a API de staging; rota client-side recarregada resolve (fallback); grep/build confirmam ausência do worker MSW no bundle `live`; `deploy-prod.yml` exige aprovação.

## [ ] FM9.8 — Smoke E2E das jornadas críticas em staging
- **Specs**: doc 11 §1 (E2E jornadas); doc 03 (jornadas por persona).
- **Entregáveis**: suíte de smoke das jornadas críticas (login→hub→ação; matrícula online; geração de cobrança com simulação; chamada/planilha de sala) executável contra **staging** em `live`; checklist de saúde pós-deploy (rotas sobem, sessão por cookie, binários autenticados).
- **Aceite**: smoke verde em staging em `live`; falha de uma jornada bloqueia a promoção; evidência (execução) anexada à issue.

## [ ] FM9.9 — Revisão de segurança final
- **Specs**: doc 00 §7 (RQ-SEG-01/04/06); doc 11 §2 (greps), §5; ADR-W-003.
- **Entregáveis**: revisão consolidada — **nenhum token em storage** (só access em memória; refresh em cookie httpOnly), **binários só por fetch autorizado→`blob:`**, **zero PII em log/URL/query**, CSP/headers do nginx, dependências auditadas; um `/security-review` da branch; greps proibitivos do doc 11 §2 verdes no CI.
- **Aceite**: `pnpm check` + greps de CI verdes; revisão de segurança sem achado bloqueante (ou achados resolvidos); evidência na issue.

## [ ] FM9.10 — Verificação final e go-live (PR stg→main)
- Rode `pnpm check` + `pnpm e2e` (a11y/visual/E2E) verdes; confirme todos os gates do doc 11 §2 verdes em browser real e o smoke em staging passando em `live`; rode um `/code-review` da branch `stg`. Abra o **PR `stg→main`** listando as issues entregues (`SIG-…`), **com aprovação manual** para o deploy de produção, e feche o Project do milestone FM9 no Linear. Não commite direto em `stg`/`main`.

> Ao concluir cada tarefa: aceites + `pnpm check` verdes; gates do doc 11 verdes nas telas tocadas; issue para **Concluído** com evidência; `[x]` aqui; commit citando `SIG-…`.
