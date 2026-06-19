# 08 — Telas: Financeiro

> Documento 08 do SDD do frontend. Catálogo exaustivo das telas do domínio **Financeiro** (BP doc 03 `FIN-01..24`; SDD-API doc 04; contrato no doc 06). Cobre receita (títulos, cotas, serviços/valores, planos, **Regra de Cobrança** DF-6, **régua**, geração em lote, CNAB+PIX), caixa físico, despesa/contábil, fiscal (NFS-e via hub Focus), negociação e o mecanismo transversal de **impedimentos** (PIL-06 + Lei 9.870/1999). Telas `TELA-080..0899`.
>
> Cada tela segue a ficha do **template §5 do doc 03**. Regras herdadas (não repetidas): envelope/erros desembrulhados pelo cliente (doc 02 §2); **dinheiro sempre em centavos no contrato, exibido `R$` só na borda** (TEC-11 / doc 02 §8); datas formatadas pt-BR / America/Sao_Paulo; **binários (PDF de boleto, arquivo CNAB) por fetch autenticado + `blob:`** (RQ-SEG-04 / doc 02 §1.4); os três estados de página obrigatórios (doc 01 §4); a11y como gate (doc 01 §5.1); navegabilidade mock como critério de pronto (doc 02 §9). **Todo lote tem passo de simulação obrigatório** (PLT-11 / Wizard §3.2 do doc 01); **operação irreversível** (baixa, cancelamento, fechamento de caixa, override) exige confirmação; escritas sensíveis enviam `Idempotency-Key` (TEC-13).
>
> **Autorização** (doc 04 §legenda): `fin` = colaborador módulo financeiro; `fin+` = `fin` com flag/alçada adicional; `parente-fin` = parente com atribuição financeiro; `resp-legal` = responsável legal (regra fixa PES-03 — nunca bloqueado para dados do próprio filho).

---

## Mapa de rotas do domínio

```
/financeiro
  /titulos                          TELA-080  Lista geral de títulos
  /titulos/:id                      TELA-081b Detalhe do título (estados paralelos)
  /alunos/:id/financeiro            TELA-081  Aba financeira do hub do aluno (sub-recurso)
  /financeiro/cadastros
    /tipos-cota                     TELA-082a Tipos de cota (seeds CMAE/CC/CRV)
    /servicos                       TELA-082b Serviços e valores (motor de preço)
    /planos-pagamento               TELA-082c Planos de pagamento
    /multas-juros                   TELA-082d Multa/juros (cadastro nomeado)
    /descontos                      TELA-082e Descontos
  /financeiro/regras-cobranca       TELA-083  Regras de Cobrança (lista + editor DF-6)
  /financeiro/regua                 TELA-084  Régua de cobrança
  /financeiro/geracao               TELA-085  Geração de cobrança em lote (wizard)
  /financeiro/remessas              TELA-086  Remessa CNAB
  /financeiro/retornos              TELA-087  Retorno CNAB + baixa manual
  /financeiro/pix                   TELA-088  PIX (conciliação / fila)
  /financeiro/agentes-cobranca      TELA-088b Agentes de cobrança (bancos)
  /financeiro/caixa                 TELA-089  Caixa físico (sessão, movimentos)
    /caixa/meios-recebimento        TELA-0890 Meios de recebimento
    /caixa/cheques                  TELA-0891 Custódia de cheques
  /financeiro/bolsas                TELA-0892 Bolsas (workflow de autorização)
  /financeiro/negociacoes           TELA-0893 Negociação/renegociação de débitos
  /financeiro/cobranca              TELA-0894 Painel de cobrança + telecobrança
  /financeiro/contas-pagar
    /fornecedores                   TELA-0895a Fornecedores/favorecidos
    /despesas                       TELA-0895b Contas a pagar (despesas)
  /financeiro/contabil
    /plano-contas                   TELA-0896a Plano de contas (TreeView)
    /centros-resultado              TELA-0896b Centros de resultado
    /contas-financeiras             TELA-0896c Contas financeiras (bancárias)
    /conciliacao                    TELA-0897a Conciliação bancária
    /dfc                            TELA-0897b DFC (fluxo de caixa)
    /exportacao                     TELA-0897c Exportação contábil
    /bloqueio                       TELA-0897d Data de bloqueio contábil
  /financeiro/nfse                  TELA-0898  NFS-e (lotes, emissão, controle)
  /financeiro/impedimentos          TELA-0899  Configuração de impedimentos por canal
/portal/responsavel/financeiro      TELA-080R Visão financeira do responsável (ref → doc 09)
```

---

### TELA-080 — Lista geral de títulos
- **Rota**: `/financeiro/titulos` (RotaPorPerfil `fin`)
- **Persona(s)**: Financeiro/Tesouraria, Direção (consulta)
- **Padrão de página** (UI-10): Lista
- **Objetivo**: visão consolidada de todos os títulos da escola, com filtros, **ações em lote** (gerar remessa, enviar régua, cancelar em aberto) e leitura rápida da situação.
- **Componentes**: `DataTable` (paginação server-side, ordenação por query, **seleção multi + barra de ação em lote**), `BadgeStatus` (tokens §1.3), filtros na URL.
- **Dados/endpoints** (doc 06/04): `GET /api/v1/titulos?situacao=&competencia=&vencimento=&agente=&cota=&pendencia=&pagina=&tamanho=`. Colunas: número (sequencial nomeado PLT-21), aluno, responsável pagador, cota, competência, vencimento, `valor_centavos`→`R$`, situação, agente, pendência. Ações em lote disparam: `POST /api/v1/remessas` (TELA-086), lote de régua (TELA-084), `POST /api/v1/titulos/{id}/cancelamentos`.
- **Estados** (RQ-UI): vazio = "Nenhum título no filtro" + ação "Gerar cobrança" (→ TELA-085); carregando = skeleton de tabela; erro = `codigo` + retry.
- **Ações & permissões**: listar (`fin`); cancelar título em aberto (`fin`, confirmação + motivo auditado — irreversível); **título liquidado é imutável** (sem edição, invariante 2 — ações de baixa/cancelamento desabilitadas com tooltip). Badge de impedimento no título quando agente "gera impedimento" + COB em aberto.
- **Regras de UX**: situação por **tokens** `status.boleto.{pago|aberto|vencido|cancelado}`; estados paralelos sinalizados (situação × cobrança registrada × situação no agente × pendência) com mini-badges; valores em `R$` na exibição; cancelamento com `<Dialog>` de confirmação. Lote **nunca sem simulação** quando aciona geração/remessa (PLT-11).
- **a11y**: tabela com cabeçalho associado; seleção de linha por teclado; barra de ação em lote anunciada (`aria-live`); badge de status com rótulo textual além da cor.
- **Mock-first**: cenários lista vazia; título vencido; título liquidado (ações bloqueadas); título com impedimento COB; erro 422 ao cancelar liquidado.
- **Rastreabilidade**: BP FIN-01/22; UI-10; PLT-11/12. Endpoints doc 04 §1.2.

---

