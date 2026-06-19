# Prompts — FM6 (Financeiro)

> Um prompt por sessão, na ordem. Pré-condição: FM0, FM1 e FM3 concluídos; sessão dentro do repo do frontend com `CLAUDE.md` na raiz e `../refs` acessível. Ritual de toda sessão embutido (ler tarefa + só as specs citadas; garantir issue no Linear e mover para Em andamento; implementar conforme `CLAUDE.md`; `pnpm check` + aceites verdes com telas navegáveis em `mock` e a11y sem critical/serious; `[x]` no plano + issue Concluído com evidência; commit citando `SIG-…`). Pendência `produto` aberta → para e pergunta. Endpoint ausente → `[LACUNA]` + handler mock provisório, segue. Feature única: `financeiro`.

## FM6.1 — Títulos: lista, aba do hub e detalhe

```
Implemente a tarefa FM6.1 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs citadas (doc 08 TELA-080/081/081b; doc 04 §1.2/§3/§4/§7/§12; doc 06 §15; doc 01 §3.1/§1.3) antes de codar.
Três telas da feature financeiro: lista geral /financeiro/titulos (DataTable server-side, filtros/ordenação na URL, seleção multi + barra de ação em lote — gerar remessa, enviar régua, cancelar em aberto), aba /alunos/:id/financeiro no HubAbas (títulos + situação financeira + impedimentos + PIX + boleto PDF) e detalhe /financeiro/titulos/:id (memória de cálculo em <table>, Timeline de envios, valor-atualizado, baixa manual 44/47 dígitos, PIX, cancelamento). INVARIANTES: título liquidado é imutável (invariante 2 — PATCH só anotação, ações bloqueadas com tooltip); dinheiro em centavos, R$ só na borda (TEC-11); PDF de boleto por fetch autenticado→blob: (RQ-SEG-04); cancelamento/baixa irreversíveis com confirmação; baixa valida bloqueio contábil FIN-24; resp-legal NUNCA tem dados do filho ocultos por impedimento (PES-03, curto-circuito em código); CPF mascarado (RQ-SEG-05). Tokens status.boleto.* e mini-badges de estados paralelos.
Ao final: aceites verdes + pnpm check (cenários mock: vazia, vencido, liquidado bloqueado, impedimento COB, baixa 44 ok e 46 dígitos→422, adimplente/inadimplente, resp-legal com dados liberados); axe sem critical/serious; Linear Concluído com evidência; [x] no plano; commit citando SIG-….
```

## FM6.2 — Cadastros financeiros (cotas, serviços/valores, planos, multa/juros, descontos)

```
Implemente a tarefa FM6.2 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-082a..e; doc 04 §1.2/§3/§5; doc 01 §3.1) antes de codar.
Cinco cadastros sob /financeiro/cadastros: tipos-cota (seeds CMAE/CC/CRV protegidos), serviços+sub-tabela de vigências de valor (motor de preço FIN-02, rejeita sobreposição→422 com campo), planos de pagamento (linhas serviço/parcela, Switch matrícula online), multa/juros (toggle %/valor com radiogroup, default por unidade, seed da base read-only — invariante 7), descontos (condicional×permanente, ordem de cálculo em cascata reordenável). INVARIANTES: moeda em centavos exibida R$ 1.234,56 (TEC-11, input nunca em float); seeds protegidos PIL-03 (editar/excluir→422); desconto condicional só até data-limite (invariante 4); conflito de vigência no campo.
Ao final: aceites verdes + pnpm check (cenários mock: 3 seeds cota + exclusão→422, serviço 2 vigências + sobreposição→422, plano 3 serviços/12 parcelas, seed multa read-only + edição→422, desconto pontualidade + cascata); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.3 — Regra de Cobrança (editor DF-6) e Régua

```
Implemente a tarefa FM6.3 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-083/084; doc 04 §1.2/§2; doc 01 §3, UI-10/UI-11) antes de codar.
Duas telas: Regra de Cobrança /financeiro/regras-cobranca + /:id (editor multidimensional em seções fieldset/legend — Origem·Alvo·Gatilho·Valor·Cota·Recorrência·Vencimento — com Comboboxes APG e botão Auditoria; "Simular"/"Gerar" levam ao lote TELA-085) e Régua /financeiro/regua (DataTable + Form com offset em dias, canal radiogroup, RichText com merge-fields sanitizados, Switch "só se registrado"). INVARIANTE 5: toda geração de título nasce de uma Regra de Cobrança — a UI NUNCA oferece "criar título avulso sem regra". Regra seed mensal sinalizada/não removível; vencimento desloca p/ dia útil; régua é execução diária parametrizável, não tempo real (PLT-18); valores em centavos; escrita auditada.
Ao final: aceites verdes + pnpm check (cenários mock: regra seed mensal, avulsa manual, com plano, gatilho renovação; seeds régua "vence hoje" e "vencido +3", e-mail só se registrado, histórico de envios no título); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.4 — Geração de cobrança em lote (wizard simular → processar)

