# 06 — Telas: Matrícula, Captação e Contratos

> Documento 06 do catálogo de telas do SDD do frontend. Cobre o domínio **Matrícula, Captação e Contratos** (BP doc 02 §2/§4: `ACA-01/02`, `MAT-01..10`, diferencial `DF-2` — requerimentos com workflow + assinatura multi-signatário + implementação automática). Especifica as telas **públicas** (agendamento de visita, ficha de inscrição, matrícula online com termos LGPD) e as **internas** (funil/captação, procedimentos documentais, requerimentos, contratos/assinatura, renovação/promoção em lote).
>
> Fontes funcionais: **BP doc 02 §2/§4** (canônico do *o quê*), **SDD-API doc 03 §2/§4** (services e endpoints internos) e **SDD-API doc 06** (contrato canônico — envelope, idempotência §1.4, paths). Convenções de tela: doc [03 §5](../03-navegacao.md) (template `TELA-xxx`). Componentes: doc [01](../01-design-system.md) (Wizard/Stepper UI-11, RichText com merge-fields, framework de lote). Fundações: doc [02](../02-fundacoes.md) (idempotência em submit sensível §2.3; recursos binários §1.4; LGPD/termos via doc 06 §3.14).
>
> **Regras herdadas** (doc 03 §5, valem sempre, não repetidas em cada ficha): envelope/erros desembrulhados pelo cliente; valores em centavos e datas formatadas só na borda; binários por `fetch` autenticado + `blob:`; os três estados de página (vazio/carregando/erro) obrigatórios; a11y como gate de release; navegabilidade no modo `mock` como critério de pronto.
>
> **Invariantes deste domínio** que toda tela respeita: idempotência (`Idempotency-Key`) em todo submit sensível (TEC-13 / doc 06 §1.4 — renovação, ficha pública, matrícula online); **todo lote passa por simulação antes de processar** (PIL-08/PLT-11 — processar sem simulação registrada → `422 simulacao_obrigatoria`); operação irreversível (finalização de turma) exige confirmação explícita (`confirmo_irreversivel=true`); termos LGPD com **aceite datado por titular** nas telas públicas (RQ-SEG-07); override de impedimento exige justificativa auditada (PIL-06/PIL-07).

---

## Mapa de rotas do domínio

| TELA | Rota | Persona | Padrão |
|---|---|---|---|
| TELA-060 | `/p/visita` | Prospect (público) | Wizard/Formulário |
| TELA-061 | `/p/inscricao` | Prospect (público) | Wizard |
| TELA-062 | `/p/matricula` | Prospect / Responsável legal (público) | Wizard |
| TELA-063 | `/matricula/captacao` | Secretaria, Captação | Lista (kanban/tabela) |
| TELA-0631 | `/matricula/captacao/:id` | Secretaria, Captação | Detalhe/Hub |
| TELA-064 | `/matricula/procedimentos` | Secretaria, Administrador | Lista + Formulário |
| TELA-0641 | `/alunos/:id/documentos` (aba do hub) | Secretaria, Coordenação | Lista/Checklist |
| TELA-065 | `/matricula/requerimentos` | Secretaria, Coordenação | Lista |
| TELA-0651 | `/matricula/requerimentos/novo` | Secretaria | Wizard/Formulário |
| TELA-0652 | `/matricula/requerimentos/:id` | Secretaria, Coordenação | Detalhe/Hub |
| TELA-066 | `/matricula/contratos` | Secretaria, Coordenação | Lista |
| TELA-0661 | `/matricula/contratos/:id` | Secretaria, Coordenação | Detalhe |
| TELA-067 | `/matricula/renovacao/lote` | Secretaria, Coordenação | Wizard de lote |
| TELA-068 | `/matricula/promocao/lote` | Secretaria, Coordenação | Wizard de lote |
| TELA-069 | `/matricula/lotes/:id` | Secretaria, Coordenação | Detalhe (log por item) |
| TELA-0690 | `/config/situacoes-aluno` | Administrador | Lista + Formulário |

---

## TELA-060 — Agendamento de visita (público)

- **Rota**: `/p/visita` — **pública** (tenant pelo subdomínio; sem auth; rate-limit).
- **Persona(s)**: Prospect (família interessada).
- **Padrão de página** (UI-10): Formulário (mini-Wizard de 1–2 passos).
- **Objetivo**: a família solicita uma visita à escola; o envio cria um prospect + interação de agendamento no CRM e dispara e-mail de confirmação (ACA-02).
- **Componentes** (doc 01): `PaginaFormulario` em shell público minimal (sem NavSidebar autenticada; cabeçalho com logomarca/marca do tenant via `GET /api/v1/tema`); `Form/*` (RHF+Zod), `Calendario`/DatePicker para data/horário pretendidos, máscaras de telefone/CPF.
- **Dados/endpoints** (doc 06 / SDD-03 §2): `POST /api/v1/publico/agendamentos-visita` (cria prospect+interação, dispara e-mail). Tema do tenant: `GET /api/v1/tema` (PLT-09).
- **Estados** (RQ-UI): vazio — n/a (formulário sempre presente); carregando — submit com botão em _loading_; erro — `<EstadoErro>` para falha de envio + erro de validação por `campo`; **sucesso** — tela de confirmação ("recebemos seu pedido, enviamos um e-mail de confirmação"); **duplicidade** — alerta informativo quando a API detecta prospect ativo com o mesmo CPF/e-mail (ACA-02), sem bloquear.
- **Ações & permissões** (POR-01): pública; nenhuma permissão. Sem PII em URL.
- **Regras de UX**: máscara de telefone/CPF; campos de unidade/agrupamento pretendidos e "por nascer" (gestação — ACA-01) conforme o form-builder da escola; **idempotência** no submit (`Idempotency-Key` por tentativa — doc 06 §1.4) evita duplo agendamento; honeypot/anti-spam de borda; nenhum dado persistido em `localStorage`.
- **a11y** (RQ-A11Y): todos os campos com rótulo; foco inicial no primeiro campo; mensagem de sucesso anunciada (`aria-live`); DatePicker navegável por teclado.
- **Mock-first** (ADR-W-002): cenários — envio com sucesso; erro 422 de validação (campo); alerta de duplicidade; falha de rede (retry seguro por idempotência). Navegável sem API.
- **Rastreabilidade**: BP `ACA-02`, `UI-11`, `RQ-SEG-07` (parcial — captação exibe termos quando coleta contato); endpoints doc 06 §1.4; SDD-API doc 03 §2 (`POST /publico/agendamentos-visita`).

---

## TELA-061 — Ficha de inscrição pública (público)

