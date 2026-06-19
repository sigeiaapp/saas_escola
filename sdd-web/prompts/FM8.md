# Prompts — FM8 (Plataforma, backoffice, configuração e relatórios)

> Pré-condição: FM1 concluído (componentes compostos: DataTable, Form, Wizard, TreeView, RichText, Calendário, HubAbas, BadgeStatus, KpiCard, ColorPicker). Um prompt por sessão, na ordem. As features `config`, `plataforma` e `relatorios` são paralelizáveis entre si — uma feature por worktree para evitar conflito.
>
> **Ritual de toda tarefa** (não repetido em cada prompt): leia a tarefa no plano e só as specs citadas; garanta a issue no Linear e mova para **Em andamento**; desenvolva **mock-first** (ADR-W-002) — toda LACUNA de contrato vira handler mock provisório com comentário `// LACUNA: SIG-…` e entrada em `../PENDENCIAS.md` como `contrato`; a maioria das telas deste milestone **não tem path no doc 06** (vide `telas/10` §"Lacunas de contrato"). Definição de pronto: aceites + `pnpm check` verde + telas navegáveis em mock com os 3 estados + a11y sem critical/serious nas telas tocadas + issue Linear **Concluído** com evidência; `[x]` no plano; commit citando `SIG-…`.

## FM8.1 — Hub de Configurações e atalhos (config)

```
Implemente a tarefa FM8.1 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-100/101/114; doc 03 §3; doc 01) antes de codar.
Crie a feature config (scaffolding, nav.ts, registro core/tela) e o Hub /config (TELA-100): cartões agrupados com atalho e badge de pendência por cartão; cartão DESABILITADO (não oculto) quando o papel não alcança a sub-tela. Atalhos TELA-101 (estrutura→doc 05) e TELA-114 (régua/templates→docs 08/09) são cartões de navegação — não duplique a UI. Sem agregador no doc 06 (LACUNA): cada badge lê o mock da própria tela.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.2 — Unidades e Empresas (config)

```
Implemente a tarefa FM8.2 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-102; doc 01; SDD-API doc 01 §1.3) antes de codar.
/config/unidades: Lista → Detalhe/Hub (abas dados/empresas/herança). Hierarquia Instituição→Unidade→Empresa(CNPJ): criar/editar unidade, herança estende_unidade (sem ciclo), empresas com CNPJ mascarado/validado, TreeView unidade→empresa. Inativação = soft delete com motivo (PIL-10). LACUNA L-01 (sem /api/v1/unidades|empresas no doc 06) → mock provisório + PENDENCIAS.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.3 — Situações de aluno e cadastros auxiliares (config)

```
Implemente a tarefa FM8.3 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-103/104; doc 01; BP PIL-04/PLT-19) antes de codar.
/config/situacoes: cada situação mapeia domínios fixos (sistema/acadêmico/Educacenso) + flags de comportamento (Switch); seeds de sistema PROTEGIDOS (sem exclusão, semântica imutável — campo desabilitado+tooltip). /config/cadastros: vocabulários em abas (parentescos/funcoes/ocorrencias/motivos/refeicoes/…), CRUD com flags por tipo, seed não removível, duplicidade/normalização barrada na entrada. Tudo auditado. LACUNA L-02/L-03 → mock provisório. Erros: seed_protegido, duplicidade.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.4 — Campos dinâmicos e sequenciais (config)

```
Implemente a tarefa FM8.4 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-105/106; doc 01; BP PLT-20/PLT-21; RQ-PAR-01) antes de codar.
/config/campos-dinamicos: campo customizado (tipo, obrigatoriedade, visibilidade portal/ficha) com PRÉVIA de onde aparece; alterar tipo em uso pede confirmação. /config/sequenciais: numerador por contexto (prefixo, valor inicial NUNCA hardcoded — RQ-PAR-01) com prévia do próximo número formatado; retroceder abaixo do emitido → erro sequencial_retrocesso (regra da API; UI reflete). Auditados. LACUNA L-04/L-05 → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.5 — Editor de parâmetros em camadas (config, PLT-18/TEC-12)

