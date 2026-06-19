# 09 — Telas: Comunicação e Portais

> Documento 09 do SDD do frontend. Catálogo **exaustivo** das telas do domínio **Comunicação e Portais** — a administração da comunicação (staff) e os **três portais web** das personas família/sala. Fonte funcional: **BP doc 04** (`COM-`/`POR-`/`LGP-`, invariantes DF-3/DF-4) e **SDD da API doc 05**; contrato canônico: **doc 06 §3** (`/api/v1`). Cada tela segue a ficha do **doc 03 §5**; regras gerais herdadas por toda tela (envelope/erros, centavos/datas na borda, binários autorizados, três estados, a11y como gate, navegabilidade mock como critério de pronto) **não são repetidas** — valem sempre.
>
> **App mobile Flutter está FORA do escopo deste SDD** (decisão do usuário, 2026-06-19; BP doc 04 POR-08 / `00-arquitetura.md` §7 TEC-07). Os endpoints que o BP/contrato descreve como "do app" (doc 06 §3 — alunos contextualizados, notificações, comunicados, circulares, fotos, financeiro do aluno, renovação, perfil) são consumidos pelos **portais web** das personas **responsável / aluno / professor**, que **estão** no escopo. Funções intrinsecamente mobile (push nativo no dispositivo, captura por câmera, deep links, versão mínima do app) **não têm tela web** — viram _no-op_/ocultas e estão registradas como pendência **PW-020** (§"Funções mobile-only"). O **centro de notificações web** (sino) é o equivalente web das notificações internas; o push nativo não.
>
> **Recursos de outros domínios dentro dos portais**: quando uma aba/recurso de um portal pertence a outro domínio (financeiro/boletos → doc 08; requerimentos/renovação/contratos → doc 06; diário/frequência/boletim/ocorrências-leitura/ficha médica → doc 07; hub e dados do aluno → doc 05), este doc especifica **a tela do portal como contêiner** (rota, gate POR-01, layout, estados) e **aponta o doc dono da regra** — sem duplicar a regra de negócio.

---

## 0. Mapa de telas e divisão administração × portais

| Faixa | Bloco | Telas |
|---|---|---|
| **TELA-090..093** | Comunicação — staff (compor/enviar) | Comunicados (lista+composer), Circulares (lote+confirmação), Ocorrências (registro+aprovação), Fotos (fila de dupla aprovação) |
| **TELA-094..097** | Comunicação — staff (operação/trilha) | Caixa de saída (DF-4), Centro de notificações + campanhas, Templates de e-mail, Termos LGPD + matriz de configuração de portais (POR-07) |
| **TELA-0980..0985** | Portal do responsável | Home/Meus alunos, Hub do aluno (abas-contêiner), Comunicados/Circulares (família), Fotos (galeria), Documentos/Porta-arquivos, Avaliação institucional |
| **TELA-0990..0992** | Portal do aluno | Home/Boletim, Horários+Carteirinha, Atividades+Comunicados |
| **TELA-0995..0997** | Portal do professor | Minhas turmas, Comunicação do professor, Fotos do professor |

> Abas que pertencem a outro domínio (boletim, diário, financeiro, requerimentos, renovação, ficha médica) aparecem como **abas-contêiner** dentro de TELA-0981 (hub do responsável) e TELA-0990/0991 (portal do aluno) e TELA-0995 (portal do professor), com o doc dono apontado em cada ficha.

---

## A. Comunicação — administração (staff)

Raiz `/comunicacao/*` (NavSidebar **Administração**, categoria *Comunicação*; itens filtrados por `colaborador:modulo=comunicacao` — POR-01). Toda escrita usa `Idempotency-Key` quando sensível (doc 02 §2.3). Toda publicação que dispara e-mail/push **alimenta a caixa de saída** (invariante 1 / DF-4) — a UI não envia direto a conector.

### TELA-090 — Comunicados (lista + composer)
- **Rota**: `/comunicacao/comunicados` (lista) · `/comunicacao/comunicados/novo` · `/comunicacao/comunicados/:id` (RotaPrivada + `RotaPorPerfil perfis=[colaborador] acao=comunicacao`)
- **Persona(s)**: Secretaria, Coordenação/Direção, Professor (cria → `pendente`); Coordenação aprova.
- **Padrão de página** (UI-10): Lista (com filtro por situação na URL) + Formulário/Composer em drawer-cheio.
- **Objetivo**: Compor e publicar **comunicados** (recado/anotação escola↔família, rich-text), com **audiência estruturada** (multi-select de turmas × situação do aluno × visibilidade), **agendamento por data de publicação**, fluxo de aprovação e **controle de leitura por destinatário**. Recado do diário e comunicado institucional são **o mesmo recurso** (COM-01 — unificação).
- **Componentes** (doc 01): `DataTable` (situação=`ativo|pendente|excluído`/lixeira), `RichText` (Tiptap) **com merge-fields** (nome do aluno, matrícula, parentesco — COM-07), `Combobox`/multi-select de turmas, `BadgeStatus` (`status.requerimento.*`? não — usar token de fluxo de aprovação: ver Lacunas), `DatePicker` (agendamento), `Timeline` (histórico de leitura), menções `@pessoa`/`#tag` e anexos.
- **Dados/endpoints** (doc 06 §3.5 / §3.14): `GET /api/v1/comunicados?aluno=&data=&situacao=&pagina=`; `GET /api/v1/comunicados/resumo?alunos=&data=&termo=`; `POST /api/v1/comunicados` (situação inicial pelo papel do token — professor→`pendente`, coordenação→`aprovado`); `PUT /api/v1/comunicados/{id}` (autor); `DELETE /api/v1/comunicados/{id}` (lixeira, soft delete); `POST /api/v1/comunicados/{id}/aprovacoes` (coordenação); `GET /api/v1/alunos/{id}/comunicados/destinatarios`. Leitura por destinatário: `POST /api/v1/comunicados/{id}/leituras` (no portal da família, TELA-0982). Query keys `[comunicacao, comunicados, …]`.
- **Estados** (RQ-UI): vazio — "Nenhum comunicado" + ação *Novo*; carregando — skeleton de tabela; erro — `codigo` + retry.
- **Ações & permissões** (POR-01): criar (parente cria `pendente` — não nesta tela admin; aqui staff); **aprovar/arquivar** só coordenação; editar só autor enquanto editável; excluir = lixeira. Agendamento futuro vira job (PLT-12), badge "agendado".
- **Regras de UX**: merge-fields inseridos do contexto, saída **sanitizada**; **destinatários materializados na publicação** (snapshot — avisar no resumo que quem entra na turma depois não recebe retroativo); confirmar publicação que dispara e-mail; **a publicação não fala com conector** — registra na caixa de saída. Audiência por situação depende de MAT-10 (situação do aluno — doc 05).
- **a11y**: editor com região rotulada e atalhos anunciados; multi-select APG; situação por badge com texto, não só cor.
- **Mock-first**: cenários vazio, comunicado `pendente` (botão aprovar), agendado, excluído (lixeira), erro 422 de regra (audiência vazia).
- **Rastreabilidade**: BP COM-01, PIL-05 (aprovação humana), PLT-12 (agendamento), UI-11 (RichText/merge-fields); endpoints doc 06 §3.5.