```
Implemente a tarefa FM6.4 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-085; doc 04 §1.2 fluxo F1; PLT-11/12; TEC-13; doc 01 §3) antes de codar.
Wizard /financeiro/geracao com 4 passos Filtrar→Editar→Simular→Processar: seleção de regra (TELA-083), DataTable de prévia por item, Progress/Loader da fila (PLT-12), BadgeStatus status.job.*, log por item por job_id. POST /regras-cobranca/{id}/simulacoes (transação revertida→job_id) e /execucoes (Idempotency-Key obrigatório, exige simulação prévia). REGRA DURA: sem simulação→não processa (PLT-11 — botão Processar desabilitado sem simulação válida, confirmação antes). Idempotência por chave regra×competência×enturmação (reexecução é no-op, TEC-13). Prévia mostra valor vigente/cota/vencimento deslocado p/ dia útil; centavos no contrato, R$ na prévia. Stepper aria-current; progresso com aria (RQ-A11Y-03).
Ao final: aceites verdes + pnpm check (cenários mock: simulação 50 itens, reexecução no-op, item com erro de cota + retry por item, concluído); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.5 — CNAB (remessa, retorno + baixa, agentes de cobrança)

```
Implemente a tarefa FM6.5 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-086/087/088b; doc 04 §4/§7 fluxo F2; PLT-11/12/21; doc 01 §3) antes de codar.
Três telas: Remessa /financeiro/remessas (Wizard filtrar títulos do agente→SIMULAR seleção→gerar; GET /remessas/{id}/arquivo download CNAB autenticado→blob:, nunca por ID público; só agentes "permite cobrança registrada"), Retorno /financeiro/retornos (upload→job_id, log por linha com BadgeStatus, Dialog de baixa manual 44/47 dígitos→liquidação §7, FIN-12 a menor/a maior), Agentes /financeiro/agentes-cobranca (flags Switch: gera impedimento/apenas em aberto/liquidar na escola/permite cobrança registrada; seeds Santander/Sicoob read-only no adaptador). INVARIANTES: simulação antes de gerar (PLT-11); sequenciamento por agente (PLT-21); liquidação irreversível com confirmação; baixa valida bloqueio FIN-24; limites FIN-12 do contrato/parametrização, sem hardcode (L-07).
Ao final: aceites verdes + pnpm check (cenários mock: remessa Santander gerada/Sicoob processando/vazia; retorno 30 baixas + 2 rejeições + retry, baixa válida e inválida, divergente a menor→FIN-12; seeds + novo agente "gera impedimento"); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.6 — PIX (conciliação / fila)

```
Implemente a tarefa FM6.6 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-088 + Lacuna L-01/PW-030; doc 04 §4 parcial; doc 01 §3) antes de codar.
Tela /financeiro/pix: DataTable de cobranças PIX, BadgeStatus pago/aberto, painel de conciliação, visualizador de QR com copia-e-cola (botão copiar com feedback). POST /titulos/{id}/pix (QR dinâmico + copia-e-cola; fin/parente-fin/resp-legal); GET /titulos/{id}/linha-digitavel. Conciliação por webhook idempotente por txid. LACUNA L-01 (PW-030): o contrato NÃO expõe GET de cobranças PIX nem fila/estado de conciliação — crie handler mock provisório de listagem/fila por txid marcado com // LACUNA: SIG-…, registre a rota GET /api/v1/pix faltante em PENDENCIAS.md e siga navegável. Valores em R$ na borda; QR com texto alternativo.
Ao final: aceites verdes + pnpm check (cenários mock: título com QR ativo, recebimento conciliado, boleto híbrido copia-e-cola); grep confirma // LACUNA; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.7 — Caixa físico (sessão, meios de recebimento, custódia de cheques)

```
Implemente a tarefa FM6.7 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-089/0890/0891; doc 04 §9 fluxo F3; PLT-21; invariante 13; doc 01 §3) antes de codar.
Três telas: Caixa /financeiro/caixa (DataTable de sessões + painel da sessão aberta com saldo e numeração sequencial GLOBAL; abre nominal, fecha com retirada automática atômica, reabre fin+; movimentos; liquidar no balcão por /valor-atualizado→liquidação §7, avalia impedimento canal recebimento_caixa + bloqueio FIN-24), Meios /financeiro/caixa/meios-recebimento (código 3 letras, cartão exige operadora+D+n, pré-datado bom-para, limites de desconto), Cheques /financeiro/caixa/cheques (Dialog de destino depósito/devolução/tesouraria). INVARIANTES: numeração sequencial global (PLT-21/inv.13); abrir/registrar só pelo operador nominal; fechar irreversível com confirmação + conferência saldo informado×calculado; reabrir é override fin+ (403 sem alçada); impedimento recebimento_caixa exige override auditado com justificativa; travas FIN-12; valores em centavos.
Ao final: aceites verdes + pnpm check (cenários mock: caixa aberto com movimentos, fechamento com divergência, liquidação com impedimento+override, reabertura sem permissão→403; dinheiro/cartão D+30/cheque pré-datado; cheques em custódia + depósito + devolução); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.8 — Bolsas, negociação e painel de cobrança

