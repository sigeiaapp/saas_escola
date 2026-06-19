# Prompts — FM4 (Matrícula e contratos)

> Feature `matricula` (telas do doc 06, TELA-060..0690). Depende de FM3 (Hub do aluno) e FM1 (componentes base). Um prompt por sessão, na ordem. Ritual de cada sessão: pegue a primeira tarefa não concluída cujas dependências estejam `[x]`; garanta a issue no Linear e mova para **Em andamento**; leia SÓ as specs citadas na tarefa; respeite a precedência do README do SDD (contrato = SDD-API doc 06; design = BP; arquitetura do front = ADRs doc 00); se faltar endpoint, registre `[LACUNA]` com handler mock provisório (`// LACUNA: SIG-…`) — não invente path. Definição de pronto: aceites + `pnpm check` verde + telas navegáveis no modo mock com os 3 estados + a11y sem critical/serious nas telas tocadas + issue Linear **Concluído** com evidência.

## FM4.1 — Esqueleto da feature `matricula`

```
Implemente a tarefa FM4.1 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 Mapa de rotas + §Adições à NavSidebar; doc 03 §2/§3/§5) antes de codar.
Crie features/matricula/ com index.ts (boundary — só exporta o público), nav.ts (itens Matrícula filtrados por colaborador:modulo=captacao|matricula|estrutura, com slots de badge âmbar/vermelho), routes.tsx lazy com placeholders de TODAS as telas TELA-060..0690, e registro TELA-xxx→rota/persona no core/tela. Monte o SHELL PÚBLICO /p/* minimal (sem NavSidebar autenticada; cabeçalho com logomarca via GET /api/v1/tema mockado); /p/* públicas (tenant por subdomínio, nunca path), internas via <RotaPorPerfil>. Importar de outra feature só pelo index.ts.
Ao final: aceites verdes + pnpm check; navegável em mock; axe nos placeholders; Linear Concluído com evidência; [x] no plano; commit citando SIG-….
```

## FM4.2 — Pública: agendamento de visita (TELA-060)

```
Implemente a tarefa FM4.2 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-060; doc 06 §1.4; SDD-03 §2; doc 02 §1.1) antes de codar.
PaginaFormulario (mini-Wizard 1–2 passos) no shell público; Form/* RHF+Zod com máscaras telefone/CPF, Calendario/DatePicker, campos de unidade/agrupamento pretendidos e "por nascer" (gestação), honeypot anti-spam. Idempotency-Key por tentativa no submit (POST /publico/agendamentos-visita) — retry seguro NÃO duplica. Tela de sucesso anunciada (aria-live). Alerta de duplicidade (mesmo CPF/e-mail) sem bloquear. NENHUM PII em localStorage.
Ao final: aceites verdes + pnpm check; navegável em mock (sucesso, 422 por campo, duplicidade, falha de rede com retry); grep sem localStorage; axe sem violação; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.3 — Pública: ficha de inscrição (TELA-061)

```
Implemente a tarefa FM4.3 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-061; doc 06 §1.4/§3.14; SDD-03 §4; RQ-SEG-07) antes de codar.
Wizard com Stepper (aria-current), passos DINÂMICOS do form-builder por tenant (campos validados por schema), draft recuperável SÓ em memória (nunca PII em localStorage), resumo final. Bloco Termos LGPD: RichText somente-leitura (GET /api/v1/termos/vigente) + checkbox de ACEITE DATADO POR TITULAR obrigatório para avançar (POST /api/v1/termos/{id}/aceites). Idempotency-Key obrigatória no submit (POST /publico/fichas-inscricao). LACUNA L2 (vinculação aceite × submissão): assuma aceite separado + correlação por Idempotency-Key/contexto até a API definir — marque // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (N passos, submissão idempotente, reenvio devolve resposta original sem duplicar, 422 por campo, termo indisponível); aceite bloqueia avanço; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.4 — Pública: matrícula online (TELA-062)

