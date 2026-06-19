# 07 — Telas: Rotina e Pedagógico

> Documento 07 do SDD do frontend (catálogo de telas). Especifica as telas da **app administrativa** do tenant para os domínios **Rotina Diária (infantil — `ROT-`, DF-1)** e **Pedagógico (seriado — `AVA-`)**: diário de rotina por turma e por aluno (presença/permanência parcial, refeições com escala de consumo, sono, medicação ministrada por horário, troca de fralda, comunicados do dia), frequência nos **dois modos** (ACA-13/C5), diário de classe (aulas/conteúdo/tarefas), **chamada**, **planilha de notas/faltas** (`GridEditavel` — UI-10), configuração do **motor de avaliação** (fases, fórmulas, datas-limite, aprovação por nota **E** frequência — só leitura/admin), **boletim** (geração/publicação/visualização) e **histórico escolar**.
>
> **Autoridade**: o que cada tela mostra/permite e a UX → BP doc 02 + doc 05 + este SDD; a regra de negócio → BP doc 02 (`ROT-`/`AVA-`/`ACA-`/`MAT-`) e SDD-API doc 03; **todo endpoint citado é canônico no SDD-API doc 06** — nenhuma tela inventa endpoint (ausência → `[LACUNA]` na §"Lacunas de contrato" e em [PENDENCIAS.md](../PENDENCIAS.md)). Cada ficha segue o **template §5 do doc 03**. As regras gerais herdadas (envelope/erros, centavos/datas na borda, binários autorizados, três estados de página, a11y como gate, navegabilidade mock como pronto) **não** se repetem nas fichas — valem sempre.
>
> **Disponibilidade letiva (RQ-LOC)**: a rotina de sala, a chamada e a planilha de notas operam em horário letivo e em rede instável — toda escrita aqui é **resiliente** (salvar parcial, _dirty state_ recuperável, idempotência) e nenhuma data/fase é fixada em código (RQ-PAR-01: tudo vem das fases/parâmetros configurados). **Aprovação humana** de notas e conteúdo é gate de produto (PIL-05). Os **portais** (professor/responsável/aluno) são detalhados no **doc 09**; aqui aparecem só como referência do que é compartilhado.

**Feature de destino**: `features/rotina/` (TELA-070..073) e `features/pedagogico/` (TELA-074..0792). Raízes de rota `/rotina/*` e `/pedagogico/*` (doc 03 §2).

**Índice das telas**

| TELA | Nome | Domínio | Padrão |
|---|---|---|---|
| TELA-070 | Diário de rotina — visão de sala (por turma, do dia) | Infantil (ROT) | Detalhe/Hub |
| TELA-071 | Diário de rotina — registro em lote por categoria | Infantil (ROT) | Lista/Grid |
| TELA-072 | Diário de rotina — visão consolidada do aluno (do dia) | Infantil (ROT) | Detalhe/Hub |
| TELA-073 | Frequência — chamada e apuração (2 modos) | Infantil + Seriado (ACA-13) | Detalhe/Grid |
| TELA-074 | Diário de classe — lista por turma×disciplina×fase | Seriado (AVA-06) | Lista |
| TELA-075 | Diário de classe — aulas, conteúdo e tarefas | Seriado (AVA-06) | Detalhe/Hub |
| TELA-076 | Planilha de notas e faltas (GridEditavel) | Seriado (AVA-07) | Grid |
| TELA-077 | Confirmação de notas e fila (professor → coordenação) | Seriado (AVA-07) | Detalhe/Lista |
| TELA-078 | Motor de avaliação — sistemas, fases, fórmulas, conceitos (admin) | Seriado (AVA-01..05) | Lista/Detalhe |
| TELA-079 | Definições e publicação de boletim (admin) | Seriado (AVA-08) | Formulário/Lista |
| TELA-0790 | Boletim do aluno — visualização e protocolo | Seriado (AVA-08) | Detalhe |
| TELA-0791 | Histórico escolar do aluno | Seriado (AVA-09) | Detalhe |
| TELA-0792 | Alteração de notas em lote (com simulação) | Seriado (AVA-07/PLT-11) | Wizard |

---

## TELA-070 — Diário de rotina: visão de sala (por turma, do dia)

- **Rota**: `/rotina/turmas/:turmaId/diario?data=` (privada; `RotaPorPerfil acao="colaborador:modulo=rotina"`)
- **Persona(s)**: Secretaria/Coordenação (web administrativa); espelhada no Portal do professor (doc 09). Operação primária da sala em horário letivo (RQ-LOC).
- **Padrão de página** (UI-10): Detalhe/Hub — abas por categoria de registro do dia.
- **Objetivo**: Operar o **diário de rotina infantil** de uma turma inteira em um dia (DF-1): registrar entrada/saída, refeições com escala de consumo, sono/repouso, medicação ministrada por horário, troca de fralda e comunicados — com a **presença parcial** carimbada quando a saída for antes do horário contratado.
- **Componentes** (doc 01): `HubAbas` (abas: Presença · Refeições · Sono · Medicação · Fraldas · Comunicados), `Calendario`/seletor de data na ContextBar, `DataTable` por aba (alunos × estado do registro), `BadgeStatus` (presença parcial, em aula, refeição concluída), `Dialog`/`Drawer` de lançamento por aluno, `Avatar`. Seletor de turma na ContextBar (lista vem de `GET /api/v1/turmas`).
- **Dados/endpoints** (doc 06): visão de sala `GET /api/v1/turmas/{id}/diario?data=` (§3 doc-API §6 / SDD-API doc 03 §6); por categoria — `GET /api/v1/turmas/{id}/frequencia?data=` (presença), `GET /api/v1/turmas/{id}/refeicoes?data=` + `.../refeicoes/{tipoId}/alunos?data=`, `GET /api/v1/turmas/{id}/repousos?data=`, `GET /api/v1/turmas/{id}/trocas-fralda?data=`, `GET /api/v1/turmas/{id}/medicacoes?data=` (doc 06 §3.10). Escrita por aluno via TELA-071/072. Query keys `["rotina","turma",turmaId,"diario",data]` e por categoria.
- **Estados** (RQ-UI): vazio = turma sem alunos presentes na data (`<EstadoVazio>` "Nenhum aluno com registro hoje" + ação registrar entrada) · carregando = _skeleton_ de tabela por aba · erro = `<EstadoErro>` com `codigo` + _retry_; data fora do dia corrente exibe aviso de leitura-apenas (regra de service: registro só no dia corrente).
- **Ações & permissões** (POR-01): registrar/editar entrada e saída, lançar refeição/sono/medicação/fralda, criar comunicado — `colaborador:modulo=rotina` com vínculo de turma (`Colab(turma)`). Responsável legal vê via portal (PES-03); aqui é operação de colaborador. Sem impedimento por canal nesta tela.
- **Regras de UX**: data corrente é o default e vem do calendário (RQ-PAR-01) — **nunca** data fixa; registro só no dia corrente (refeição/repouso/fralda/chamada) e medicação hoje/próximo dia útil são refletidos como campos desabilitados com tooltip explicativo; **saída antecipada** dispara confirmação e marca todos os registros do dia como **presença parcial** (invariante 5) com badge visível; tela leve e tolerante a rede instável (RQ-LOC) — _optimistic update_ por lançamento com reconciliação. Escala de consumo exibida com rótulos pt-BR (0 recusou · 1 pouco · 2 metade · 3 bem · 4 muito bem), nunca número cru.
- **a11y** (RQ-A11Y): abas APG (`tabs`); cada lançamento por `Dialog` com foco preso e retorno; escala de consumo como `radiogroup` rotulado; badges com texto além de cor; ícones de categoria com `aria-label`.
- **Mock-first** (ADR-W-002): cenários turma vazia, dia com presença parcial, medicação com ministração pendente em horário, erro `422 fora_do_dia` ao tentar registrar data passada. Navegável sem API; _store_ em memória mantém coerência com TELA-071/072.
- **Rastreabilidade**: BP ROT-01/02/03, DF-1, ACA-13 (modo presença diária), UI-13 (Hub), UI-14 (estados); endpoints doc 06 §3.10.