### TELA-081 — Aba financeira do hub do aluno (títulos como sub-recurso)
- **Rota**: `/alunos/:id/financeiro` (aba do Hub 360° — UI-13; `fin` · `parente-fin` · `resp-legal`)
- **Persona(s)**: Secretaria/Financeiro; e por composição, o responsável no portal (detalhe em doc 09)
- **Padrão de página** (UI-10): Detalhe/Hub (aba)
- **Objetivo**: títulos, situação financeira, descontos/bolsas, impedimentos e valor atualizado do aluno num só lugar.
- **Componentes**: `HubAbas` (aba "Financeiro/Cobranças"), `DataTable` interna de títulos, `BadgeStatus` da situação financeira, painel de impedimentos.
- **Dados/endpoints**: `GET /api/v1/alunos/{id}/titulos?situacao=&pagina=`; situação financeira do aluno (`status.financeiro.{adimplente|inadimplente|negociado}`); `GET /api/v1/alunos/{id}/impedimentos`; `GET /api/v1/alunos/{id}/solicitacoes-bolsa` (vínculo TELA-0892). Por título: ações navegam ao detalhe (TELA-081b).
- **Estados**: vazio = "Aluno sem títulos"; carregando = skeleton de lista; erro = retry.
- **Ações & permissões**: ver títulos (`fin`/`parente-fin`/`resp-legal`); gerar PIX (`POST /api/v1/titulos/{id}/pix`); baixar boleto (PDF autenticado); **`resp-legal` nunca tem dados do filho ocultos por impedimento** (PES-03 — fixo em código, doc 02 §4).
- **Regras de UX**: CPF do responsável mascarado em consulta (RQ-SEG-05); impedimentos exibem badge + "corrigir impedimento"; disclaimer legal exibido quando o canal toca boletim/documento.
- **a11y**: abas com APG _tabs_; estado financeiro lido como texto.
- **Mock-first**: aluno adimplente; inadimplente com FNC; com bolsa vigente; responsável legal com impedimento ativo (dados liberados).
- **Rastreabilidade**: BP FIN-01/10/22; UI-13; PES-03. Endpoints doc 04 §1.2/§5/§12.

---

### TELA-081b — Detalhe do título (estados paralelos)
- **Rota**: `/financeiro/titulos/:id` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página** (UI-10): Detalhe
- **Objetivo**: ficha completa do título — composição de valor, memória de cálculo, histórico de envios da régua, estados paralelos e ações (baixa manual, PIX, cancelamento).
- **Componentes**: `PaginaDetalhe`, `Timeline` (histórico de envios + auditoria), tabela de memória de cálculo, `BadgeStatus`.
- **Dados/endpoints**: `GET/PATCH /api/v1/titulos/{id}` (PATCH **rejeitado se liquidado** — só anotações); `GET /api/v1/titulos/{id}/valor-atualizado?data=` (com memória item a item — multa/mora/desconto); `GET /api/v1/titulos/{id}/envios` (régua); `GET /api/v1/titulos/{id}/linha-digitavel`; `GET /api/v1/titulos/{id}/boleto/pdf` (**fetch autenticado → `blob:`**); `POST /api/v1/titulos/{id}/baixas-manuais` (código de barras 44/47 dígitos); `POST /api/v1/titulos/{id}/pix`; `POST /api/v1/titulos/{id}/cancelamentos`.
- **Estados**: vazio (n/a — detalhe sempre tem entidade); carregando = skeleton de ficha; erro = `codigo` (404 sem vínculo) + retry.
- **Ações & permissões**: baixa manual (`fin`, valida 44/47 dígitos, **confirmação**, delega à liquidação §7 — valida bloqueio contábil FIN-24); cancelar (`fin`, motivo auditado, irreversível); editar anotação (livre); **edição de valor bloqueada após liquidação** (invariante 2 — campos read-only com tooltip).
- **Regras de UX**: memória de cálculo exibível e auditável; desconto-pontualidade só até a data-limite (sinaliza quando expirado, invariante 4); valores em `R$`; baixa manual com máscara de código de barras; confirmação de irreversível.
- **a11y**: memória em `<table>` semântica; timeline navegável por teclado; foco preso no `<Dialog>` de baixa.
- **Mock-first**: título em aberto; liquidado (read-only); com memória multa+mora; baixa manual válida e inválida (código 46 dígitos → erro).
- **Rastreabilidade**: BP FIN-01/07/09; UI-10/12. Endpoints doc 04 §1.2/§3/§4.

---

### TELA-082a — Tipos de cota
- **Rota**: `/financeiro/cadastros/tipos-cota` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: classificar títulos por cota; **seeds CMAE/CC/CRV protegidos** (PIL-03) — não removíveis.
- **Componentes**: `DataTable`, `Form` (RHF+Zod).
- **Dados/endpoints**: `GET/POST /api/v1/tipos-cota` · `PATCH /{id}`.
- **Estados**: vazio (só com seeds nunca ocorre); carregando/erro padrão.
- **Ações & permissões**: criar/editar (`fin`); **seeds bloqueados para exclusão** (badge "seed do sistema", botão desabilitado).
- **Regras de UX**: CRV conecta-se à reserva de vaga paga (MAT-04) — nota informativa; seeds sinalizados.
- **a11y**: badge "seed" textual; formulário com rótulos.
- **Mock-first**: lista com 3 seeds; tentativa de excluir seed → 422.
- **Rastreabilidade**: BP FIN-03; PIL-03. Endpoints doc 04 §1.2.

---

### TELA-082b — Serviços e valores (motor de preço)
- **Rota**: `/financeiro/cadastros/servicos` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Detalhe (vigências)
- **Objetivo**: cadastrar serviços (combinação de dimensões) e seus **valores com vigência** (motor FIN-02), base de toda geração e simulação.
- **Componentes**: `DataTable` de serviços; sub-tabela de vigências de valor; `Form` com input de moeda em centavos.
- **Dados/endpoints**: `GET/POST /api/v1/servicos` · `PATCH /{id}`; `GET/POST /api/v1/servicos/{id}/valores` (**rejeita sobreposição de vigências** — erro com `campo`).
- **Estados**: vazio = "Nenhum serviço"; carregando/erro padrão.
- **Ações & permissões**: criar/editar serviço e vigências (`fin`); ordenável; obrigatório/opcional.
- **Regras de UX**: input de moeda opera **centavos** e exibe `R$ 1.234,56`; conflito de vigência mostrado no campo; vigência (início/fim) com DatePicker.
- **a11y**: tabela de vigências com cabeçalho; máscara de moeda acessível.
- **Mock-first**: serviço com 2 vigências; tentativa de vigência sobreposta → 422.
- **Rastreabilidade**: BP FIN-02. Endpoints doc 04 §1.2.

---

### TELA-082c — Planos de pagamento
- **Rota**: `/financeiro/cadastros/planos-pagamento` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: empacotar serviços × parcelas × valores × descontos como **oferta** na matrícula (FIN-04), vinculada a período e disponível na matrícula online.
- **Componentes**: `DataTable`; `Form` com linhas de serviço/parcela; Switch "disponível na matrícula online".
- **Dados/endpoints**: `GET/POST /api/v1/planos-pagamento` · `PATCH /{id}`.
- **Estados**: vazio = "Nenhum plano"; padrão.
- **Ações & permissões**: criar/editar (`fin`); vínculo a período.
- **Regras de UX**: valores em centavos; é camada de oferta — não substitui o motor de preço (nota); descontos referenciados (TELA-082e).
- **a11y**: linhas de serviço como lista semântica.
- **Mock-first**: plano com 3 serviços e 12 parcelas; plano disponível na matrícula online.
- **Rastreabilidade**: BP FIN-04. Endpoints doc 04 §1.2.

---

### TELA-082d — Multa/juros (cadastro nomeado)
- **Rota**: `/financeiro/cadastros/multas-juros` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: cadastro nomeado reutilizável de multa/juros, com **default por unidade**; **seed da base imutável** (multa 2%, juro mínimo R$ 0,01/dia — invariante 7).
- **Componentes**: `DataTable`; `Form` (percentual OU valor de multa; % ao mês OU valor diário de juros).
- **Dados/endpoints**: `GET/POST /api/v1/multas-juros` · `PATCH /{id}`.
- **Estados**: padrão; seed sempre presente.
- **Ações & permissões**: criar/editar (`fin`); marcar default por unidade; **seed de sistema read-only**.
- **Regras de UX**: valores em centavos; toggle %/valor; default por unidade explicitado; alimenta o cálculo central §3 (único caminho de valorização).
- **a11y**: campos mutuamente exclusivos com `radiogroup`.
- **Mock-first**: seed da base + cadastro custom; tentativa de editar seed → 422.
- **Rastreabilidade**: BP FIN-07; invariante 7. Endpoints doc 04 §3.

---