- **Rota**: `/p/inscricao` — **pública** (tenant pelo subdomínio; rate-limit; `Idempotency-Key` obrigatória).
- **Persona(s)**: Prospect.
- **Padrão de página** (UI-10): **Wizard** com Stepper (UI-11), etapas configuráveis pela escola (form-builder por tenant — MAT-03).
- **Objetivo**: a família preenche a ficha de inscrição da escola (dados do aluno, responsáveis, contato), aceita os termos LGPD e submete — gerando/atualizando um prospect ou pré-matrícula conforme a configuração da escola.
- **Componentes** (doc 01): `PaginaWizard`/`Wizard` (passos navegáveis, validação por passo, _draft_ recuperável em memória — nunca PII em `localStorage`, doc 02 §1.1, resumo final); `Form/*`; bloco de **Termos LGPD** com `RichText` somente-leitura (consentimento + uso de imagem) e checkbox de aceite por titular.
- **Dados/endpoints** (doc 06 / SDD-03 §4): `POST /api/v1/publico/fichas-inscricao` (`Idempotency-Key` obrigatória — doc 06 §1.4). Termos: `GET /api/v1/termos/vigente` (texto vigente) e `POST /api/v1/termos/{id}/aceites` (registra aceite datado — doc 06 §3.14 / RQ-SEG-07); a vinculação do aceite à submissão segue o que a API expor (ver Lacunas). Tema: `GET /api/v1/tema`.
- **Estados** (RQ-UI): vazio — n/a; carregando — _skeleton_ de passo enquanto carrega a definição do form-builder + termos; erro — `<EstadoErro>` (falha ao carregar definição/termos; falha de submit); **sucesso** — confirmação com próximos passos.
- **Ações & permissões** (POR-01): pública. O **aceite dos termos é obrigatório** para avançar do passo de consentimento (RQ-SEG-07); registrado com data/hora por titular.
- **Regras de UX**: passos definidos pelo form-builder da escola (campos dinâmicos validados por schema); **aceite LGPD datado por titular** antes do envio; **idempotência** garante que reenvio/duplo-clique não duplica a inscrição; resumo final antes de submeter; máscaras (CPF/CNPJ, telefone, CEP com lookup na borda — INT-08).
- **a11y** (RQ-A11Y): Stepper com `aria-current` no passo ativo; cada campo rotulado; erro por passo lido ao foco; texto dos termos em região rolável com rótulo.
- **Mock-first** (ADR-W-002): cenários — definição de form-builder com N passos; submissão idempotente bem-sucedida; reenvio com mesma chave devolve a resposta original (sem duplicar); 422 de validação; termo indisponível. Navegável sem API.
- **Rastreabilidade**: BP `MAT-03` (etapa ficha pública), `RQ-SEG-07`, `UI-11`, `PIL-14`; endpoints doc 06 §1.4 (idempotência ficha pública), §3.14 (termos); SDD-API doc 03 §4 (`MatriculaOnlineService`).

---

## TELA-062 — Matrícula online (wizard público)

- **Rota**: `/p/matricula` — **pública** (prospect) **ou** autenticada (`responsavel_legal`); tenant pelo subdomínio; `Idempotency-Key` obrigatória.
- **Persona(s)**: Prospect / Responsável legal.
- **Padrão de página** (UI-10): **Wizard multi-etapa** com Stepper (UI-11). Etapas configuráveis (MAT-03): dados do aluno · responsáveis (papéis legal/financeiro/pedagógico) · ficha médica · seleção de plano/forma de pagamento · serviços adicionais · **termos LGPD** · revisão.
- **Objetivo**: a família realiza a matrícula online self-service de ponta a ponta; a submissão dispara a conversão (pessoa+aluno+atendimento+responsáveis+financeiro em transação única, enturmação em situação seed *pré-matrícula*, convites de acesso enfileirados — F1 do SDD-03 §9).
- **Componentes** (doc 01): `PaginaWizard`/`Wizard` (validação por passo, _draft_ recuperável, resumo final); `Form/*` com máscaras (CPF/CNPJ, moeda em **centavos**, telefone, CEP); bloco **Termos LGPD** (`RichText` somente-leitura + checkbox de aceite datado por titular); `BadgeStatus` para o resultado (pré-matrícula).
- **Dados/endpoints** (doc 06 / SDD-03 §4): `POST /api/v1/matriculas-online` (`Idempotency-Key` obrigatória — doc 06 §1.4). Termos: `GET /api/v1/termos/vigente` + `POST /api/v1/termos/{id}/aceites` (aceite datado — RQ-SEG-07). Catálogos de apoio (planos/serviços/agrupamento por nascimento): pelo que o form-builder/contrato expõe (ver Lacunas). Tema: `GET /api/v1/tema`.
- **Estados** (RQ-UI): vazio — n/a; carregando — _skeleton_ por passo (definição de etapas, planos, termos); erro — `<EstadoErro>` por passo + validação por `campo`; **sucesso** — confirmação com a situação *pré-matrícula*, próximos passos (procedimentos documentais pendentes, contrato a assinar/pagar) e aviso de e-mail de convite.
- **Ações & permissões** (POR-01): pública/`responsavel_legal`. Aceite LGPD **obrigatório** (consentimento + uso de imagem) com data/hora por titular antes da revisão final.
- **Regras de UX**: **simulação/cálculo de valores** dos planos exibido em centavos antes de confirmar; **idempotência** no submit final (duplo-clique/retry seguro — TEC-13); resumo final com tudo o que será criado; nenhum PII persistido em `localStorage`; o resultado é *pré-matrícula* — a **efetivação** depende do gatilho configurado pela escola (assinatura, pagamento da pré-matrícula, ou ambos — MAT-04), exibido como pendência, não concluído aqui.
- **a11y** (RQ-A11Y): Stepper acessível; foco gerenciado entre passos; erros por passo anunciados; termos em região rolável rotulada; botões de avançar/voltar com nomes claros.
- **Mock-first** (ADR-W-002): cenários — fluxo completo até *pré-matrícula*; reenvio idempotente (devolve resposta original); 422 de regra (ex.: agrupamento incompatível com a data de nascimento — invariante 2); termo indisponível; plano sem vaga. Navegável sem API.
- **Rastreabilidade**: BP `MAT-03`/`MAT-04`, `RQ-SEG-07`, `UI-11`, `PIL-14`; endpoints doc 06 §1.4 (idempotência matrícula online), §3.14 (termos); SDD-API doc 03 §4 (`MatriculaOnlineService`, fluxo F1) / §9.

---

## TELA-063 — Funil de captação (kanban/lista de prospects)