---

## TELA-071 — Diário de rotina: registro em lote por categoria

- **Rota**: `/rotina/turmas/:turmaId/diario/lote?categoria=&data=` (privada; `colaborador:modulo=rotina`). `categoria ∈ refeicoes | repousos | trocas-fralda | medicacoes | presenca`.
- **Persona(s)**: Colaborador de sala (web e portal do professor — doc 09). RQ-LOC: lançamento rápido de toda a turma de uma vez.
- **Padrão de página** (UI-10): Lista/Grid — uma linha por aluno presente, colunas da categoria selecionada, edição inline.
- **Objetivo**: Lançar uma categoria de registro para **vários alunos da turma de uma vez** (ex.: marcar o almoço de todos com a escala de consumo, registrar repouso coletivo, dar baixa de ministração de medicação no horário) — minimizando toques na rotina de sala.
- **Componentes** (doc 01): `GridEditavel` (edição inline, navegação por teclado setas/Tab/Enter, _dirty state_, salvar consolidado idempotente), seletor de categoria + data na ContextBar, `BadgeStatus` por linha, coluna de escala de consumo como controle de célula (select 0–4 rotulado). Barra de ação "Salvar lançamentos".
- **Dados/endpoints** (doc 06): leitura da turma para a categoria — `GET /api/v1/turmas/{id}/refeicoes/{tipoId}/alunos?data=`, `.../repousos?data=`, `.../trocas-fralda?data=`, `.../medicacoes?data=`, `.../frequencia?data=` (doc 06 §3.10). Escrita **por aluno** (não há endpoint de lote de rotina no contrato): `POST /api/v1/alunos/{id}/diario/refeicoes`, `.../repousos`, `.../trocas-fralda`, `POST /api/v1/alunos/{id}/medicacoes`, `POST /api/v1/medicacoes/{id}/ministracoes`, `POST /api/v1/turmas/{id}/frequencia/registros` (doc 06 §3.4/§3.10). **`[LACUNA]`** não existe um endpoint único de gravação consolidada por turma para rotina (existe o consolidado **por aluno** `POST /api/v1/alunos/{id}/diario` — doc 06 §3.4); o "salvar consolidado" da grade é emulado por **fan-out de chamadas por aluno**, cada uma com `Idempotency-Key` própria — ver §Lacunas.
- **Estados** (RQ-UI): vazio = nenhum aluno faz a categoria na data · carregando = _skeleton_ de grade · erro = `<EstadoErro>`; erro por célula é mostrado na própria célula (validação) sem perder o restante.
- **Ações & permissões** (POR-01): editar e salvar lançamentos da categoria — `Colab(turma)`. Edição de troca de fralda só pelo autor do registro (`PATCH .../trocas-fralda/{registroId}` exige autor — doc 06 §3.4); a grade desabilita edição de registros de outro autor com tooltip.
- **Regras de UX**: **salvar parcial e idempotente** (RQ-LOC) — o _commit_ percorre só as linhas _dirty_; falha em uma linha não desfaz as salvas; cada linha mantém status (pendente/salvando/salvo/erro) com retry por linha; ao reabrir, o _draft_ não persistido é recuperado da memória. Escala de consumo e horários validados por célula. Sem simulação (não é lote de domínio PLT-11 — é entrada de dados de sala).
- **a11y** (RQ-A11Y): grade APG (`grid`); navegação por teclado completa; cada célula editável com rótulo de coluna; status por linha anunciado (`aria-live` discreto).
- **Mock-first** (ADR-W-002): cenários grade cheia, célula com erro de validação (escala inválida), salvamento parcial com 1 linha em erro de rede (retry), categoria vazia.
- **Rastreabilidade**: BP ROT-02/03, DF-1; UI-10 (GridEditavel), RQ-LOC; endpoints doc 06 §3.4/§3.10.

---

## TELA-072 — Diário de rotina: visão consolidada do aluno (do dia)

- **Rota**: `/alunos/:id/rotina?data=` e aba **Diário** do Hub 360° do aluno (`/alunos/:id` — doc 05) (privada; `colaborador:modulo=rotina` ∨ `parente:atribuicao=diario` ∨ `RespLegal`).
- **Persona(s)**: Secretaria/Coordenação; responsável legal/parente com atribuição `diario` (referência ao portal do responsável — doc 09). RespLegal nunca perde acesso (PES-03).
- **Padrão de página** (UI-10): Detalhe/Hub — o dia de **um** aluno, todas as categorias em uma timeline.
- **Objetivo**: Ver e, conforme o papel, registrar o **diário consolidado do dia** de um aluno: presença (com flag de parcial), refeições com escala, repousos, medicações por horário (com quem ministrou), trocas de fralda e comunicados; é a "ficha do dia" que a família acompanha quase em tempo real (DF-1).
- **Componentes** (doc 01): `HubAbas`/seções, `Timeline` (sequência do dia por horário), `BadgeStatus` (presença parcial, ministração completa/parcial, refeição), `Dialog` de lançamento, `Avatar`, anexo de receita de medicação por **recurso binário autorizado** (doc 02 §1.4). Seletor de data na ContextBar.
- **Dados/endpoints** (doc 06): `GET /api/v1/alunos/{id}/diario?data=` (consolidado — doc 06 §3.4); medicações `GET /api/v1/alunos/{id}/medicacoes?data=`. Escrita: **gravação consolidada** `POST /api/v1/alunos/{id}/diario` (`Idempotency-Key`; **parente grava apenas mensagens+medicações**, colaborador grava tudo — doc 06 §3.4); pontuais `POST .../diario/refeicoes|repousos|trocas-fralda`, `POST .../medicacoes`, `POST /api/v1/medicacoes/{id}/ministracoes`, `DELETE /api/v1/medicacoes/{id}/ministracoes/{horario}`. Query key `["rotina","aluno",id,"diario",data]`.
- **Estados** (RQ-UI): vazio = aluno sem registro no dia (`<EstadoVazio>` + ação registrar entrada, conforme papel) · carregando = _skeleton_ de timeline · erro = `<EstadoErro>`.
- **Ações & permissões** (POR-01): colaborador registra/edita/exclui qualquer categoria do dia; **parente/responsável** só cria mensagem (comunicado) e medicação (`POST .../medicacoes`) — a UI **reflete** o filtro do contrato (parente grava apenas mensagens+medicações) e oculta/desabilita o resto; RespLegal sempre **lê** tudo do filho (PES-03), independentemente de impedimento. Ministração de medicação registra o **ator pelo token** (não há campo de pessoa no body — doc 06 §3.4).
- **Regras de UX**: presença parcial destacada no topo do dia; medicação mostra cada horário prescrito com estado ministrado/pendente e quem ministrou; receita anexa exibida via `blob:` autorizado (nunca `<img src>` por id — doc 02 §1.4); gravação consolidada com `Idempotency-Key` por submit (retry seguro — TEC-13). Restrição alimentar da ficha médica alertada ao lançar refeição (regra de service ROT-02).
- **a11y** (RQ-A11Y): timeline como lista semântica ordenada; estados de ministração com texto; `Dialog` acessível; rótulo em todos os campos.
- **Mock-first** (ADR-W-002): cenários dia completo com parcial, medicação parcialmente ministrada, parente lançando medicação (escopo restrito), aluno sem registro, anexo de receita.
- **Rastreabilidade**: BP ROT-01/02/03, DF-1, PES-03, UI-13; endpoints doc 06 §3.4.