### TELA-091 — Circulares (lote + confirmação de leitura)
- **Rota**: `/comunicacao/circulares` · `/comunicacao/circulares/nova` · `/comunicacao/circulares/:id` (gate `acao=comunicacao`)
- **Persona(s)**: Secretaria, Coordenação/Direção.
- **Padrão de página** (UI-10): Lista + Detalhe (lote → exemplares por destinatário) + Wizard de criação (filtrar turmas → conteúdo → data de envio → simular → enviar).
- **Objetivo**: Comunicado formal **individualizado por aluno/destinatário** derivado de um **lote** (COM-02), com **rastreio de entrega**, **confirmação de leitura por destinatário** (lido / lido em) e **reenvio aos não confirmados** (lote PLT-11).
- **Componentes** (doc 01): `Wizard` (com **passo de simulação obrigatório** — PLT-11), `RichText` + merge-fields, `DataTable` (exemplares: destinatário, situação de entrega, lido/lido em), `KpiCard` (% de leitura do lote), visualizador de PDF (binário autorizado).
- **Dados/endpoints** (doc 06 §3.6): `GET /api/v1/circulares?aluno=&pagina=`; `GET /api/v1/circulares/{id}` (lote + agregado de confirmações); `GET /api/v1/circulares/{id}/pdf` (binário autorizado, `core/api/binario`); `POST /api/v1/circulares/{id}/reenvios` (lote sobre não confirmados); `GET /api/v1/turmas/{id}/circulares?pagina=` (lotes da turma com % de leitura). Confirmação de leitura ocorre no portal da família: `POST /api/v1/circulares/{id}/leituras`.
- **Estados**: vazio — "Nenhuma circular"; carregando — skeleton; erro — retry.
- **Ações & permissões**: criar/editar lote, **reenviar aos não confirmados** (abre lote: filtra não confirmados → simula → processa); cada reenvio é logado na caixa de saída (DF-4). Sem criação por parente.
- **Regras de UX**: **POST de criação do lote não está explícito no doc 06** — ver Lacuna L-091; agrupamento por mês é da borda; PDF nunca por `<img/href>` público — sempre `blob:` autenticado. Simulação obrigatória antes de processar o reenvio.
- **a11y**: stepper com `aria-current`; tabela de exemplares com leitura de status; PDF com fallback de download rotulado.
- **Mock-first**: lote com N exemplares, alguns não confirmados (habilita reenvio), 100% lido, erro de envio (item em falha).
- **Rastreabilidade**: BP COM-02, invariante 4 (reenvio/confirmação rastreada), PLT-11 (lote+simulação), DF-4 (caixa de saída); endpoints doc 06 §3.6.

### TELA-092 — Ocorrências (registro + aprovação + liberação)
- **Rota**: `/comunicacao/ocorrencias` · `/comunicacao/ocorrencias/nova` · `/comunicacao/ocorrencias/:id` (gate `acao=comunicacao`)
- **Persona(s)**: Secretaria, Coordenação/Direção, Professor.
- **Padrão de página** (UI-10): Lista + Detalhe (com comentários encadeados).
- **Objetivo**: Registrar incidente/observação (COM-03) com **tipo** (pedagógica, disciplinar, financeira, psicológica), texto com menções/tags, **comentários encadeados (respostas)**, **data de liberação** ao responsável, **visibilidade por categoria** no portal e flag **gera impedimento**.
- **Componentes** (doc 01): `DataTable` (filtro por tipo/situação), `RichText`, `Timeline`/lista de comentários encadeados, `Combobox` (tipo — cadastro auxiliar PLT-19), `DatePicker` (data de liberação), `Switch` (gera impedimento; visibilidade por categoria).
- **Dados/endpoints** (doc 06 §3.5-adj / §3.14): `GET/POST /api/v1/ocorrencias` (lista/criação de staff — **lista raiz no doc 05; ver Lacuna L-092**); `PATCH/DELETE /api/v1/ocorrencias/{id}`; `POST /api/v1/ocorrencias/{id}/comentarios`; leitura pela família: `GET /api/v1/alunos/{id}/ocorrencias` (doc 06 §3.14, com liberação × categoria visível).
- **Estados**: vazio — "Nenhuma ocorrência"; carregando — skeleton; erro — retry.
- **Ações & permissões**: registrar (staff/professor), comentar (staff ou parente com vínculo), editar/excluir; **flag gera_impedimento** → ao liberar, o financeiro materializa impedimento OBS (FIN-22 — doc 08 é dono; aqui só a flag); a ocorrência **fica invisível ao responsável antes da data de liberação**.
- **Regras de UX**: avisar que liberar publica `ocorrencia.liberada` (push/notificação à família); visibilidade por categoria controla o que aparece no portal (POR-07); confirmar exclusão.
- **a11y**: árvore de comentários navegável por teclado; tipo/situação com texto.
- **Mock-first**: ocorrência não liberada (agendada), liberada visível, com `gera_impedimento`, com comentários encadeados; erro 422.
- **Rastreabilidade**: BP COM-03, FIN-22 (impedimento OBS — doc 08), POR-07 (visibilidade), PLT-19 (tipos); endpoints doc 06 §3.5/§3.14.

### TELA-093 — Fotos: fila de dupla aprovação (DF-3) + termo de imagem
- **Rota**: `/comunicacao/fotos` (galeria/fila) · `/comunicacao/fotos/nova` (upload) · `/comunicacao/fotos/:id` (gate `acao=comunicacao`)
- **Persona(s)**: Colaborador de sala/Secretaria (upload), Coordenação/Direção (aprovadores).
- **Padrão de página** (UI-10): Lista (galeria) com filtro por situação na URL + Detalhe/aprovação.
- **Objetivo**: Upload de fotos de evento/rotina (descrição, alunos e colaboradores mencionados) e operar a **dupla aprovação** (DF-3 / PIL-05): **duas aprovações de atores distintos** ativam a publicação **E** a publicação verifica o **consentimento de imagem vigente** (LGP-02) dos alunos envolvidos.
- **Componentes** (doc 01): `DataTable`/galeria de cards, `BadgeStatus` com **tokens `status.foto.pendente|aprovada|recusada`** (doc 01 §1.3), upload multipart (não base64; sem captura por câmera no web — PW-020), `Combobox` de menções, painel de aprovação mostrando "1ª/2ª aprovação" e atores.
- **Dados/endpoints** (doc 06 §3.7): `GET /api/v1/fotos?aluno=&autor=&situacao=&data=&pagina=` (`situacao=pendente|aprovada|lixeira`; `autor=eu|unidade`); `POST /api/v1/fotos` (multipart); `PUT /api/v1/fotos/{id}`; `POST /api/v1/fotos/{id}/aprovacoes` (service rejeita 2ª aprovação do mesmo ator); `DELETE /api/v1/fotos/{id}` (lixeira); binário `GET /api/v1/fotos/{id}/arquivo?tamanho=` (autorizado, `blob:`); `GET /api/v1/fotos/mencionaveis?termo=`.
- **Estados**: vazio — "Nenhuma foto na fila"; carregando — skeleton de galeria; erro — retry.
- **Ações & permissões**: upload (colaborador); **aprovar/recusar** (a UI **esconde o botão de aprovar para o ator que já aprovou** — reflete o `409`/`422` da API, defesa em profundidade); excluir = lixeira. Publicação **bloqueada se algum aluno envolvido não tiver consentimento de imagem vigente** (opção mais restritiva assumida — ver Lacuna L-093) — a UI mostra o porquê (alunos sem termo) com link à TELA-097.
- **Regras de UX**: estado **só vira publicada após 2 aprovações distintas + termo vigente** (invariante 2/DF-3); jamais expor foto por ID público; aprovação humana obrigatória (PIL-05). Captura por câmera é mobile — ausente no web (PW-020).
- **a11y**: cada foto com `alt` da descrição; contagem de aprovações anunciada; botão de aprovar com `aria-label` que inclui a foto.
- **Mock-first**: foto `pendente` 0/2, 1/2 (mesmo ator não aprova de novo), 2/2 → publicada, recusada, **bloqueada por consentimento ausente**, lixeira.
- **Rastreabilidade**: BP COM-04, LGP-02, DF-3, PIL-05, RQ-SEG-04 (binário autorizado), RQ-TOK-04 (`status.foto.*`); endpoints doc 06 §3.7.

