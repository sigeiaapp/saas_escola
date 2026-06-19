# Prompts — FM2 (Pessoas e acesso)

> Pré-condição: FM1 concluído (DataTable/Form/Wizard/GridEditavel/TreeView/HubAbas/BadgeStatus/KpiCard, guardas `<RotaPrivada>`/`<RotaPorPerfil>`, `useAutorizacao`, `core/format` com CPF mascarado). Uma feature por sessão — toda FM2 é a feature `pessoas` (TELA-0497 fica na feature `conta`). Um prompt por sessão, na ordem. As telas públicas de senha/convite (TELA-0494/0495/0496) já saíram em FM1: **referencie, nunca reimplemente**.

## FM2.1 — Lista + cadastro de Pessoa (PF/PJ)

```
Implemente a tarefa FM2.1 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-040 e TELA-041; doc 06 §3.3; SDD-API doc 03 §1) antes de codar.
Crie o scaffold da feature pessoas (rotas, nav.ts, registro core/tela). TELA-040 /pessoas: DataTable com busca por nome/CPF/CNPJ, filtro papel/situacao e paginação NA URL, ordenação por query, linha clicável → hub, BadgeStatus, Avatar por blob:, botão Nova pessoa. CPF/CNPJ MASCARADO na coluna (RQ-SEG-05) com ação "Revelar — auditado" via handler mock (L-04B). Navegação por id (UUID) — zero PII em URL (RQ-SEG-04). TELA-041 /pessoas/novo e /pessoas/:id/editar: Form/* (RHF+Zod), toggle PF↔PJ que alterna o conjunto de campos (confirma se já houver dados), validação algorítmica de CPF/CNPJ no cliente (unicidade é da API), field arrays de e-mails/telefones/endereços, lookup de CEP pela borda (ViaCEP/BrasilAPI, INT-08 — não passa pela API do SIGE), nome social condicional, avatar multipart com preview blob: (PUT provisório L-04A). Idempotency-Key no POST de criação; erros 400/422 voltam POR CAMPO (cpf_duplicado/cnpj_duplicado/CPF inválido). Máscara na entrada, valor limpo no submit; CPF não mascarado durante a edição (é a entrada do dado).
Registre L-04A e L-04B em ../refs/PENDENCIAS.md com handler mock // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; criar reflete na lista (store em memória); navegabilidade mock dos 3 estados; axe sem critical/serious nas duas telas; mova a issue no Linear para Concluído com evidência, marque [x] no plano e commite citando SIG-….
```

## FM2.2 — Hub 360° da pessoa e aba Cadastro do aluno

```
Implemente a tarefa FM2.2 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-042 e TELA-043; doc 06 §3.3) antes de codar.
TELA-042 /pessoas/:id (redireciona à aba default) e /pessoas/:id/cadastro: HubAbas com abas persistentes na URL (?aba=), aba Cadastro (cartões de dados/contatos/endereços, Avatar, BadgeStatus ativo/inativo), abas de papel CONDICIONAIS aos vínculos (Como aluno → ref. doc 05; Como parente → TELA-044; Como colaborador → TELA-047), Timeline de auditoria como placeholder (L-04C), CPF mascarado com revelar auditado, Dialog de inativação = soft delete com motivo (corpo provisório L-04D, PIL-10). Abas lazy: trocar de aba não recarrega o hub. TELA-043 /alunos/:id/cadastro como UMA aba do hub do aluno (cabeçalho nome/foto/situação de matrícula por token de domínio), reusa os blocos da TELA-041 em leitura/edição, chips do vínculo do sujeito (respLegal/financeiro/atribuições), botão Editar dados → PATCH /pessoas/{id}.
Regra fixa PES-03 (invariante 13): o cliente NUNCA oculta a aba de cadastro do aluno para o responsável legal por impedimento — reflete a exceção que a API aplica. A barreira real é a API (404/403 graciosos, não vaza existência); autorização refletida via useAutorizacao.
Registre L-04C e L-04D em PENDENCIAS.
Ao final: aceites verdes + pnpm check; abas navegáveis sem API; navegabilidade mock dos 3 estados; axe sem critical/serious (abas APG, diálogo com foco preso); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM2.3 — Parentes, vínculos e editor de atribuições

```
Implemente a tarefa FM2.3 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-044 e TELA-045; doc 06 §3.3; SDD-API doc 03 §1 ParenteService) antes de codar.
TELA-044 /alunos/:id/parentes (lista/detalhe): lista de vínculos (parente, parentesco, badges legal/financeiro/pedagógico, resumo de atribuições), botão Vincular parente (busca Pessoa existente via TELA-040 ou cria TELA-041 — evita duplicar PES-01), Combobox de parentesco (cadastro configurável PLT-19), Switches de papel INDEPENDENTES por vínculo (PATCH /parentes/{id}), Drawer de detalhe, link Atribuições → TELA-045, Dialog de remoção = soft delete com motivo (L-04D), aviso visual quando o aluno fica sem responsável legal, CPF mascarado. TELA-045 /alunos/:id/parentes/:parenteId/atribuicoes como DRAWER: checkboxes do catálogo PES-02 (diario|comunicados|diario_completo|financeiro|dados|renovacao|fotos|fotos_nao_resp|push) com microcopy por item, carga via bloco da lista de parentes (L-04E), PUT /parentes/{id}/atribuicoes como SUBSTITUIÇÃO TOTAL (não merge), estado dirty + confirmação ao fechar.
Regra fixa PES-03: para o responsável legal, as atribuições de acesso pleno aparecem TRAVADAS (aria-disabled + microcopy "Responsável legal tem acesso pleno por lei"); o 422 da API ao tentar esvaziar é a barreira real. Toda mudança de papel/atribuição invalida o cache de autorização (useAutorizacao, 02 §4).
Registre L-04D e L-04E em PENDENCIAS.
Ao final: aceites verdes + pnpm check; criar/editar vínculo reflete na lista; navegabilidade mock dos 3 estados (incl. 422 ao esvaziar atribuição do respLegal); axe sem critical/serious (switches/checkboxes com rótulo e estado, drawer APG); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM2.4 — Colaboradores: lista, hub e importação em lote