---

## TELA-073 — Frequência: chamada e apuração (dois modos)

- **Rota**: modo seriado — `/pedagogico/diarios-classe/:diarioId/aulas/:aulaId/chamada`; modo infantil — chamada vive na TELA-070 (presença diária). Apuração consolidada — `/rotina/frequencia?aluno=&periodo=` e aba **Frequência** do Hub do aluno. (Privada; seriado `professor:alocacao` ∨ `colaborador:modulo=avaliacao`; infantil `colaborador:modulo=rotina`; apuração `colaborador:modulo=academico` ∨ `parente:atribuicao=diario`.)
- **Persona(s)**: Professor (chamada por aula — portal, doc 09), colaborador de sala (presença diária), Coordenação/Secretaria (apuração e relatórios).
- **Padrão de página** (UI-10): Detalhe/Grid — chamada é grade aluno×presente/ausente; apuração é detalhe de percentuais.
- **Objetivo**: Operar a **frequência nos dois modos definidos pela turma** (ACA-13/C5) — (a) **presença diária** infantil (entrada/saída reais, fechamento noturno, presença parcial) e (b) **chamada por aula** seriada (presente/falta/falta justificada/dispensada) — e exibir a **apuração única** que alimenta a regra de aprovação por frequência (AVA-04). A UI nunca decide o modo: lê o modo da turma do contrato.
- **Componentes** (doc 01): `GridEditavel` para chamada por aula (marcação rápida presente/falta, navegação por teclado, salvar consolidado idempotente), `DataTable` para apuração, `BadgeStatus` (falta justificada/dispensada, presença parcial), `KpiCard` de frequência %.
- **Dados/endpoints** (doc 06): **chamada por aula (seriado)** `POST /api/v1/diarios-classe/{id}/aulas/{aula_id}/chamadas` (doc 06 §3.10 nota / SDD-API doc 03 §7); **presença diária (infantil)** `GET/POST /api/v1/turmas/{id}/frequencia?data=` + `/frequencia/registros`, `PATCH/DELETE /api/v1/frequencia/registros/{id}` (saída aplica parcial — doc 06 §3.10); **apuração consolidada** `GET /api/v1/alunos/{id}/frequencia?periodo=` (doc 06 §3.14 / SDD-API doc 03 §7). Query keys por turma/aula/aluno.
- **Estados** (RQ-UI): vazio = aula sem roster / aluno sem registros no período · carregando = _skeleton_ · erro = `<EstadoErro>`; modo da turma indefinido → aviso de configuração pendente (não inventa modo).
- **Ações & permissões** (POR-01): chamada por aula — `professor:alocacao` (própria alocação) ∨ coordenação; presença diária — `Colab(turma)`; apuração — leitura por `colaborador:modulo=academico` ∨ `parente:atribuicao=diario`. Saída antecipada no modo infantil aplica **presença parcial** (invariante 5).
- **Regras de UX** (RQ-LOC, prioridade): chamada salva **consolidada e idempotente**, tolerante a rede — _dirty state_ recuperável, marca todos como presentes por padrão e o professor inverte exceções; o **peso da falta justificada/dispensada** na aprovação vem da parametrização série×período (PLT-18), nunca fixo; a apuração mostra como cada modo contribui sem expor a fórmula. Bloqueio por comunicado pendente na saída do infantil é refletido como regra de service (mensagem do `codigo`).
- **a11y** (RQ-A11Y): grade de chamada navegável por teclado; estados por aluno com texto + cor; KPI com rótulo; foco gerenciado ao salvar.
- **Mock-first** (ADR-W-002): cenários turma modo seriado (chamada por aula), turma modo infantil (presença diária), falta justificada com peso, apuração com aluno em risco de reprovação por frequência, erro de salvar parcial.
- **Rastreabilidade**: BP ACA-13 (C5), AVA-04, ROT-03, invariantes 5/6/7; UI-10; endpoints doc 06 §3.10/§3.14.

---

## TELA-074 — Diário de classe: lista por turma×disciplina×fase

- **Rota**: `/pedagogico/turmas/:turmaId/diarios-classe?fase=` (privada; `professor:alocacao` ∨ `colaborador:modulo=avaliacao`)
- **Persona(s)**: Professor (própria alocação — portal, doc 09), Coordenação.
- **Padrão de página** (UI-10): Lista — diários da turma com situação e progresso.
- **Objetivo**: Listar os **diários de classe** (turma × disciplina × fase de nota) de uma turma e abrir o diário de trabalho; mostrar a **situação** de cada diário (`disponível → concluído → confirmado`) e a fase a que pertence — **sem hardcodar bimestre** (as fases vêm do sistema de avaliação configurado, RQ-PAR-01).
- **Componentes** (doc 01): `DataTable` (colunas: disciplina, fase, situação, % conteúdo/tarefas, alocação), filtro por **fase** e situação na URL (ContextBar), `BadgeStatus` (situação do diário), `Tabs` por fase.
- **Dados/endpoints** (doc 06): `GET /api/v1/turmas/{id}/diarios-classe` (doc 06 §3.14 / SDD-API doc 03 §8). As fases disponíveis vêm do sistema de avaliação (TELA-078) — `GET /api/v1/fases-nota` (leitura). Query key `["pedagogico","turma",turmaId,"diarios-classe",fase]`.
- **Estados** (RQ-UI): vazio = turma sem disciplinas/grade ou sem diários criados (`<EstadoVazio>` explicando dependência de grade e sistema de avaliação) · carregando = _skeleton_ de tabela · erro = `<EstadoErro>`.
- **Ações & permissões** (POR-01): abrir diário (qualquer perfil autorizado da alocação); criar/gerar diário e aulas automáticas é configuração de avaliação (`colaborador:modulo=avaliacao`) — a criação automática de aulas roda por job a partir do quadro de horário (AVA-06).
- **Regras de UX**: fase como filtro de URL (ADR-W-007); situação do diário com semântica de cor (token `status.academico.*` / job); diário fora da alocação do professor é invisível (PES-05 — sem alocação, sem acesso). Datas-limite de digitação exibidas a partir da fase (somente leitura aqui).
- **a11y** (RQ-A11Y): tabela semântica; filtros rotulados; badges com texto.
- **Mock-first** (ADR-W-002): cenários turma com diários em situações distintas, turma sem grade (vazio orientado), professor com só uma alocação.
- **Rastreabilidade**: BP AVA-06, ACA-10 (grade), RQ-PAR-01; UI-10; endpoints doc 06 §3.14 / SDD-API doc 03 §8.