```
Implemente a tarefa FM4.4 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-062; doc 06 §1.4/§3.14; SDD-03 §4 fluxo F1 / §9; MAT-03/MAT-04; RQ-SEG-07) antes de codar.
Wizard multi-etapa configurável (dados do aluno · responsáveis papéis legal/financeiro/pedagógico · ficha médica · plano/forma de pagamento · serviços adicionais · termos LGPD · revisão), validação por passo, draft recuperável, máscaras (CPF/CNPJ, moeda em CENTAVOS, telefone, CEP). Simulação/cálculo de valores em centavos antes de confirmar. Reuse o bloco de termos da FM4.3 (aceite datado por titular, obrigatório antes da revisão). Idempotency-Key obrigatória no submit final (POST /matriculas-online). O resultado é PRÉ-MATRÍCULA — a tela de sucesso mostra a situação + pendências (procedimentos documentais, contrato a assinar/pagar) + aviso de convite; a EFETIVAÇÃO depende do gatilho MAT-04 e NÃO acontece aqui.
Ao final: aceites verdes + pnpm check; navegável em mock (fluxo completo até pré-matrícula, reenvio idempotente, 422 agrupamento×nascimento, termo indisponível, plano sem vaga); valores em centavos; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.5 — Funil de captação (TELA-063 + TELA-0631)

```
Implemente a tarefa FM4.5 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-063/0631; SDD-03 §2; ACA-01/02) antes de codar.
TELA-063: Lista com Tabs kanban/tabela (modo na URL). Kanban por status (novo·em contato·proposta·matriculado·desistência) com cartões MOVÍVEIS POR TECLADO (menu/atalho, não só drag) + PATCH otimista com rollback em erro; DataTable com busca/filtros (status/unidade/agrupamento/ano na URL); modal de inativação com MOTIVO OBRIGATÓRIO; alerta de duplicidade; KpiCard de funil (LACUNA L6 → mock provisório // LACUNA: SIG-…). TELA-0631: HubAbas (dados · interações/Timeline · conversão), edição via Form/*, registro de interação (tipo/data/anexos/próximo contato; status pendente/atrasada/concluída), botão WhatsApp do consultor (registra interação, disparo manual), CPF mascarado, anexos por binário autenticado; converter delega ao wizard de matrícula (TELA-062 autenticado).
Ao final: aceites verdes + pnpm check; navegável em mock (5 estágios, vazio, erro ao mover com rollback, inativação com motivo, duplicidade, com/sem interações, interação atrasada); kanban por teclado; filtros na query string; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.6 — Procedimentos documentais (TELA-064 + TELA-0641)

```
Implemente a tarefa FM4.6 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-064/0641; SDD-03 §4; doc 06 §3.14/§1.4; MAT-03, PIL-06, PES-03) antes de codar.
TELA-064: DataTable de itens do checklist (documento, escopo série/agrupamento×período, obrigatório?, prazo) + Form/* de criação/edição com Switch de obrigatoriedade e DatePicker/dias de prazo (GET/POST /procedimentos-matricula). LACUNA L7 (PATCH/DELETE de item): assuma por simetria CRUD, mock provisório // LACUNA: SIG-…. TELA-0641 é ABA do Hub 360° do aluno (doc 05): checklist de pendências com BadgeStatus (pendente/entregue/atrasado), UPLOAD multipart por binário autenticado + Progress, arquivo no preview por blob: (NUNCA <img src> por ID), alerta de impedimento PDM + disclaimer legal quando o canal estiver bloqueado (PIL-06); responsável legal NUNCA perde acesso ao filho (PES-03).
Ao final: aceites verdes + pnpm check; navegável em mock (obrigatórios/opcionais, vazio, prazo inválido 422; pendência obrigatória vencida com impedimento, tudo entregue, upload com erro/retry); blob: no preview; upload por teclado; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.7 — Requerimentos: lista e criação (TELA-065 + TELA-0651)

```
Implemente a tarefa FM4.7 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-065/0651; SDD-03 §4; doc 01 §1.3 tokens status.requerimento.*; MAT-06 DF-2) antes de codar.
TELA-065: DataTable com Tabs por painel = filtro de status na URL (em aberto·aguardando assinatura·aguardando implementação·aprovados·reprovados), busca por aluno/tipo, BadgeStatus (status.requerimento.*), data de implementação ("a partir de") na linha, itens com data_implementacao<=hoje em status assinado destacados (GET /requerimentos). TELA-0651: Wizard (tipo → dados específicos → revisão) com formulário DINÂMICO por tipo (8 seeds MAT-06) validado por schema; DatePicker da data de implementação (não retroativa); RichText de justificativa quando aplicável; nasce em status 0 em aberto (NÃO aprova); POST /requerimentos leva ao detalhe TELA-0652. Permissão colaborador:modulo=matricula ou parente:atribuicao=dados (só próprio filho).
Ao final: aceites verdes + pnpm check; navegável em mock (requerimentos em cada status, painel vazio, aguardando implementação com data passada; cada tipo com seu schema, 422 por campo, data inválida); painéis na URL; BadgeStatus com rótulo textual; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.8 — Requerimento: detalhe, aprovação e assinatura (TELA-0652)