- **Rota**: `/matricula/captacao` — `<RotaPorPerfil acao="captacao">` (módulo `captacao`).
- **Persona(s)**: Secretaria, Vendedor de captação.
- **Padrão de página** (UI-10): **Lista** com dois modos de exibição — **kanban por status** (novo · em contato · proposta · matriculado · desistência) e **tabela** (`DataTable`). Modo na URL.
- **Objetivo**: operar o funil comercial: visualizar prospects por estágio, mover entre status, inativar com motivo, registrar interações e converter em matrícula (ACA-01/02).
- **Componentes** (doc 01): `Tabs` (kanban/tabela); `DataTable` (busca, filtros por status/unidade/agrupamento/ano na URL, paginação server-side, linha clicável); colunas kanban com cartões arrastáveis; `BadgeStatus` de estágio; `KpiCard` de funil (ganhas/perdidas) no topo (ContextBar/dashboard).
- **Dados/endpoints** (SDD-03 §2): `GET /api/v1/prospects?status=&unidade=&agrupamento=&ano=&pagina=`; `PATCH /api/v1/prospects/{id}` (move de status); `POST /api/v1/prospects/{id}/inativacoes` (inativação motivada). KPIs do funil: agregadores PLT-16 (ver Lacunas para o path do indicador).
- **Estados** (RQ-UI): vazio — `<EstadoVazio>` "nenhum prospect neste filtro" + ação "novo prospect"; carregando — _skeleton_ de colunas kanban / linhas de tabela; erro — `<EstadoErro>` com retry.
- **Ações & permissões** (POR-01): criar/editar prospect, mover status, inativar — `colaborador:modulo=captacao`; **converter em matrícula** abre o wizard interno de matrícula (delega ao fluxo de `/p/matricula` em contexto autenticado ou ao hub do aluno). Inativação exige **motivo** (cadastro auxiliar PLT-19).
- **Regras de UX**: mover cartão no kanban dispara `PATCH` de status com confirmação otimista + rollback em erro; inativação abre modal com motivo obrigatório; alerta de duplicidade ao detectar prospect ativo com mesmo CPF/e-mail; filtros e estágio na _query string_.
- **a11y** (RQ-A11Y): kanban operável por teclado (mover cartão por menu/atalho, não só drag); colunas como regiões rotuladas; status anunciado ao mover; `DataTable` com cabeçalhos associados.
- **Mock-first** (ADR-W-002): cenários — funil populado nos 5 estágios; lista vazia; erro ao mover (rollback); inativação com motivo; duplicidade. Navegável sem API.
- **Rastreabilidade**: BP `ACA-01`/`ACA-02`, `UI-10`, `PLT-16` (KPIs de funil); endpoints SDD-API doc 03 §2.

---

## TELA-0631 — Prospect: detalhe e interações

- **Rota**: `/matricula/captacao/:id` — `<RotaPorPerfil acao="captacao">`.
- **Persona(s)**: Secretaria, Vendedor de captação.
- **Padrão de página** (UI-10): **Detalhe/Hub** com abas (dados do prospect · interações/timeline · conversão).
- **Objetivo**: ver e editar o prospect, registrar interações e agendamentos, acompanhar o histórico e disparar a conversão em matrícula.
- **Componentes** (doc 01): `HubAbas`; `Timeline` de interações; `Form/*` para edição; `BadgeStatus` de estágio; botão de **WhatsApp do consultor** (registra a interação no CRM — ACA-02; o disparo é manual, sem integração na v1).
- **Dados/endpoints** (SDD-03 §2): `GET/PATCH /api/v1/prospects/{id}`; `GET/POST /api/v1/prospects/{id}/interacoes`; `POST /api/v1/prospects/{id}/inativacoes`. Conversão → wizard de matrícula (TELA-062 em contexto autenticado).
- **Estados** (RQ-UI): vazio — aba de interações sem registros (`<EstadoVazio>` + "registrar interação"); carregando — _skeleton_ de abas; erro — `<EstadoErro>` por aba.
- **Ações & permissões** (POR-01): editar/interagir/inativar/converter — `colaborador:modulo=captacao`. Interação registra tipo, data/hora, anexos, próximo contato; status derivado (pendente/atrasada/concluída).
- **Regras de UX**: próximo contato alimenta a rotina Funil (interações atrasadas destacadas em âmbar); anexos por recurso binário autenticado; CPF mascarado na consulta (RQ-SEG-05).
- **a11y** (RQ-A11Y): abas com `aria-controls`; timeline como lista semântica; foco preservado ao registrar interação.
- **Mock-first** (ADR-W-002): cenários — prospect com várias interações; sem interações; interação atrasada; conversão. Navegável sem API.
- **Rastreabilidade**: BP `ACA-01`/`ACA-02`, `UI-13`, `PIL-07` (auditoria de interação); endpoints SDD-API doc 03 §2.

---

## TELA-064 — Procedimentos documentais (configuração do checklist)

- **Rota**: `/matricula/procedimentos` — `<RotaPorPerfil acao="matricula">` (config: secretaria/administrador).
- **Persona(s)**: Secretaria, Administrador.
- **Padrão de página** (UI-10): **Lista** (`DataTable`) + **Formulário** de edição.
- **Objetivo**: configurar o checklist documental de matrícula por **série/agrupamento × período** (ex.: carteira de vacinação, laudos, fotos) com obrigatoriedade e prazo de entrega — alimenta a pendência (PDM) e os impedimentos (MAT-03 etapa 3).
- **Componentes** (doc 01): `DataTable` de itens do checklist (documento, escopo série/agrupamento/período, obrigatório?, prazo); `Form/*` de criação/edição; `Switch` para obrigatoriedade; DatePicker/oferta de prazo (dias).
- **Dados/endpoints** (SDD-03 §4): `GET/POST /api/v1/procedimentos-matricula` (config — `colaborador:modulo=matricula`). PATCH/DELETE por item conforme o contrato expõe (ver Lacunas).
- **Estados** (RQ-UI): vazio — `<EstadoVazio>` "nenhum procedimento configurado" + ação criar; carregando — _skeleton_ de tabela; erro — `<EstadoErro>` com retry.
- **Ações & permissões** (POR-01): criar/editar/remover procedimento — `colaborador:modulo=matricula`. Definir obrigatoriedade e prazo por item.
- **Regras de UX**: a obrigatoriedade + prazo de um item ativo passa a gerar pendência documental nas matrículas do escopo (PDM → impedimento PIL-06); item somente é por escopo (série/agrupamento × período), não por aluno.
- **a11y** (RQ-A11Y): `Switch` rotulado; tabela com cabeçalhos; formulário com erros por `campo`.
- **Mock-first** (ADR-W-002): cenários — checklist com itens obrigatórios e opcionais; vazio; erro de validação (prazo inválido). Navegável sem API.
- **Rastreabilidade**: BP `MAT-03` (procedimentos), `PIL-06` (impedimento PDM); endpoints SDD-API doc 03 §4 (`ProcedimentoMatriculaService`).

---

## TELA-0641 — Documentos do aluno (checklist de pendências e upload)