### TELA-094 — Caixa de saída (trilha universal de envios) (DF-4)
- **Rota**: `/comunicacao/caixa-saida` · `/comunicacao/caixa-saida/:id` (gate `acao=comunicacao`)
- **Persona(s)**: Secretaria, Coordenação/Direção, Tesouraria (cobrança).
- **Padrão de página** (UI-10): Lista (DataTable rica em filtros) + Detalhe (log de entrega).
- **Objetivo**: Log central de **toda** comunicação enviada às famílias (e-mail/SMS/push), o **ponto único de auditoria** (PIL-07/DF-4): por envio — inserção, tipo/canal, **destinatário e tipo de destinatário**, agendamento, data de envio e **log de entrega** (inserido→enviando→enviado→entregue|falha; aberto/bounce via webhooks). Reenvio em lote sobre falhas/filtros.
- **Componentes** (doc 01): `DataTable` com filtros por **tipo/canal/destinatário/estado/período** (todos na URL), **ações em lote** (selecionar falhas → reenviar), `BadgeStatus` (`status.job.*` para estado de entrega), `Timeline` no detalhe (eventos de entrega do conector).
- **Dados/endpoints** (doc 06 §05 da API §2): `GET /api/v1/caixa-saida` (filtros tipo/canal/destinatário/estado/período; paginado); `GET /api/v1/caixa-saida/{id}` (detalhe + log de entrega); `POST /api/v1/caixa-saida/reenvios` (lote PLT-11). Webhooks de entrega são server-side (`POST /api/v1/webhooks/{conector}/{provedor}`) — não há tela.
- **Estados**: vazio — "Nenhum envio registrado"; carregando — skeleton; erro — retry.
- **Ações & permissões**: visualizar/auditar (qualquer colaborador do módulo); **reenviar em lote** (PLT-11: filtrar → simular → processar). Push aparece como **canal** na trilha mesmo sem tela de push web (o envio é registrado; o disparo nativo é mobile — PW-020).
- **Regras de UX**: é prova de entrega — leitura/auditoria, sem edição de envio; filtros persistidos na URL; datas formatadas na borda; chave de referência exibida para rastrear o fato de origem (comunicado/circular/título).
- **a11y**: tabela com cabeçalhos associados; estado de entrega por texto+badge; barra de ação em lote anunciada.
- **Mock-first**: envios em todos os estados (entregue, falha, aberto, bounce, agendado), seleção de falhas + reenvio, vazio.
- **Rastreabilidade**: BP COM-05, DF-4, PIL-07 (auditoria), PLT-11 (reenvio em lote), RQ-TOK-04 (`status.job.*`); endpoints SDD-API doc 05 §2.

### TELA-095 — Centro de notificações + campanhas push
- **Rota**: centro do sino → overlay no AppHeader (doc 03 §4) + página `/conta/notificacoes`; campanhas: `/comunicacao/campanhas-push` · `/comunicacao/campanhas-push/nova` · `/comunicacao/campanhas-push/:id` (gate `acao=comunicacao`)
- **Persona(s)**: Todos (centro próprio); Administrador/Coordenação (campanhas).
- **Padrão de página** (UI-10): Lista/overlay (notificações) + Formulário+Lista (campanhas).
- **Objetivo**: (a) **Centro de notificações internas** ("sino") do sujeito do token — equivalente web do push (push nativo é mobile, PW-020); (b) **campanhas push** do administrador: seleção de alunos/turmas + **filtro por atribuição do parente**, envio em lote, **registro individual** e **espelhamento como notificação interna** (invariante 5).
- **Componentes** (doc 01): `Toaster`/lista de notificações com metadados de vínculo (aluno+boleto…), `DataTable` (campanhas: log individual), `Combobox`/multi-select de alunos/turmas, `RichText`/texto simples (título+corpo da campanha).
- **Dados/endpoints** (doc 06 §3.2 / §05 da API §3): notificações — `GET /api/v1/notificacoes?lida=&pagina=`, `GET /api/v1/notificacoes/contagem`, `POST /api/v1/notificacoes/{id}/leituras`, `POST /api/v1/notificacoes/leituras` (todas). Campanhas — `GET/POST /api/v1/campanhas-push`, `GET /api/v1/campanhas-push/{id}` (log individual). Registro de **token de dispositivo** `POST /api/v1/dispositivos` é **mobile** → no web é **no-op/ausente** (PW-020).
- **Estados**: vazio — "Sem notificações" / "Nenhuma campanha"; carregando — skeleton; erro — retry.
- **Ações & permissões**: marcar lida/todas (dona da notificação); criar campanha (administrador); **a campanha sempre espelha notificação interna** — a UI deixa claro que o push é entregue ao app (mobile) e a notificação interna fica visível no web.
- **Regras de UX**: filtro por atribuição do parente (`push`) na seleção; envio em lote com confirmação; o registro individual aparece na caixa de saída (TELA-094) como canal `push`.
- **a11y**: badge de contagem com `aria-live`; itens de notificação como lista; foco retornado ao fechar o overlay.
- **Mock-first**: notificações lidas/não lidas com vínculo, contagem, campanha enviada com log por destinatário, vazio.
- **Rastreabilidade**: BP COM-06, invariante 5 (espelhamento), UI-05 (centro de notificações), PW-020 (push nativo/dispositivos); endpoints doc 06 §3.2 / SDD-API doc 05 §3.

### TELA-096 — Templates de e-mail
- **Rota**: `/comunicacao/templates-email` · `/comunicacao/templates-email/:codigo` (gate `acao=comunicacao`)
- **Persona(s)**: Administrador, Coordenação/Direção.
- **Padrão de página** (UI-10): Lista + Formulário (editor com prévia).
- **Objetivo**: Editar **templates HTML por escola** com **variáveis declaradas por template** (nome do aluno, matrícula, parentesco…) e **cabeçalho/rodapé white-label** (PLT-09). Seeds = textos transacionais atuais (cobrança, circular, comunicado, ocorrência, convite, recuperação, prospect inscrito/duplicado/convertido).
- **Componentes** (doc 01): `RichText`/editor HTML **com merge-fields** (variáveis do template), `DataTable` (lista de templates por `codigo`), botão **Prévia** (render de teste).
- **Dados/endpoints** (SDD-API doc 05 §3): `GET/PUT /api/v1/templates-email/{codigo}`; `POST /api/v1/templates-email/{codigo}/previa` (render de teste). **Lista de templates** (`GET /api/v1/templates-email`) **não está explícita** — ver Lacuna L-096.
- **Estados**: vazio — N/A (seeds sempre existem); carregando — skeleton; erro — retry.
- **Ações & permissões**: editar template (administrador); prévia mostra render com white-label e variáveis de exemplo (sem PII real).
- **Regras de UX**: render **valida variáveis declaradas** — inserir só merge-fields válidos do template; remetente SMTP por unidade é parâmetro (PLT-18 — tela em doc 10); saída sanitizada.
- **a11y**: editor rotulado; lista de variáveis disponível por teclado.
- **Mock-first**: template seed editado, prévia renderizada, erro de variável inválida.
- **Rastreabilidade**: BP COM-07, PLT-09 (white-label), UI-11 (RichText/merge-fields); endpoints SDD-API doc 05 §3.