```
Implemente a tarefa FM2.4 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-046, TELA-047, TELA-048; doc 06 §3.3; SDD-API doc 03 §1 ColaboradorService) antes de codar.
TELA-046 /pessoas/colaboradores (acao="rh:ler"): DataTable com filtro função/unidade/situacao e paginação na URL, BadgeStatus ativo/demitido, CPF mascarado, botões Novo colaborador e Importar em lote. Salário/VT NÃO aparecem na lista (segregado RQ-SEG-05). TELA-047 /pessoas/colaboradores/:id com HubAbas: Cadastro (dados da pessoa + admissão/demissão, jornada, salário base e VT EM CENTAVOS, bancários, foto), Função e acesso (TreeView tri-state de unidades e módulos de acesso, Switches de flags: assina contrato/testemunha, altera vencimento de boleto, visível para parentes), Segmento seriado (formação, disciplinas habilitadas multi, INEP/Educacenso), Disponibilidade (GridEditavel turno×dia — ACA-11/AVA-06), Timeline (L-04C), Dialog de demissão = soft delete com motivo+data (L-04D). Dados sensíveis segregados/mascarados com revelar auditado; alterar unidades/módulos invalida o cache de autorização. TELA-048 /pessoas/colaboradores/importacao (Wizard PLT-11): carregar/mapear → editar/validar (GridEditavel, erros por linha) → SIMULAR (obrigatório, não pulável) → processar; POST …/lotes-importacao/simulacoes e POST …/lotes-importacao (→ job_id); Progress da fila com token status.job.* e retry por item (PLT-12); botão Processar DESABILITADO sem simulação (422 simulacao_obrigatoria, invariante 15); Idempotency-Key. Estado do lote via handler provisório (doc 04 TELA-048 nota).
Moeda sempre em centavos na entrada (02 §8). Registre as lacunas em PENDENCIAS.
Ao final: aceites verdes + pnpm check; criar colaborador reflete na lista; navegabilidade mock dos 3 estados nas três telas; axe sem critical/serious (GridEditavel por teclado, tri-state aria-checked, stepper aria-current); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM2.5 — Prospects: funil, cadastro e hub (lacuna L-04F)

```
Implemente a tarefa FM2.5 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-049, TELA-0490, TELA-0491; SDD-API doc 03 §2 ProspectService/InteracaoService) antes de codar.
ATENÇÃO contrato: prospects NÃO constam no doc 06 §3 (lacuna L-04F) — TODOS os endpoints de prospects vão por handler mock provisório (// LACUNA: SIG-…), registrados em PENDENCIAS; a fonte funcional é o SDD-API doc 03 §2. TELA-049 /pessoas/prospects (acao="captacao:ler"): DataTable com filtro por STATUS na URL (novo/em contato/proposta/matriculado/desistência) + filtros unidade/agrupamento/ano/responsável, BadgeStatus por token de domínio, KpiCards de funil ganhas/perdidas com LINK à lista-alvo (PLT-16; KPIs via handler L-04F), botão Novo prospect. Agrupamento CALCULADO pela idade exibido como derivado não-editável (ACA-07); "por nascer" marcado; CPF/e-mail mascarados. TELA-0490 /pessoas/prospects/novo e /…/:id/editar: Form/* com bloco de Pessoa (reusa/vincula PES-01), Combobox de unidade/agrupamento pretendido (sugestão calculada por idade, editável)/ano/turno/permanência/horário/meio/responsável, Switch "por nascer" (alterna obrigatoriedade de nascimento → data prevista), alerta de duplicidade NÃO-bloqueante por CPF/e-mail com link ao existente; Idempotency-Key. TELA-0491 /pessoas/prospects/:id (HubAbas): Dados (0490 em leitura), Interações (Timeline PIL-07, Form de nova interação com tipo/data-hora/anexo multipart/próximo contato, BadgeStatus pendente/atrasada/concluída DERIVADO, botão WhatsApp do consultor que abre o link e exige registrar a interação — [SUPOSIÇÃO] registro manual v1), Inativação motivada (soft delete PIL-10), CTA Converter em matrícula → link doc 06 (fora desta feature).
Ao final: aceites verdes + pnpm check; novo prospect reflete no funil; navegabilidade mock dos 3 estados nas três telas (incl. por nascer, duplicidade, interação atrasada); axe sem critical/serious; lacuna L-04F (e L-04C) em PENDENCIAS; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM2.6 — Gestão de usuários/convites e autosserviço de dados (lacuna L-04G)

```
Implemente a tarefa FM2.6 do plano (../refs/sdd-web/plano/FM2.md), lendo a tarefa e as specs (doc 04 TELA-0492, TELA-0493, TELA-0497; doc 06 §3.12 e §3.1) antes de codar.
ATENÇÃO escopo: as telas PÚBLICAS de senha/convite (TELA-0494 aceite de convite, 0495 recuperação, 0496 troca de senha) já saíram em FM1 — REFERENCIE, não reimplemente. Aqui é a GESTÃO pelo staff. Gestão de usuários e convites NÃO consta no doc 06 (lacunas L-04G/L-04H) → handler mock provisório (// LACUNA: SIG-…) registrado em PENDENCIAS. TELA-0492 /pessoas/usuarios (acao="acesso:gerir" — L-04H, módulo assumido administrador): DataTable (pessoa, perfil, estado do convite via BadgeStatus pendente/aceito/expirado, último acesso; filtro por estado na URL; AÇÕES EM LOTE enviar/reenviar a múltiplos — PLT-11/PLT-12 fila visível), botão Convidar (drawer), Dialog de revogação; CPF mascarado; convite NUNCA define senha pela escola (RQ-SEG-03) — só dispara link/token; nenhum token em URL. TELA-0493 /pessoas/usuarios/convidar como DRAWER sobre 0492: Form/* com Combobox de pessoa (PES-01), perfil a conceder (parente/colaborador/aluno), canal e-mail/SMS (espelha canal de /auth/recuperacao, doc 06 §3.1), preview, Enviar convite; valida que a pessoa tem o contato do canal; reenvio; ações auditadas (PIL-07). TELA-0497 /conta/dados-pessoais (feature conta, qualquer sessão): Form/* de dados+endereço (máscaras, CEP), avatar (PUT /conta/avatar, preview blob:), cartão de resumo do perfil ativo (GET /conta/perfil); GET/PUT /conta/dados-pessoais SEM id de ator no body (invariante 4); CPF mascarado na leitura, valor limpo no submit.
Ao final: aceites verdes + pnpm check; navegabilidade mock dos 3 estados nas três telas (incl. convite em massa, pessoa sem contato do canal, erro de validação por campo); axe sem critical/serious (seleção acessível, drawer APG, campos rotulados); lacunas L-04G/L-04H em PENDENCIAS; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM2.7 — Verificação de FM2

```
Rode a verificação de fim de FM2 (../refs/sdd-web/plano/FM2.md, tarefa FM2.7): pnpm check + pnpm e2e verdes; confirme a feature pessoas navegável em modo mock com os 3 estados em todas as TELA-040..0493 + 0497, coerência cross-tela do store (criar pessoa/colaborador/prospect/convite reflete nas listas), abas dos hubs persistentes na URL, e a11y sem critical/serious por tela (gate de release). Confira que as lacunas L-04A..H estão em ../refs/PENDENCIAS.md com os // LACUNA: SIG-… apontando para issues, e que as telas públicas TELA-0494/0495/0496 foram referenciadas (não reimplementadas). Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM2 no Linear. Não commite direto em stg/main.
```