- **Rota**: `/alunos/:id/documentos` — **aba do Hub 360° do aluno** (doc 05); `<RotaPrivada>` + autorização por vínculo.
- **Persona(s)**: Secretaria, Coordenação; **upload** também pelo responsável (atribuição `dados`) no portal (doc 09).
- **Padrão de página** (UI-10): **Lista/Checklist** dentro do `HubAbas` do aluno.
- **Objetivo**: ver as pendências documentais do aluno (do checklist da TELA-064), seu status (pendente/entregue), prazo e obrigatoriedade, e fazer upload do documento.
- **Componentes** (doc 01): `DataTable`/lista de pendências com `BadgeStatus` (pendente/entregue/atrasado); upload por componente de arquivo (multipart, recurso binário autenticado — doc 02 §1.4); `Progress` de upload; alerta de impedimento (PDM) quando há pendência obrigatória ativa.
- **Dados/endpoints** (SDD-03 §4): `GET /api/v1/alunos/{id}/pendencias-documentais`; `POST /api/v1/alunos/{id}/pendencias-documentais/{id}/entregas` (upload da entrega — `parente:atribuicao=dados` ou colaborador). Impedimentos do aluno: `GET /api/v1/alunos/{id}/impedimentos` (doc 06 §3.14).
- **Estados** (RQ-UI): vazio — `<EstadoVazio>` "nenhuma pendência documental"; carregando — _skeleton_ de lista; erro — `<EstadoErro>` (falha de upload com retry).
- **Ações & permissões** (POR-01): entregar documento — secretaria/coordenação ou responsável (`atribuicao=dados`); o **responsável legal nunca perde acesso** aos dados do próprio filho (PES-03, regra fixa, doc 02 §4).
- **Regras de UX**: pendência **obrigatória** vencida exibe badge de impedimento e o disclaimer legal quando o canal estiver bloqueado (PIL-06); prazo formatado na borda; arquivo exibido por `blob:` (nunca `<img src>` por ID — RQ-SEG-04).
- **a11y** (RQ-A11Y): upload acionável por teclado; `Progress` com `aria`; status de cada item lido.
- **Mock-first** (ADR-W-002): cenários — aluno com pendência obrigatória vencida (impedimento ativo); tudo entregue; upload com erro/retry; item opcional. Navegável sem API.
- **Rastreabilidade**: BP `MAT-03`, `PIL-06`, `PES-03`; endpoints SDD-API doc 03 §4 + doc 06 §3.14 (impedimentos).

---

## TELA-065 — Requerimentos (lista e painéis por status — DF-2)

- **Rota**: `/matricula/requerimentos` — `<RotaPorPerfil acao="matricula">`.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Lista** (`DataTable`) com filtro por status na URL, materializando os painéis do MAT-06: em aberto · aguardando assinatura · aguardando implementação · aprovados · reprovados.
- **Objetivo**: acompanhar todos os requerimentos (solicitações formais sobre matrícula/atendimento) ao longo do workflow canônico até a **implementação automática na data prevista** (DF-2).
- **Componentes** (doc 01): `DataTable` (busca por aluno/tipo, filtros por status/tipo/período na URL, paginação server-side, linha clicável, ações em lote opcionais); `BadgeStatus` com os tokens `status.requerimento.*` (`em_analise`/`aprovado`/`assinatura`/`implementado` — doc 01 §1.3); `Tabs` por painel.
- **Dados/endpoints** (SDD-03 §4 / doc 06): `GET /api/v1/requerimentos?status=&tipo=&aluno=&pagina=` (filtros alimentam os painéis). Tipos seed (MAT-06): contrato de serviços, alteração de permanência, alteração de turno/horário, cancelamento de serviços, contratação de serviços, solicitação de documentos, alteração de turma, renovação de matrícula.
- **Estados** (RQ-UI): vazio — `<EstadoVazio>` por painel ("nenhum requerimento em aberto"); carregando — _skeleton_ de tabela; erro — `<EstadoErro>` com retry.
- **Ações & permissões** (POR-01): listar — `colaborador:modulo=matricula`. Criar abre TELA-0651; aprovar/negar a partir do detalhe (coordenação).
- **Regras de UX**: o workflow é **0 em aberto → 1 aprovado → 3 aguardando assinatura → 4 assinado → implementado** (com 2 negado e 5 cancelado/finalizado); cada painel é um filtro de status na URL; **data de implementação** ("a partir de") visível na linha; itens com `data_implementacao <= hoje` em status assinado destacados (aguardando rotina).
- **a11y** (RQ-A11Y): `Tabs` de painel acessíveis; tabela com cabeçalhos; status com rótulo textual além de cor.
- **Mock-first** (ADR-W-002): cenários — requerimentos em cada status; painel vazio; requerimento aguardando implementação com data passada. Navegável sem API.
- **Rastreabilidade**: BP `MAT-06` (DF-2), `UI-10`, `PIL-14`; tokens doc 01 §1.3 (`status.requerimento.*`); endpoints SDD-API doc 03 §4.

---

## TELA-0651 — Novo requerimento (formulário dinâmico por tipo)

- **Rota**: `/matricula/requerimentos/novo` — `<RotaPorPerfil acao="matricula">` (ou `parente:atribuicao=dados` para criar p/ próprio filho).
- **Persona(s)**: Secretaria; Responsável (para o próprio filho).
- **Padrão de página** (UI-10): **Wizard/Formulário** com formulário **dinâmico por tipo** de requerimento.
- **Objetivo**: criar um requerimento escolhendo o tipo (8 seeds — MAT-06), preenchendo os dados específicos do tipo (JSONB validado por schema) e a **data de implementação** ("a partir de").
- **Componentes** (doc 01): `Wizard` (tipo → dados específicos → revisão); `Form/*` cujos campos mudam por tipo (ex.: alteração de turma exige turma destino; alteração de permanência exige nova permanência); DatePicker para a data de implementação; `RichText` para justificativa quando aplicável.
- **Dados/endpoints** (SDD-03 §4): `POST /api/v1/requerimentos` (cria em status *0 em aberto*; formulário dinâmico por tipo). Catálogos de destino (turmas/serviços/permanências) pelos endpoints de estrutura/matrícula (doc 03 §3/§4).
- **Estados** (RQ-UI): vazio — n/a; carregando — _skeleton_ do schema do tipo; erro — validação por `campo`; **sucesso** — leva ao detalhe (TELA-0652).
- **Ações & permissões** (POR-01): criar — `colaborador:modulo=matricula` ou `parente:atribuicao=dados` (só para o próprio filho). A criação **não** aprova: nasce em aberto.
- **Regras de UX**: campos do passo de dados variam pelo tipo (schema por tipo); a **data de implementação** é a base da implementação automática (DF-2) — destacada e validada (não pode ser retroativa conforme regra da API); resumo antes de criar.
- **a11y** (RQ-A11Y): Stepper acessível; campos dinâmicos rotulados; erro por passo lido.
- **Mock-first** (ADR-W-002): cenários — cada tipo com seu schema; 422 de campo; data inválida. Navegável sem API.
- **Rastreabilidade**: BP `MAT-06`, `UI-11`, `PIL-14`; endpoints SDD-API doc 03 §4 (`RequerimentoService`).