### TELA-082e — Descontos
- **Rota**: `/financeiro/cadastros/descontos` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: cadastro de descontos **condicional** (pontualidade, expira) × **permanente**, com **ordem de cálculo em cascata**, classificação contábil e regra de concessão; seed = desconto-pontualidade da base.
- **Componentes**: `DataTable`; `Form`; campo de ordem (reordenável).
- **Dados/endpoints**: `GET/POST /api/v1/descontos` · `PATCH /{id}`.
- **Estados**: padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: **desconto condicional só vale até a data-limite** (invariante 4 — nota); ordem de cálculo define cascata; relatórios contábeis tratam condicionais à parte (informativo).
- **a11y**: lista de ordem por teclado.
- **Mock-first**: desconto pontualidade (condicional) + permanente; cascata de 2 descontos.
- **Rastreabilidade**: BP FIN-10. Endpoints doc 04 §5.

---

### TELA-083 — Regras de Cobrança (editor DF-6) — conceito de 1ª classe
- **Rota**: `/financeiro/regras-cobranca` (lista) · `/financeiro/regras-cobranca/:id` (editor) (`fin`)
- **Persona(s)**: Financeiro/Tesouraria, Administrador
- **Padrão de página** (UI-10): Lista + Formulário (editor multidimensional)
- **Objetivo**: configurar **o que cobrar × de quem × quando × quanto × cota × recorrência × vencimento** (FIN-05 / DF-6) — entidade que unifica e torna explícita a geração de cobrança. Referencia régua (TELA-084), multa/juros (TELA-082d) e descontos (TELA-082e) como cadastros próprios.
- **Componentes**: `DataTable` (lista de regras); editor em seções (Origem · Alvo · Gatilho · Valor · Cota · Recorrência · Vencimento); `Form` com Comboboxes; **botão Auditoria** (escrita auditada).
- **Dados/endpoints**: `GET/POST /api/v1/regras-cobranca` · `PATCH /{id}`. Dimensões: Origem (serviço contratado · plano · matrícula/pré-matrícula · avulso); Alvo (responsável financeiro); Gatilho (mensal recorrente · matrícula · renovação · manual); Valor (resolvido do Serviço/Valor vigente FIN-02 ou plano FIN-04); Cota (TELA-082a); Recorrência (periodicidade, nº parcelas, competência); Vencimento (dia do responsável FIN-07, deslocado p/ dia útil). Da regra parte-se para simular/gerar (TELA-085): `POST /api/v1/regras-cobranca/{id}/simulacoes` e `/execucoes`.
- **Estados**: vazio = "Crie a primeira regra" + nota da seed (geração mensal da base existe como seed); carregando/erro padrão.
- **Ações & permissões**: criar/editar (`fin`); **regra seed reproduz a geração mensal da base** (sinalizada, não removível); "Simular" e "Gerar" levam ao lote (TELA-085).
- **Regras de UX**: **toda geração de título nasce de uma Regra de Cobrança** (invariante 5 — não há criação de título sem regra; a UI nunca oferece "criar título avulso sem regra"); valores em centavos; vencimento desloca para dia útil (nota informativa, calendário/feriados ACA); escrita auditada.
- **a11y**: seções como `fieldset`/`legend`; Comboboxes APG.
- **Mock-first**: regra seed mensal; regra avulsa manual; nova regra com plano; gatilho de renovação.
- **Rastreabilidade**: BP FIN-05 (DF-6/G7); UI-10; invariante 5. Endpoints doc 04 §1.2.

---

### TELA-084 — Régua de cobrança
- **Rota**: `/financeiro/regua` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + Formulário
- **Objetivo**: configurar comunicação automática sobre títulos — **offset de dias do vencimento × canal × texto** (FIN-06): e-mail/SMS/push, lista de serviços, forma de recebimento, template por regra, conta de envio e flag "só enviar se registrado". Seeds "vence hoje" e "vencido com reaviso a cada 3 dias".
- **Componentes**: `DataTable` de regras da régua; `Form` com campo de offset (ex.: -15, -5, 0, +N), seletor de canal, `RichText` (template com merge-fields), Switch "só se registrado".
- **Dados/endpoints**: `GET/POST /api/v1/regras-regua` · `PATCH /{id}`. Histórico de envios por título em `GET /api/v1/titulos/{id}/envios` (exibido na TELA-081b). Tudo logado na **caixa de saída** (doc 09).
- **Estados**: vazio = "Nenhuma regra de régua" + seeds; padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: offset em dias (negativo = antes do vencimento); template via `RichText` com merge-fields do contexto (saída sanitizada); execução é **diária em horário parametrizável** (PLT-18; *14h exemplo*) — **não é tempo real** (nota); valor da mensagem usa o cálculo central (valor atualizado).
- **a11y**: editor rich-text acessível; canal por `radiogroup`.
- **Mock-first**: seeds "vence hoje" e "vencido +3 em +3"; regra de e-mail só se registrado; histórico de envios no título.
- **Rastreabilidade**: BP FIN-06; UI-11 (RichText). Endpoints doc 04 §2.

---

### TELA-085 — Geração de cobrança em lote (wizard: filtrar → editar → simular → processar)
- **Rota**: `/financeiro/geracao` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página** (UI-10): Wizard (framework de lote PLT-11)
- **Objetivo**: executar uma Regra de Cobrança gerando títulos em massa, com **simulação obrigatória** e processamento **idempotente**.
- **Componentes**: `Wizard`/Stepper (passos: **Filtrar → Editar → Simular → Processar**), `DataTable` de prévia por item, `Progress`/`Loader` da fila (PLT-12), `BadgeStatus` `status.job.*`.
- **Dados/endpoints**: seleciona regra (TELA-083); `POST /api/v1/regras-cobranca/{id}/simulacoes` (transação revertida → retorna `job_id`, resultado previsto por item); `POST /api/v1/regras-cobranca/{id}/execucoes` (**`Idempotency-Key` obrigatório**; exige simulação prévia registrada → `job_id`). Estado/log por item consultável pelo `job_id`. Chave **regra×competência×enturmação** torna reexecução no-op (TEC-13).
- **Estados**: vazio = "Selecione uma regra"; carregando = progresso da fila; erro = item com erro no log + retry por item.
- **Ações & permissões**: simular (`fin`); processar (`fin`, **só após simulação** — botão "Processar" desabilitado sem simulação válida); confirmação antes de processar.
- **Regras de UX**: **sem simulação → não processa** (PLT-11, regra do Wizard §3.2); passo Simular mostra prévia por item (valor vigente, cota, vencimento deslocado p/ dia útil); idempotência garante retry seguro; valores em `R$` na prévia, centavos no contrato.
- **a11y**: stepper com `aria-current`; progresso com `aria` (RQ-A11Y-03); log por item em tabela.
- **Mock-first**: simulação com 50 itens; reexecução no-op (idempotência); item com erro (cota faltante); processamento concluído.
- **Rastreabilidade**: BP FIN-05; PLT-11/12; TEC-13. Endpoints doc 04 §1.2; fluxo F1.

---

### TELA-086 — Remessa CNAB
- **Rota**: `/financeiro/remessas` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + Wizard de geração
- **Objetivo**: gerar arquivo CNAB de remessa por agente (entrada de título / pedido de baixa), com **estado de fila** (PLT-12), sequenciamento de lotes e download autenticado.
- **Componentes**: `DataTable` de remessas; Wizard (filtrar títulos do agente → simular seleção → gerar); `Progress` da fila; `BadgeStatus` `status.job.*`.
- **Dados/endpoints**: `GET/POST /api/v1/remessas` (filtros de títulos por agente → `job_id`); `GET /api/v1/remessas/{id}/arquivo` (**download CNAB autenticado** → `blob:`). Marca títulos "em remessa"; notificação aos responsáveis pós-emissão via caixa de saída.
- **Estados**: vazio = "Nenhuma remessa"; carregando = fila; erro = `codigo` + retry.
- **Ações & permissões**: gerar (`fin`); baixar arquivo (`fin`, autenticado); só agentes com "permite cobrança registrada".
- **Regras de UX**: seleção de títulos é a etapa de filtro; **simulação da seleção antes de gerar** (PLT-11); sequenciamento de lote por agente (sequencial PLT-21); arquivo nunca por ID público.
- **a11y**: estado da fila anunciado; botão de download com rótulo.
- **Mock-first**: remessa Santander gerada; Sicoob em processamento; remessa vazia (sem títulos elegíveis).
- **Rastreabilidade**: BP FIN-08/09; PLT-12/21. Endpoints doc 04 §4; fluxo F2.