---

## TELA-075 — Diário de classe: aulas, conteúdo e tarefas

- **Rota**: `/pedagogico/diarios-classe/:diarioId` (abas) (privada; `professor:alocacao` ∨ `colaborador:modulo=avaliacao`)
- **Persona(s)**: Professor (própria alocação — portal, doc 09), Coordenação (aprova conteúdo — PIL-05).
- **Padrão de página** (UI-10): Detalhe/Hub — abas Aulas · Conteúdo · Tarefas · Chamada · Notas.
- **Objetivo**: Trabalhar um **diário de classe**: registrar/editar aulas (data, ordem, tipo de horário), publicar **conteúdo programático** e **tarefas**, acessar a chamada por aula (TELA-073) e a planilha de notas (TELA-076); avançar a situação do diário até `concluído` para confirmação.
- **Componentes** (doc 01): `HubAbas`, `DataTable` de aulas, `RichText` (Tiptap) para conteúdo/tarefa com _merge-fields_ do contexto (UI-11), `Calendario` para datas das aulas, `BadgeStatus` de situação, atalho para TELA-073 (chamada) e TELA-076 (notas).
- **Dados/endpoints** (doc 06): `GET/POST /api/v1/diarios-classe/{id}/aulas`, `.../conteudos`, `.../tarefas` (doc 06 §3.14 / SDD-API doc 03 §8). Chamada e planilha em telas próprias. Conclusão do diário é pré-requisito da confirmação (TELA-077). Query key `["pedagogico","diario",diarioId,...]`.
- **Estados** (RQ-UI): vazio = diário sem aulas/conteúdo (`<EstadoVazio>` + ação criar aula ou gerar pelo quadro de horário) · carregando = _skeleton_ por aba · erro = `<EstadoErro>`.
- **Ações & permissões** (POR-01): professor da alocação cria/edita aulas, publica conteúdo/tarefas; **exigência de conteúdo/tarefa** e aulas em feriado são parâmetros do diário (≈25 parâmetros AVA-06) refletidos como validações; conteúdo pode passar por aprovação de coordenação (PIL-05) conforme parametrização.
- **Regras de UX**: editor sanitiza saída (UI-11); _merge-fields_ por tipo de documento (PW-012); criação automática de aulas pelo quadro de horário é ação assíncrona (job) com `Progress`; roster com data de entrada/saída do aluno suporta transferências no meio da fase (exibido na chamada/planilha). Sem data/fase hardcoded (RQ-PAR-01).
- **a11y** (RQ-A11Y): abas APG; editor rich-text acessível (toolbar com rótulos, atalhos); tabela de aulas semântica.
- **Mock-first** (ADR-W-002): cenários diário sem aulas, conteúdo publicado, tarefa com prazo, geração automática de aulas (job em progresso), diário concluído pronto para confirmar.
- **Rastreabilidade**: BP AVA-06, PIL-05; UI-11 (RichText), UI-13; endpoints doc 06 §3.14.

---

## TELA-076 — Planilha de notas e faltas (GridEditavel)

- **Rota**: `/pedagogico/diarios-classe/:diarioId/planilha-notas` (privada; `professor:alocacao` ∨ `colaborador:modulo=avaliacao`)
- **Persona(s)**: Professor (própria alocação — portal, doc 09), Coordenação.
- **Padrão de página** (UI-10): Grid — **componente mais crítico do domínio** (UI-10 GridEditavel).
- **Objetivo**: Lançar **notas e faltas** de um diário (período×curso×série×turma×disciplina×fase×situação) numa **planilha editável**: edição inline, navegação por teclado, colar de planilha externa, validação por célula e **salvar consolidado idempotente** — resiliente a rede instável em horário letivo (RQ-LOC). Só digita em fase **digitada**, dentro da **data-limite**, para aluno cuja situação tem flag `digita_nota` (AVA-07).
- **Componentes** (doc 01): `GridEditavel` (edição inline, setas/Tab/Enter, colar, _dirty state_, validação por célula, salvar consolidado), colunas declarativas por fase/avaliação, `BadgeStatus` por aluno (situação, resultado parcial), barra de salvar com indicador de _dirty_, atalho de importar padrão de avaliação.
- **Dados/endpoints** (doc 06): `GET /api/v1/diarios-classe/{id}/planilha-notas` (leitura completa) e **`PUT`** no mesmo path (gravação consolidada — valida fase/data-limite/situação) (doc 06 §3.14 / SDD-API doc 03 §8). Alteração **em lote multi-diário** é a TELA-0792 (`/api/v1/notas/lotes`). Query key `["pedagogico","diario",diarioId,"planilha"]`; PUT envia `Idempotency-Key`.
- **Estados** (RQ-UI): vazio = diário sem roster (`<EstadoVazio>`) · carregando = _skeleton_ de planilha (estrutura conhecida, não spinner) · erro = `<EstadoErro>` com `codigo`; célula fora da data-limite ou de fase calculada/virtual fica **somente leitura** com tooltip (invariante 9 — fases calculadas/virtuais não editáveis).
- **Ações & permissões** (POR-01): professor da alocação digita; coordenação tem acesso amplo; aluno com situação sem `digita_nota` aparece bloqueado por linha (refletindo a regra de service). **Aprovação humana** (PIL-05): a planilha **não publica** — a nota segue para confirmação (TELA-077). Importar padrão de avaliação é ação de configuração.
- **Regras de UX** (RQ-LOC, prioridade máxima): **salvar parcial e idempotente** — `PUT` consolidado com `Idempotency-Key`; _dirty state_ por célula persistido em memória e **recuperável** após queda/recarga; salvar não bloqueia a edição (otimista com reconciliação); validação por célula em pt-BR (escala/casas decimais conforme parâmetro da unidade, **não** hardcoded — AVA-03); colar de planilha mapeia colunas; navegação por teclado completa. Datas-limite e valor máximo vêm da fase (RQ-PAR-01). Nunca exibe "bimestre" fixo — usa o nome/sigla da fase configurada.
- **a11y** (RQ-A11Y): `grid` APG com navegação por setas/Tab; cada célula com rótulo de linha (aluno) + coluna (avaliação); estado de célula (somente leitura/erro/salvo) anunciado; foco preservado ao salvar.
- **Mock-first** (ADR-W-002): cenários planilha cheia, fase fora da data-limite (linha read-only), aluno sem `digita_nota`, célula com erro de validação, salvar consolidado com `Idempotency-Key` (idempotência: reenvio devolve o mesmo resultado), recuperação de _draft_ após "queda".
- **Rastreabilidade**: BP AVA-02/03/07, PIL-05, invariante 9, RQ-LOC, RQ-PAR-01; UI-10 (GridEditavel); endpoints doc 06 §3.14 / SDD-API doc 03 §8.

---

## TELA-077 — Confirmação de notas e fila (professor → coordenação)