### TELA-097 — Termos LGPD + matriz de configuração de portais (POR-07)
- **Rota**: `/comunicacao/termos` (consentimento LGP-01 e uso de imagem LGP-02) · `/config/portais` (matriz POR-07) (gate `acao=comunicacao`; matriz exige Administrador)
- **Persona(s)**: Administrador, DPO, Coordenação/Direção.
- **Padrão de página** (UI-10): Lista/Formulário (termos versionados) + Formulário matricial (configuração de portais).
- **Objetivo**: (a) Editar **termos** (consentimento LGP-01, **uso de imagem** LGP-02) com **versionamento** e visualizar **aceites datados por titular**; (b) editar a **matriz de configuração dos portais** (POR-07): por persona × situação × recurso (toggles de financeiro/boletim/frequência/comunicados/ocorrências **por categoria**/ficha médica editável/lista de turma/agendamento; edição cadastral pelo responsável **por campo**; descontos ocultáveis).
- **Componentes** (doc 01): `RichText` (texto rico do termo), `DataTable` (versões; aceites por titular), `TreeView`/`Switch` em grade (matriz persona×recurso), `BadgeStatus` (vigente/ativo).
- **Dados/endpoints** (SDD-API doc 05 §5 / doc 06 §3.14): termos — `GET/POST /api/v1/termos`, `GET /api/v1/termos/vigente?tipo=` (leitura do vigente pode ser pública por subdomínio — ficha de inscrição), `POST /api/v1/termos/{id}/aceites`, `GET /api/v1/pessoas/{id}/aceites`. **Matriz POR-07** é parametrização (`portal.<persona>.<recurso>`, camadas tenant/unidade) — endpoint de edição de parâmetros é do domínio **plataforma/config (doc 10)**; aqui a tela referencia esse contrato. `GET /api/v1/conta/permissoes` expõe o **efeito resolvido** (consumido pelos portais).
- **Estados**: vazio — N/A (seeds); carregando — skeleton; erro — retry.
- **Ações & permissões**: editar termo cria **nova versão** (aceites referenciam a versão); editar matriz (administrador). **Exceção fixa (PES-03)**: nenhuma chave da matriz desliga o acesso do **responsável legal** aos dados do filho — a UI **não oferece** toggle que viole isso e exibe nota.
- **Regras de UX**: aceite é **datado por titular** com finalidade e canal (registrado pelos fluxos — matrícula online doc 06, alteração cadastral); a publicação de foto (TELA-093) consulta `imagem_vigente`; a exportação de contatos (doc 10) consulta `consentimento_vigente`. O termo vigente é seed editável (PLT-04).
- **a11y**: grade de toggles com cabeçalhos de linha/coluna associados; texto do termo com hierarquia.
- **Mock-first**: termo com 2 versões + aceites, matriz com toggles por persona, tentativa de desligar dados do filho de resp. legal (bloqueada).
- **Rastreabilidade**: BP LGP-01, LGP-02, POR-07, PES-03 (exceção do responsável legal), RQ-SEG-07 (consentimento p/ exportação); endpoints SDD-API doc 05 §5.

---

## B. Portal do responsável

Raiz `/portal/responsavel/*` (NavSidebar **Portal do responsável**; sessão de parente; **todo recurso filtrado por POR-01** = atribuição parente×aluno PES-02 × situação MAT-10 × configuração POR-07; o mais restritivo vence — **exceto** dados do filho para o **responsável legal**, PES-03). A fonte de permissão efetiva é `GET /api/v1/conta/permissoes` (doc 06 §3.1) — `useAutorizacao` reflete, a API decide (doc 02 §4).

### TELA-0980 — Home / Meus alunos (por atribuição)
- **Rota**: `/portal/responsavel` (RotaPrivada + `RotaPorPerfil perfis=[parente]`)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): Dashboard (cards por aluno) + atalhos.
- **Objetivo**: Listar **os alunos vinculados ao responsável, contextualizados por atribuição** (PES-02): cada card mostra só os recursos que aquela atribuição libera; ponto de entrada para o hub de cada filho. Atalhos: última circular, próximas aulas, notificações.
- **Componentes** (doc 01): cards de aluno (`Avatar` binário autorizado), `KpiCard`/atalhos, `BadgeStatus` de situação, lista de próximas aulas (calendário).
- **Dados/endpoints** (doc 06 §3.3 / §3.6 / §3.11): `GET /api/v1/alunos?atribuicao=&contexto=&data=&pagina=` (lista única contextualizada — parente vê por atribuição: `diario|comunicados|diario_completo|financeiro|dados|renovacao|fotos|fotos_nao_resp|push`); `GET /api/v1/circulares/ultima`; `GET /api/v1/calendario/proxima-aula?alunos=&a-partir-de=`; `GET /api/v1/conta/permissoes` (recursos efetivos por aluno).
- **Estados**: vazio — "Nenhum aluno vinculado"; carregando — skeleton de cards; erro — retry.
- **Ações & permissões**: navegar ao hub do aluno (TELA-0981); cada atalho só aparece se a atribuição/POR-07 liberar. **Responsável legal sempre vê o filho** (PES-03).
- **Regras de UX**: avatar por `blob:` autenticado; situação inativa-finalizada pode desligar recursos (POR-01) mas não os dados do filho do resp. legal.
- **a11y**: cards como lista navegável; atribuições resumidas em texto.
- **Mock-first**: 1 aluno só com `comunicados`, outro com tudo, responsável legal, lista vazia.
- **Rastreabilidade**: BP POR-02/POR-03, PES-02 (atribuições), PES-03, POR-01; endpoints doc 06 §3.3.

### TELA-0981 — Hub do aluno (abas-contêiner)
- **Rota**: `/portal/responsavel/alunos/:id` (abas persistentes na URL: `?aba=`) (gate POR-01 por recurso)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): **Detalhe/HubAbas** (UI-13) — abas carregadas lazy, cada uma com estados próprios.
- **Objetivo**: Reunir, em um único hub por filho, **todas as abas que o responsável acessa**, respeitando POR-01 por aba. Este doc é dono apenas das abas de **comunicação**; as demais são **contêineres que apontam o doc dono**.
- **Componentes** (doc 01): `HubAbas` (UI-13), `BadgeStatus`, `Avatar`; cada aba compõe componentes do doc dono.
- **Abas e dono da regra**:
  - **Dados pessoais / cadastro** (consulta/edição por campo conforme POR-07) → **doc 05** (`GET /api/v1/alunos/{id}`, `GET /api/v1/alunos/{id}/parentes`, `PUT /api/v1/conta/dados-pessoais`, `PUT /api/v1/alunos/{id}/avatar`). CPF mascarado (RQ-SEG-05).
  - **Diário do filho** (presença/refeições/sono/medicações/trocas/comunicados do dia; anotações) → **doc 07** (`GET/POST /api/v1/alunos/{id}/diario?data=`; `GET/POST /api/v1/alunos/{id}/medicacoes`). Parente grava apenas mensagens+medicações.
  - **Frequência / boletim / histórico** (segmentos seriados) → **doc 07** (`GET /api/v1/alunos/{id}/frequencia?periodo=`, `GET /api/v1/alunos/{id}/boletins`).
  - **Ficha médica** (visualizar/editar conforme toggle) → **doc 07** (`GET/PUT /api/v1/alunos/{id}/ficha-medica`; escopo `dados_sensiveis` — RQ-SEG-05).
  - **Financeiro / boletos** (títulos, linha digitável, PDF, PIX, IR) → **doc 08** (`GET /api/v1/alunos/{id}/titulos`, `GET /api/v1/titulos/{id}/boleto/pdf`, `GET /api/v1/titulos/{id}/linha-digitavel`, `POST /api/v1/titulos/{id}/pix`). Impedimentos por canal (PIL-06, doc 08).
  - **Requerimentos / renovação** (renovação sazonal restrita a resp. legal/atribuição `renovacao`) → **doc 06** (`GET /api/v1/alunos/{id}/renovacao`, `GET …/parcelas-cota`, `POST …/renovacao` com `Idempotency-Key`, `POST …/recusas`).
  - **Ocorrências (leitura)** → este doc, via TELA-0982/aba (`GET /api/v1/alunos/{id}/ocorrencias` — liberação × categoria visível).
  - **Comunicados/Circulares/Fotos** → TELA-0982/0983 (aba contextualizada ao aluno).
- **Estados**: vazio/carregando/erro por aba.
- **Ações & permissões**: cada aba só aparece/edita conforme POR-01; **resp. legal nunca perde os dados do filho** (PES-03). Edição cadastral por campo (POR-07).
- **Regras de UX**: aba persiste na URL; contexto (período/ano) na ContextBar; binários autorizados.
- **a11y**: APG tabs; foco gerenciado ao trocar aba.
- **Mock-first**: hub com abas liberadas variando por atribuição; aba financeira com impedimento; aba sem permissão (não renderiza).
- **Rastreabilidade**: BP POR-02/POR-03, POR-01, PES-02/PES-03, UI-13; docs 05/06/07/08 donos das abas; endpoints respectivos.