---

### TELA-087 — Retorno CNAB + baixa manual
- **Rota**: `/financeiro/retornos` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + upload + log por item
- **Objetivo**: importar arquivo de retorno do banco com **baixa automática** (data + valor), ver log por item (baixados/rejeitados/ocorrências) e fazer **baixa manual** por código de barras.
- **Componentes**: `DataTable` de retornos; upload (`Form` de arquivo); `DataTable` de itens com `BadgeStatus`; `Dialog` de baixa manual.
- **Dados/endpoints**: `POST /api/v1/retornos` (upload → `job_id`); `GET /api/v1/retornos/{id}/itens` (log por linha); `POST /api/v1/titulos/{id}/baixas-manuais` (**44/47 dígitos** validados). Baixa delega à liquidação (§7) → `titulo.liquidado`.
- **Estados**: vazio = "Nenhum retorno importado"; carregando = processando arquivo; erro = item rejeitado com retry manual.
- **Ações & permissões**: importar (`fin`); baixa manual (`fin`, **confirmação**, valida bloqueio contábil FIN-24); aplica FIN-12 (a menor/a maior) quando divergente.
- **Regras de UX**: parse por adaptador (Santander/Sicoob); cada baixa em transação própria; rejeição com motivo e retry por item; máscara de código de barras; **liquidação é irreversível** (confirmação).
- **a11y**: log por item em tabela; foco no `Dialog`.
- **Mock-first**: retorno com 30 baixas automáticas; 2 rejeições; baixa manual válida e código inválido; baixa divergente (a menor → FIN-12).
- **Rastreabilidade**: BP FIN-09/12; PLT-12. Endpoints doc 04 §4/§7; fluxo F2.

---

### TELA-088 — PIX (conciliação / fila)
- **Rota**: `/financeiro/pix` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista/Dashboard de conciliação
- **Objetivo**: acompanhar QR dinâmico/copia-e-cola por título e a **conciliação automática** de recebimentos PIX (webhook idempotente por `txid`).
- **Componentes**: `DataTable` de cobranças PIX; `BadgeStatus` (pago/aberto); painel de conciliação; visualizador de QR.
- **Dados/endpoints**: `POST /api/v1/titulos/{id}/pix` (gera/retorna QR dinâmico + copia-e-cola — `fin`/`parente-fin`/`resp-legal`); `GET /api/v1/titulos/{id}/linha-digitavel` (copia-e-cola quando híbrido). Conciliação por webhook do conector PIX → liquidação idempotente. **[LACUNA]** não há endpoint de **listagem/painel de conciliação PIX** no contrato (doc 04/06 só expõe gerar PIX por título e o webhook) — ver Lacunas.
- **Estados**: vazio = "Nenhuma cobrança PIX"; carregando = fila de conciliação; erro = retry.
- **Ações & permissões**: gerar PIX (`fin`/`parente-fin`/`resp-legal`); conciliação é automática (sem ação manual de baixa salvo exceção).
- **Regras de UX**: QR exibido; copia-e-cola com botão "copiar"; conciliação idempotente por `txid` (nota); valores em `R$`.
- **a11y**: QR com texto alternativo (copia-e-cola); botão copiar com feedback.
- **Mock-first**: título com QR ativo; recebimento conciliado; boleto híbrido (copia-e-cola).
- **Rastreabilidade**: BP FIN-09; PLT-12. Endpoints doc 04 §4 (parcial — ver Lacunas).

---

### TELA-088b — Agentes de cobrança (bancos)
- **Rota**: `/financeiro/agentes-cobranca` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: cadastrar agente de cobrança (banco/carteira/formato CNAB + flags); **seeds Santander/Sicoob** protegidos; adaptadores plugáveis.
- **Componentes**: `DataTable`; `Form` com flags (Switch): gera impedimento, apenas em aberto, liquidar na escola, permite cobrança registrada.
- **Dados/endpoints**: `GET/POST /api/v1/agentes-cobranca` · `PATCH /{id}`.
- **Estados**: padrão; seeds presentes.
- **Ações & permissões**: criar/editar (`fin`); seeds read-only quanto ao adaptador.
- **Regras de UX**: registro online via API bancária **fora da v1** (nota); flags determinam comportamento de remessa/impedimento.
- **a11y**: flags com rótulos; badge "seed".
- **Mock-first**: Santander e Sicoob seeds; novo agente com "gera impedimento".
- **Rastreabilidade**: BP FIN-08. Endpoints doc 04 §4.

---

### TELA-089 — Caixa físico (sessão de tesouraria)
- **Rota**: `/financeiro/caixa` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria (operador nominal)
- **Padrão de página** (UI-10): Detalhe operacional (sessão aberta) + Lista (sessões)
- **Objetivo**: **abertura/fechamento nominal** de caixa, lançamento de movimentos (liquidação no balcão, sangria, suprimento), conferência e retirada automática ao fechar.
- **Componentes**: `DataTable` de sessões; painel da sessão aberta (saldo, numeração sequencial global); `DataTable` de movimentos; `Dialog` de abertura/fechamento; busca de título para liquidar no balcão.
- **Dados/endpoints**: `GET/POST /api/v1/caixas` (lista / abre nominal); `POST /api/v1/caixas/{id}/fechamentos` (retirada automática) · `/reaberturas` (`fin+` permissão); `GET/POST /api/v1/caixas/{id}/movimentos` (extrato / registra). Liquidação no balcão usa valor atualizado (`/valor-atualizado`) e delega à liquidação §7; **avalia impedimento canal `recebimento_caixa`** e bloqueio contábil FIN-24.
- **Estados**: vazio = "Nenhum caixa aberto" + ação "Abrir caixa"; carregando = skeleton; erro = `codigo` + retry.
- **Ações & permissões**: abrir (`fin`, nominal — operador da sessão); registrar movimento (`fin`, só operador da sessão); **fechar** (`fin`, **confirmação** — gera retirada atômica, irreversível); **reabrir** (`fin+`, override de permissão); liquidação no balcão respeita **limites de desconto** por % e valor (parâmetro por unidade).
- **Regras de UX**: numeração sequencial **global** (PLT-21, invariante 13); impedimento `recebimento_caixa` exige **override auditado** com justificativa; meios de recebimento (TELA-0890) com operadora/D+n/bom-para; valores em `R$`; fechamento/abertura com `Dialog` de confirmação. Travas de lote (FIN-12) na liquidação. Conferência: confronto saldo informado × calculado no fechamento.
- **a11y**: saldo e numeração como texto; foco no `Dialog`; tabela de movimentos com cabeçalho.
- **Mock-first**: caixa aberto com movimentos; fechamento com divergência de conferência; liquidação no balcão com impedimento (override); reabertura sem permissão (403).
- **Rastreabilidade**: BP FIN-14/15; PLT-21; invariante 13. Endpoints doc 04 §9; fluxo F3.

---

### TELA-0890 — Meios de recebimento
- **Rota**: `/financeiro/caixa/meios-recebimento` (`fin`)
- **Persona(s)**: Financeiro, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: cadastro dos meios de recebimento do caixa (código de 3 letras): dinheiro, cartão (crédito/débito com **operadora e repasse D+n**), cheque e **pré-datado** (bom-para), custódia, depósito, PIX presencial, liquidação manual.
- **Componentes**: `DataTable`; `Form` (tipo, código 3 letras, operadora, D+n, limites de desconto).
- **Dados/endpoints**: `GET/POST /api/v1/meios-recebimento` · `PATCH /{id}`.
- **Estados**: padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: cartão exige operadora + D+n (repasse para conta da operadora — invariante 13); pré-datado valorizado pelo "bom-para"; limites de desconto no balcão por % e valor.
- **a11y**: campos condicionais por tipo anunciados.
- **Mock-first**: dinheiro, cartão crédito (operadora D+30), cheque pré-datado.
- **Rastreabilidade**: BP FIN-15; invariante 13. Endpoints doc 04 §9.