```
Implemente a tarefa FM4.8 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-0652; SDD-03 §4; doc 06 §1.2; MAT-06, PIL-05, PIL-07, invariantes 4/12) antes de codar.
HubAbas (dados · workflow/Timeline status.requerimento.* · documento/assinatura). Form/* de aprovação/negação com MOTIVO OBRIGATÓRIO na negação. A TRANSIÇÃO é a única forma de mudar status (POST /requerimentos/{id}/transicoes {status_destino, motivo}); workflow 0→1→3→4→implementado + 2 negado/5 cancelado; destinos inválidos → 422 (UI bloqueia, mas a API é a barreira real — proibido setter de estado puro). Painel de assinatura multi-signatário REUTILIZANDO o componente de contrato (FM4.10) quando contratual (status reflete contrato.assinado). SEM botão de "implementar" — a implementação é AUTOMÁTICA na data_implementacao (rotina F2); a tela só acompanha. Nota de ocupação projetada da turma destino (invariante 4); recálculo financeiro ao implementar (invariante 12).
Ao final: aceites verdes + pnpm check; navegável em mock (em aberto aprovar/negar, aguardando assinatura parcial, assinado aguardando implementação data futura/passada, implementado, transição inválida 422); negação exige motivo; sem botão de implementar; foco gerenciado; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.9 — Contratos: lista e SLA de assinatura (TELA-066)

```
Implemente a tarefa FM4.9 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-066; SDD-03 §4; doc 06 §5; doc 07; MAT-04/05) antes de codar.
DataTable com filtro por status na URL (não enviado·aguardando assinatura·parcialmente assinado·assinado·cancelado por SLA), busca por aluno/responsável, BadgeStatus de assinatura, indicador de SLA (âmbar ao aproximar, vermelho ao vencer — cancelamento automático por rotina Contratos, parâmetro), ação de reenvio EM LOTE idempotente (POST /contratos/{id}/reenvios). MARCAR ASSINADO É AUTOMÁTICO (webhook/verificação) — NÃO há ação manual de "marcar assinado". SLA comunicado por texto além de cor; valores/datas formatados na borda.
Ao final: aceites verdes + pnpm check; navegável em mock (SLA distante/próximo/vencido, parcialmente assinado, assinado, cancelado por SLA, reenvio); reenvio com confirmação; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.10 — Contrato: detalhe, signatários e template merge-fields (TELA-0661)

```
Implemente a tarefa FM4.10 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-0661; SDD-03 §4; doc 02 §1.4; doc 06 §5/§3.14; doc 07; MAT-05, RQ-SEG-04) antes de codar.
Detalhe com visualizador de PDF por blob: (fetch autenticado — NUNCA <img/iframe src> por ID). Painel de signatários MULTI (responsável, representante da escola, testemunhas — cada um BadgeStatus assinou/pendente + data) — EXTRAIA esse painel como componente reutilizável (FM4.8 o consome). Timeline de eventos do conector; botão de reenvio (POST /contratos/{id}/reenvios). PDF via GET /contratos/{id}/arquivo, acessível ao responsavel_legal signatário. Edição de TEMPLATE (merge-fields: aluno/responsáveis/serviços/valores em centavos) via RichText — opcional. LACUNA L3 (GET /contratos/{id} de detalhe) e LACUNA L4 (CRUD de template GET/POST/PUT /modelos-contrato): proponha, mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (1 de 3 assinado, todos assinados, reenvio, falha ao carregar PDF); grep sem src por ID; lista de signatários semântica; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.11 — Renovação de matrícula em lote (TELA-067)

```
Implemente a tarefa FM4.11 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-067; SDD-03 §4; doc 06 §1.4; MAT-08 F3, PLT-11/PIL-08, invariante 15; doc 01 §1.3) antes de codar.
Wizard de lote 4 passos filtrar → editar → simular → processar: (1) Filtrar DataTable multi-seleção de enturmações elegíveis (turma/série/situação/impedidos na URL); (2) Editar parâmetros (período destino, ajustes de serviços, próxima série/agrupamento PIL-11); (3) SIMULAR (OBRIGATÓRIO, NÃO-PULÁVEL) resultado por item com alertas (serviço inexistente na turma destino), valores em centavos (POST /renovacoes/lotes/simulacoes → job_id/resultado); (4) Processar resumo da simulação + CONFIRMAÇÃO EXPLÍCITA + Idempotency-Key (POST /renovacoes/lotes). O botão Processar fica DESABILITADO sem simulação registrada (guarda PLT-11) e a API rejeita com 422 simulacao_obrigatoria. Progress/BadgeStatus (status.job.*); ao processar, encaminhe ao acompanhamento (FM4.13).
Ao final: aceites verdes + pnpm check; navegável em mock (elegíveis, simulação com alertas, processar sem simular bloqueado na UI + 422 mock, sucesso/itens em erro, reenvio idempotente); passo simular não-pulável; centavos; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.12 — Promoção e finalização em lote (TELA-068)