### TELA-0982 — Comunicados e circulares (família)
- **Rota**: `/portal/responsavel/comunicados` (e como abas do hub `?aba=comunicados|circulares|ocorrencias`) (gate `parente:atribuicao=comunicados`)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): Lista/Detalhe.
- **Objetivo**: Ler **comunicados** e **circulares** dos filhos, **marcar leitura** (comunicado) e **confirmar leitura** (circular — lido/lido em), e ler **ocorrências liberadas** por categoria visível.
- **Componentes** (doc 01): `DataTable`/lista (resumo por aluno, não lidas), visualizador de PDF (circular, autorizado), `BadgeStatus` (lida/não lida/confirmada), lista de comentários (ocorrências).
- **Dados/endpoints** (doc 06 §3.5/§3.6/§3.14): comunicados — `GET /api/v1/comunicados?aluno=&data=&situacao=`, `GET /api/v1/comunicados/resumo?alunos=&data=&termo=`, `POST /api/v1/comunicados/{id}/leituras`; circulares — `GET /api/v1/circulares?aluno=`, `GET /api/v1/circulares/ultima`, `GET /api/v1/circulares/{id}`, `GET /api/v1/circulares/{id}/pdf` (binário), `POST /api/v1/circulares/{id}/leituras` (confirmação); ocorrências — `GET /api/v1/alunos/{id}/ocorrencias`, `POST /api/v1/ocorrencias/{id}/comentarios` (resposta do parente).
- **Estados**: vazio — "Sem comunicados/circulares"; carregando — skeleton; erro — retry.
- **Ações & permissões**: ler/confirmar (destinatário do exemplar — sujeito do token); responder ocorrência (parente com vínculo); circular sob atribuição `comunicados` (não existe atribuição `circulares`). Leitura do comunicado **não tem efeito colateral** no GET — marcar é ação explícita.
- **Regras de UX**: PDF por `blob:` autenticado; confirmação de leitura é ação explícita e datada; ocorrência só aparece após data de liberação e se categoria visível (POR-07).
- **a11y**: lista com status por texto; PDF com download rotulado; confirmação anunciada.
- **Mock-first**: comunicado não lido (marcar), circular não confirmada (confirmar) → confirmada, ocorrência liberada com comentário, vazio.
- **Rastreabilidade**: BP COM-01/COM-02/COM-03, POR-01 (atribuição `comunicados`), invariante 4; endpoints doc 06 §3.5/§3.6/§3.14.

### TELA-0983 — Fotos (galeria do responsável)
- **Rota**: `/portal/responsavel/fotos` (e aba `?aba=fotos`) (gate `parente:atribuicao=fotos` ou `fotos_nao_resp`)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): Lista (galeria).
- **Objetivo**: Galeria de **fotos aprovadas** dos filhos conforme **atribuição** (`fotos` / `fotos_nao_resp` — compartilhamento seletivo), com **registro de visualização/compartilhamento**.
- **Componentes** (doc 01): galeria de cards, visualizador (binário autorizado por `blob:`), botão compartilhar (registra log).
- **Dados/endpoints** (doc 06 §3.7 / §3.14): `GET /api/v1/fotos?aluno=&situacao=&pagina=` (parente vê **aprovadas**); `GET /api/v1/fotos/{id}/arquivo?tamanho=` (binário); `POST /api/v1/fotos/{id}/visualizacoes`; `POST /api/v1/fotos/{id}/compartilhamentos`.
- **Estados**: vazio — "Sem fotos disponíveis"; carregando — skeleton de galeria; erro — retry.
- **Ações & permissões**: ver/compartilhar (parente com vínculo conforme atribuição); só fotos **publicadas** (dupla aprovação + consentimento — garantido no servidor). Visualização/compartilhamento são registrados.
- **Regras de UX**: nunca expor foto por ID público (binário autorizado); o consentimento de imagem é condição de publicação (lado staff TELA-093) — aqui só aparece o já publicado.
- **a11y**: imagens com `alt` (descrição); compartilhar com `aria-label`.
- **Mock-first**: galeria com fotos, foto só por `fotos_nao_resp`, vazio.
- **Rastreabilidade**: BP COM-04, LGP-02, POR-01 (atribuições de foto), RQ-SEG-04; endpoints doc 06 §3.7.

### TELA-0984 — Documentos institucionais e porta-arquivos
- **Rota**: `/portal/responsavel/documentos` (gate POR-01)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): Lista (capítulos ordenáveis) + upload (porta-arquivos).
- **Objetivo**: Biblioteca de **documentos institucionais** (capítulos ordenáveis, visualização autenticada) e **porta-arquivos** do aluno (upload de arquivos pela família; reusado pelos **procedimentos de matrícula** — MAT-03, doc 06).
- **Componentes** (doc 01): lista/acordeão de capítulos, visualizador de binário autorizado, upload multipart.
- **Dados/endpoints** (SDD-API doc 05 §3): documentos institucionais — `documento`/`capitulo` com binário autenticado (**endpoint de leitura não explicitado no doc 06** — ver Lacuna L-098); porta-arquivos — `GET/POST /api/v1/alunos/{id}/arquivos` (parente com vínculo, doc 06 §3.14).
- **Estados**: vazio — "Nenhum documento"; carregando — skeleton; erro — retry.
- **Ações & permissões**: visualizar documentos institucionais; **enviar arquivos** do aluno (porta-arquivos) conforme vínculo; reuso pelos procedimentos de matrícula é do doc 06.
- **Regras de UX**: binários autorizados; upload sem captura por câmera (web — PW-020).
- **a11y**: lista de capítulos navegável; upload rotulado.
- **Mock-first**: capítulos com documentos, porta-arquivos com upload, vazio.
- **Rastreabilidade**: BP COM-08, MAT-03 (doc 06 dono do reuso); endpoints SDD-API doc 05 §3 / doc 06 §3.14.

### TELA-0985 — Avaliação institucional (resposta da família)
- **Rota**: `/portal/responsavel/avaliacoes` · `/portal/responsavel/avaliacoes/:id` (gate POR-01)
- **Persona(s)**: Responsável / parente.
- **Padrão de página** (UI-10): Lista + Formulário (responder pesquisa).
- **Objetivo**: Responder **pesquisa de satisfação** publicada pela escola (COM-09 — canal família→escola).
- **Componentes** (doc 01): `Form/*` (RHF+Zod), lista de pesquisas abertas.
- **Dados/endpoints** (SDD-API doc 05 §3): `GET /api/v1/avaliacoes-institucionais` (colaborador publica; parente lista as abertas), `POST /api/v1/avaliacoes-institucionais/{id}/respostas` (parente com vínculo). Relatório (`GET …/{id}/respostas`) é do staff.
- **Estados**: vazio — "Nenhuma pesquisa aberta"; carregando — skeleton; erro — retry.
- **Ações & permissões**: responder (parente com vínculo); uma resposta por titular conforme regra do contrato.
- **Regras de UX**: validação por schema; confirmar envio.
- **a11y**: formulário rotulado; progresso anunciado.
- **Mock-first**: pesquisa aberta respondível, já respondida, vazio.
- **Rastreabilidade**: BP COM-09; endpoints SDD-API doc 05 §3.

> **Recursos do responsável que vivem como abas-contêiner (donos em outro doc)** — não duplicados aqui: **financeiro/boletos/IR** (doc 08), **renovação/requerimentos/contratos** (doc 06), **diário/frequência/boletim/ficha médica** (doc 07), **dados pessoais/carteirinha** (doc 05). Acréscimos do BP **agendamento de reunião self-service** e **contato por setor** (POR-02): especificados pelo doc dono da disponibilidade do colaborador (doc 07/05) — aqui só herdam o gate POR-01; **declaração de IR** é financeiro (doc 08). `[LACUNA]` de endpoints destes acréscimos registrada abaixo.