---

### TELA-0891 — Custódia de cheques
- **Rota**: `/financeiro/caixa/cheques` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + ação de destino
- **Objetivo**: gerenciar cheques em custódia e definir destino (depósito, devolução, tesouraria).
- **Componentes**: `DataTable`; `Dialog` de destino; `BadgeStatus` por situação do cheque.
- **Dados/endpoints**: `GET/POST /api/v1/cheques` · `POST /api/v1/cheques/{id}/destinos`.
- **Estados**: vazio = "Nenhum cheque em custódia"; padrão.
- **Ações & permissões**: registrar cheque (`fin`); definir destino (`fin`, **confirmação** — movimentação).
- **Regras de UX**: pré-datado mostra "bom-para"; destino é ação de domínio (recurso-evento plural).
- **a11y**: situação textual; foco no `Dialog`.
- **Mock-first**: cheques em custódia; envio para depósito; devolução.
- **Rastreabilidade**: BP FIN-15. Endpoints doc 04 §9.

---

### TELA-0892 — Bolsas (workflow de autorização)
- **Rota**: `/financeiro/bolsas` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria, Direção (alçada)
- **Padrão de página**: Lista + Formulário/Workflow
- **Objetivo**: conceder bolsa aluno×turma×vigência com **autor da autorização e origem da solicitação**; aprovar solicitações vindas do portal (com termo de consentimento).
- **Componentes**: `DataTable` (pendentes/vigentes/expiradas); `Form` de concessão; `Dialog` de autorização; `BadgeStatus`.
- **Dados/endpoints**: `GET/POST /api/v1/bolsas` (lista / concede, **autor obrigatório**); `POST /api/v1/bolsas/{id}/autorizacoes` (`fin+` alçada); solicitação pelo portal em `POST /api/v1/alunos/{id}/solicitacoes-bolsa` (parente-fin/resp-legal, com aceite de termo — origem aqui).
- **Estados**: vazio = "Nenhuma bolsa"; carregando/erro padrão.
- **Ações & permissões**: conceder (`fin`); **autorizar** (`fin+`, alçada — pendência); aprovação humana (PIL-05).
- **Regras de UX**: vigência monitorada por rotina (alerta de expiração — badge âmbar); autoria e origem obrigatórias (invariante 14); termo de consentimento na solicitação (LGPD).
- **a11y**: workflow com estados textuais; alçada sinalizada.
- **Mock-first**: bolsa vigente; solicitação pendente do portal; bolsa a expirar (alerta); autorização sem alçada (403).
- **Rastreabilidade**: BP FIN-10; PIL-05/07; invariante 14. Endpoints doc 04 §5.

---

### TELA-0893 — Negociação / renegociação de débitos
- **Rota**: `/financeiro/negociacoes` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página** (UI-10): Lista + Wizard de negociação
- **Objetivo**: criar **título derivado** com regras próprias de multa/juros/desconto a partir de títulos de origem, mantendo a imutabilidade do título liquidado.
- **Componentes**: `DataTable` de negociações; Wizard (selecionar títulos de origem → condições → simular → confirmar); `DataTable` da prévia.
- **Dados/endpoints**: `GET/POST /api/v1/negociacoes` (lista / cria — títulos de origem + condições); `GET /api/v1/negociacoes/{id}` (detalhe: origem + derivado). **[LACUNA]** o contrato não expõe endpoint de **simulação** dedicado da negociação (a tela precisa do passo simular do PLT-11) — ver Lacunas.
- **Estados**: vazio = "Nenhuma negociação"; carregando/erro padrão.
- **Ações & permissões**: criar (`fin`, confirmação); "multa/juros de negociação" vira serviço do título; negociação de título em cobrança registrada conforme parâmetro (gera pedido de baixa na próxima remessa).
- **Regras de UX**: **não toca título liquidado** (invariante 2); títulos de origem recebem situação "negociado" (`status.financeiro.negociado`); serviços tipo negociação **excluídos dos relatórios contábeis de faturamento** (nota, invariante 10); valores em centavos; mantém descontos condicionais conforme parâmetro.
- **a11y**: stepper acessível; prévia em tabela.
- **Mock-first**: negociação de 3 títulos vencidos; com título em cobrança registrada; detalhe origem×derivado.
- **Rastreabilidade**: BP FIN-11; invariantes 2/10. Endpoints doc 04 §6 (sem simulação — ver Lacunas).

---

### TELA-0894 — Painel de cobrança + telecobrança
- **Rota**: `/financeiro/cobranca` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página** (UI-10): Dashboard + Lista
- **Objetivo**: inadimplência consolidada por responsável (valores atualizados), agenda de **telecobrança** (próximo contato) e disparo de e-mails consolidados de débitos.
- **Componentes**: `KpiCard` (inadimplência total, em cobrança); `DataTable` por responsável; agenda de contatos; Wizard de lote de e-mails.
- **Dados/endpoints**: `GET /api/v1/painel-cobranca` (consolidado por responsável, valores via cálculo central §3); `GET/POST /api/v1/telecobrancas` · `PATCH /{id}` (contatos + próximo contato); `POST /api/v1/painel-cobranca/emails` (**lote com simulação PLT-11** → `job_id`).
- **Estados**: vazio = "Sem inadimplência"; carregando/erro padrão.
- **Ações & permissões**: registrar contato (`fin`); disparar e-mails consolidados (`fin`, **simulação obrigatória**).
- **Regras de UX**: valores **sempre atualizados** pelo cálculo central; lote de e-mails sem simulação → não envia; KPI com link para a lista-alvo (PLT-16). **[LACUNA]** o BP não detalha campos do registro de telecobrança (resultado, canal do contato) — modelado mínimo (doc 04 §8), ver Lacunas.
- **a11y**: KPIs com rótulo + link; agenda navegável.
- **Mock-first**: responsável inadimplente; agenda com próximo contato; lote de e-mails simulado.
- **Rastreabilidade**: BP FIN-13; PLT-11/16. Endpoints doc 04 §8.

---

### TELA-0895a — Fornecedores / favorecidos
- **Rota**: `/financeiro/contas-pagar/fornecedores` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + Formulário
- **Objetivo**: cadastrar favorecidos PF/PJ para contas a pagar.
- **Componentes**: `DataTable`; `Form` com máscara CPF/CNPJ.
- **Dados/endpoints**: `GET/POST /api/v1/fornecedores` · `PATCH /{id}`.
- **Estados**: vazio = "Nenhum fornecedor"; padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: máscara CPF/CNPJ; CPF mascarado em consulta (RQ-SEG-05).
- **a11y**: máscaras acessíveis.
- **Mock-first**: fornecedor PJ; favorecido PF.
- **Rastreabilidade**: BP FIN-16. Endpoints doc 04 §10.

---

### TELA-0895b — Contas a pagar (despesas)
- **Rota**: `/financeiro/contas-pagar/despesas` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + Formulário + baixa
- **Objetivo**: lançar despesas com empresa, plano de contas (multi-select), centro de resultado, datas e situação; **baixar** (valida bloqueio contábil).
- **Componentes**: `DataTable`; `Form` (multi-select de plano de contas, "pago pelo caixa?"); `Dialog` de baixa.
- **Dados/endpoints**: `GET/POST /api/v1/despesas` · `PATCH /{id}`; `POST /api/v1/despesas/{id}/baixas` (valida FIN-24).
- **Estados**: vazio = "Nenhuma despesa"; padrão.
- **Ações & permissões**: criar/editar (`fin`); **baixar** (`fin`, **confirmação** — valida data de bloqueio contábil; override se anterior à data).
- **Regras de UX**: valores em centavos; multi-select de contas (TreeView TELA-0896a como origem); "pago pelo caixa?" vincula ao caixa; baixa irreversível com confirmação.
- **a11y**: multi-select acessível; foco no `Dialog`.
- **Mock-first**: despesa em aberto; baixa normal; baixa anterior à data de bloqueio (exige override).
- **Rastreabilidade**: BP FIN-16/24. Endpoints doc 04 §10/§12.

