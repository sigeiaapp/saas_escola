# Prompts — FM5 (Rotina e pedagógico)

> Pré-condição: FM0–FM3 concluídos (shell, sessão, MSW, design system, hub do aluno). Um prompt por sessão, na ordem. Cada sessão pega a primeira tarefa não concluída com dependências `[x]`, garante/abre a issue no Linear (Em andamento), lê **só** as specs citadas, e fecha com o ritual. Princípios transversais (valem sempre, sem repetir): nada de bimestre/data hardcoded (fases/parâmetros do contrato — RQ-PAR-01); escrita de sala/chamada/planilha resiliente (salvar parcial, _dirty_ recuperável, `Idempotency-Key` — RQ-LOC); aprovação humana de notas (PIL-05); binários por `blob:` autorizado; escalas/estados com rótulo pt-BR; lacunas PW-070..074 → handler mock provisório `// LACUNA: SIG-…` + [PENDENCIAS.md](../PENDENCIAS.md).

## FM5.1 — Fundações da feature `rotina`

```
Implemente a tarefa FM5.1 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-070 §Dados/endpoints e §Adições à NavSidebar; doc 03 §2–3; doc 06 §3.4/§3.10) antes de codar.
Crie features/rotina/ com index.ts (boundary — importação externa só pelo index), nav.ts (item "Rotina (infantil)" /rotina, sub-itens Visão de sala · Registro em lote · Frequência, visibilidade colaborador:modulo=rotina, badge âmbar de presença parcial), rotas lazy /rotina/* (placeholders), a camada de hooks orval/react-query dos GETs por categoria com as query keys do doc 07, e handlers MSW + store.ts em memória COERENTE entre as telas de rotina. Registre TELA-070..073 no core/tela. Faça o componente reutilizável de escala de consumo (radiogroup 0–4 rotulado: 0 recusou · 1 pouco · 2 metade · 3 bem · 4 muito bem) — nunca número cru. Nenhum endpoint inventado: lacunas viram handler com // LACUNA:.
Ao final: aceites verdes + pnpm check; nav filtrada por perfil; rotas placeholder navegáveis em mock; axe na escala; mova a issue no Linear para Concluído com evidência, marque [x] no plano e commite citando SIG-….
```

## FM5.2 — Diário de rotina: visão de sala e do aluno (TELA-070, TELA-072)

```
Implemente a tarefa FM5.2 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-070 e TELA-072; doc 06 §3.4/§3.10; doc 02 §1.4) antes de codar.
TELA-070 /rotina/turmas/:turmaId/diario?data= com HubAbas (Presença·Refeições·Sono·Medicação·Fraldas·Comunicados), seletor turma+data na ContextBar, DataTable por aba, Dialog/Drawer de lançamento, BadgeStatus. Data corrente default vinda do calendário (NUNCA fixa); saída antecipada confirma e carimba todos os registros do dia como presença parcial (invariante 5); data passada = leitura-apenas com aviso; optimistic update por lançamento. TELA-072 /alunos/:id/rotina?data= + aba Diário do hub: Timeline do dia, gravação consolidada POST /alunos/{id}/diario com Idempotency-Key, medicação por horário (ministrado/pendente + ator pelo token), receita via blob: autorizado (nunca <img src> por id), escopo de PARENTE restrito (só mensagens+medicações — a UI reflete e desabilita o resto), RespLegal sempre lê (PES-03). Mantenha coerência via store com a TELA-071.
Ao final: aceites verdes + pnpm check; navegável em mock (cenários da ficha, incl. 422 fora_do_dia e parente restrito); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.3 — Diário de rotina: registro em lote (TELA-071)

```
Implemente a tarefa FM5.3 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-071; doc 06 §3.4/§3.10; lacuna PW-070) antes de codar.
/rotina/turmas/:turmaId/diario/lote?categoria=&data= (categoria ∈ refeicoes|repousos|trocas-fralda|medicacoes|presenca) com GridEditavel (linha por aluno presente, edição inline, setas/Tab/Enter, dirty state), seletor categoria+data, escala de consumo como controle de célula, barra "Salvar lançamentos". NÃO existe endpoint de gravação consolidada de rotina por turma (PW-070): emule o "salvar consolidado" por FAN-OUT por aluno, cada POST com Idempotency-Key própria — handler mock // LACUNA: SIG-…. O commit percorre só as linhas dirty; falha em uma não desfaz as salvas; status por linha (pendente/salvando/salvo/erro) com retry por linha; draft recuperado da memória ao reabrir; erro por célula não perde o restante; troca de fralda só editável pelo autor.
Ao final: aceites verdes + pnpm check; navegável em mock (grade cheia, escala inválida, salvamento parcial com 1 linha em erro + retry, vazio); idempotência verificada (reenvio não duplica); axe sem critical/serious (grid APG, teclado, aria-live de status); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.4 — Frequência nos dois modos (TELA-073)