---

## C. Portal do aluno

Raiz `/portal/aluno/*` (NavSidebar **Portal do aluno**; sessão de aluno; **habilitado por segmento** via POR-07 — sem sentido no infantil). Recursos pedagógicos são **contêineres** que apontam o doc 07.

### TELA-0990 — Home / Boletim (aluno)
- **Rota**: `/portal/aluno` (RotaPrivada + `RotaPorPerfil perfis=[aluno]`) com aba `?aba=boletim`
- **Persona(s)**: Aluno (segmentos com idade para tal).
- **Padrão de página** (UI-10): Dashboard + Detalhe (boletim).
- **Objetivo**: Visão inicial do aluno e **boletim/notas** (contêiner — doc 07 é dono da regra de avaliação).
- **Componentes** (doc 01): `KpiCard` (resumo), tabela de boletim, `BadgeStatus` (`status.academico.*`).
- **Dados/endpoints** (doc 06 §3.14): `GET /api/v1/alunos/{id}/boletins?periodo=` (doc 07 dono); `GET /api/v1/conta/permissoes` (segmento habilitado).
- **Estados**: vazio — "Boletim não disponível"; carregando — skeleton; erro — retry.
- **Ações & permissões**: ler boletim do próprio aluno (sujeito do token); habilitado por POR-07.
- **Regras de UX**: notas conforme escala do contrato (não hardcoda casas); contêiner — regra no doc 07.
- **a11y**: tabela de boletim com cabeçalhos; resultado por texto+token.
- **Mock-first**: boletim com notas, sem boletim (infantil/não habilitado), erro.
- **Rastreabilidade**: BP POR-06, POR-07 (habilitação por segmento); doc 07 dono; endpoints doc 06 §3.14.

### TELA-0991 — Horários + Carteirinha digital
- **Rota**: `/portal/aluno/horarios` · `/portal/aluno/carteirinha` (gate POR-07)
- **Persona(s)**: Aluno.
- **Padrão de página** (UI-10): Detalhe (quadro de horários) + Detalhe (carteirinha).
- **Objetivo**: **Quadro de horários** e **carteirinha digital** do aluno.
- **Componentes** (doc 01): `Calendario`/grade de horários, card de carteirinha (`Avatar` autorizado, dados do aluno).
- **Dados/endpoints** (doc 06 §3.11 / §3.3): horários derivados do calendário/grade — `GET /api/v1/calendario/dias-letivos?...`, `GET /api/v1/calendario/proxima-aula?...`; carteirinha a partir de `GET /api/v1/alunos/{id}`. **Endpoint dedicado de carteirinha/quadro de horários não explícito** — ver Lacuna L-099.
- **Estados**: vazio — "Sem horários"; carregando — skeleton; erro — retry.
- **Ações & permissões**: visualizar próprio horário/carteirinha; habilitado por segmento.
- **Regras de UX**: carteirinha por binário autorizado; sem QR nativo dependente de mobile (PW-020 se aplicável).
- **a11y**: grade de horários com cabeçalhos dia/horário; carteirinha com texto alternativo.
- **Mock-first**: horário preenchido, carteirinha, vazio.
- **Rastreabilidade**: BP POR-06; endpoints doc 06 §3.11/§3.3 (carteirinha = `[LACUNA]` L-099).

### TELA-0992 — Atividades + Comunicados (aluno)
- **Rota**: `/portal/aluno/atividades` · `/portal/aluno/comunicados` · `/portal/aluno/documentos` (gate POR-07)
- **Persona(s)**: Aluno.
- **Padrão de página** (UI-10): Lista.
- **Objetivo**: **Atividades avaliativas**, **comunicados** ao aluno e **porta-arquivos** (POR-06).
- **Componentes** (doc 01): `DataTable`/lista de atividades, lista de comunicados, upload/porta-arquivos.
- **Dados/endpoints** (doc 06 §3.5/§3.14): comunicados — `GET /api/v1/comunicados?aluno=&...`, `POST /api/v1/comunicados/{id}/leituras`; porta-arquivos — `GET/POST /api/v1/alunos/{id}/arquivos`; **atividades avaliativas** (lista de avaliações do período) → **doc 07 dono**; endpoint dedicado de "atividades" do aluno **não explícito** — ver Lacuna L-099.
- **Estados**: vazio — "Sem atividades/comunicados"; carregando — skeleton; erro — retry.
- **Ações & permissões**: ler/baixar (próprio aluno); enviar arquivos (porta-arquivos).
- **Regras de UX**: comunicados sob as mesmas regras de leitura; contêiner de atividades aponta doc 07.
- **a11y**: listas navegáveis; download rotulado.
- **Mock-first**: atividades, comunicados não lidos, porta-arquivos, vazio.
- **Rastreabilidade**: BP POR-06; doc 07 (atividades); endpoints doc 06 §3.5/§3.14 (atividades = `[LACUNA]` L-099).

---

## D. Portal do professor

Raiz `/portal/professor/*` (NavSidebar **Portal do professor**; sessão de colaborador; **acesso ativado pela alocação didática** — PES-05: sem alocação, sem portal; visível só conforme situação ativa). Recursos pedagógicos (diário de classe/chamada/notas) são **contêineres** que apontam o doc 07; comunicação e fotos são deste doc.

### TELA-0995 — Minhas turmas (com abas pedagógicas — contêiner)
- **Rota**: `/portal/professor` (RotaPrivada + `RotaPorPerfil perfis=[colaborador] acao=alocacao`) · `/portal/professor/turmas/:id?aba=`
- **Persona(s)**: Professor / colaborador de sala.
- **Padrão de página** (UI-10): Lista (turmas) + Detalhe/HubAbas por turma.
- **Objetivo**: Listar **as turmas da alocação** do professor e dar acesso, por turma, às abas pedagógicas; este doc é dono apenas de comunicação/fotos — diário/chamada/notas apontam o doc 07.
- **Componentes** (doc 01): `DataTable` (turmas), `HubAbas` por turma; abas compõem componentes do doc dono.
- **Abas e dono da regra**:
  - **Diário de classe / chamada** → **doc 07** (`GET /api/v1/turmas/{id}/frequencia?data=`, `POST /api/v1/turmas/{id}/frequencia/registros`, `PATCH/DELETE /api/v1/frequencia/registros/{id}`; chamada por aula seriada `POST /diarios-classe/{id}/aulas/{aula_id}/chamadas`).
  - **Notas / lançamento e confirmação** → **doc 07** (motor de avaliação AVA-07; `GridEditavel`).
  - **Alunos da turma / rotina** → **doc 07** (`GET /api/v1/turmas/{id}/alunos`, refeições/repousos/trocas/medicações).
  - **Comunicação da turma** → TELA-0996.
  - **Fotos da turma** → TELA-0997.
- **Dados/endpoints** (doc 06 §3.10): `GET /api/v1/turmas?refeicao=` (turmas do colaborador no ano corrente); `GET /api/v1/turmas/{id}/alunos`. Acesso derivado da alocação (PES-05).
- **Estados**: vazio — "Sem turmas alocadas"; carregando — skeleton; erro — retry.
- **Ações & permissões**: ver turmas próprias; abas pedagógicas só com alocação ativa; escrita sempre cruzada com a alocação do colaborador (defesa em profundidade — server decide).
- **Regras de UX**: aba persiste na URL; ano letivo corrente do calendário (sem hardcode).
- **a11y**: APG tabs; tabela de turmas navegável.
- **Mock-first**: professor com turmas e abas, sem alocação (sem portal), turma vazia.
- **Rastreabilidade**: BP POR-05, PES-05 (alocação); doc 07 dono das abas pedagógicas; endpoints doc 06 §3.10.