---

## TELA-0652 — Requerimento: detalhe, aprovação e assinatura (DF-2)

- **Rota**: `/matricula/requerimentos/:id` — `<RotaPorPerfil acao="matricula">`; **aprovar/negar** exige coordenação.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Detalhe/Hub** com abas (dados · workflow/timeline · documento/assinatura).
- **Objetivo**: conduzir o requerimento pelo workflow — aprovar/negar com motivo, acompanhar a assinatura eletrônica (quando contratual) e a implementação automática na data prevista (DF-2).
- **Componentes** (doc 01): `HubAbas`; `Timeline` do workflow (`status.requerimento.*`); `Form/*` de aprovação/negação (motivo); painel de **assinatura multi-signatário** (lista de signatários com seus estados — responsável, representante da escola, testemunhas) reaproveitando o componente de contrato (TELA-0661); `BadgeStatus`.
- **Dados/endpoints** (SDD-03 §4): `GET /api/v1/requerimentos/{id}`; `POST /api/v1/requerimentos/{id}/transicoes` (body `{status_destino, motivo}`; transições fora do workflow → `422`). Para requerimentos contratuais, a assinatura é conduzida pelo `ContratoService` (TELA-066/0661) e o status reflete `contrato.assinado`.
- **Estados** (RQ-UI): vazio — n/a; carregando — _skeleton_ de abas; erro — `<EstadoErro>` (transição inválida → 422 com mensagem do `codigo`).
- **Ações & permissões** (POR-01): **aprovar/negar** — coordenação (`colaborador:modulo=matricula`); a transição é a única forma de mudar status (proibido setter de estado puro — doc 06 §1.2). Implementação ocorre **automaticamente** na `data_implementacao` pela rotina Matrícula (F2) — a tela **não** tem botão de "implementar"; apenas acompanha.
- **Regras de UX**: negação exige **motivo**; transições respeitam o workflow canônico (UI bloqueia destinos inválidos, mas a API é a barreira real); o status *implementado* aparece após a rotina rodar (recálculo financeiro incluído — invariante 12); para alteração de turma, a ocupação projetada da turma destino já conta o requerimento status 4 (invariante 4) — exibido como nota.
- **a11y** (RQ-A11Y): abas acessíveis; timeline como lista; ação de aprovar/negar com confirmação e foco gerenciado; estado anunciado.
- **Mock-first** (ADR-W-002): cenários — em aberto (aprovar/negar disponíveis); aguardando assinatura (signatários parciais); assinado aguardando implementação (data futura/passada); implementado; transição inválida → 422. Navegável sem API.
- **Rastreabilidade**: BP `MAT-06` (DF-2, implementação automática), `PIL-05` (aprovação humana), `PIL-07` (auditoria), `UI-13`; tokens doc 01 §1.3; endpoints SDD-API doc 03 §4.

---

## TELA-066 — Contratos (lista e status de assinatura)

- **Rota**: `/matricula/contratos` — `<RotaPorPerfil acao="matricula">`.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Lista** (`DataTable`) com filtro por status na URL.
- **Objetivo**: acompanhar os contratos gerados, seu status de assinatura (não enviado · aguardando assinatura · parcialmente assinado · assinado · cancelado por SLA) e disparar reenvios; é o painel de "contratos não assinados" (APRIMORADO — MAT-04/05).
- **Componentes** (doc 01): `DataTable` (busca por aluno/responsável, filtros por status/período na URL, paginação server-side, linha clicável, ações em lote para reenvio); `BadgeStatus` de status de assinatura; indicador de **SLA de assinatura** (alerta âmbar ao se aproximar do prazo; vermelho ao vencer — cancelamento automático por rotina Contratos, parâmetro, *14 dias (exemplo)*).
- **Dados/endpoints** (SDD-03 §4): `GET /api/v1/contratos?status=&aluno=&pagina=`; `POST /api/v1/contratos/{id}/reenvios` (reenvio ao conector de assinatura). Geração: `POST /api/v1/contratos` (gera PDF no worker — ver TELA-0651/fluxo). Conector abstrato Autentique/Clicksign (doc 07).
- **Estados** (RQ-UI): vazio — `<EstadoVazio>` "nenhum contrato neste filtro"; carregando — _skeleton_ de tabela; erro — `<EstadoErro>` com retry.
- **Ações & permissões** (POR-01): listar/reenviar — `colaborador:modulo=matricula`; gerar contrato (a partir do requerimento contratual). O **marcar assinado é automático** (webhook/verificação periódica — rotina Contratos) — não há ação manual de "marcar assinado".
- **Regras de UX**: status reflete eventos do conector (`contrato.assinado`); SLA visível com alertas; reenvio é ação idempotente de domínio (recurso-evento `/reenvios`); valores e datas formatados na borda.
- **a11y** (RQ-A11Y): tabela com cabeçalhos; SLA comunicado por texto além de cor; ação de reenvio com confirmação.
- **Mock-first** (ADR-W-002): cenários — contrato aguardando assinatura (SLA distante/próximo/vencido); parcialmente assinado; assinado; cancelado por SLA; reenvio. Navegável sem API.
- **Rastreabilidade**: BP `MAT-04`/`MAT-05`, `UI-10`, `PIL-05`; endpoints SDD-API doc 03 §4 (`ContratoService`, `EfetivacaoService`) + doc 07 (conector); webhook doc 06 §5.

---

## TELA-0661 — Contrato: detalhe, geração (merge-fields) e signatários