```
Implemente a tarefa FM4.12 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-068; SDD-03 §4; MAT-09, PLT-11/PIL-08, invariantes 10 e 15) antes de codar.
Reuse o Wizard de lote da FM4.11 (filtrar → editar → SIMULAR OBRIGATÓRIO → processar) com sub-modos: promoção origem→destino (encadeamento próxima série PIL-11, filtro impedidos/não impedidos), finalização de turmas (IRREVERSÍVEL) e inativação de enturmações em lote. POST /promocoes/lotes(/simulacoes); POST /turmas/finalizacoes/lotes(/simulacoes) exige confirmo_irreversivel=true. MODAL de confirmação de irreversibilidade dedicado para finalização: checkbox confirmo_irreversivel + botão de confirmação, foco PRESO, aviso aria-describedby de que gera histórico (AVA-09) e não tem operação inversa. Idempotência no processamento; simulação obrigatória (guarda + 422). LACUNA L5 (inativação de enturmações em lote): proponha POST /enturmacoes/inativacoes/lotes(/simulacoes), mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (promoção com impedidos filtrados, finalização irreversível com dupla confirmação, inativação em lote, processar sem simular bloqueado + 422, itens em erro no log); modal com foco preso e aviso lido; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.13 — Acompanhamento de lote (TELA-069)

```
Implemente a tarefa FM4.13 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-069; doc 06 §4/§1.4b; doc 01 §1.3; PLT-12, PIL-08) antes de codar.
Detalhe com fila assíncrona visível (Progress) + DataTable de log por item com BadgeStatus (status.job.inserido/processando/concluido/erro), detalhe de erro por item, RETRY por item/lote (no-op idempotente — não reprocessa concluídos). Polling/refresh do estado enquanto processando; atualização anunciada (aria-live discreto); falha de um item não bloqueia os demais. LACUNA L1: o doc 06 só expõe GET /api/publica/v1/lotes/{id} (público); proponha GET /api/v1/lotes/{id} espelhando o público (estado + job_item por item), mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (processando, concluído com itens em erro, retry de item, todos concluídos); polling para quando não-processando; retry não reprocessa concluídos; Progress com aria; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.14 — Situações do aluno (TELA-0690)

```
Implemente a tarefa FM4.14 do plano (../refs/sdd-web/plano/FM4.md), lendo a tarefa e as specs (telas/06 TELA-0690; SDD-03 §5; MAT-10/PIL-04/PIL-03, invariante 11) antes de codar.
Lista (DataTable) com badge "protegido" em seed + ação de remover DESABILITADA com tooltip; Form/* com selects de domínio fixo (situação de sistema/acadêmica/Educacenso) e Switch por flag (digita nota, assina, mantém acesso do parente, corta cobrança, reativável) com explicações; aviso ao editar seed (semântica protegida). CRUD /situacoes-aluno (colaborador:modulo=estrutura, Administrador); a UI desabilita alterar semântica/remover seed mas a API é a barreira real (DELETE seed → 422 com constraint nomeada). Categoria Configurações.
Ao final: aceites verdes + pnpm check; navegável em mock (seeds protegidos + criadas, remover seed 422, criar nova); Switch rotulado; estado protegido por texto; axe; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM4.15 — Verificação de FM4

```
Rode a verificação de fim de FM4 (../refs/sdd-web/plano/FM4.md, tarefa FM4.15): pnpm check + pnpm e2e verdes; confirme TELA-060..0690 navegáveis em modo mock com os 3 estados e a11y sem critical/serious. Verifique os invariantes do domínio: Idempotency-Key em visita/ficha/matrícula/renovação/promoção; passo de simulação NÃO-PULÁVEL + 422 simulacao_obrigatoria; confirmação de irreversível (confirmo_irreversivel) na finalização de turma; aceite LGPD datado por titular nas telas públicas; status de requerimento/contrato só por transição/evento (sem setter manual). Confira que as lacunas L1..L7 estão com handler mock // LACUNA: SIG-… e registradas em PENDENCIAS.md. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM4 no Linear. Não commite direto em stg/main.
```