---

### TELA-0896a — Plano de contas (TreeView)
- **Rota**: `/financeiro/contabil/plano-contas` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria, Administrador
- **Padrão de página** (UI-10): Detalhe com **TreeView**
- **Objetivo**: gerir o plano de contas **hierárquico** (sintética/analítica, conta-pai, natureza entrada/saída, nº contábil) — lançamento só em analítica.
- **Componentes**: **`TreeView`** (tri-state pai/indeterminado/filho, APG _tree_); `Form` lateral de conta selecionada.
- **Dados/endpoints**: `GET/POST /api/v1/contas-contabeis`.
- **Estados**: vazio = "Plano de contas vazio" + ação; carregando = skeleton de árvore; erro = retry.
- **Ações & permissões**: criar/editar conta (`fin`); só conta **analítica** recebe lançamento (guarda — sintética bloqueia lançamento, sinalizado).
- **Regras de UX**: TreeView com checkboxes tri-state; natureza entrada/saída; nº contábil para exportação; conta sintética não recebe lançamento (nota); soft delete (PIL-10).
- **a11y**: TreeView com `aria-checked` e navegação por teclado (RQ-A11Y-02).
- **Mock-first**: árvore com sintéticas e analíticas; tentativa de lançar em sintética → 422.
- **Rastreabilidade**: BP FIN-17; UI-10 (TreeView). Endpoints doc 04 §10.

---

### TELA-0896b — Centros de resultado
- **Rota**: `/financeiro/contabil/centros-resultado` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + Formulário
- **Objetivo**: classificação gerencial por centro de resultado.
- **Componentes**: `DataTable`; `Form`.
- **Dados/endpoints**: `GET/POST /api/v1/centros-resultado`.
- **Estados**: padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: usado em despesas (TELA-0895b).
- **a11y**: padrão.
- **Mock-first**: lista de centros; centro vinculado a despesa.
- **Rastreabilidade**: BP FIN-17. Endpoints doc 04 §10.

---

### TELA-0896c — Contas financeiras (bancárias)
- **Rota**: `/financeiro/contabil/contas-financeiras` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria, Administrador
- **Padrão de página**: Lista + Formulário
- **Objetivo**: conta bancária por empresa/unidade (banco/agência/conta com dígitos, saldo inicial, saldo negativo, conciliação, layouts de remessa/retorno, conta contábil de integração, disponível para retirada de caixa).
- **Componentes**: `DataTable`; `Form`.
- **Dados/endpoints**: `GET/POST /api/v1/contas-financeiras` · `PATCH /{id}`.
- **Estados**: padrão.
- **Ações & permissões**: criar/editar (`fin`).
- **Regras de UX**: saldo inicial em centavos; flag "disponível para retirada de caixa" (destino do fechamento TELA-089); data de início de conciliação.
- **a11y**: campos bancários com rótulo.
- **Mock-first**: conta com conciliação ativa; conta disponível para retirada.
- **Rastreabilidade**: BP FIN-19. Endpoints doc 04 §10.

---

### TELA-0897a — Conciliação bancária
- **Rota**: `/financeiro/contabil/conciliacao` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Lista + import + log
- **Objetivo**: conciliação bancária por conta (importação de extrato), conciliação título×movimento e **prova real** (rotinas PLT-12).
- **Componentes**: `DataTable` de conciliações; upload de extrato; `Progress` da rotina; log por item.
- **Dados/endpoints**: `POST /api/v1/contas-financeiras/{id}/extratos` (importa → `job_id`); `GET/POST /api/v1/conciliacoes` (estado/execução).
- **Estados**: vazio = "Nenhuma conciliação"; carregando = rotina; erro = retry.
- **Ações & permissões**: importar extrato (`fin`); executar conciliação (`fin`).
- **Regras de UX**: data de início de conciliação por conta; log por item; **[LACUNA]** formato do extrato (OFX/CSV/CNAB 240) não definido no BP — delegado ao conector bancário (doc 07), ver Lacunas.
- **a11y**: rotina com progresso anunciado.
- **Mock-first**: extrato importado; itens conciliados/não conciliados; prova real.
- **Rastreabilidade**: BP FIN-18; PLT-12. Endpoints doc 04 §10.

---

### TELA-0897b — DFC (fluxo de caixa)
- **Rota**: `/financeiro/contabil/dfc` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria, Direção
- **Padrão de página** (UI-10): Dashboard
- **Objetivo**: DFC previsto × realizado por período/empresa.
- **Componentes**: `KpiCard`; tabela/gráfico previsto×realizado; filtros de contexto na ContextBar.
- **Dados/endpoints**: `GET /api/v1/dfc?de=&ate=&empresa=`.
- **Estados**: vazio = "Sem dados no período"; carregando = skeleton; erro = retry.
- **Ações & permissões**: consultar (`fin`).
- **Regras de UX**: valores em `R$`; seletor de período/empresa; previsto×realizado distintos.
- **a11y**: dados em tabela acessível além de gráfico.
- **Mock-first**: DFC com previsto e realizado; período vazio.
- **Rastreabilidade**: BP FIN-18. Endpoints doc 04 §10.

---

### TELA-0897c — Exportação contábil
- **Rota**: `/financeiro/contabil/exportacao` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página**: Formulário + Lista de exportações
- **Objetivo**: gerar exportação contábil (nº de conta contábil, data de corte) para o contador, como job.
- **Componentes**: `Form` (data de corte); `DataTable` de exportações; download autenticado.
- **Dados/endpoints**: `POST /api/v1/exportacoes-contabeis` (data de corte → `job_id`). **[LACUNA]** não há endpoint listado de **download do arquivo de exportação** nem de listagem dos jobs de exportação no doc 04/06 — ver Lacunas.
- **Estados**: vazio = "Nenhuma exportação"; carregando = job; erro = retry.
- **Ações & permissões**: gerar (`fin`).
- **Regras de UX**: aplica invariante 10 (exclui negociação do faturamento; cancelamentos só repercutem após o mês); data de corte obrigatória; arquivo por endpoint autenticado.
- **a11y**: job com progresso; download com rótulo.
- **Mock-first**: exportação gerada; job em processamento.
- **Rastreabilidade**: BP FIN-18; invariante 10; PLT-15. Endpoints doc 04 §10 (download ausente — ver Lacunas).

---

### TELA-0897d — Data de bloqueio contábil
- **Rota**: `/financeiro/contabil/bloqueio` (RotaPorPerfil `fin+` gestão)
- **Persona(s)**: Financeiro/Tesouraria (gestão), Administrador
- **Padrão de página**: Formulário
- **Objetivo**: definir data de corte por empresa (FIN-24) — operação retroativa anterior exige operador autorizado (override auditado).
- **Componentes**: `Form` (data por empresa); aviso de impacto.
- **Dados/endpoints**: `GET/PUT /api/v1/bloqueios-contabeis` (`fin+`).
- **Estados**: padrão.
- **Ações & permissões**: definir (`fin+` gestão).
- **Regras de UX**: aviso claro de que operações anteriores exigirão override auditado (invariante 9); consumida por liquidação/baixa/movimento de caixa/cancelamento.
- **a11y**: aviso como alerta; campo de data com rótulo.
- **Mock-first**: data definida por empresa; tentativa de operação retroativa em outra tela exige override.
- **Rastreabilidade**: BP FIN-24; invariante 9. Endpoints doc 04 §12.

---