- **Rota**: `/matricula/contratos/:id` — `<RotaPorPerfil acao="matricula">`; **PDF** também acessível ao `responsavel_legal` signatário.
- **Persona(s)**: Secretaria, Coordenação; visualização do PDF pelo responsável signatário.
- **Padrão de página** (UI-10): **Detalhe** com pré-visualização e painel de signatários.
- **Objetivo**: ver o contrato gerado (PDF via merge-fields com dados do aluno/responsáveis/serviços/valores), a lista de **signatários multi** com seus estados, eventos de assinatura e disparar reenvio.
- **Componentes** (doc 01): visualizador de PDF por `blob:` (recurso binário autenticado — doc 02 §1.4); painel de signatários (responsável, representante da escola, testemunhas — cada um com `BadgeStatus` assinou/pendente); `Timeline` de eventos do conector; botão de reenvio. **Edição de template** de contrato (merge-fields) usa o `RichText` (UI-11) — ver Lacunas para o endpoint de template.
- **Dados/endpoints** (SDD-03 §4): `GET /api/v1/contratos/{id}` (dados/signatários/eventos — ver Lacunas se o GET de detalhe não estiver explícito); `GET /api/v1/contratos/{id}/arquivo` (PDF binário autenticado — `responsavel_legal` signatário também); `POST /api/v1/contratos/{id}/reenvios`. Conector Autentique/Clicksign (doc 07); status de eventos via webhook (doc 06 §5).
- **Estados** (RQ-UI): vazio — n/a; carregando — _skeleton_ do visualizador + painel de signatários; erro — `<EstadoErro>` (falha ao carregar PDF/eventos).
- **Ações & permissões** (POR-01): ver/baixar PDF — secretaria/coordenação e responsável signatário (vínculo verificado pela API); reenviar — `colaborador:modulo=matricula`. Credencial de assinatura por colaborador signatário (assina como representante/testemunha — PES-04, gerida na API).
- **Regras de UX**: PDF servido por `fetch` autenticado + `blob:` (nunca `<img/iframe src>` por ID — RQ-SEG-04); cada signatário mostra estado e data de assinatura; o status de assinado é atualizado por evento, não por ação manual; merge-fields do template são do contexto do contrato (aluno/responsáveis/serviços/valores em centavos).
- **a11y** (RQ-A11Y): visualizador com alternativa de download; lista de signatários semântica; estados com rótulo textual.
- **Mock-first** (ADR-W-002): cenários — contrato com 1 de 3 signatários assinado; todos assinados; reenvio; falha ao carregar PDF. Navegável sem API.
- **Rastreabilidade**: BP `MAT-05` (assinatura eletrônica multi-signatário), `RQ-SEG-04`, `UI-11` (RichText merge-fields), `PIL-07`; endpoints SDD-API doc 03 §4 + doc 06 §5/§3.14; doc 07 (conector).

---

## TELA-067 — Renovação de matrícula em lote (framework PLT-11)

- **Rota**: `/matricula/renovacao/lote` — `<RotaPorPerfil acao="matricula">`.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Wizard de lote** com Stepper (UI-11), seguindo o framework **filtrar → editar → simular → processar** (PLT-11/PIL-08).
- **Objetivo**: processar a renovação anual de matrículas em lote — projetar o novo atendimento (próximo período/série/agrupamento via PIL-11, serviços e valores do novo ano), **simular** e então processar, gerando requerimentos de renovação e novas enturmações em *pré-matrícula* (MAT-08, fluxo F3).
- **Componentes** (doc 01): `Wizard` com 4 passos: **(1) Filtrar** — `DataTable` com seleção multi de enturmações elegíveis (filtros por turma/série/situação/impedidos na URL); **(2) Editar** — parâmetros do lote (período destino, ajustes de serviços); **(3) Simular** (obrigatório) — resultado por item com alertas (ex.: serviço inexistente na turma destino), valores em centavos; **(4) Processar** — confirmação + envio. `Progress` da fila; `BadgeStatus` (`status.job.*`).
- **Dados/endpoints** (SDD-03 §4 / doc 06): `POST /api/v1/renovacoes/lotes/simulacoes` (gera a simulação, retorna `job_id`/resultado por item); `POST /api/v1/renovacoes/lotes` (`Idempotency-Key`; **processar sem simulação registrada → `422 simulacao_obrigatoria`**). Acompanhamento do lote: TELA-069.
- **Estados** (RQ-UI): vazio — passo de filtro sem elegíveis (`<EstadoVazio>`); carregando — _skeleton_/`Progress` durante simulação e processamento; erro — `<EstadoErro>` (simulação/processo falho com retry).
- **Ações & permissões** (POR-01): simular/processar — `colaborador:modulo=matricula`. **A simulação é obrigatória antes de processar** (guarda PLT-11 — sem simulação, o botão Processar fica desabilitado e a API rejeita com 422).
- **Regras de UX**: **passo de simulação não-pulável**; o passo Processar mostra o resumo da simulação e exige confirmação explícita; **idempotência** no submit de processamento (TEC-13 — retry seguro, não duplica); alertas de serviço inexistente destacados antes de processar; valores do novo ano em centavos.
- **a11y** (RQ-A11Y): Stepper com `aria-current`; resultado da simulação como tabela rotulada; `Progress` com `aria`; confirmação final com foco gerenciado.
- **Mock-first** (ADR-W-002): cenários — lote com itens elegíveis; simulação com alertas (serviço inexistente); tentativa de processar sem simular (bloqueada na UI + 422 mock); processamento com sucesso/itens em erro; reenvio idempotente. Navegável sem API.
- **Rastreabilidade**: BP `MAT-08`, `PLT-11`/`PIL-08`, `UI-11`, invariante 15; endpoints SDD-API doc 03 §4 + doc 06 §1.4 (idempotência renovação).

---

## TELA-068 — Promoção e finalização em lote (framework PLT-11)

- **Rota**: `/matricula/promocao/lote` — `<RotaPorPerfil acao="matricula">`.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Wizard de lote** (filtrar → editar → **simular** → processar), com sub-modos: **promoção origem→destino**, **finalização de turmas (irreversível)** e **inativação de enturmações em lote** (MAT-09).
- **Objetivo**: promover alunos entre séries em lote (filtro por situação e por impedidos/não impedidos, situação de destino), finalizar turmas (gera histórico — AVA-09) e inativar enturmações — sempre com simulação prévia.
- **Componentes** (doc 01): `Wizard` (filtro com `DataTable` multi-seleção · edição de parâmetros — série/situação destino · **simulação obrigatória** com resultado por item · processar); `Progress`/`BadgeStatus` (`status.job.*`); **modal de confirmação de irreversibilidade** para finalização (`confirmo_irreversivel`).
- **Dados/endpoints** (SDD-03 §4): `POST /api/v1/promocoes/lotes/simulacoes` · `POST /api/v1/promocoes/lotes`; `POST /api/v1/turmas/finalizacoes/lotes/simulacoes` · `POST /api/v1/turmas/finalizacoes/lotes` (exige `confirmo_irreversivel=true`). Inativação de enturmações em lote pelo mesmo framework (ver Lacunas para o path explícito). Acompanhamento: TELA-069.
- **Estados** (RQ-UI): vazio — filtro sem itens; carregando — `Progress` de simulação/processo; erro — `<EstadoErro>` (item em erro consultável no log).
- **Ações & permissões** (POR-01): simular/processar — `colaborador:modulo=matricula`. **Finalização de turma é irreversível** (invariante 10): exige confirmação explícita `confirmo_irreversivel=true` num modal dedicado, com aviso de que dispara a geração de histórico e não tem operação inversa.
- **Regras de UX**: **simulação obrigatória** antes de processar (PLT-11 — guarda + 422); finalização exige **dupla confirmação** (checkbox de irreversível + botão de confirmação no modal); idempotência no processamento; filtro de impedidos/não impedidos visível; promoção usa o encadeamento `próxima série` (PIL-11).
- **a11y** (RQ-A11Y): Stepper acessível; modal de irreversível com foco preso e aviso lido (`aria-describedby`); resultado da simulação tabelado; confirmação clara.
- **Mock-first** (ADR-W-002): cenários — promoção com impedidos filtrados; finalização irreversível (confirmação obrigatória); inativação em lote; processar sem simular (bloqueado + 422); itens em erro no log. Navegável sem API.
- **Rastreabilidade**: BP `MAT-09`, `PLT-11`/`PIL-08`, invariantes 10 e 15, `UI-11`; endpoints SDD-API doc 03 §4.