```
Implemente a tarefa FM6.8 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-0892/0893/0894 + Lacunas L-04/L-05; doc 04 §5/§6/§8; PLT-11/16; PIL-05/07; invariantes 2/10/14; doc 01 §3) antes de codar.
Três telas: Bolsas /financeiro/bolsas (DataTable pendentes/vigentes/expiradas, Form de concessão com autor obrigatório, Dialog de autorização fin+ alçada→403 sem ela, solicitação do portal com termo LGPD, badge âmbar a expirar — invariante 14), Negociação /financeiro/negociacoes (Wizard selecionar origem→condições→SIMULAR→confirmar; título de origem vira status.financeiro.negociado; NÃO toca título liquidado invariante 2; serviço de negociação excluído do faturamento contábil invariante 10), Cobrança /financeiro/cobranca (KpiCard inadimplência com link à lista PLT-16, DataTable por responsável com valores do cálculo central §3, agenda de telecobrança, Wizard de lote de e-mails com SIMULAÇÃO obrigatória). LACUNAS: L-04/PW-033 — negociação sem /simulacoes no contrato, mock POST /negociacoes/simulacoes; L-05/PW-034 — campos de telecobrança não detalhados, formulário mínimo (data, próximo contato, observação). Ambos com // LACUNA: SIG-… em PENDENCIAS.md.
Ao final: aceites verdes + pnpm check (cenários mock: bolsa vigente, solicitação pendente, a expirar, autorização sem alçada→403; negociação 3 títulos, com cobrança registrada, detalhe origem×derivado; responsável inadimplente, agenda, lote simulado); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.9 — Contas a pagar (fornecedores e despesas)

```
Implemente a tarefa FM6.9 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-0895a/0895b; doc 04 §10/§12; doc 01 §3) antes de codar.
Duas telas: Fornecedores /financeiro/contas-pagar/fornecedores (Form PF/PJ com máscara CPF/CNPJ, CPF mascarado em consulta RQ-SEG-05) e Despesas /financeiro/contas-pagar/despesas (Form com empresa, multi-select de plano de contas da TreeView TELA-0896a, centro de resultado, datas, situação, "pago pelo caixa?"; Dialog de baixa via POST /despesas/{id}/baixas valida FIN-24). INVARIANTES: valores em centavos; baixa irreversível com confirmação; baixa anterior à data de bloqueio contábil exige override (invariante 9/FIN-24).
Ao final: aceites verdes + pnpm check (cenários mock: fornecedor PJ + favorecido PF; despesa em aberto, baixa normal, baixa anterior ao bloqueio exige override); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.10 — Contábil (plano de contas, centros, contas financeiras, conciliação, DFC, exportação, bloqueio)