### TELA-0898 — NFS-e (lotes, emissão, controle mensal)
- **Rota**: `/financeiro/nfse` (`fin`)
- **Persona(s)**: Financeiro/Tesouraria
- **Padrão de página** (UI-10): Lista + Wizard de lote + Detalhe de controle
- **Objetivo**: gerar RPS/DPS por período, **simular**, emitir em lote via **hub Focus** (conector fiscal abstrato), acompanhar status por item, **recriar lote só com rejeitados** e ver controle mensal por unidade.
- **Componentes**: `DataTable` de lotes e de notas; Wizard (período → **simular** → emitir); `DataTable` de itens com `BadgeStatus` (emitida/rejeitada+motivo); painel de controle mensal.
- **Dados/endpoints**: `POST /api/v1/nfse-lotes/simulacoes` (**simulação prévia obrigatória**, transação revertida → `job_id`); `POST /api/v1/nfse-lotes` (**`Idempotency-Key` obrigatório**; exige simulação → `job_id`); `GET /api/v1/nfse-lotes` · `/{id}` (status por item); `POST /api/v1/nfse-lotes/{id}/reemissoes` (`Idempotency-Key`; novo lote só com rejeitados corrigidos); `GET /api/v1/nfse?competencia=&aluno=` (notas emitidas, vínculo a alunos); `GET /api/v1/nfse/controle-mensal?competencia=&unidade=` (contagem de alunos e valor por unidade). **[LACUNA]** não há endpoint de **download de PDF/XML** da nota emitida no doc 04/06 (status traz número, mas o binário autorizado não tem rota) — ver Lacunas.
- **Estados**: vazio = "Nenhum lote"; carregando = fila do conector; erro = item rejeitado com motivo municipal + ação de reemissão.
- **Ações & permissões**: simular (`fin`); emitir (`fin`, **só após simulação**, `Idempotency-Key`); reemitir rejeitados (`fin`); multi-CNPJ — **uma nota por empresa**.
- **Regras de UX**: nenhuma integração direta com prefeitura (hub abstrato, invariante 11); dedup por referência idempotente impede nota duplicada; controle mensal exclui cancelados e não emissores; variáveis na discriminação (nome/CPF/matrícula); retenções configuráveis; valores em `R$`.
- **a11y**: stepper acessível; status por item em tabela; motivo de rejeição textual.
- **Mock-first**: simulação de competência; emissão com 2 rejeitadas; reemissão só de rejeitadas; controle mensal por unidade.
- **Rastreabilidade**: BP FIN-20/21; PLT-11/12; TEC-13; invariante 11. Endpoints doc 04 §11 (download PDF/XML ausente — ver Lacunas); fluxo F4.

---

### TELA-0899 — Configuração de impedimentos por canal
- **Rota**: `/financeiro/impedimentos` (RotaPorPerfil `fin+` gestão)
- **Persona(s)**: Financeiro/Tesouraria (gestão), Administrador
- **Padrão de página**: Formulário (matriz) + auditoria
- **Objetivo**: configurar a **matriz canal × tipo de impedimento** por unidade (FIN-22/23), com **disclaimers legais** (Lei 9.870/1999, ECA) e gestão de overrides auditados.
- **Componentes**: matriz (TreeView/grade de canais × tipos com checkboxes); **disclaimer legal** (texto vindo do contrato, nunca hardcoded); `Dialog` de override com justificativa; `Timeline` de auditoria de overrides.
- **Dados/endpoints**: `GET/PUT /api/v1/impedimentos/configuracoes?unidade=` (`fin+`, matriz canal×tipo com disclaimers); `POST /api/v1/impedimentos/overrides` (`fin+`, **justificativa obrigatória**, auditado); `GET /api/v1/alunos/{id}/impedimentos` (badges/tipos ativos, consumido por TELA-081). Canais: matrícula, rematrícula, agendamento, boleto web, caixa, RM online, web/portal, **boletim**. Tipos: OBS, FNC, COB, PDM.
- **Estados**: vazio (matriz sempre tem canais); carregando = skeleton; erro = retry.
- **Ações & permissões**: configurar matriz (`fin+` gestão); **override** (`fin+` alçada, justificativa obrigatória — auditado PIL-07).
- **Regras de UX**: **disclaimer legal obrigatório** nas linhas que tocam boletim/documentos (a escola decide, mas o produto avisa — FIN-23); **regra fixa inviolável**: responsável legal nunca perde acesso aos dados do filho (PES-03 — exibido como nota não-configurável, curto-circuito em código, doc 02 §4); badges `status.impedimento.{ativo|com_override}`; override com `Dialog` de justificativa; "corrigir impedimento" navega à pendência de origem.
- **a11y**: matriz com cabeçalhos de linha/coluna; disclaimer como `note`; foco no `Dialog`.
- **Mock-first**: matriz com boletim bloqueado (disclaimer exibido); override auditado com justificativa; aluno com impedimento ativo; responsável legal (dados do filho liberados).
- **Rastreabilidade**: BP FIN-22/23; PIL-06/07; PES-03; Lei 9.870/1999. Endpoints doc 04 §12; fluxo F5.

---

### TELA-080R — Visão financeira do responsável (referência)
- **Rota**: `/portal/responsavel/financeiro` (`parente-fin` · `resp-legal`)
- **Persona(s)**: Responsável / parente com atribuição financeiro
- **Padrão de página**: Lista/Detalhe (no portal)
- **Objetivo**: **referência apenas** — o responsável vê títulos do(s) filho(s), baixa boleto, gera PIX e solicita bolsa. Detalhe completo no **doc 09 (portais)**.
- **Componentes**: `DataTable` de títulos; botões boleto/PIX; solicitação de bolsa.
- **Dados/endpoints**: `GET /api/v1/alunos/{id}/titulos?situacao=&pagina=`; `GET /api/v1/titulos/{id}/boleto/pdf` (autenticado); `GET /api/v1/titulos/{id}/linha-digitavel`; `POST /api/v1/titulos/{id}/pix`; `GET /api/v1/titulos/{id}/valor-atualizado?data=`; `POST /api/v1/alunos/{id}/solicitacoes-bolsa`.
- **Estados/Ações/UX/a11y/Mock-first**: especificados no **doc 09** (esta entrada existe só para rastrear o vínculo financeiro→portal e evitar duplicidade).
- **Regras de UX (vínculo)**: **impedimento nunca bloqueia dados do filho ao responsável legal** (PES-03); CPF mascarado; valores em `R$`; PDF/PIX por fetch autenticado.
- **Rastreabilidade**: BP FIN-01/09/10; PES-03; POR-01. Endpoints doc 06 §3 (App/portais) / doc 04 §1.2/§4/§5. Detalhe: doc 09.

---

## Lacunas de contrato

> Registradas também em `PENDENCIAS.md` (tipo `contrato`, ID `PW-0xx`). Cada handler mock provisório recebe `// LACUNA: SIG-…`. O frontend segue navegável no modo `mock`.