### TELA-0996 — Comunicação do professor
- **Rota**: `/portal/professor/comunicacao` (e aba `?aba=comunicacao`) (gate `colaborador` com alocação)
- **Persona(s)**: Professor / colaborador de sala.
- **Padrão de página** (UI-10): Lista + Composer.
- **Objetivo**: Criar/editar/excluir **comunicados** das turmas alocadas (situação inicial `pendente` quando professor — gate de aprovação V2-07), com menções e destinatários; registrar **ocorrências**.
- **Componentes** (doc 01): `RichText` + merge-fields, `Combobox` de destinatários/menções, `DataTable` de comunicados próprios, lista de ocorrências.
- **Dados/endpoints** (doc 06 §3.5): `GET /api/v1/comunicados?...`, `POST /api/v1/comunicados` (professor → `pendente`), `PUT /api/v1/comunicados/{id}` (autor), `DELETE /api/v1/comunicados/{id}` (autor ∨ coordenação), `GET /api/v1/alunos/{id}/comunicados/destinatarios`; ocorrências `GET/POST /api/v1/ocorrencias`, `POST /api/v1/ocorrencias/{id}/comentarios`.
- **Estados**: vazio — "Nenhum comunicado"; carregando — skeleton; erro — retry.
- **Ações & permissões**: criar (vai a `pendente`, aprovação por coordenação — PIL-05); editar/excluir próprio; destinatários = parentes com atribuição de diário.
- **Regras de UX**: o comunicado do professor entra **pendente** até aprovação; dispara e-mail/notificação só após publicação (caixa de saída).
- **a11y**: editor rotulado; situação por texto.
- **Mock-first**: comunicado próprio pendente, aprovado, excluído; ocorrência criada.
- **Rastreabilidade**: BP POR-05, COM-01/COM-03, PIL-05 (aprovação); endpoints doc 06 §3.5.

### TELA-0997 — Fotos do professor (upload + fila própria)
- **Rota**: `/portal/professor/fotos` (e aba `?aba=fotos`) (gate `colaborador` com alocação)
- **Persona(s)**: Professor / colaborador de sala.
- **Padrão de página** (UI-10): Lista (galeria) + upload.
- **Objetivo**: Upload de fotos das turmas (menções a alunos/colaboradores), acompanhar a **fila de aprovação** (situação inicial pelo papel) e a lixeira — a **dupla aprovação** (DF-3) e o consentimento (LGP-02) são operados na TELA-093 (coordenação aprova).
- **Componentes** (doc 01): galeria de cards, upload multipart (sem câmera no web — PW-020), `BadgeStatus` (`status.foto.*`), `Combobox` de menções.
- **Dados/endpoints** (doc 06 §3.7): `GET /api/v1/fotos?autor=eu&situacao=&pagina=`; `POST /api/v1/fotos` (multipart, menções); `PUT /api/v1/fotos/{id}`; `DELETE /api/v1/fotos/{id}` (lixeira); `GET /api/v1/fotos/{id}/arquivo` (binário); `GET /api/v1/fotos/mencionaveis?termo=`.
- **Estados**: vazio — "Sem fotos enviadas"; carregando — skeleton; erro — retry.
- **Ações & permissões**: enviar/editar/excluir próprias; aprovação é de outro ator (coordenação) — o professor **não conclui sozinho** (DF-3). Pode acompanhar status (pendente/aprovada/recusada).
- **Regras de UX**: foto só publica com 2 aprovações distintas + consentimento (garantido no servidor); binário autorizado.
- **a11y**: imagens com `alt`; status anunciado.
- **Mock-first**: foto própria pendente, aprovada, recusada, lixeira; upload.
- **Rastreabilidade**: BP POR-04/POR-05, COM-04, DF-3, LGP-02; endpoints doc 06 §3.7.

---

## Funções mobile-only → no-op/ocultas no web (PW-020)

Registradas na pendência **PW-020** (PENDENCIAS.md). No web destas telas **não há** UI para:

| Função | Origem (contrato) | Tratamento no web |
|---|---|---|
| **Push nativo** no dispositivo | COM-06 / `POST /api/v1/dispositivos` | Sem disparo nativo; o equivalente é o **centro de notificações** (TELA-095). A campanha **registra** o push (caixa de saída) e **espelha** notificação interna. |
| **Registro de token de dispositivo** | `POST /api/v1/dispositivos` (doc 06 §3.14) | **No-op/ausente** — só faz sentido no app. |
| **Captura por câmera** (upload de foto/receita) | COM-04 / fotos / medicações | Upload por **seletor de arquivo** (multipart), nunca câmera. |
| **Deep links / universal links** | POR-08 / `/.well-known/*` | Servidos pela borda; **sem tela**. |
| **Versão mínima do app** | POR-08 / `GET /api/v1/app/versao-minima` | Gate de servidor para o app; **sem tela web**. |
| **Login social do app** | `POST /api/v1/auth/social/{provedor}` | O portal web pode oferecer login social na feature `conta` (doc 04) — **fora deste doc**; o callback Android é mobile. |

---

## Lacunas de contrato

Registradas em PENDENCIAS.md (tipo `contrato`); seguem com **handler mock provisório** marcado `// LACUNA: SIG-…` (ADR-W-002). Pendência de produto **PW-020** (mobile-only) já consolidada acima.

| ID | Tela | Lacuna | Endpoint esperado (não confirmado no doc 06) |
|---|---|---|---|
| **L-091** | TELA-091 | **Criação do lote de circular** não tem POST explícito no doc 06 §3.6 (só GET, reenvios, leituras, pdf). | `POST /api/v1/circulares` (lote) |
| **L-092** | TELA-092 | **Lista/criação raiz de ocorrências** pelo staff: o doc 06 §3.14 só lista a **leitura por aluno** (`GET /api/v1/alunos/{id}/ocorrencias`); o CRUD raiz (`GET/POST /api/v1/ocorrencias`, `PATCH/DELETE`, `/comentarios`) está no SDD-API doc 05 §1.3 mas **não no catálogo do doc 06 §3**. Confirmar paths canônicos. | `GET/POST /api/v1/ocorrencias`, `PATCH/DELETE /api/v1/ocorrencias/{id}`, `POST /api/v1/ocorrencias/{id}/comentarios` |
| **L-093** | TELA-093 | **Regra de bloqueio por consentimento ausente**: o doc 05 §1.4 declara `[LACUNA]` se um aluno sem consentimento bloqueia a foto **inteira** ou só a exibição àquele aluno — assumida a opção **mais restritiva** (bloqueia publicação) até decisão de produto. | (regra — não endpoint) |
| **L-096** | TELA-096 | **Lista de templates de e-mail**: o doc 05 §3 só define `GET/PUT /api/v1/templates-email/{codigo}` e `…/previa`; **falta a listagem** (`GET /api/v1/templates-email`) para a tela de catálogo. | `GET /api/v1/templates-email` |
| **L-097** | TELA-097 | **Edição da matriz POR-07** (parâmetros `portal.<persona>.<recurso>`): a **leitura do efeito** é `GET /api/v1/conta/permissoes`, mas o **endpoint de escrita da parametrização** é do domínio plataforma/config (doc 10) e não está no doc 06 §3. Confirmar contrato de parâmetros. | `PUT /api/v1/parametros/portais` (a confirmar — doc 10) |
| **L-098** | TELA-0984 | **Leitura de documentos institucionais** (`documento`/`capitulo`): citada no doc 05 §3 sem path no doc 06 §3; só o **porta-arquivos** (`/api/v1/alunos/{id}/arquivos`) está no catálogo. | `GET /api/v1/documentos` / `GET /api/v1/capitulos` |
| **L-099** | TELA-0991/0992 | **Carteirinha digital**, **quadro de horários** e **lista de atividades avaliativas do aluno** não têm endpoint dedicado no doc 06 §3; derivados parciais de `/alunos/{id}`, calendário e boletins. Confirmar com doc 05/07. | `GET /api/v1/alunos/{id}/carteirinha` · `GET /api/v1/alunos/{id}/horarios` · `GET /api/v1/alunos/{id}/atividades` (a confirmar) |
| **L-0980** | TELA-0985 (resp.) | **Acréscimos do BP POR-02** sem endpoint no doc 06: **agendamento de reunião self-service** (sobre `disponibilidade` do colaborador), **contato por setor**, **declaração de IR**. Donos: doc 07 (disponibilidade) / doc 08 (IR). | `POST /api/v1/agendamentos` · `GET /api/v1/setores-contato` · `GET /api/v1/alunos/{id}/declaracao-ir` (a confirmar) |