---

## TELA-069 — Acompanhamento de lote (fila e log por item — PLT-12)

- **Rota**: `/matricula/lotes/:id` — `<RotaPorPerfil acao="matricula">`.
- **Persona(s)**: Secretaria, Coordenação.
- **Padrão de página** (UI-10): **Detalhe** com fila assíncrona visível e **log por item**.
- **Objetivo**: acompanhar o estado de um lote (renovação/promoção/finalização) processado de forma assíncrona, com progresso, resultado por item e retry de itens em erro (PLT-12 — fila visível, log por item, retry).
- **Componentes** (doc 01): `Progress` da fila; `DataTable` de itens com `BadgeStatus` (`status.job.inserido`/`processando`/`concluido`/`erro` — doc 01 §1.3); detalhe de erro por item; ação de retry por item/lote.
- **Dados/endpoints** (doc 06 / SDD-03): `GET` de estado e log por item do lote. **[LACUNA]** o doc 06 expõe `GET /api/publica/v1/lotes/{id}` para a **API pública**; os lotes **internos** (renovação/promoção/finalização/importação) retornam `job_id` mas o catálogo do app **não define** o path de consulta de estado/log por item — ver "Lacunas de contrato".
- **Estados** (RQ-UI): vazio — n/a (lote sempre tem itens); carregando — _skeleton_ + `Progress`; erro — `<EstadoErro>` (falha ao consultar o lote).
- **Ações & permissões** (POR-01): consultar/retry — `colaborador:modulo=matricula`. Retry de item em erro é seguro (idempotência por referência de negócio — doc 06 §1.4b).
- **Regras de UX**: polling/refresh do estado enquanto `processando`; cada item mostra resultado e mensagem de erro do `codigo`; falha de um item não bloqueia os demais (log por item — F2/F3); retry não reprocessa itens já concluídos (no-op idempotente).
- **a11y** (RQ-A11Y): `Progress` com `aria`; atualização de status anunciada (`aria-live` discreto); tabela rotulada.
- **Mock-first** (ADR-W-002): cenários — lote processando; concluído com itens em erro; retry de item; todos concluídos. Navegável sem API.
- **Rastreabilidade**: BP `PLT-12` (fila/log por item), `PIL-08`; endpoints doc 06 §4 (`/lotes/{id}` público — referência) + **[LACUNA]** path interno.

---

## TELA-0690 — Situações do aluno (meta-modelo PIL-04 — seeds protegidos)

- **Rota**: `/config/situacoes-aluno` — `<RotaPorPerfil acao="estrutura">` (Administrador).
- **Persona(s)**: Administrador.
- **Padrão de página** (UI-10): **Lista** (`DataTable`) + **Formulário** de edição.
- **Objetivo**: configurar o cadastro de "situação do aluno na turma" (MAT-10/PIL-04) — cada situação mapeia para situação de sistema/acadêmica/Educacenso e flags de comportamento (digita nota, assina, mantém acesso do parente, corta cobrança, reativável) — respeitando os seeds protegidos. *(Incluído aqui por ser o meta-modelo que governa pré-matrícula, cancelamento e reativação do domínio de matrícula; o cadastro pertence à configuração acadêmica — doc 05/10.)*
- **Componentes** (doc 01): `DataTable` de situações com badge de seed (não removível); `Form/*` com selects de domínio fixo (sistema/acadêmica/Educacenso) e `Switch` por flag; aviso ao editar seed (semântica protegida).
- **Dados/endpoints** (SDD-03 §5): CRUD `/api/v1/situacoes-aluno` (`colaborador:modulo=estrutura`); `DELETE` de seed → `422` com constraint nomeada (seeds não removíveis — invariante 11).
- **Estados** (RQ-UI): vazio — n/a (sempre há seeds); carregando — _skeleton_; erro — `<EstadoErro>` (ex.: remover seed → 422).
- **Ações & permissões** (POR-01): criar/editar situações novas — Administrador; **não** pode alterar a semântica nem remover seeds (a UI desabilita; a API é a barreira real).
- **Regras de UX**: seed de sistema com badge "protegido" e ação de remover desabilitada com tooltip; flags explicadas (ex.: "corta geração de cobrança"); a escola cria situações adicionais sem quebrar invariantes.
- **a11y** (RQ-A11Y): `Switch` rotulado; estado protegido comunicado por texto; tabela rotulada.
- **Mock-first** (ADR-W-002): cenários — seeds protegidos + situações criadas; tentativa de remover seed → 422; criar situação nova. Navegável sem API.
- **Rastreabilidade**: BP `MAT-10`/`PIL-04`/`PIL-03`, invariante 11; endpoints SDD-API doc 03 §5.

---

## Adições à NavSidebar

Itens da categoria **Matrícula** na NavSidebar da **Administração da escola** (doc 03 §3), filtrados por papel (POR-01) — sub-itens só aparecem ao perfil com o módulo correspondente:

| Item (sub-item) | Rota | TELA | Visível a |
|---|---|---|---|
| **Matrícula › Captação (funil)** | `/matricula/captacao` | TELA-063 / 0631 | `colaborador:modulo=captacao` |
| **Matrícula › Requerimentos** | `/matricula/requerimentos` | TELA-065 / 0651 / 0652 | `colaborador:modulo=matricula` — **badge âmbar** = requerimentos em aberto / aguardando implementação |
| **Matrícula › Contratos** | `/matricula/contratos` | TELA-066 / 0661 | `colaborador:modulo=matricula` — **badge âmbar** = SLA de assinatura próximo do vencimento |
| **Matrícula › Procedimentos documentais** | `/matricula/procedimentos` | TELA-064 | `colaborador:modulo=matricula` (admin/secretaria) |
| **Matrícula › Renovação em lote** | `/matricula/renovacao/lote` | TELA-067 | `colaborador:modulo=matricula` (visível na janela de renovação) |
| **Matrícula › Promoção / finalização** | `/matricula/promocao/lote` | TELA-068 | `colaborador:modulo=matricula` |
| **Matrícula › Lotes em andamento** | `/matricula/lotes/:id` | TELA-069 | `colaborador:modulo=matricula` — **badge vermelho** = lote com itens em erro |
| **Configurações › Situações do aluno** | `/config/situacoes-aluno` | TELA-0690 | Administrador (categoria Configurações) |

