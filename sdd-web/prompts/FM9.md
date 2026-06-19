# Prompts — FM9 (Hardening e go-live)

> Pré-condição: FM2–FM8 concluídos (todas as `TELA-xxx` navegáveis em `mock` com os 3 estados); `ci.yml` e os esqueletos `deploy-stg.yml`/`deploy-prod.yml` presentes (FM0.12). Um prompt por sessão, na ordem. FM9 é o último milestone.

## FM9.1 — Varredura de a11y final por tela (gate de release)

```
Implemente a tarefa FM9.1 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §1 E2E+a11y, §2 gate de a11y; RQ-A11Y-06) antes de codar.
Suíte Playwright + @axe-core/playwright percorrendo TODAS as TELA-xxx em browser real (modo mock), por persona e nos 3 estados (cenários MSW vazio/erro_regra/com_impedimento). Corrija toda violação encontrada — o gate é de RELEASE: zero critical/serious em qualquer tela. Torne o job de a11y bloqueante no CI.
Ao final: pnpm e2e (a11y) zero critical/serious; um PR de teste com violação axe injetada reprova o gate; Linear Concluído com o relatório axe; [x] no plano; commit citando SIG-….
```

## FM9.2 — Snapshots visuais claro/escuro e regressão

```
Implemente a tarefa FM9.2 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §1 visual; doc 01 §2) antes de codar.
Snapshots Playwright das telas-chave de cada área e dos componentes compostos críticos, em CLARO e ESCURO e nos colapsos da shell (290↔80, laterais). Baseline aprovada e versionada; estabilize fonte/scroll/animação para não flutuar. Documente em poucas linhas como aprovar/atualizar baseline.
Ao final: pnpm e2e (visual) verde com baseline; uma mudança de cor/spacing de teste produz diff detectável; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.3 — Orçamentos de bundle/perf por rota e Web Vitals

```
Implemente a tarefa FM9.3 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §2 build/orçamento, §5 performance; RQ-LOC) antes de codar.
Confira o code splitting por rota/feature; aplique orçamento de tamanho de bundle por rota no vite build (alerta/erro no CI acima do limite). Colete Web Vitals (LCP/INP/CLS) de forma ANÔNIMA e opt-in, sem identificadores. Verifique que as telas de chamada/planilha de sala (RQ-LOC) têm chunk próprio e seguem resilientes (retry/save parcial — doc 07).
Ao final: pnpm check/build verdes dentro do orçamento; relatório de bundle por rota; grep sem PII na telemetria; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.4 — Observabilidade no browser sem PII

```
Implemente a tarefa FM9.4 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §5 RQ-SEG-06; doc 00 ADR-W-003; doc 02 §10) antes de codar.
Captador global de erros + ErrorBoundary de app enviam a um coletor com mensagens SANITIZADAS (sem PII, sem token, sem URL com identificador), com consentimento/opt-in. Telemetria de produto anonimizada, opt-in, base legal explícita. SEM session-replay em telas com PII de menores. Coletores/chaves por ambiente em variáveis de build.
Ao final: pnpm check verde; grep sem PII/token nas cargas; erro de render capturado e sanitizado; telemetria off até consentimento (teste); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.5 — Virada hybrid→live por domínio (sessão, CSRF, CORS, tema, erros)

```
Implemente a tarefa FM9.5 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 00 ADR-W-002/ADR-W-003; doc 02 §1, §2, §9; PENDENCIAS PW-001/002/003/004) antes de codar.
Para cada domínio cujo contrato a API publicou: retire o handler de pendentes.ts e ligue o endpoint real (hybrid→live); regenere o cliente orval do OpenAPI publicado (NUNCA editado à mão). Resolva contra a API de staging: PW-001/PW-002 (refresh em cookie httpOnly+Secure+SameSite, X-CSRF-Token nas escritas, CORS Allow-Credentials para o subdomínio do tenant), PW-003 (GET /tenant/tema com validação de contraste), PW-004 (catálogo de codigo de erro pt-BR espelhando a API). Domínios sem contrato seguem em mock provisório marcado // LACUNA: SIG-…. Atualize as pendências PW-001..004 em PENDENCIAS.md.
Ao final: pnpm check (incl. pnpm gen sem diff) verde; login/refresh/logout por cookie em live contra staging; escrita sem CSRF rejeitada; tema aplicado; mapa de erro casa com a API; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.6 — Educacenso (exportação/conferência) end-to-end

```
Implemente a tarefa FM9.6 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (telas doc 10 TELA-135; BP doc 00 §1; PIL-04) antes de codar.
Fluxo de conferência item a item das inconsistências + exportação end-to-end (job + download por core/api/binario.ts → blob:). Ligue ao endpoint real se publicado; senão mock provisório marcado // LACUNA: SIG-… e pendência registrada. Teste de tela com cenários "com inconsistências" e "pronto para exportar". Nunca id em URL; sem PII em log/URL.
Ao final: pnpm check verde; jornada conferir→exportar passa no teste; download autenticado→blob:; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.7 — Ativar deploy-stg.yml / deploy-prod.yml

```
Implemente a tarefa FM9.7 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §4; doc 00 ADR-W-006) antes de codar.
Ative deploy-stg.yml (auto em stg, VITE_API_MODE=live + VITE_API_BASE_URL de staging) e deploy-prod.yml (em main, COM aprovação manual). Build estático no nginx (mesmo host/TLS wildcard dos subdomínios), SPA fallback (index.html em rota desconhecida), cache/hash nos assets e index.html sem cache. Garanta que o service worker do MSW NÃO vai para o bundle live.
Ao final: deploy de stg publica e a app sobe em live contra staging; rota client-side recarregada resolve; grep/build confirmam ausência do worker MSW no live; deploy-prod exige aprovação; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.8 — Smoke E2E das jornadas críticas em staging

```
Implemente a tarefa FM9.8 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 11 §1 E2E; doc 03 jornadas) antes de codar.
Suíte de smoke das jornadas críticas (login→hub→ação; matrícula online; geração de cobrança com simulação; chamada/planilha de sala) executável contra STAGING em live. Checklist de saúde pós-deploy (rotas sobem, sessão por cookie, binários autenticados). Falha de uma jornada bloqueia a promoção.
Ao final: smoke verde em staging em live; evidência anexada; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.9 — Revisão de segurança final

```
Implemente a tarefa FM9.9 do plano (../refs/sdd-web/plano/FM9.md), lendo a tarefa e as specs (doc 00 §7 RQ-SEG-01/04/06; doc 11 §2 greps, §5; ADR-W-003) antes de codar.
Revisão consolidada: nenhum token em storage (access só em memória; refresh em cookie httpOnly), binários só por fetch autorizado→blob:, zero PII em log/URL/query, CSP/headers do nginx, dependências auditadas. Rode um /security-review da branch e garanta os greps proibitivos do doc 11 §2 verdes no CI.
Ao final: pnpm check + greps de CI verdes; revisão sem achado bloqueante (ou resolvidos); evidência; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM9.10 — Verificação final e go-live (PR stg→main)

```
Rode a verificação de fim de FM9 (../refs/sdd-web/plano/FM9.md, tarefa FM9.10): pnpm check + pnpm e2e (a11y/visual/E2E) verdes; confirme TODOS os gates do doc 11 §2 verdes em browser real e o smoke em staging passando em live; rode um /code-review da branch stg. Abra o PR stg→main listando as issues entregues (SIG-…), COM aprovação manual para o deploy de produção — fecha o Project do milestone FM9 no Linear. Não commite direto em stg/main.
```