- **Rota**: `/pedagogico/diarios-classe/:diarioId/confirmacao` e painel `/pedagogico/confirmacoes` (fila) (privada; `professor:alocacao` conforme permissão parametrizada / coordenação `colaborador:modulo=avaliacao`)
- **Persona(s)**: Professor (solicita confirmação — portal, doc 09), Coordenação (confirma/desconfirma — PIL-05).
- **Padrão de página** (UI-10): Detalhe (do diário) + Lista (fila de confirmações).
- **Objetivo**: Operar o **gate de aprovação humana de notas** (PIL-05): o professor conclui o diário e solicita confirmação; o processamento roda **assíncrono em fila** (PLT-12) — valida completude, executa fases calculadas/virtuais com snapshot de fórmula, aplica roteamento condicional e a regra **nota E frequência** (AVA-04); a coordenação confirma/desconfirma. Mostra estado do job, log por item e reprocessamento controlado.
- **Componentes** (doc 01): `DataTable` da fila (diário, situação, resultado do job), `Progress`/`Loader` de processamento, `BadgeStatus` (`status.job.*`: inserido/processando/concluído/erro), `Timeline` de transições, `Dialog` de confirmação/desconfirmação com motivo.
- **Dados/endpoints** (doc 06): `POST /api/v1/diarios-classe/{id}/confirmacoes` e `.../desconfirmacoes` (retornam `job_id` — doc 06 §3.14 / SDD-API doc 03 §8). **`[LACUNA]`** o doc 06 não expõe um endpoint de **consulta de estado/log do job de confirmação** por `job_id` (a API pública tem `GET /api/publica/v1/lotes/{id}`, mas o app não tem equivalente para confirmações internas) — ver §Lacunas; mock provisório até a API publicar. Query key `["pedagogico","confirmacoes",...]`.
- **Estados** (RQ-UI): vazio = nenhuma confirmação pendente (`<EstadoVazio>`) · carregando = _skeleton_ + estado de job em progresso · erro = `<EstadoErro>` por item com `codigo` e ação de reprocessar.
- **Ações & permissões** (POR-01): professor **solicita** confirmação (se a permissão parametrizada permite); coordenação **confirma/desconfirma** com motivo; desconfirmar reabre o diário (situação `disponível`). Gate "bloquear boletim com impedimento" é avaliado na publicação (TELA-079), não aqui. Confirmação é pré-requisito da publicação do boletim (PIL-05/AVA-08).
- **Regras de UX**: processamento assíncrono visível (PLT-12) com `Progress` e log por item; erro de um item não bloqueia os demais; reprocessamento controlado; nota **E** frequência só calculada no worker (a UI mostra o resultado, não recalcula); aprovação humana explícita e auditada (PIL-07).
- **a11y** (RQ-A11Y): progresso com `aria` (RQ-A11Y-03); fila como tabela semântica; `Dialog` de motivo acessível; estados de job com texto.
- **Mock-first** (ADR-W-002): cenários fila vazia, job processando, job concluído com aluno em recuperação/reprovado por frequência, job com erro por item + reprocessar, desconfirmação reabrindo diário.
- **Rastreabilidade**: BP AVA-04/07, PIL-05, PIL-12, PLT-12; UI-12 (Progress); endpoints doc 06 §3.14.

---

## TELA-078 — Motor de avaliação: sistemas, fases, fórmulas, conceitos (admin, só leitura/edição admin)

- **Rota**: `/config/avaliacao/sistemas` · `/config/avaliacao/sistemas/:id` (fases · fórmulas · conceitos) (privada; `colaborador:modulo=avaliacao`; **Administrador** para editar — em geral só leitura para os demais)
- **Persona(s)**: Administrador / Coordenação. Professor **não** edita o motor (consome via diário/planilha).
- **Padrão de página** (UI-10): Lista (sistemas) + Detalhe (fases/fórmulas/conceitos por sistema).
- **Objetivo**: Configurar (admin) ou inspecionar (só leitura) o **motor de avaliação configurável**: sistemas de avaliação (Ativo/Bloqueado + ação "validar"), **fases de nota** (tipo digitada/composição/calculada/virtual, valor máximo, datas — início/fim de aulas, **limite de digitação**, início de exibição no portal, dispensa automática, flags de boletim), **fórmulas de composição** (DSL, roteamento condicional aprovado→X/reprovado→recuperação, casas decimais, truncar×arredondar) e **conceitos** (escala qualitativa, unidade única). **Nada de bimestre em código** — fases são dados (RQ-PAR-01); a **regra de aprovação por nota E frequência** (AVA-04) é exibida como propriedade configurada, não inventada pela UI.
- **Componentes** (doc 01): `DataTable` de sistemas, `HubAbas` por sistema (Fases · Fórmulas · Conceitos · Validação), `TreeView`/lista ordenável de fases, editor de fórmula (DSL — campo de texto com validação e diagnóstico, **não** o `RichText`), `BadgeStatus` (Ativo/Bloqueado, resultado de validação por fase), `Form/*` para datas-limite.
- **Dados/endpoints** (doc 06): CRUD `/api/v1/sistemas-avaliacao`, `/api/v1/fases-nota`, `/api/v1/formulas`, `/api/v1/conceitos`; validação `POST /api/v1/sistemas-avaliacao/{id}/validacoes` (retorna diagnóstico por fase) (doc 06 §3.14 / SDD-API doc 03 §8). Query keys por sistema/fase.
- **Estados** (RQ-UI): vazio = tenant sem sistema de avaliação configurado (`<EstadoVazio>` + ação criar/aplicar template) · carregando = _skeleton_ · erro = `<EstadoErro>`; validação com falhas mostra diagnóstico por fase distinto de erro de carregamento.
- **Ações & permissões** (POR-01): **editar** só Administrador (`colaborador:modulo=avaliacao` com papel admin); demais perfis em **somente leitura**; ação "validar o sistema" antes de ativar; fases calculadas/virtuais e fórmulas usadas em cálculo são **versionadas/snapshot** (a UI mostra que a alteração gera nova versão). Datas-limite alteram o comportamento de TELA-076 (read-only fora da janela).
- **Regras de UX**: ordem de exibição ≠ ordem interna da fase (dois campos distintos); fórmula validada na gravação com mensagens de erro de DSL em pt-BR; conceito com **unidade única** fixada pelo primeiro conceito (invariante 8) — UI impede misturar nota e percentual; **avaliação por relatório (descritiva)** e por competência aparecem como métodos alternativos (descritiva aderente ao infantil/Montessori — AVA-05). Nenhum valor de exemplo (bimestre, 25, etc.) é default.
- **a11y** (RQ-A11Y): tabelas/abas semânticas; editor de DSL com rótulo e mensagens de erro associadas; diagnóstico de validação com `aria-live`.
- **Mock-first** (ADR-W-002): cenários sistema válido ativo, sistema bloqueado, validação com falha por fase, fórmula com erro de DSL, conceito com unidade fixada, tela em modo somente-leitura (não-admin).
- **Rastreabilidade**: BP AVA-01/02/03/04/05, invariantes 7/8/9, RQ-PAR-01; UI-10/UI-11; endpoints doc 06 §3.14 / SDD-API doc 03 §8.

---

## TELA-079 — Definições e publicação de boletim (admin)