```
Implemente a tarefa FM6.10 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-0896a..0897d + Lacunas L-03/L-06; doc 04 §10/§12; UI-10 TreeView APG, RQ-A11Y-02; doc 01 §3) antes de codar.
Sete telas sob /financeiro/contabil: plano-contas (TreeView tri-state APG + Form lateral; sintética/analítica, conta-pai, natureza, nº contábil; SÓ analítica recebe lançamento — sintética→422; soft delete PIL-10), centros-resultado, contas-financeiras (saldo inicial em centavos, flag "disponível para retirada de caixa" destino do fechamento TELA-089, início de conciliação), conciliacao (upload de extrato→job_id, GET/POST /conciliacoes, Progress, log por item, prova real), dfc (KpiCard + previsto×realizado em tabela acessível além de gráfico, filtros na ContextBar), exportacao (Form data de corte→job_id, invariante 10), bloqueio (/bloqueio RotaPorPerfil fin+, data por empresa, aviso de impacto). LACUNAS: L-03/PW-032 — exportação sem GET de listagem/download, mock GET /exportacoes-contabeis + /{id}/arquivo autenticado; L-06/PW-035 — formato de extrato indefinido, upload genérico no mock. Ambos // LACUNA: SIG-…. TreeView com aria-checked + teclado (RQ-A11Y-02).
Ao final: aceites verdes + pnpm check (cenários mock: árvore sintéticas+analíticas + lançar em sintética→422; centros; conta com conciliação + retirada; extrato com conciliados/não + prova real; DFC previsto/realizado + período vazio; exportação gerada + job; bloqueio por empresa); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.11 — NFS-e (lotes, emissão, controle mensal)

```
Implemente a tarefa FM6.11 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-0898 + Lacuna L-02; doc 04 §11 fluxo F4; PLT-11/12; TEC-13; invariante 11; doc 01 §3) antes de codar.
Tela /financeiro/nfse: DataTable de lotes e de notas; Wizard período→SIMULAR→emitir. POST /nfse-lotes/simulacoes (simulação prévia obrigatória, transação revertida→job_id); POST /nfse-lotes (Idempotency-Key obrigatório, exige simulação→job_id); GET /nfse-lotes·/{id} (status por item com motivo municipal); POST /nfse-lotes/{id}/reemissoes (Idempotency-Key, novo lote SÓ com rejeitados corrigidos); GET /nfse; GET /nfse/controle-mensal (contagem de alunos e valor por unidade). REGRAS: emitir só após simulação; hub Focus abstrato — nenhuma integração direta com prefeitura (invariante 11); dedup idempotente impede nota duplicada; multi-CNPJ uma nota por empresa; controle mensal exclui cancelados/não-emissores. LACUNA L-02/PW-031: sem rota autenticada de binário PDF/XML — mock GET /nfse/{id}/pdf (fetch autenticado→blob:) com // LACUNA: SIG-… em PENDENCIAS.md.
Ao final: aceites verdes + pnpm check (cenários mock: simulação de competência, emissão com 2 rejeitadas, reemissão só de rejeitadas, controle mensal por unidade); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.12 — Impedimentos por canal (matriz + override auditado)

```
Implemente a tarefa FM6.12 do plano (../refs/sdd-web/plano/FM6.md), lendo a tarefa e as specs (doc 08 TELA-0899 + Lacuna L-08; doc 04 §12 fluxo F5; PIL-06/07; PES-03; Lei 9.870/1999; doc 01 §3) antes de codar.
Tela /financeiro/impedimentos (RotaPorPerfil fin+ gestão): matriz canal×tipo com checkboxes (canais: matrícula, rematrícula, agendamento, boleto web, caixa, RM online, web/portal, BOLETIM; tipos OBS/FNC/COB/PDM). GET/PUT /impedimentos/configuracoes?unidade=; POST /impedimentos/overrides (justificativa obrigatória, auditado PIL-07); Timeline de auditoria; GET /alunos/{id}/impedimentos consumido pela TELA-081. Badges status.impedimento.{ativo|com_override}. REGRA FIXA INVIOLÁVEL: responsável legal NUNCA perde acesso aos dados do filho (PES-03 — nota não-configurável, curto-circuito em código, doc 02 §4). Disclaimer legal OBRIGATÓRIO nas linhas que tocam boletim/documentos (FIN-23). LACUNA L-08/PW-038: texto dos disclaimers (Lei 9.870/1999/ECA) NÃO está no contrato — NUNCA hardcodar (doc 02 §5); mock provisório do texto marcado como conteúdo de contrato com // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check (cenários mock: matriz com boletim bloqueado exibindo disclaimer, override auditado com justificativa, aluno com impedimento ativo, resp-legal com dados do filho liberados); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM6.13 — Verificação de FM6

```
Rode a verificação de fim de FM6 (../refs/sdd-web/plano/FM6.md, tarefa FM6.13): pnpm check + pnpm e2e verdes; confirme toda a feature financeiro navegável em modo mock — NavSidebar categoria Financeiro filtrada por papel, e itens de gestão fin+ (impedimentos, bloqueio contábil, autorização de bolsa, reabertura de caixa) só aparecem com alçada (useAutorizacao). Confira a cobertura do doc 08 (FIN-01..24 com tela; TELA-080..0899), os 3 estados e a11y sem critical/serious por tela. Verifique os invariantes transversais: centavos no contrato (TEC-11), simulação obrigatória nos lotes (PLT-11: geração, remessa, negociação, e-mails, NFS-e), idempotência (TEC-13: geração, NFS-e), binário autenticado (RQ-SEG-04: boleto, CNAB, PDF/XML NFS-e), resp-legal nunca bloqueado (PES-03). Confirme que cada lacuna L-01..L-09 (PW-030..038) tem handler mock com // LACUNA: SIG-… registrado em PENDENCIAS.md. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM6 no Linear. Não commite direto em stg/main.
```