```
Implemente a tarefa FM5.4 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-073; doc 06 §3.10/§3.14; ACA-13/C5, AVA-04, invariantes 5/6/7) antes de codar.
A UI NUNCA decide o modo — lê o modo da turma do contrato; modo indefinido = aviso de configuração pendente. Chamada seriada /pedagogico/diarios-classe/:diarioId/aulas/:aulaId/chamada com GridEditavel (presente/falta/justificada/dispensada, teclado, salvar consolidado idempotente, todos presentes por padrão e inverte exceções, dirty recuperável). Presença diária infantil reaproveita TELA-070. Apuração /rotina/frequencia?aluno=&periodo= + aba Frequência do hub: DataTable + KpiCard de frequência %, mostrando como cada modo contribui SEM expor a fórmula. Peso de falta justificada/dispensada vem da parametrização (PLT-18), nunca fixo. Saída antecipada infantil aplica presença parcial.
Ao final: aceites verdes + pnpm check; navegável em mock (modo seriado, modo infantil, falta justificada com peso, aluno em risco por frequência, erro de salvar parcial); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.5 — Feature `pedagogico` + diário de classe (TELA-074, TELA-075)

```
Implemente a tarefa FM5.5 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-074 e TELA-075; doc 06 §3.14 / SDD-API doc 03 §8; AVA-06, PIL-05; lacuna PW-073) antes de codar.
Crie features/pedagogico/ com index.ts (boundary), nav.ts (Diário de classe, Notas, Boletim, Config Avaliação conforme telas/07 §Adições), rotas lazy /pedagogico/*, registro TELA-074..0792 no core/tela e hooks/mocks dos diários. TELA-074 /pedagogico/turmas/:turmaId/diarios-classe?fase= com DataTable (disciplina, fase, situação, % conteúdo/tarefas, alocação), filtro fase+situação na URL, Tabs por fase, BadgeStatus; fases vêm de GET /fases-nota (SEM bimestre hardcoded); diário fora da alocação do professor é invisível (PES-05). TELA-075 /pedagogico/diarios-classe/:diarioId com HubAbas (Aulas·Conteúdo·Tarefas·Chamada·Notas), DataTable de aulas, RichText (Tiptap, saída sanitizada, merge-fields), Calendario; geração automática de aulas como job com Progress; conteúdo pode passar por aprovação de coordenação (PIL-05); atalhos para chamada (TELA-073) e notas (TELA-076); avançar situação até concluído.
Ao final: aceites verdes + pnpm check; navegável em mock (situações distintas, turma sem grade=vazio orientado, diário sem aulas, conteúdo/tarefa, job em progresso, concluído); filtro de fase na URL; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.6 — Planilha de notas e faltas (TELA-076)

```
Implemente a tarefa FM5.6 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-076; doc 06 §3.14 / SDD-API doc 03 §8; AVA-02/03/07, PIL-05, invariante 9, RQ-LOC, RQ-PAR-01; lacunas PW-073/PW-074) antes de codar.
Componente MAIS CRÍTICO do domínio. /pedagogico/diarios-classe/:diarioId/planilha-notas com GridEditavel: edição inline, setas/Tab/Enter, COLAR de planilha externa (mapeia colunas), validação por célula em pt-BR (escala/casas decimais conforme parâmetro da unidade, NÃO hardcoded), colunas declarativas por fase/avaliação, BadgeStatus por aluno, barra de salvar com indicador dirty. Leitura GET .../planilha-notas; gravação consolidada PUT no mesmo path com Idempotency-Key (idempotente: reenvio devolve o mesmo resultado). DIRTY STATE por célula persistido em memória e RECUPERÁVEL após queda/recarga; salvar otimista sem bloquear edição. Célula fora da data-limite ou de fase calculada/virtual = somente leitura com tooltip (invariante 9); aluno sem flag digita_nota bloqueado por linha. Use nome/sigla da fase configurada (nunca "bimestre"). A planilha NÃO publica — segue para confirmação (TELA-077). Estrutura mínima para descritiva/competência (PW-074).
Ao final: aceites verdes + pnpm check; navegável em mock (planilha cheia, fase fora da data-limite read-only, sem digita_nota, célula com erro, salvar idempotente, recuperação de draft após queda); carregando = skeleton de planilha (não spinner); axe sem critical/serious (grid APG, rótulo linha+coluna, estado anunciado, foco preservado ao salvar); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.7 — Confirmação de notas e fila (TELA-077)

```
Implemente a tarefa FM5.7 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-077; doc 06 §3.14; PIL-05, PLT-12, AVA-04; lacuna PW-071) antes de codar.
/pedagogico/diarios-classe/:diarioId/confirmacao (detalhe) + /pedagogico/confirmacoes (fila) com DataTable da fila, Progress/Loader, BadgeStatus status.job.* (inserido/processando/concluído/erro), Timeline de transições, Dialog de confirmação/desconfirmação com motivo. Professor SOLICITA POST .../confirmacoes (retorna job_id); coordenação confirma/desconfirma (desconfirmar reabre o diário em disponível). PW-071: NÃO há consulta de estado/log do job por job_id no app — mock provisório com POLLING (// LACUNA: SIG-…) exibindo progresso e log por item. Erro de um item não bloqueia os demais; reprocessamento controlado; nota E frequência calculada só no worker (a UI mostra, não recalcula). Confirmação é pré-requisito da publicação do boletim (PIL-05).
Ao final: aceites verdes + pnpm check; navegável em mock (fila vazia, processando, concluído com aluno em recuperação/reprovado por frequência, erro por item + reprocessar, desconfirmação reabrindo diário); axe sem critical/serious (Progress com aria, fila semântica, Dialog acessível); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.8 — Motor de avaliação (TELA-078)

```
Implemente a tarefa FM5.8 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-078; doc 06 §3.14 / SDD-API doc 03 §8; AVA-01..05, invariantes 7/8/9, RQ-PAR-01; lacuna PW-074) antes de codar.
/config/avaliacao/sistemas (lista) + /config/avaliacao/sistemas/:id (detalhe) com DataTable de sistemas (Ativo/Bloqueado), HubAbas por sistema (Fases·Fórmulas·Conceitos·Validação), TreeView/lista ordenável de fases (tipo digitada/composição/calculada/virtual, valor máximo, datas + limite de digitação + início de exibição no portal, dispensa automática, flags de boletim), editor de fórmula DSL (campo de texto com validação/diagnóstico em pt-BR — NÃO o RichText), Form/* para datas-limite, BadgeStatus, ação validar POST .../validacoes (diagnóstico por fase). CRUD de sistemas-avaliacao/fases-nota/formulas/conceitos. EDITAR só Administrador; demais perfis SOMENTE LEITURA. Ordem de exibição ≠ ordem interna (campos distintos); conceito com unidade única fixada pelo primeiro (invariante 8 — impeça misturar nota e percentual); fases calculadas/virtuais e fórmulas em uso versionadas/snapshot (a UI mostra que alterar gera nova versão); descritiva e competência como métodos alternativos (estrutura mínima, PW-074). NENHUM valor de exemplo (bimestre/25) como default. As datas-limite aqui controlam o read-only da planilha (TELA-076).
Ao final: aceites verdes + pnpm check; navegável em mock (válido ativo, bloqueado, validação com falha por fase, fórmula com erro de DSL, unidade fixada, modo somente-leitura não-admin); axe sem critical/serious (DSL rotulado com erros associados, diagnóstico em aria-live); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.9 — Boletim: definições, publicação e visualização (TELA-079, TELA-0790)

```
Implemente a tarefa FM5.9 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-079 e TELA-0790; doc 06 §3.14; AVA-08, PIL-05/PIL-06, invariante 14, PES-03, DF-3; lacuna PW-071) antes de codar.
TELA-079 /config/avaliacao/boletim + /pedagogico/boletins/publicacoes: Form/* extenso de definições (notas por fase, faltas, frequência %, foto, filiação, dispensadas, médias de componentes, agrupamento BNCC, cores por nota, progressão parcial — RANKING FORA DA V1, oculto; assinaturas; textos via RichText; protocolo), DataTable de publicações com BadgeStatus status.job.*, Progress, Dialog de publicação confirmando as regras (data de início de exibição + GATE DE IMPEDIMENTO — invariante 14) com lista de alunos afetados quando bloqueado. CRUD /definicoes-boletim; publicação POST /boletins/publicacoes (job_id); estado do job por mock/polling (PW-071, // LACUNA:). Publicação é o ÚNICO caminho de tornar boletim visível (sem escrita direta de estado); impedimento por canal vem do contrato (a UI nunca infere). TELA-0790 /alunos/:id/boletins?periodo= + aba Boletim do hub: visualização tabular (notas por fase, faltas, frequência %, resultado status.academico.*), PDF via blob: autorizado, Dialog de protocolo de recebimento (POST .../protocolos-recebimento, só responsavel_legal), badge status.impedimento.* quando canal cortado; boletim só aparece após data de exibição e canal liberado, EXCETO RespLegal sobre os dados do filho (PES-03); nomes de fase da configuração.
Ao final: aceites verdes + pnpm check; navegável em mock (079: definição salva, publicação em progresso, bloqueio por impedimento, data futura, sem definição; 0790: aprovado/recuperação, data futura=vazio orientado, impedimento com badge+disclaimer, RespLegal vendo apesar de impedimento, protocolo registrado); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.10 — Histórico escolar (TELA-0791)

```
Implemente a tarefa FM5.10 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-0791; doc 06 §3.14; AVA-09, MAT-09, PES-03, PIL-07/PIL-09, RQ-PAR-01; lacuna PW-072) antes de codar.
/alunos/:id/historico-escolar + aba Histórico do hub: visualização tabular hierárquica por ano/série (notas/resultados, totais por ano: dias letivos, faltas, média global, frequência %, dispensadas/inaptas, carga horária calculada, histórico de escola de origem distinto do próprio), Timeline da vida escolar, PDF via blob: autorizado, BadgeStatus de resultado. Leitura GET /alunos/{id}/historico-escolar; geração automática por job ao finalizar turma (irreversível — MAT-09); visualizam secretaria e RespLegal (PES-03). PW-072: a EDIÇÃO controlada de nota (Dialog) só aparece quando o parâmetro do período permite e só colaborador:modulo=secretaria, com auditoria — NÃO há endpoint de escrita no contrato: ação OCULTA por padrão e, quando habilitada, mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (histórico completo, sem turma concluída=vazio orientado, edição controlada por parâmetro, escola de origem, PDF); axe sem critical/serious (tabela por ano semântica, edição em Dialog acessível, resultado com texto); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.11 — Alteração de notas em lote com simulação (TELA-0792)

```
Implemente a tarefa FM5.11 do plano (../refs/sdd-web/plano/FM5.md), lendo a tarefa e as specs (telas/07 TELA-0792; doc 06 §4 / SDD-API doc 03 §8; AVA-07, PLT-11, PIL-08, invariantes 9/15; lacuna PW-071) antes de codar.
/pedagogico/notas/lotes com Wizard + Stepper (Filtrar·Editar·Simular·Processar·Resultado), DataTable de seleção, GridEditavel do ajuste, Progress da fila, BadgeStatus status.job.*, log por item. SIMULAÇÃO OBRIGATÓRIA NÃO PULÁVEL (PIL-08/PLT-11): o Wizard impede avançar sem simular; processar sem simulação = 422 simulacao_obrigatoria exibido como bloqueio explícito do passo. POST /notas/lotes/simulacoes (impacto por item antes de confirmar) e POST /notas/lotes (processa — exige simulação prévia), ambos com Idempotency-Key. Fases calculadas/virtuais EXCLUÍDAS do filtro (invariante 9). Estado do lote por mock/polling (PW-071, // LACUNA:); erro por item com retry.
Ao final: aceites verdes + pnpm check; navegável em mock (filtro vazio, simulação com impacto, processar sem simular=422, lote com erro por item + retry, fase calculada bloqueada); axe sem critical/serious (stepper APG, passos por teclado, Progress com aria, tabela de impacto semântica); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM5.12 — Verificação de FM5

```
Rode a verificação de fim de FM5 (../refs/sdd-web/plano/FM5.md, tarefa FM5.12): pnpm check + pnpm e2e verdes; confirme TELA-070..0792 navegáveis em mock com os 3 estados, as abas do hub do aluno (Diário/Frequência/Boletim/Histórico) integradas e a NavSidebar de Rotina/Pedagógico filtrada por perfil; revise a11y (zero critical/serious por tela tocada) e a coerência cross-tela via store (lançar rotina/chamada/nota reflete nas visões consolidadas); confirme que as 5 lacunas PW-070..074 têm handler mock provisório // LACUNA: SIG-… e constam em PENDENCIAS.md; considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM5 no Linear. Não commite direto em stg/main.
```