```
Implemente a tarefa FM8.5 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-107; doc 01; BP PLT-18/TEC-12/RQ-PAR-03; SDD-API doc 01 §4) antes de codar.
/config/parametros (escopo+chave na URL): catálogo de chaves (chave, tipo, valor efetivo, camada-origem, badge) + seletor de escopo/contexto na ContextBar (camada + unidade/série/turma/diário). A UI EDITA UMA CAMADA e REEXIBE o efetivo+origem que a API resolve — NUNCA calcula a precedência local. Limpar sobrescrita volta à camada superior. Limites operacionais (paginação/lote/TTL/SLA) são chaves deste catálogo, nunca constantes (RQ-PAR-03). Mudança auditada. LACUNA L-06 → mock que devolve { valor, camada_origem }. Erro: parametro_invalido (JSON).
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.6 — White-label / Identidade visual do tenant (config)

```
Implemente a tarefa FM8.6 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-108; doc 01 §1.2; SDD-API doc 01 §10; PENDENCIAS PW-003) antes de codar.
/config/marca: Form + preview ao vivo. ColorPicker da cor primária com derivadas geradas pela camada de tokens EM RUNTIME — o frontend NUNCA hardcoda cor de escola. Logo claro/escuro e favicon por binário autorizado. Preview do AppShell claro+escuro lado a lado. Painel de contraste EXIBE o resultado que a API retorna (par fundo/texto, razão, aprovado/reprovado por token) — a UI NÃO calcula contraste. Salvar BLOQUEADO enquanto a API marca a paleta reprovada. Ação auditada. Leitura GET /api/v1/tema; LACUNA L-07/PW-003 (escrita+contraste) → mock que devolve aprovado/reprovado por par.
Ao final: aceites verdes + pnpm check (incl. nenhum hex literal de escola no código); navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.7 — Feature flags do tenant e Perfis/permissões (config)

```
Implemente a tarefa FM8.7 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-109/110; doc 01; BP PLT-05/POR-01/PES-03/PIL-06; SDD-API doc 01 §9/§2.4) antes de codar.
/config/flags: Switch por flag + filtro de escopo na URL; estado efetivo combina global→tenant→perfil com a ORIGEM exibida (precedência da API); flag global é read-only aqui (gerida no backoffice — FM8.13); flag de módulo revela/oculta itens da NavSidebar. /config/perfis: Lista → Detalhe com TreeView checkboxes tri-state (módulo→recurso→ação) + unidades de acesso; regra fixa EXIBIDA e não-editável: responsável legal sempre acessa dados do filho (PES-03/PIL-06). A UI REFLETE a autorização; a barreira real é a API. Auditados. LACUNA L-08/L-09 → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe (TreeView APG, aria-checked tri-state); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.8 — Calendário/feriados e Termos LGPD (config)

```
Implemente a tarefa FM8.8 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-111/112; doc 01; BP RQ-PAR-02/RQ-SEG-07; doc 06 §3.11/§3.14) antes de codar.
/config/calendario: Calendario mensal (dias letivos/não letivos, feriados, eventos com efeito tipado/financeiro); criar/editar/excluir evento; copiar calendário entre períodos como LOTE COM SIMULAÇÃO ANTES (PLT-11). Dias letivos derivam do calendário real (sem fim de semana hardcoded). /config/termos: RichText versionado com vigência (merge-fields, saída sanitizada); nova versão NÃO invalida aceites passados. Auditados; datas DD/MM/AAAA. Leitura calendário §3.11, termos §3.14; LACUNA L-10/L-11 (escrita) → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.9 — Integrações da API pública e Avisos da escola (config)

```
Implemente a tarefa FM8.9 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-113/115; doc 01; BP PUB-02/PLT-17/RQ-SEG-02/04; doc 06 §4) antes de codar.
/config/integracoes: clientes OAuth2 da API pública por tenant (client_id, escopos via checkbox — sensíveis com confirmação reforçada, ativar/revogar); segredo gerado/rotacionado EXIBIDO UMA VEZ em Dialog (foco preso), NUNCA persiste no browser (toda credencial na API); estado dos conectores sem expor segredo. /config/avisos: banner da tela inicial com vigência (início/fim, público-alvo); banner resultante role=status/dispensável; distinto do aviso do operador (FM8.15). Auditados. LACUNA L-12/L-13 → mock provisório.
Ao final: aceites verdes + pnpm check (incl. grep: nenhum segredo em store/localStorage); navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.10 — Auditoria, Impersonações no tenant e Fila/jobs (config)

```
Implemente a tarefa FM8.10 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-116/117/118; doc 01; BP PLT-14/PIL-07/PLT-06/PLT-12; SDD-API doc 01 §3/§7) antes de codar.
/config/auditoria: DataTable (filtros entidade/ator/data na URL) + Timeline por entidade + Dialog de diff antes/depois (PII mascarada por padrão); reutilizável como DRAWER "botão Auditoria" em telas de config/financeiro; impersonação exibida como "operador X como usuário Y". /config/impersonacoes: histórico de impersonações no tenant (visão da escola, somente leitura). /config/jobs: fila do tenant (inserido→processando→concluído|erro por token status.job.*, nunca cor crua), Progress, log e erro por item, retry manual item/lote; rotinas agendadas com última execução; sem PII em log (RQ-SEG-06). LACUNA L-14/L-15/L-16 → mock seguindo a forma de §3.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.11 — Backoffice: Catálogo e Detalhe do tenant (plataforma)