- **Rota**: `/config/avaliacao/boletim` · `/pedagogico/boletins/publicacoes` (privada; `colaborador:modulo=avaliacao`)
- **Persona(s)**: Administrador / Coordenação (publica — PIL-05).
- **Padrão de página** (UI-10): Formulário (definições) + Lista (publicações/jobs).
- **Objetivo**: Configurar as **definições de boletim** por sistema/série (opções de exibição: notas por fase, faltas, frequência %, foto, filiação, dispensadas, médias de componentes, agrupamento BNCC, cores por nota, progressão parcial — *ranking fora da v1*; assinaturas digitalizadas; textos personalizados; protocolo de recebimento) e **publicar** boletins com **regras de publicação explícitas** (data de início de exibição + **gate de impedimento** — invariante 14, PIL-05).
- **Componentes** (doc 01): `Form/*` extenso (toggles de exibição), `RichText` para textos personalizados, `DataTable` de publicações com `BadgeStatus` (`status.job.*`), `Progress` de geração, `Dialog` de publicação com confirmação das regras e gate de impedimento.
- **Dados/endpoints** (doc 06): CRUD `/api/v1/definicoes-boletim`; publicação `POST /api/v1/boletins/publicacoes` (retorna `job_id`) (doc 06 §3.14 / SDD-API doc 03 §8). Boletim por aluno na TELA-0790. **`[LACUNA]`** sem endpoint de consulta de estado do job de publicação por `job_id` no app (ver §Lacunas). Query keys `["pedagogico","definicoes-boletim"]`, `["pedagogico","boletins","publicacoes"]`.
- **Estados** (RQ-UI): vazio = sem definição de boletim (`<EstadoVazio>`) · carregando = _skeleton_ · erro = `<EstadoErro>`; publicação bloqueada por impedimento mostra os alunos afetados (gate), distinto de erro técnico.
- **Ações & permissões** (POR-01): definir e publicar — `colaborador:modulo=avaliacao`; publicação é **único caminho** de tornar boletim visível (não há escrita direta de estado — invariante 14); gate "bloquear boletim com impedimento" avaliado na publicação (PIL-06 por canal — o boletim pode ser cortado por impedimento configurado); **data de início de exibição** controla quando o responsável vê (TELA-0790).
- **Regras de UX**: publicação como job (PLT-12) com `Progress`; regras de publicação exibidas e confirmadas antes (PIL-05); impedimento por canal respeitado conforme o contrato (a UI nunca infere bloqueio — doc 02 §5); ranking **fora da v1** (oculto); textos sanitizados.
- **a11y** (RQ-A11Y): formulário com todos os toggles rotulados; progresso com `aria`; `Dialog` de publicação acessível.
- **Mock-first** (ADR-W-002): cenários definição salva, publicação em progresso, publicação com alunos bloqueados por impedimento, data de exibição futura, sem definição (vazio).
- **Rastreabilidade**: BP AVA-08, invariante 14, PIL-05/PIL-06; UI-11/UI-12; endpoints doc 06 §3.14.

---

## TELA-0790 — Boletim do aluno: visualização e protocolo

- **Rota**: `/alunos/:id/boletins?periodo=` e aba **Boletim** do Hub do aluno (privada; `colaborador:modulo=avaliacao` ∨ `responsavel_legal` ∨ `parente:atribuicao=diario`)
- **Persona(s)**: Secretaria/Coordenação; responsável legal/parente (referência ao portal do responsável — doc 09). RespLegal sempre acessa (PES-03).
- **Padrão de página** (UI-10): Detalhe — boletim publicado de um aluno por período/fase.
- **Objetivo**: Visualizar o **boletim publicado** do aluno (notas por fase, faltas, frequência %, resultado por fase com semântica de cor) conforme as definições (TELA-079), respeitando a **data de início de exibição** e o **gate de impedimento por canal**; registrar o **protocolo de recebimento** pelo responsável (AVA-08).
- **Componentes** (doc 01): visualização tabular do boletim (`DataTable`/tabela), `BadgeStatus` (`status.academico.aprovado/recuperacao/reprovado`), PDF via **recurso binário autorizado** (`blob:` — doc 02 §1.4), `Dialog`/ação de protocolo de recebimento, badge de impedimento (`status.impedimento.*`) quando o canal estiver cortado.
- **Dados/endpoints** (doc 06): `GET /api/v1/alunos/{id}/boletins` (boletim publicado); protocolo `POST /api/v1/boletins/{id}/protocolos-recebimento` (datado — doc 06 §3.14 / SDD-API doc 03 §8). PDF por endpoint binário autenticado. Query key `["pedagogico","aluno",id,"boletins",periodo]`.
- **Estados** (RQ-UI): vazio = nenhum boletim publicado/visível ainda (`<EstadoVazio>` "Boletim ainda não disponível" — distinto de bloqueio) · carregando = _skeleton_ · erro = `<EstadoErro>`; **impedimento** mostra disclaimer/badge específico do canal, não erro técnico (PIL-06) — e RespLegal nunca é bloqueado dos **dados** do filho (PES-03).
- **Ações & permissões** (POR-01): visualizar (perfis autorizados); **protocolo de recebimento** só pelo responsável (`responsavel_legal`); colaborador não protocola pelo responsável; boletim só aparece após data de exibição e se o canal não estiver impedido (exceto curto-circuito RespLegal sobre dados).
- **Regras de UX**: nomes de fase vêm da configuração (sem "bimestre" fixo — RQ-PAR-01); cores por nota conforme definição; protocolo datado e auditado (PIL-07); impedimento por canal respeitado conforme contrato; PDF servido por binário autorizado (nunca por id público).
- **a11y** (RQ-A11Y): tabela do boletim semântica; resultado com texto além de cor; ação de protocolo rotulada; PDF com alternativa de download acessível.
- **Mock-first** (ADR-W-002): cenários boletim publicado aprovado/recuperação, boletim com data de exibição futura (vazio orientado), boletim com impedimento de canal (badge + disclaimer), RespLegal vendo dados apesar de impedimento, protocolo registrado.
- **Rastreabilidade**: BP AVA-08, PES-03, PIL-06, DF-3 (privacidade de acesso); UI-12 (BadgeStatus); endpoints doc 06 §3.14.

---

## TELA-0791 — Histórico escolar do aluno