---

## Adições à NavSidebar

A NavSidebar é montada por registro declarativo filtrado por **perfil ativo** + `useAutorizacao` (doc 03 §3). Este domínio adiciona, **por área**:

### Administração da escola — categoria *Comunicação* (`colaborador:modulo=comunicacao`)
- **Comunicados** → `/comunicacao/comunicados` (TELA-090) — badge âmbar: pendentes de aprovação.
- **Circulares** → `/comunicacao/circulares` (TELA-091) — badge: não confirmadas.
- **Ocorrências** → `/comunicacao/ocorrencias` (TELA-092).
- **Fotos** → `/comunicacao/fotos` (TELA-093) — badge âmbar (`status.foto.pendente`): fila de aprovação.
- **Caixa de saída** → `/comunicacao/caixa-saida` (TELA-094) — badge vermelho (`status.job.erro`): falhas de entrega.
- **Notificações / Campanhas** → `/comunicacao/campanhas-push` (TELA-095).
- **Templates de e-mail** → `/comunicacao/templates-email` (TELA-096).
- **Termos LGPD** → `/comunicacao/termos` (TELA-097); **Configuração de portais** (POR-07) sob *Configurações* → `/config/portais` (TELA-097, só Administrador).

### Portal do responsável (`/portal/responsavel`, sessão de parente — itens filtrados por POR-01)
- **Meus alunos** → `/portal/responsavel` (TELA-0980) [hub por aluno → TELA-0981].
- **Comunicados/Circulares** → `/portal/responsavel/comunicados` (TELA-0982) — badge: não lidas.
- **Fotos** → `/portal/responsavel/fotos` (TELA-0983).
- **Financeiro/Boletos** → contêiner no hub (doc 08).
- **Requerimentos** → contêiner no hub (doc 06).
- **Documentos** → `/portal/responsavel/documentos` (TELA-0984).
- **Avaliações** → `/portal/responsavel/avaliacoes` (TELA-0985) — quando houver pesquisa aberta.
- (Diário/Boletim/Ficha médica aparecem como **abas do hub** TELA-0981, donos doc 07.)

### Portal do aluno (`/portal/aluno`, sessão de aluno — habilitado por segmento POR-07)
- **Boletim** → `/portal/aluno` (TELA-0990).
- **Horários** → `/portal/aluno/horarios` (TELA-0991).
- **Atividades** → `/portal/aluno/atividades` (TELA-0992).
- **Carteirinha** → `/portal/aluno/carteirinha` (TELA-0991).
- **Comunicados** → `/portal/aluno/comunicados` (TELA-0992).

### Portal do professor (`/portal/professor`, sessão de colaborador — ativado pela alocação PES-05)
- **Minhas turmas** → `/portal/professor` (TELA-0995) [hub por turma].
- **Diário/Chamada** → aba do hub (doc 07).
- **Notas** → aba do hub (doc 07).
- **Comunicação** → `/portal/professor/comunicacao` (TELA-0996).
- **Fotos** → `/portal/professor/fotos` (TELA-0997) — badge âmbar: minhas pendentes.

> Indicadores (badges) consomem **tokens de domínio** (doc 01 §1.3): `status.foto.pendente` (âmbar), `status.job.erro` (vermelho), não lidas (âmbar). Conteúdo/ordenação final das NavSidebars está sob **PW-011** (PENDENCIAS.md).

---

## Cobertura

| ID do BP | Onde é atendido |
|---|---|
| **COM-01** Comunicados (audiência, agendamento, aprovação, leitura) | TELA-090; portais TELA-0982/0992/0996 |
| **COM-02** Circulares (lote, confirmação, reenvio) | TELA-091; confirmação no TELA-0982 |
| **COM-03** Ocorrências (tipos, comentários, liberação, impedimento) | TELA-092; leitura/resposta TELA-0982 |
| **COM-04** Fotos com dupla aprovação (DF-3) + consentimento | TELA-093 (fila/aprovação); galeria TELA-0983; upload TELA-0997 |
| **COM-05** Caixa de saída (DF-4, trilha universal, reenvio) | TELA-094 |
| **COM-06** Notificações internas + campanhas push (espelhamento) | TELA-095 (push nativo → PW-020) |
| **COM-07** Templates de e-mail (variáveis, white-label) | TELA-096 |
| **COM-08** Documentos institucionais + porta-arquivos | TELA-0984 (porta-arquivos no aluno TELA-0992) |
| **COM-09** Avaliação institucional | TELA-0985 (relatório staff — referência) |
| **POR-01** Permissões em camadas (atribuição×situação×config; restritivo vence) | Gate em todas as telas de portal; doc 02 §4 |
| **POR-02/POR-03** Portal/app e web do responsável (paridade, mesma API) | TELA-0980..0985 (+ abas-contêiner docs 05/06/07/08) |
| **POR-04** Operação de sala (colaborador) | TELA-0995/0996/0997 (rotina → doc 07) |
| **POR-05** Portal do professor (alocação didática) | TELA-0995/0996/0997 |
| **POR-06** Portal do aluno (por segmento) | TELA-0990/0991/0992 |
| **POR-07** Matriz de configuração dos portais | TELA-097 (`/config/portais`) |
| **POR-08** App (versão mínima, deep links, push nativo) | **Fora do escopo** — PW-020 (sem tela web) |
| **LGP-01** Termo de consentimento (aceite datado) | TELA-097 (consumido por fluxos doc 06) |
| **LGP-02** Termo de uso de imagem (compõe com dupla aprovação) | TELA-097 + condição em TELA-093 |
| **LGP-03** Dados sensíveis e minimização (CPF mascarado, consentimento p/ exportação) | Herdado (doc 02 §8); exportação em doc 10 |
| **DF-3** Dupla aprovação de fotos | TELA-093 (+ TELA-0997) |
| **DF-4** Caixa de saída (log universal) | TELA-094 |
| **PES-02** Atribuições parente×aluno | TELA-0980/0981/0982/0983 (gates por atribuição) |
| **PES-03** Responsável legal nunca perde dados do filho | TELA-0980/0981/097 (exceção fixa, doc 02 §4) |
| **PES-05** Alocação didática habilita portal do professor | TELA-0995 |
| **PIL-05** Aprovação humana (comunicados/fotos) | TELA-090/093/0996/0997 |
| **PIL-06** Impedimentos por canal | Abas financeiras do hub (doc 08); doc 02 §5 |
| **PIL-07** Auditoria de comunicação | TELA-094 (caixa de saída) |
| **RQ-SEG-04** Binários autorizados | TELA-091/093/0983 (PDF/foto por `blob:`) |
| **RQ-SEG-07** Exportação de contatos com consentimento | TELA-097 (`consentimento_vigente`); exportação doc 10 |
| **RQ-TOK-04** Tokens de status de domínio (`status.foto.*`, `status.job.*`) | TELA-093/094 e badges da NavSidebar |
| **UI-11/UI-13** RichText+merge-fields, HubAbas | TELA-090/091/092/096/097; hubs TELA-0981/0995 |

**IDs cobertos**: COM-01..09 · POR-01..08 (POR-08 fora do escopo/PW-020) · LGP-01..03 · DF-3 · DF-4 · PES-02/03/05 · PIL-05/06/07 · RQ-SEG-04/07 · RQ-TOK-04 · UI-11/13.

**Lacunas de contrato**: L-091, L-092, L-093, L-096, L-097, L-098, L-099, L-0980 (tabela acima) + pendência de produto **PW-020** (mobile-only). Todas em PENDENCIAS.md.