```
Implemente a tarefa FM8.11 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-120/121; doc 03 §1/§3; doc 01; BP PLT-03/invariante 8/PIL-10; SDD-API doc 01 §1.1) antes de codar.
Crie a feature plataforma (scaffolding, nav.ts própria do operador, registro core/tela, guarda perfis=['operador'] no host/subdomínio de operação). /backoffice/tenants: catálogo (subdomínio, nome, estado provisionando|ativo|suspenso|desativado, versão de schema, datas), filtros/estado na URL, paginação server-side, tenant fora da versão destacado. /backoffice/tenants/:slug: Hub com abas + ações de ciclo de vida ativar/suspender/desativar + exportação + tenant_redirect; cada transição com Dialog de confirmação + JUSTIFICATIVA (auditada). Suspensão bloqueia login mas preserva; desativação congela (read-only); nada apagado (PIL-10). LACUNA L-17 (todo /backoffice/* fora do doc 06) → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.12 — Backoffice: Onboarding (wizard) e Templates de estrutura (plataforma)

```
Implemente a tarefa FM8.12 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-122/127; doc 01; BP PLT-04/PIL-08/RQ-SEG-03/invariante 8; SDD-API doc 01 §1.4) antes de codar.
/backoffice/onboarding (+/:jobId): Wizard de provisionamento — (1) Instituição (subdomínio ÚNICO com validação de disponibilidade) → (2) Unidades/Empresas → (3) Template de estrutura → (4) Seeds → (5) Usuário inicial (convite, senha definida pelo admin — RQ-SEG-03) → (6) Ativação (checklist mínimo); SIMULAÇÃO/PREVIEW OBRIGATÓRIA ANTES DE ATIVAR (PIL-08); draft recuperável; cada etapa com estado e retry (PLT-12). /backoffice/templates-estrutura: modelos Infantil/Fundamental/Médio com preview da árvore; sem ano/série hardcoded (RQ-PAR-01). LACUNA L-18/L-21 → mock que simula o job por etapas.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe (Stepper APG, erros por campo); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.13 — Backoffice: Flags globais e Operadores (plataforma)

```
Implemente a tarefa FM8.13 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-123/128; doc 01; BP PLT-05/PLT-08/PLT-06/RQ-SEG-03; SDD-API doc 01 §9/§1.1) antes de codar.
/backoffice/flags: flags de escopo global (define o piso global→tenant→perfil); mudança AUDITADA com aviso de impacto (afeta todos os tenants); distinga de flag de tenant/perfil (FM8.7); flags NÃO são tiers comerciais (PLT-08). /backoffice/operadores: usuários do backoffice e papéis de operador; convite com senha definida (RQ-SEG-03); permissão de impersonação DESTACADA (sensível); soft delete (PIL-10); auditado. LACUNA L-08/L-09 → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.14 — Backoffice: Monitoramento e Jobs de plataforma (plataforma)

```
Implemente a tarefa FM8.14 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-124/126; doc 01; BP PLT-07/PLT-12; doc 06 §3.13; SDD-API doc 01 §1.1/§1.4/§7) antes de codar.
/backoffice/monitoramento: painel de saúde por tenant (filas/rotinas com última execução/erros/pendentes, saúde de integrações, versão mínima, suspensos); ações reprocessar item/reexecutar rotina/pausar rotina por tenant; SAÚDE VERDE NÃO USA o componente de alerta (estado positivo — RQ-UI); KPI de integração linka às pendências (FM8.15). /backoffice/jobs: runner de migrations (aplica revisão, registra versão, PARA NO PRIMEIRO ERRO — tenant em erro destacado, sem tráfego de escrita até resolver), onboarding e exportações; estado por tenant, log, retry. Tokens de status (nunca cor crua); sem PII em log. Leitura versao-minima §3.13; LACUNA L-19/L-16 → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.15 — Backoffice: Impersonação auditada, Avisos e Pendências de integração (plataforma)