- A aba **Documentos** do aluno (TELA-0641) vive no Hub 360° do aluno (doc 05), não na NavSidebar de Matrícula.
- As telas **públicas** (TELA-060/061/062) não têm entrada na NavSidebar autenticada — vivem no shell público `/p/*` (sem NavSidebar), acessadas por link/QR de marketing da escola.
- O contexto de **período letivo corrente** (ContextBar) filtra requerimentos, contratos e lotes; a janela de renovação (ACA-05) condiciona a visibilidade/disponibilidade de TELA-067.

---

## Cobertura

| ID do BP / requisito | Telas que cobrem |
|---|---|
| `ACA-01` (prospect/funil), `ACA-02` (interações, agendamento de visita) | TELA-060, TELA-063, TELA-0631 |
| `MAT-03` (ficha pública, matrícula online, procedimentos documentais) | TELA-061, TELA-062, TELA-064, TELA-0641 |
| `MAT-04` (efetivação por gatilho configurável), `MAT-05` (contrato + assinatura multi-signatário) | TELA-062 (resultado pré-matrícula), TELA-066, TELA-0661 |
| `MAT-06` / **DF-2** (requerimentos: workflow, aprovação, assinatura, implementação automática) | TELA-065, TELA-0651, TELA-0652 |
| `MAT-07` (cancelamento) / `MAT-10` (situação como meta-modelo) | TELA-0690 (situações); cancelamento/reativação operados no Hub do aluno (doc 05) via `enturmacoes/{id}/cancelamentos`/`reativacoes` |
| `MAT-08` (renovação anual em lote) | TELA-067, TELA-069 |
| `MAT-09` (promoção/finalização irreversível/inativação em lote) | TELA-068, TELA-069 |
| `RQ-SEG-07` (termos LGPD com aceite datado por titular) | TELA-061, TELA-062 (telas públicas) |
| `PLT-11`/`PIL-08` (lote: filtrar→editar→**simular**→processar; sem simulação não processa) | TELA-067, TELA-068 |
| `PLT-12` (fila assíncrona visível, log por item, retry) | TELA-069 |
| `TEC-13` (idempotência em submit sensível) | TELA-060, TELA-061, TELA-062, TELA-067, TELA-068 |
| `PIL-06` (impedimento documental/financeiro por canal) | TELA-0641 (PDM) |
| `PIL-04`/`PIL-03` (seeds protegidos) | TELA-0690 |
| `UI-11` (Wizard/Stepper; RichText merge-fields) | TELA-061, TELA-062, TELA-0651, TELA-0661, TELA-067, TELA-068 |
| `UI-10` (DataTable + filtro por status na URL) | TELA-063, TELA-065, TELA-066, TELA-069 |
| `UI-13` (Hub de abas) | TELA-0631, TELA-0652, TELA-0641 |

**Invariantes do domínio honradas pela UI**: simulação obrigatória antes de processar lote (15); finalização de turma irreversível com confirmação explícita (10); implementação de requerimento automática na data prevista — sem botão manual (12); responsável legal nunca perde acesso aos dados do filho (13); seeds de situação não removíveis (11).

---

## Lacunas de contrato

> Registradas também em [PENDENCIAS.md](../PENDENCIAS.md) com ID `PW-xxx`; cada uma segue com handler mock provisório marcado `// LACUNA: SIG-…` (ADR-W-002). Nenhum endpoint foi inventado: as telas consomem apenas paths presentes no doc 06 / SDD-API doc 03; o que falta está listado abaixo.

| # | Lacuna | Impacto na tela | Encaminhamento |
|---|---|---|---|
| L1 | **Estado/log por item de lote interno**: o doc 06 expõe `GET /api/publica/v1/lotes/{id}` (API pública), mas o catálogo do app (`/api/v1`) **não define** o path de consulta de estado e log por item dos lotes internos (renovação/promoção/finalização/importação), que retornam `job_id`. | TELA-069 (acompanhamento de lote) e a barra de progresso de TELA-067/068 dependem desse GET. | `[LACUNA]` — propor `GET /api/v1/lotes/{id}` espelhando o público (estado + `job_item` por item). Levar ao dono da API. |
| L2 | **Vinculação aceite LGPD × submissão pública**: doc 06 §3.14 define `GET /api/v1/termos/vigente` e `POST /api/v1/termos/{id}/aceites`, mas **não** detalha como o aceite (datado, por titular) se vincula ao corpo de `POST /publico/fichas-inscricao` / `POST /matriculas-online` (ordem, payload, dependência transacional). | TELA-061, TELA-062 (passo de termos). | `[LACUNA]` — confirmar se o aceite é referência no payload de submissão ou aceite separado correlacionado por chave; assumir aceite separado + correlação por `Idempotency-Key`/contexto até a API definir. |
| L3 | **GET de detalhe de contrato**: o SDD-03 §4 lista `GET /api/v1/contratos` (lista) e `GET /{id}/arquivo` (PDF), mas **não** explicita um `GET /api/v1/contratos/{id}` para dados/signatários/eventos de assinatura. | TELA-0661 (painel de signatários e timeline de eventos). | `[LACUNA]` — propor `GET /api/v1/contratos/{id}` (signatários, estados, eventos do conector). Até lá, mock provisório. |
| L4 | **Template de contrato (merge-fields)**: não há no doc 06 / SDD-03 endpoint para **gerir o template** de contrato/termo com merge-fields (criar/editar/listar). MAT-05 cita merge-fields, mas o CRUD do template não está no contrato. | TELA-0661 (edição de template via RichText) — função opcional. | `[LACUNA]` — propor `GET/POST/PUT /api/v1/modelos-contrato` (RichText + merge-fields do contexto). Confirmar se template é por turma (ACA-09 cita "modelo de contrato" da turma). |
| L5 | **Path explícito de inativação de enturmações em lote**: MAT-09 prevê inativação de enturmações em lote pelo framework PLT-11; SDD-03 §4 lista promoção e finalização, mas **não** nomeia o path da inativação em lote. | TELA-068 (sub-modo de inativação em lote). | `[LACUNA]` — propor `POST /api/v1/enturmacoes/inativacoes/lotes(/simulacoes)`. Até lá, mock provisório. |
| L6 | **KPIs do funil (ganhas/perdidas)**: ACA-01/PLT-16 preveem KPIs de funil no dashboard, mas o doc 06 / SDD-03 não nomeia o endpoint de indicador do funil. | TELA-063 (`KpiCard` de ganhas/perdidas). | `[LACUNA]` — depende da central de relatórios/KPIs (doc 10); referenciar quando o path do indicador for definido. |
| L7 | **PATCH/DELETE de itens do checklist documental**: SDD-03 §4 lista `GET/POST /api/v1/procedimentos-matricula`, mas não explicita edição/remoção de item de procedimento. | TELA-064 (editar/remover procedimento). | `[LACUNA]` — propor `PATCH/DELETE /api/v1/procedimentos-matricula/{id}`; assumido por simetria CRUD até confirmação. |