| # | Lacuna | Tela(s) | Impacto / mock provisório |
|---|---|---|---|
| L-01 | **PIX — painel/listagem de conciliação**: o contrato (doc 04 §4 / doc 06) só expõe gerar PIX por título (`POST /titulos/{id}/pix`), linha-digitável e o webhook de conciliação; **não há `GET` de cobranças PIX nem de fila/estado de conciliação** para montar TELA-088. | TELA-088 | Mock provisório de listagem/fila por `txid`; levar ao dono da API um `GET /api/v1/pix?...` e/ou estado de conciliação. |
| L-02 | **NFS-e — download de PDF/XML da nota emitida**: `GET /nfse` e `/nfse-lotes/{id}` trazem número/status, mas **não há rota autenticada de binário** (PDF/XML) da nota — exigido por RQ-SEG-04 (binário nunca por ID público). | TELA-0898 | Mock provisório de `GET /api/v1/nfse/{id}/pdf` (fetch autenticado → `blob:`); registrar rota faltante. |
| L-03 | **Exportação contábil — download e listagem**: `POST /exportacoes-contabeis` retorna `job_id`, mas **não há `GET` de listagem dos jobs nem rota de download do arquivo** gerado. | TELA-0897c | Mock de `GET /api/v1/exportacoes-contabeis` + `/{id}/arquivo` autenticado; registrar. |
| L-04 | **Negociação — endpoint de simulação**: o PLT-11 exige passo "simular" antes de processar, mas `GET/POST /negociacoes` **não expõe `/simulacoes`** (diferente de regras-cobranca e nfse-lotes, que expõem). | TELA-0893 | Mock provisório de `POST /api/v1/negociacoes/simulacoes`; pedir padronização com PLT-11. |
| L-05 | **Telecobrança — campos do registro de contato**: o doc 04 §8 declara `[LACUNA]` (resultado do contato, canal) modelada minimamente; a UI precisa do conjunto de campos/tipos de interação. | TELA-0894 | Formulário mínimo (data, próximo contato, observação); confirmar cadastro auxiliar de tipos de interação (PLT-19). |
| L-06 | **Conciliação — formato do extrato importado** (OFX/CSV/CNAB 240) não definido no BP (doc 04 §10 `[LACUNA]`), delegado ao conector bancário (doc 07). | TELA-0897a | Upload aceita arquivo genérico no mock; restringir quando o conector definir o formato. |
| L-07 | **Liquidação — valores-limite FIN-12** (desconto automático a menor, "a maior como juros") e forma de **devolução rastreada** não fixados (doc 04 §7 `[LACUNA]`); são parâmetros por unidade (PLT-18) e a devolução é `[SUPOSIÇÃO]` movimento de saída de caixa. | TELA-087, TELA-089 | UI lê limites do contrato/parametrização; mock usa limites sintéticos; não hardcoda valores. |
| L-08 | **Configuração de impedimentos — texto dos disclaimers legais**: a config (`GET /impedimentos/configuracoes`) retorna disclaimers junto à matriz (doc 04 §12), mas o **conteúdo/forma do texto legal** não está no contrato exposto — o frontend nunca hardcoda (doc 02 §5). | TELA-0899 | Mock provisório do texto da Lei 9.870/1999/ECA marcado como conteúdo de contrato; confirmar campo. |
| L-09 | **Geometria do detalhe do título**: doc 06 lista títulos como sub-recurso do aluno (`/alunos/{id}/titulos`) e a coleção raiz `/titulos`; o **detalhe `/titulos/{id}` (PATCH)** aparece no doc 04, mas o doc 06 (contrato canônico) não o reexpõe explicitamente na §15 financeira — confirmar consolidação. | TELA-081b | Seguir doc 04 (`GET/PATCH /api/v1/titulos/{id}`); pedir reflexo no doc 06. |

---

## Adições à NavSidebar

Categoria **Financeiro** (Administração da escola), visível para Tesouraria/Financeiro e Administrador (filtrada por papel — PW-011), sub-itens consumindo tokens de status de domínio (badges):

- **Títulos** → TELA-080 (badge âmbar: vencidos do dia; vermelho: itens em erro de fila)
- **Cadastros** (sub-árvore): Cotas (082a) · Serviços e valores (082b) · Planos de pagamento (082c) · Multa/juros (082d) · Descontos (082e)
- **Regras de Cobrança** → TELA-083
- **Régua** → TELA-084
- **Geração de cobrança** → TELA-085 (badge: lotes em processamento — `status.job.*`)
- **CNAB**: Remessas (086) · Retornos (087) · Agentes de cobrança (088b)
- **PIX** → TELA-088
- **Caixa** → TELA-089 (indicador: caixa aberto do operador) · Meios de recebimento (0890) · Cheques (0891)
- **Bolsas** → TELA-0892 (badge âmbar: solicitações pendentes / a expirar)
- **Negociações** → TELA-0893
- **Cobrança/Telecobrança** → TELA-0894
- **Contas a pagar**: Fornecedores (0895a) · Despesas (0895b)
- **Contábil**: Plano de contas (0896a) · Centros de resultado (0896b) · Contas financeiras (0896c) · Conciliação (0897a) · DFC (0897b) · Exportação (0897c) · Bloqueio (0897d)
- **NFS-e** → TELA-0898 (badge vermelho: lote com itens rejeitados)
- **Impedimentos** → TELA-0899 (sub-item de Configurações, `fin+` gestão)

Itens de gestão (`fin+`): Impedimentos (0899), Bloqueio contábil (0897d), Autorização de bolsa (0892), Reabertura de caixa (089) — só aparecem com a alçada correspondente (`useAutorizacao`, doc 02 §4). A visão financeira do responsável (TELA-080R) vive na NavSidebar do **Portal do responsável** (doc 09), não na Administração.

---

## Cobertura

| ID do BP / capacidade | Tela(s) |
|---|---|
| FIN-01 Título (sub-recurso + visão geral, estados paralelos, status §1.3, lote) | TELA-080, TELA-081, TELA-081b |
| FIN-02 Serviço/Valor (motor de preço, vigências) | TELA-082b |
| FIN-03 Cota (CMAE/CC/CRV, seeds) | TELA-082a |
| FIN-04 Plano de pagamento | TELA-082c |
| FIN-05 **Regra de Cobrança (DF-6/G7)** | TELA-083 (geração: TELA-085) |
| FIN-06 Régua (offset×canal×texto) | TELA-084 |
| FIN-07 Multa/juros, dia de vencimento | TELA-082d (cálculo exibido em TELA-081b) |
| FIN-08 Formas de recebimento / Agente de Cobrança | TELA-088b (meios: TELA-0890) |
| FIN-09 CNAB remessa/retorno + PIX | TELA-086, TELA-087, TELA-088 |
| FIN-10 Descontos e bolsas | TELA-082e, TELA-0892 |
| FIN-11 Negociação | TELA-0893 |
| FIN-12 Pagamento a menor/a maior | TELA-087, TELA-089 (liquidação) |
| FIN-13 Telecobrança / painel | TELA-0894 |
| FIN-14/15 Caixa físico + meios + cheques | TELA-089, TELA-0890, TELA-0891 |
| FIN-16 Contas a pagar / fornecedores | TELA-0895a, TELA-0895b |
| FIN-17 Plano de contas (TreeView) / centro de resultado | TELA-0896a, TELA-0896b |
| FIN-18 Conciliação / DFC / exportação | TELA-0897a, TELA-0897b, TELA-0897c |
| FIN-19 Conta financeira | TELA-0896c |
| FIN-20/21 NFS-e via hub Focus | TELA-0898 |
| FIN-22/23 Impedimentos por canal + disclaimer | TELA-0899 |
| FIN-24 Data de bloqueio contábil | TELA-0897d |
| DF-6 Regra de Cobrança 1ª classe | TELA-083 |
| PLT-11 Lote com simulação obrigatória | TELA-085, TELA-086, TELA-0893, TELA-0894, TELA-0898 |
| PLT-12 Fila/estado de processamento | TELA-085, TELA-086, TELA-087, TELA-088, TELA-0897a, TELA-0898 |
| PLT-21 Sequencial nomeado | TELA-080, TELA-086, TELA-089 |
| PIL-06 Impedimento (override + disclaimer) | TELA-0899 (consumido em TELA-080/081/089) |
| PES-03 Responsável legal nunca bloqueado | TELA-081, TELA-0899, TELA-080R |
| TEC-11 Centavos | todas (input/exibição) |
| TEC-13 Idempotência | TELA-085, TELA-0898 (geração/fiscal) |
| RQ-SEG-04 Binário autenticado | TELA-081b, TELA-086, TELA-0898 (PDF/XML/CNAB) |
| UI-10 DataTable/TreeView · UI-11 Wizard/RichText · UI-13 Hub | TELA-080/0896a · TELA-085/084 · TELA-081 |

**Faixa usada**: TELA-080..0899 (+ TELA-080R referência ao portal). Todas as capacidades `FIN-01..24` têm tela de destino; lacunas de contrato (L-01..L-09) não impedem a navegabilidade mock (ADR-W-002). Rastreabilidade fina (cada aba do hub e cada UI-/RQ- a componente) consolidada no doc 12.