```
Implemente a tarefa FM8.15 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-125/129/130; doc 01; BP PLT-06/RQ-SEG-02/invariante 4/PLT-17/INT-10; doc 06 §3.13/§5; SDD-API doc 01 §2.5) antes de codar.
Impersonação (/backoffice/tenants/:slug/impersonar ou ação no detalhe): Form (alvo, JUSTIFICATIVA OBRIGATÓRIA, PRAZO) + Dialog + BANNER GLOBAL PERSISTENTE na sessão impersonada (contagem regressiva, botão "encerrar" sempre alcançável por teclado); operador vê a visão do tenant respeitando a autorização do alvo; NENHUMA impersonação silenciosa; substitui senha-mestre (RQ-SEG-02), única via de suporte. /backoffice/avisos: banner do operador (todos/seleção de tenants). /backoffice/integracoes-pendencias: webhooks com falha/assinatura inválida (INT-10), payload bruto sem PII em mock, reprocessar idempotente. Auditados. Impersonação POST /backoffice/tenants/{slug}/impersonacoes (SDD-API §2.5, LACUNA L-20 ausente do doc 06; encerrar/listar sem path); LACUNA L-13/L-22 → mock provisório. Erros: 403 sem permissão, 422 justificativa_obrigatoria.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe (banner role=status, contagem acessível); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.16 — Relatórios: Dashboard de KPIs acionáveis (Início)

```
Implemente a tarefa FM8.16 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-131; doc 01; BP PLT-16/RQ-PAR-01; SDD-API doc 01 §11) antes de codar.
Crie a feature relatorios (scaffolding, nav.ts, registro core/tela). /inicio: home com KPIs acionáveis por papel (matrículas/cancelamentos/prospects, ocupação regulares×inclusivas, inadimplência em R$, títulos pendentes, contratos aguardando assinatura há mais de N dias — N é PARÂMETRO, não hardcoded, funil de captação); cada KpiCard DEVE LINKAR à lista-alvo (respeitando a autorização do destino); filtros unidade/período na URL; centavos→Real na borda. LACUNA L-23 (sem /api/v1/indicadores/* no doc 06) → mock que retorna { valor, variacao, lista_alvo }. Vazio = estado positivo, não alerta.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.17 — Relatórios: Central, Geração/exportação e Histórico

```
Implemente a tarefa FM8.17 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-132/133/134; doc 01; BP PLT-15/PLT-12/RQ-SEG-04/07; doc 02 §1.4) antes de codar.
/relatorios: central/catálogo por domínio com filtros padronizados (período/unidade/situação), favoritos por usuário (persistem), atalhos à Geração e ao Histórico; exportação de contatos SÓ com consentimento (botão bloqueado/avisa — RQ-SEG-07). /relatorios/:slug: Form de filtros → leve inline, pesado ENFILEIRA COMO JOB (PLT-12) com Progress/BadgeStatus e download por BINÁRIO AUTORIZADO (core/api/binario.ts, nunca ID público — RQ-SEG-04). /relatorios/historico: exportações com filtros usados, data, estado, download enquanto disponível (arquivo expira → indisponível). Sem PII em URL. LACUNA L-24 → mock provisório.
Ao final: aceites verdes + pnpm check; navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.18 — Relatórios: base preservada e exportação de contatos (consentimento)

```
Implemente a tarefa FM8.18 do plano (../refs/sdd-web/plano/FM8.md), lendo a tarefa e as specs (telas/10 TELA-136/137/138; doc 01; BP PLT-15/PIL-04/RQ-SEG-05/07; SDD-API doc 01 §11) antes de codar.
/relatorios/alunos-por-unidade e /relatorios/responsaveis-faixa-etaria: relatórios da base com filtros padronizados (período/unidade/SITUAÇÃO PIL-04), DataTable, exportação reusando a fila (FM8.17); CPF MASCARADO em consulta (RQ-SEG-05); sem PII em URL. /relatorios/contatos: exportação CSV CONDICIONADA A CONSENTIMENTO (RQ-SEG-07) — Form (filtros + finalidade) + prévia elegíveis × EXCLUÍDOS por falta de consentimento com contagem explicada; a guarda é da API, a UI REFLETE e explica; CSV por binário autorizado. LACUNA L-24 → mock provisório. Erro: consentimento_insuficiente.
Ao final: aceites verdes + pnpm check (incl. grep: sem PII em URL/log); navegabilidade mock + axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM8.19 — Verificação de FM8

```
Rode a verificação de fim de FM8 (../refs/sdd-web/plano/FM8.md, tarefa FM8.19): pnpm check + pnpm e2e verdes; confirme as features config, plataforma e relatorios navegáveis em modo mock com os 3 estados, a NavSidebar de Configurações (só Administrador) e a NavSidebar própria do Backoffice (operador), e as rotas Relatórios/Início povoadas. Verifique os invariantes de borda: white-label não hardcoda cor e exibe o contraste da API; parâmetros/flags mostram a regra resolvida + camada-origem; impersonação/overrides/transições auditados; lote simula antes de processar. Consolide as lacunas de contrato (L-01..L-24) em ../PENDENCIAS.md como contrato com seus SIG-…. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM8 no Linear. Não commite direto em stg/main.
```