- **Rota**: `/alunos/:id/historico-escolar` e aba **Histórico** do Hub do aluno (privada; `colaborador:modulo=secretaria` ∨ `responsavel_legal`)
- **Persona(s)**: Secretaria; responsável legal (PES-03).
- **Padrão de página** (UI-10): Detalhe — histórico escolar consolidado, gerado ao concluir/finalizar a turma.
- **Objetivo**: Visualizar (e, conforme parâmetro, editar com auditoria) o **histórico escolar** gerado automaticamente ao concluir/finalizar a turma (AVA-09): notas e resultados por ano/série, totais por ano (dias letivos, faltas, média global, frequência %), disciplinas dispensadas/inaptas conforme parâmetro, carga horária calculada e suporte a histórico de escola de origem.
- **Componentes** (doc 01): visualização tabular por ano/série (`DataTable`/tabela hierárquica), `Timeline` da vida escolar, PDF via binário autorizado, `Dialog` de edição controlada de nota (quando o parâmetro do período permite), `BadgeStatus` de resultado.
- **Dados/endpoints** (doc 06): `GET /api/v1/alunos/{id}/historico-escolar` (PDF por endpoint binário autenticado — doc 06 §3.14 / SDD-API doc 03 §8). **`[LACUNA]`** o contrato expõe **GET**; a **edição controlada de notas no histórico** (AVA-09, condicionada a parâmetro do período, com auditoria) **não tem endpoint de escrita** no doc 06 (a própria SDD-API marca `[LACUNA]` sobre quem autoriza) — ver §Lacunas; a UI exibe a ação só quando o parâmetro permitir e usa mock provisório. Query key `["pedagogico","aluno",id,"historico"]`.
- **Estados** (RQ-UI): vazio = aluno sem turma concluída / histórico não gerado (`<EstadoVazio>` explicando geração ao finalizar turma) · carregando = _skeleton_ · erro = `<EstadoErro>`.
- **Ações & permissões** (POR-01): visualizar — secretaria e RespLegal (PES-03); **editar nota do histórico** só `colaborador:modulo=secretaria` quando o parâmetro do período permite, com auditoria (SDD-API doc 03 §8 assume essa permissão); geração é automática por job ao finalizar turma (irreversível — MAT-09).
- **Regras de UX**: edição controlada e auditada (PIL-07/PIL-09 — sem rotina de correção; é escrita com invariante); carga horária e inclusão de dispensadas conforme parâmetro (RQ-PAR-01); histórico de escola de origem distinto do próprio; PDF por binário autorizado.
- **a11y** (RQ-A11Y): tabela por ano semântica; edição em `Dialog` acessível; resultado com texto.
- **Mock-first** (ADR-W-002): cenários histórico completo, aluno sem turma concluída (vazio), edição controlada habilitada por parâmetro, histórico com escola de origem, PDF.
- **Rastreabilidade**: BP AVA-09, MAT-09, PIL-07/PIL-09, RQ-PAR-01; UI-12; endpoints doc 06 §3.14.

---

## TELA-0792 — Alteração de notas em lote (com simulação)

- **Rota**: `/pedagogico/notas/lotes` (privada; `colaborador:modulo=avaliacao`)
- **Persona(s)**: Coordenação / Administrador.
- **Padrão de página** (UI-10): Wizard — **framework de lote** (filtrar → editar → **simular** → processar — PLT-11/PIL-08).
- **Objetivo**: Alterar notas **em lote** entre diários/turmas (ex.: aplicar um ajuste, importar padrão de avaliação) pelo framework de lote com **simulação obrigatória** (PIL-08): sem simulação registrada, não processa (`422`). Fases **calculadas/virtuais são excluídas** do filtro (invariante 9).
- **Componentes** (doc 01): `Wizard` com Stepper (Filtrar · Editar · Simular · Processar · Resultado), `DataTable` de seleção, `GridEditavel` para o ajuste, `Progress` da fila, `BadgeStatus` (`status.job.*`), log por item.
- **Dados/endpoints** (doc 06): `POST /api/v1/notas/lotes/simulacoes` (simula) e `POST /api/v1/notas/lotes` (processa — exige simulação prévia; fases calculadas/virtuais excluídas) (doc 06 §4 nota / SDD-API doc 03 §8). Estado do lote: a API pública tem `GET /api/publica/v1/lotes/{id}`, mas **`[LACUNA]`** não há equivalente de consulta de lote interno no app (ver §Lacunas). Query keys `["pedagogico","notas","lotes",...]`; ambos com `Idempotency-Key`.
- **Estados** (RQ-UI): vazio = filtro sem resultados · carregando = _skeleton_/progresso · erro = `<EstadoErro>`; tentar processar sem simulação → `422 simulacao_obrigatoria` exibido como bloqueio explícito do passo.
- **Ações & permissões** (POR-01): `colaborador:modulo=avaliacao`; **simulação obrigatória** antes de processar (guarda do framework — PLT-11/PIL-08); processamento assíncrono com log por item e retry; fases calculadas/virtuais não selecionáveis (invariante 9).
- **Regras de UX**: passo de **simulação não pulável** (Wizard impede avançar sem simular); resultado da simulação mostra o impacto por item antes de confirmar; idempotência por submit; aprovação/efeito segue para confirmação/publicação conforme o fluxo (PIL-05).
- **a11y** (RQ-A11Y): stepper APG; passos navegáveis por teclado; progresso com `aria`; tabela de impacto semântica.
- **Mock-first** (ADR-W-002): cenários filtro vazio, simulação com impacto, tentativa de processar sem simular (`422`), lote processado com erro por item + retry, fase calculada bloqueada.
- **Rastreabilidade**: BP AVA-07, PLT-11, PIL-08, invariante 9/15; UI-11 (Wizard); endpoints doc 06 §4 / SDD-API doc 03 §8.

---

## Referência: o que é compartilhado com os portais (doc 09)

As telas acima são da **app administrativa**. As mesmas capacidades aparecem nos portais, especificadas em detalhe no **doc 09** — aqui só a referência do que é compartilhado:

- **Portal do professor** (`/portal/professor`): diário de classe (TELA-075), chamada (TELA-073, modo seriado), planilha de notas (TELA-076), solicitação de confirmação (TELA-077), rotina de sala (TELA-070/071 no modo infantil). Acesso **derivado da alocação** turma×disciplina (PES-05) — sem alocação, sem portal.
- **Portal do responsável** (`/portal/responsavel`): diário de rotina consolidado do filho (TELA-072, leitura + mensagens/medicações), boletim e protocolo (TELA-0790), apuração de frequência (TELA-073). Filtrado por **atribuição** parente×aluno (PES-02); RespLegal sempre vê os dados do filho (PES-03).
- **Portal do aluno** (`/portal/aluno`): boletim (TELA-0790, leitura), atividades/tarefas (de TELA-075), frequência (TELA-073, leitura).

Os componentes e hooks de dados (`features/rotina/`, `features/pedagogico/`) são **reutilizados** pelos portais com guarda de perfil e escopo de leitura próprios; nenhuma regra de negócio é duplicada (doc 00 §2).

---

## Lacunas de contrato

Registradas também em [PENDENCIAS.md](../PENDENCIAS.md) (tipo `contrato`/`api-cross`); cada uma segue com handler mock provisório marcado `// LACUNA: SIG-…` (ADR-W-002).

| ID | Lacuna | Telas | Encaminhamento |
|---|---|---|---|
| PW-070 | **Gravação consolidada de rotina por turma**: o doc 06 só tem consolidado **por aluno** (`POST /api/v1/alunos/{id}/diario`) e escritas pontuais por categoria; não há endpoint de gravação por turma. O "salvar consolidado" da grade (TELA-071) é emulado por **fan-out por aluno** com `Idempotency-Key` por chamada. | TELA-071 | Confirmar com o dono da API se haverá um `POST /api/v1/turmas/{id}/diario` consolidado; até lá, fan-out idempotente. |
| PW-071 | **Consulta de estado/log de job interno do app** por `job_id` ausente no doc 06 para: confirmação de notas (TELA-077), publicação de boletim (TELA-079), lote de notas (TELA-0792). A API pública tem `GET /api/publica/v1/lotes/{id}`, mas o app (`/api/v1`) não expõe equivalente. | TELA-077, TELA-079, TELA-0792 | Solicitar um `GET /api/v1/lotes/{id}` (ou `…/jobs/{id}`) no contrato do app; mock provisório com polling até publicar. |
| PW-072 | **Edição de nota no histórico escolar**: o doc 06 expõe só `GET /api/v1/alunos/{id}/historico-escolar`; a edição controlada por parâmetro (AVA-09) **não tem endpoint de escrita** (a SDD-API marca `[LACUNA]` sobre autorização). | TELA-0791 | Definir endpoint de escrita + autorização (assumido `colaborador:modulo=secretaria` com auditoria); UI esconde a ação até existir. |
| PW-073 | **Leitura de fases/sistema de avaliação para preencher filtros e cabeçalhos** (nomes/siglas de fase, datas-limite) é assumida via `GET /api/v1/fases-nota` / `/sistemas-avaliacao` (doc 06 §3.14 lista CRUD). Confirmar que a leitura está liberada para `professor:alocacao` (e não só `modulo=avaliacao`), senão a planilha/diário do professor não consegue rotular as fases. | TELA-074, TELA-076, TELA-078 | Confirmar autorização de leitura das fases para o professor. |
| PW-074 | **Avaliação por competência e por relatório (descritiva)**: a SDD-API marca `[LACUNA]` (índices/planilha de competência não detalhados). As telas preveem a descritiva (aderente ao infantil/Montessori) e a competência como estrutura mínima espelhando a planilha, a detalhar com a escola-piloto. | TELA-076, TELA-078 | Detalhar com a escola-piloto; estrutura mínima por ora. |

---

## Adições à NavSidebar

Itens da **Administração da escola** (doc 03 §3), categoria **Rotina/Pedagógico**, filtrados por papel/módulo (`useAutorizacao`):

| Item | Rota | Sub-itens | Visibilidade (POR-01) | Badge de status |
|---|---|---|---|---|
| **Rotina (infantil)** | `/rotina` | Visão de sala (turma do dia) · Registro em lote · Frequência | `colaborador:modulo=rotina` | presença parcial pendente de fechamento (âmbar) |
| **Diário de classe** | `/pedagogico/turmas/.../diarios-classe` | Diários por turma · Aulas/Conteúdo/Tarefas | `professor:alocacao` ∨ `colaborador:modulo=avaliacao` | diários por concluir (âmbar) |
| **Notas** | `/pedagogico/diarios-classe/.../planilha-notas` | Planilha · Confirmações · Alteração em lote | `professor:alocacao` ∨ `colaborador:modulo=avaliacao` | confirmações pendentes (âmbar); job em erro (vermelho) |
| **Boletim** | `/pedagogico/boletins/publicacoes` | Publicações · Boletim do aluno | `colaborador:modulo=avaliacao` | publicação bloqueada por impedimento (âmbar) |
| **Configurações › Avaliação** | `/config/avaliacao/sistemas` | Sistemas · Fases · Fórmulas · Conceitos · Definições de boletim | **Administrador** (edição); leitura `colaborador:modulo=avaliacao` | sistema bloqueado / validação com falha (âmbar) |

No **Portal do professor** (doc 03 §3 / doc 09): Diário/Chamada → TELA-073/075; Notas → TELA-076/077. No **Portal do responsável**: o diário (TELA-072), boletim (TELA-0790) e frequência (TELA-073) aparecem dentro do hub por aluno. Os badges consomem tokens de domínio (`status.academico.*`, `status.job.*`, `status.impedimento.*` — doc 01 §1.3); ordenação definitiva pende de **PW-011**.

---

## Cobertura

**IDs de domínio cobertos**

| ID | Onde | 
|---|---|
| ROT-01 (diário de rotina, agregador do dia) | TELA-070, TELA-072 |
| ROT-02 (refeições/escala, medicação por horário, fralda, repouso) | TELA-070, TELA-071, TELA-072 |
| ROT-03 (operação de sala, presença parcial, fechamento noturno) | TELA-070, TELA-071, TELA-073 |
| ROT-07 (ficha médica — alerta de restrição alimentar) | referenciada em TELA-070/072 (tela própria no doc 05/09) |
| ACA-13 / C5 (frequência nos 2 modos; apuração única) | TELA-073 |
| AVA-01 (sistema de avaliação) | TELA-078 |
| AVA-02 (fase de nota, datas-limite, dispensa automática) | TELA-076, TELA-078 |
| AVA-03 (fórmulas, roteamento condicional, snapshot, parâmetros de cálculo) | TELA-078, TELA-076 |
| AVA-04 (aprovação por nota **E** frequência) | TELA-073, TELA-077, TELA-078 |
| AVA-05 (conceitos, descritiva, competência) | TELA-078 (lacuna PW-074) |
| AVA-06 (diário de classe: aulas/conteúdo/tarefas) | TELA-074, TELA-075 |
| AVA-07 (planilha, confirmação/fila, lote com simulação) | TELA-076, TELA-077, TELA-0792 |
| AVA-08 (boletim: definição, publicação, protocolo) | TELA-079, TELA-0790 |
| AVA-09 (histórico escolar) | TELA-0791 |
| DF-1 (rotina infantil integral, presença parcial, tempo quase real) | TELA-070, TELA-071, TELA-072 |
| DF-3 (privacidade de acesso por atribuição/RespLegal) | TELA-072, TELA-0790 |
| PIL-05 (aprovação humana: confirmação de notas, publicação de boletim) | TELA-077, TELA-079 |
| PIL-06 (impedimento por canal no boletim) | TELA-079, TELA-0790 |
| PIL-08 / PLT-11 (lote com simulação obrigatória) | TELA-0792 |
| PIL-12 / PLT-12 (fila assíncrona com log por item) | TELA-077, TELA-079, TELA-0792 |
| PES-03 (RespLegal nunca perde acesso aos dados do filho) | TELA-072, TELA-0790, TELA-0791 |
| PES-05 (acesso do professor derivado da alocação) | TELA-074, TELA-075, TELA-076 |
| RQ-PAR-01 (nada de bimestre/data hardcoded — fases configuradas) | TELA-074, TELA-076, TELA-078, TELA-0790 |
| RQ-LOC (resiliência em horário letivo: salvar parcial/idempotente/recuperável) | TELA-070, TELA-071, TELA-073, TELA-076 |
| Invariantes 5/6/7/8/9/14/15 (BP doc 02 §10) | TELA-070/073 (5/6/7), TELA-078 (8/9), TELA-079 (14), TELA-0792 (9/15) |

**Componentes do design system exercitados**: `GridEditavel` (UI-10 — TELA-071/073/076/0792, núcleo crítico), `DataTable` (UI-10), `HubAbas`/Hub 360° (UI-13), `Calendario` (UI-11), `RichText`/Tiptap (UI-11 — TELA-075/079), `Wizard` (UI-11 — TELA-0792), `Timeline`, `Progress`/`Loader` (UI-12), `BadgeStatus` (UI-12 + tokens de domínio §1.3), recurso binário autorizado (doc 02 §1.4 — receitas, PDFs de boletim/histórico).

**Endpoints do doc 06 consumidos** (todos canônicos): §3.4 (rotina/diário/medicações), §3.10 (turmas/frequência/refeições/repousos/fraldas), §3.14 + SDD-API doc 03 §7/§8 (frequência consolidada, ficha médica, diários de classe, planilha, confirmações, definições/publicações de boletim, boletins, protocolos, histórico, lotes de notas), §4 (lotes). Nenhum endpoint inventado; **5 lacunas** registradas (PW-070..074).

**Telas catalogadas**: 13 (TELA-070..0792). Faixa 070..079 conforme escopo, com 0790/0791/0792 para boletim do aluno, histórico e lote de notas.
