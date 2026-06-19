# 05 — Telas: Estrutura Acadêmica e Hub do Aluno

> Documento 05 do SDD do frontend (catálogo de telas). Especifica, no template `TELA-xxx` do [doc 03 §5](../03-navegacao.md), as telas do domínio **Estrutura Acadêmica configurável** (períodos/ano letivo, cursos, agrupamentos/séries, níveis, turnos, permanência, tipos de horário, disciplinas e **grade curricular**, situações do aluno) e da **operação centrada no aluno** (turmas, enturmação e o **Hub 360º do aluno — UI-13**).
>
> **Fontes de domínio**: BP [02 — Domínio Acadêmico](../../bp/bp_sige_novo/02-dominio-academico.md) (`ACA-`, `MAT-`, `ROT-`, `PIL-`, glossário do BP [00](../../bp/bp_sige_novo/00-visao-e-principios.md)); SDD da API [03 — Domínio Acadêmico](../../sdd/03-dominio-academico.md) (services e endpoints) e [06 — Contrato de API](../../sdd/06-contrato-api.md) (canônico para todo endpoint).
>
> **Precedência** (README do SDD §«Precedência»): contrato de endpoint = doc 06 da API; design system/a11y = BP doc 05 + docs [01](../01-design-system.md); regra de negócio = BP 02 + SDD-API 03. Toda tela herda as regras gerais do doc 03 §5 (envelope/erros pelo cliente, centavos/datas na borda, binários autorizados, três estados de página, a11y como gate, navegabilidade mock como pronto) — não repetidas em cada ficha.
>
> **Princípios aplicados**: parametrização em camadas (TEC-12 — a UI lê opções/efeitos **resolvidos** do contrato; nunca decide regra); situação como meta-modelo (PIL-04); seeds protegidos (PIL-03 — UI bloqueia remoção/edição de semântica de seed); encadeamento temporal (PIL-11 — `próximo período`/`próxima série`); soft delete (PIL-10 — inativar com motivo, nunca apagar); auditoria/override (PIL-06/07). Os endpoints administrativos deste domínio exigem `colaborador:modulo=estrutura` ou `=matricula`; a UI **reflete** a autorização (doc 02 §4), mas a barreira real é da API.

---

## Índice das telas

| TELA | Nome | Padrão | Rota |
|---|---|---|---|
| TELA-050 | Períodos letivos e calendário | Lista + Formulário + Calendário | `/config/academico/periodos` |
| TELA-051 | Cursos | Lista + Formulário | `/config/academico/cursos` |
| TELA-052 | Agrupamentos, séries e níveis | Lista + Formulário | `/config/academico/series` |
| TELA-053 | Turnos, permanência e tipos de horário | Lista + Formulário | `/config/academico/horarios` |
| TELA-054 | Disciplinas e grade curricular | Lista + TreeView | `/config/academico/grade` |
| TELA-055 | Situações do aluno (meta-modelo) | Lista + Formulário | `/config/academico/situacoes` |
| TELA-056 | Turmas (lista e ocupação) | Lista | `/academico/turmas` |
| TELA-057 | Cadastro de turma | Wizard | `/academico/turmas/nova` · `/:id/editar` |
| TELA-058 | Enturmação (vínculo aluno×turma×período) | Formulário/Detalhe | `/academico/enturmacoes/:id` · `/nova` |
| TELA-059 | Hub 360º do aluno — shell | Detalhe/Hub (UI-13) | `/alunos/:id` |
| TELA-0590 | Hub · aba Cadastro | Aba (contêiner → doc 04) | `/alunos/:id/cadastro` |
| TELA-0591 | Hub · aba Ficha médica | Aba (nativa) | `/alunos/:id/ficha-medica` |
| TELA-0592 | Hub · aba Turmas e atendimento | Aba (nativa) | `/alunos/:id/atendimento` |
| TELA-0593 | Hub · aba Ocorrências | Aba (contêiner → doc 09) | `/alunos/:id/ocorrencias` |
| TELA-0594 | Hub · aba Histórico e boletins | Aba (contêiner → doc 07) | `/alunos/:id/historico` |
| TELA-0595 | Hub · aba Descontos e cobranças | Aba (contêiner → doc 08) | `/alunos/:id/financeiro` |
| TELA-0596 | Hub · aba Diário | Aba (contêiner → doc 07) | `/alunos/:id/diario` |

---

## TELA-050 — Períodos letivos e calendário

- **Rota**: `/config/academico/periodos` (privada; guarda `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador, Secretaria/Coordenação (configuração de estrutura)
- **Padrão de página** (UI-10): Lista (períodos) + Formulário (período) + **Calendário** (feriados/dias letivos) em painel de detalhe
- **Objetivo**: Cadastrar e manter os períodos/anos letivos (ACA-05), definir **o corrente** (invariante 1 — só um por vez), encadear o `próximo período` (PIL-11) e administrar o **calendário** (dias letivos e feriados com efeitos tipados, cópia entre períodos — RQ-PAR-02).
- **Componentes** (doc 01): `DataTable` (períodos), `Form/*` (sigla, nome, datas início/fim, janela de renovação, `próximo período` via Combobox), `Calendario` (dias letivos/feriados), `BadgeStatus` (`corrente`/`encerrado`/`futuro`), `Dialog` (confirmar troca de corrente; copiar feriados).
- **Dados/endpoints** (doc 06 / SDD-API 03 §3):
  - `GET/POST/PUT/DELETE /api/v1/periodos-letivos` · `/{id}` — CRUD (query key `[academico, periodos]`).
  - `POST /api/v1/periodos-letivos/{id}/corrente` — troca o corrente (transação única, atômica). Setter de estado puro nomeado no singular (doc 06 §1.2).
  - `GET/POST/PUT/DELETE /api/v1/dias-letivos` · `/api/v1/feriados`; `POST /api/v1/feriados/copias` — copia feriados entre períodos.
  - Cálculo de dias/semanas letivas (descontando feriados) é da API; a tela **exibe** o resultado, não recalcula.
- **Estados** (RQ-UI): vazio «Nenhum período letivo cadastrado — crie o primeiro ano letivo» (ação primária Novo período); carregando skeleton de lista + calendário; erro com `codigo` (ex.: tentativa de segundo corrente).
- **Ações & permissões** (POR-01): criar/editar/inativar período (`modulo=estrutura`); definir corrente (confirmação obrigatória — muda o contexto de toda a app, doc 03/ContextBar); copiar feriados (Wizard simples ou Dialog de origem→destino). Inativação é **soft delete com motivo** (PIL-10), nunca exclusão física.
- **Regras de UX**: trocar o corrente exibe Dialog de confirmação explicando o impacto (seletor de período da ContextBar passa a usar o novo corrente); datas civis exibidas `DD/MM/AAAA` (doc 02 §8); a tela **não** fixa ano/data em código (RQ-PAR-01) — tudo vem do cadastro; efeito de feriado (financeiro etc.) é exibido como rótulo resolvido do contrato (TEC-12).
- **a11y** (RQ-A11Y): `Calendario` navegável por teclado (APG); troca de corrente confirmada com foco preso no Dialog; badge de situação com texto, não só cor.
- **Mock-first** (ADR-W-002): cenários — lista vazia; um período corrente + um futuro encadeado; tentativa de definir segundo corrente → erro de regra; cópia de feriados gerando conflito de data.
- **Rastreabilidade**: BP ACA-05, PIL-11, RQ-PAR-01/02, invariante acadêmica 1; UI-06/10/11. Endpoints doc 06 §3.11 (calendário de app é leitura) + SDD-API 03 §3 (CRUD administrativo).

---

## TELA-051 — Cursos

- **Rota**: `/config/academico/cursos` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador, Coordenação
- **Padrão de página** (UI-10): Lista + Formulário (Drawer/rota de detalhe)
- **Objetivo**: Cadastrar os cursos/segmentos (ACA-06): nome, código, modalidade, flag **oficial**, portaria de autorização, coordenador responsável, **serviço financeiro** associado, código de integração; vincular agrupamentos/séries conforme o template (ACA-03/04).
- **Componentes** (doc 01): `DataTable` (cursos, filtro por modalidade/oficial na URL), `Form/*` (Combobox de coordenador = colaborador; Combobox de serviço financeiro), `BadgeStatus` (oficial/livre).
- **Dados/endpoints**: `CRUD /api/v1/cursos` (SDD-API 03 §3, `modulo=estrutura`). Combobox de coordenador consome busca de colaboradores (doc 04); serviço financeiro consome cadastro do financeiro (doc 08) — leitura.
- **Estados**: vazio «Nenhum curso — comece pela estrutura do seu segmento»; carregando skeleton; erro por `codigo`.
- **Ações & permissões**: criar/editar/inativar (soft delete com motivo — PIL-10). O **template aplicado na ativação do tenant** (PLT-04/ACA-03) traz cursos seed; a UI sinaliza itens de template e respeita seeds protegidos (PIL-03).
- **Regras de UX**: a flag «oficial» determina obrigatoriedade da portaria (validação do schema espelha o contrato); a UI não infere modalidade — lê o catálogo resolvido (TEC-12).
- **a11y**: campos com rótulo (RQ-A11Y-01); filtros de tabela operáveis por teclado.
- **Mock-first**: lista vazia; curso oficial com portaria; curso livre/extracurricular; inativação com motivo.
- **Rastreabilidade**: BP ACA-06, ACA-03/04, PLT-04, PIL-03/10; UI-10/11. SDD-API 03 §3.

---

## TELA-052 — Agrupamentos, séries e níveis

- **Rota**: `/config/academico/series` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador, Coordenação
- **Padrão de página** (UI-10): Lista (com abas por dimensão: Agrupamentos · Séries · Níveis) + Formulário
- **Objetivo**: Configurar o **nível estrutural** do curso conforme o template (ACA-04): **agrupamento etário + nível** (template infantil, ACA-07) ou **série** (template seriado, ACA-08). Manter o encadeamento `próxima série`/progressão por idade (PIL-11) que habilita promoção/renovação em lote.
- **Componentes** (doc 01): `Tabs` (Agrupamentos/Séries/Níveis), `DataTable`, `Form/*`. Para **agrupamento**: faixa etária em meses (mín/máx), ordenação. Para **série**: nome, código, **prefixo de matrícula**, **serviço financeiro padrão**, **próxima série** (Combobox encadeamento), código Educacenso, flags `permite matrícula repetida`, `dependências`/`quantidade de dependências`, situações default de resultado (FK → situações, TELA-055), flags `utiliza avaliação por nota/meta/relatório`, `utiliza rotina de educação infantil`, `permitir saída sozinho`.
- **Dados/endpoints**: `CRUD /api/v1/agrupamentos` · `/niveis` · `/series` (SDD-API 03 §3, `modulo=estrutura`). Situações default referenciam `/api/v1/situacoes-aluno` (TELA-055).
- **Estados**: vazio por dimensão (cada aba tem seu empty, ex. «Este template não usa agrupamento etário»); carregando; erro por `codigo`.
- **Ações & permissões**: criar/editar/inativar (soft delete). O encadeamento `próxima série` é editável só dentro do mesmo curso/segmento; UI bloqueia ciclo (reflete validação do contrato).
- **Regras de UX**: as flags de série (avaliação por nota/relatório, rotina infantil) **ativam dimensões** do modelo (TEC-12) — a UI mostra/oculta campos dependentes lendo o efeito resolvido, sem decidir a regra. Faixa etária em meses; no infantil o agrupamento é **calculado** pela data de nascimento (invariante 2) — a tela só configura as faixas; a classificação é da API.
- **a11y**: abas APG; combobox de `próxima série` com busca acessível.
- **Mock-first**: template infantil (agrupamentos+níveis, sem séries); template seriado (séries com próxima série encadeada); série terminal sem próxima série; tentativa de ciclo de encadeamento → erro.
- **Rastreabilidade**: BP ACA-07/08, ACA-04, PIL-11, invariante 2; UI-10/11. SDD-API 03 §3.

---

## TELA-053 — Turnos, permanência e tipos de horário

- **Rota**: `/config/academico/horarios` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador, Coordenação/Secretaria
- **Padrão de página** (UI-10): Lista (abas: Turnos · Permanência · Tipos de horário) + Formulário
- **Objetivo**: Manter as três dimensões-âncora do modelo de creche, preservadas para qualquer template (ACA-04): **turno**, **permanência** (carga diária — integral/parcial) e **tipo de horário** (ACA-11: malha de até 8 slots de aula por turno + tolerância de atraso). Alimenta turmas e o quadro de disponibilidade do professor (PES-04).
- **Componentes** (doc 01): `Tabs`, `DataTable`, `Form/*` (janela de entrada/saída por turno; slots de aula do tipo de horário; tolerância em minutos).
- **Dados/endpoints**: `CRUD /api/v1/tipos-horario` (SDD-API 03 §3, `modulo=estrutura`). `[LACUNA]` Turno e permanência aparecem como **dimensões de atendimento/turma** no domínio (ACA-04/09) mas **não há endpoint CRUD dedicado** no doc 06 nem em SDD-API 03 §3 — ver «Lacunas de contrato».
- **Estados**: vazio por aba; carregando; erro por `codigo`.
- **Ações & permissões**: criar/editar/inativar (soft delete).
- **Regras de UX**: horário inicial < final (invariante 3 — validação espelha o contrato; UI impede submit inconsistente); slots exibidos como malha tokenizada; tolerância em minutos sem hardcode.
- **a11y**: edição de slots por teclado; rótulos por slot.
- **Mock-first**: tipo de horário com 4 slots de manhã; permanência integral × parcial; turno noturno; horário inválido (início ≥ fim) → erro.
- **Rastreabilidade**: BP ACA-11, ACA-04, PES-04, invariante 3; UI-10/11. SDD-API 03 §3 (tipos-horario); `[LACUNA]` turno/permanência.

---

## TELA-054 — Disciplinas e grade curricular

- **Rota**: `/config/academico/grade` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador, Coordenação (template seriado)
- **Padrão de página** (UI-10): Lista (disciplinas) + **TreeView** (grade curricular)
- **Objetivo**: Cadastrar disciplinas (ACA-10: nome, sigla, tipo normal/composta, agrupamento de área BNCC, ordem, código MEC/Educacenso; **compostas** mãe+componentes; pseudo-disciplina de **frequência diária**) e montar a **Grade Curricular** = disciplina × série × período (carga anual/semanal hora-relógio/hora-aula, `requer nota`, `usa conceito`, ordem no boletim, exibe em boletim/ata/histórico, conteúdo programático, disciplina alternativa, itinerários NEM).
- **Componentes** (doc 01): `DataTable` (disciplinas); **`TreeView` com checkboxes tri-state** (UI-10) para compor a grade por **série → área BNCC → disciplina → componentes** (pai/indeterminado/filho); `Form/*` para os atributos de cada item de grade.
- **Dados/endpoints**: `CRUD /api/v1/disciplinas` · `/grades-curriculares` (SDD-API 03 §3, `modulo=estrutura`). Disciplinas compostas e pseudo-disciplina de frequência são tipos do cadastro (lidos do contrato, não decididos na UI).
- **Estados**: vazio «Este segmento não usa grade curricular» (templates infantis); carregando skeleton de árvore; erro por `codigo`.
- **Ações & permissões**: criar/editar/inativar disciplina; incluir/remover disciplina na grade de uma série×período via TreeView; soft delete.
- **Regras de UX**: a TreeView usa estado tri-state (selecionar a área seleciona componentes); disciplina composta mostra mãe + componentes aninhados; `usa conceito`/`requer nota` são flags resolvidas que ativam dimensões de boletim (TEC-12); a grade é por série **e** período — seletor de período na ContextBar.
- **a11y**: TreeView APG (`aria-checked`, navegação por setas — doc 01 §3.1); cada nó com rótulo.
- **Mock-first**: série fundamental com BNCC + disciplina composta (mãe+2 componentes); disciplina alternativa; itinerário NEM por área; segmento infantil sem grade (empty).
- **Rastreabilidade**: BP ACA-10, ACA-04; UI-10 (TreeView), UI-13 contexto. SDD-API 03 §3.

---

## TELA-055 — Situações do aluno (meta-modelo)

- **Rota**: `/config/academico/situacoes` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista + Formulário
- **Objetivo**: Manter o cadastro configurável de **situação do aluno na turma** (PIL-04 / MAT-10): cada situação mapeia a **situação de sistema** (seleção/pré-matrícula/ativo/inativo), **situação acadêmica** (aprovado/reprovado/cursando), **situação Educacenso**, e **flags de comportamento** (digita nota/falta, permite assinatura eletrônica, mantém acesso do parente, corta geração de cobrança, reativável). Respeitar **seeds protegidos** (PIL-03): seeds de sistema não removíveis e com semântica imutável.
- **Componentes** (doc 01): `DataTable` (situações; coluna de origem seed/escola), `Form/*` (selects de domínio fixo lidos do contrato; switches de flags), `BadgeStatus` (consome tokens `status.matricula.*` — doc 01 §1.3), `Dialog` (impedir DELETE de seed).
- **Dados/endpoints**: `CRUD /api/v1/situacoes-aluno` (SDD-API 03 §5, `modulo=estrutura`). `DELETE` de seed → `422` com constraint nomeada (a UI desabilita a ação e, se tentada, mostra o `codigo`).
- **Estados**: vazio (improvável — seeds existem após ativação); carregando; erro por `codigo` (ex.: remoção de seed).
- **Ações & permissões**: criar **situações novas**; editar flags de **não-seed**; UI **bloqueia** alterar a semântica de seed (PIL-03) — campos de domínio fixo da seed ficam somente-leitura. Soft delete (PIL-10) para situações da escola.
- **Regras de UX**: os domínios fixos (sistema/acadêmica/Educacenso) e as flags vêm **resolvidos do contrato** (TEC-12) — a UI não enumera valores em código; flags têm explicação inline do efeito (ex.: «corta geração de cobrança» → impede títulos futuros, doc 08); seed exibe selo «sistema — protegida».
- **a11y**: switches com nome acessível (RQ-A11Y-03); selos de seed lidos por leitor de tela.
- **Mock-first**: seeds (Ativo/Cursando, Cancelado reativável, Finalizado); criar «Lista de espera»; tentar excluir seed → erro 422; situação com `corta cobrança` sinalizada.
- **Rastreabilidade**: BP MAT-10, PIL-03/04, invariante 11; UI-10/11; tokens doc 01 §1.3. SDD-API 03 §5.

---

## TELA-056 — Turmas (lista e ocupação)

- **Rota**: `/academico/turmas` (privada; `colaborador:modulo=estrutura` para gerir, `=matricula` para ocupação)
- **Persona(s)**: Secretaria, Coordenação, Administrador
- **Padrão de página** (UI-10): Lista
- **Objetivo**: Listar turmas do período com **ocupação projetada** (ACA-09): vagas regulares × inclusivas, ocupadas × projetadas (considerando trocas de turma aprovadas e ainda não implementadas — invariante 4). Ponto de entrada para criar turma (TELA-057) e abrir a turma.
- **Componentes** (doc 01): `DataTable` (turmas; filtros por curso/série/turno/situação na URL; paginação server-side), `BadgeStatus` (ocupação: lotada/disponível/inclusiva), `KpiCard` opcional (ocupação total) com link para a lista-alvo (PLT-16).
- **Dados/endpoints**:
  - `GET /api/v1/turmas` (SDD-API 03 §3 administrativo / doc 06 §3.10 para visão de colaborador) — lista do ano letivo corrente do calendário.
  - `GET /api/v1/turmas/{id}/ocupacao` (SDD-API 03 §3, `modulo=matricula`) — vagas regulares/inclusivas × ocupadas × projetadas.
- **Estados**: vazio «Nenhuma turma neste período» (ação Nova turma); carregando skeleton de tabela; erro por `codigo`.
- **Ações & permissões**: criar (→ TELA-057); editar/inativar (soft delete); finalizar turmas é **irreversível** e ocorre via lote de promoção (doc 06/SDD-API 03 §4 — `/api/v1/turmas/finalizacoes/lotes`), fora desta tela de leitura.
- **Regras de UX**: ocupação **separa** vagas regulares de inclusivas (não soma) — diferencial de inclusão preservado (invariante 4); a projeção inclui trocas aprovadas não implementadas, com rótulo explicando; seletor de período na ContextBar.
- **a11y**: tabela com cabeçalhos associados; badge de ocupação com texto.
- **Mock-first**: lista com turma lotada (regular) mas com vaga inclusiva; turma com troca projetada; lista vazia; erro de carregamento.
- **Rastreabilidade**: BP ACA-09, invariante 4, PLT-16; UI-10. Endpoints doc 06 §3.10 + SDD-API 03 §3.

---

## TELA-057 — Cadastro de turma (Wizard)

- **Rota**: `/academico/turmas/nova` · `/academico/turmas/:id/editar` (privada; `colaborador:modulo=estrutura`)
- **Persona(s)**: Secretaria, Coordenação, Administrador
- **Padrão de página** (UI-10): **Wizard** com Stepper (UI-11)
- **Objetivo**: Criar/editar turma (ACA-09) com todos os campos e validar as invariantes de ativação (≥1 colaborador, horário início<fim).
- **Componentes** (doc 01): `Wizard` (passos navegáveis, validação por passo, _draft_ recuperável, resumo final), `Form/*` (Combobox de curso/agrupamento-série/colaboradores; máscaras de data), `Calendario`/seletor de tipo de horário, `BadgeStatus`.
- **Passos** (sugestão de UX, validação por passo):
  1. **Identificação**: nome, sigla/código, curso, agrupamento/série, período, sala.
  2. **Capacidade**: vagas regulares e inclusivas **separadas**, turno, permanência, tipo de horário (TELA-053), datas início/fim, **modo de frequência** (presença diária × por aula — C5/ACA-13).
  3. **Elegibilidade**: nascimento mín/máx, sexo, pré-requisito «exigir vínculo em outra turma» (extracurriculares), código INEP.
  4. **Equipe e serviços**: colaboradores responsáveis/coordenador (≥1 — invariante 3), serviço de mensalidade, modelo de contrato, tipos de refeição servidos (infantil).
  5. **Resumo & confirmação**.
- **Dados/endpoints**: `POST/PATCH /api/v1/turmas` · `/{id}` (SDD-API 03 §3, `modulo=estrutura`). PATCH valida invariante 3 na ativação. Combobox de colaboradores/serviços por busca (docs 04/08, leitura).
- **Estados**: vazio (não aplicável — wizard de criação); carregando (edição: skeleton de form); erro por `codigo` (ex.: horário inválido, sem colaborador).
- **Ações & permissões**: salvar rascunho; criar/editar (`modulo=estrutura`). Escrita sensível envia `Idempotency-Key` (doc 02 §2.3).
- **Regras de UX**: validação por passo impede avançar com horário início ≥ fim ou sem colaborador (espelha invariante 3); vagas regulares e inclusivas em campos distintos; modo de frequência é **propriedade da turma** (invariante 6) e define o restante da operação (rotina/diário); tipos de refeição só aparecem para segmento infantil (efeito resolvido — TEC-12).
- **a11y**: stepper com `aria-current`; erros por campo associados (RQ-A11Y-01); foco move ao primeiro erro do passo.
- **Mock-first**: criação infantil (refeições + presença diária); criação seriada (frequência por aula); tentativa de salvar sem colaborador → erro de regra; edição de turma existente; draft recuperado.
- **Rastreabilidade**: BP ACA-09, ACA-13/C5, invariantes 3/6; UI-11 (Wizard). SDD-API 03 §3.

---

## TELA-058 — Enturmação (vínculo aluno×turma×período)

- **Rota**: `/academico/enturmacoes/:id` · `/academico/enturmacoes/nova` (privada; `colaborador:modulo=matricula`)
- **Persona(s)**: Secretaria, Coordenação
- **Padrão de página** (UI-10): Formulário/Detalhe (também acessível como ação dentro do Hub do aluno — TELA-0592)
- **Objetivo**: Criar/editar a **enturmação** (MAT-01), entidade central que reúne: número de matrícula (sequencial nomeado, prefixo da série — PLT-21), datas de matrícula/efetivação/início, **situação do aluno** (PIL-04 — TELA-055), responsáveis do vínculo (principal/secundário, cada um com papel), dados financeiros (responsável financeiro, plano/forma, dia de vencimento), serviços contratados (obrigatórios/opcionais), tipos de refeição, turmas (uma por tipo de serviço). Suportar **planos distintos** para pré-matrícula e matrícula efetivada e a **matrícula apesar de impedimento** (override auditado).
- **Componentes** (doc 01): `Form/*` (Combobox de turma elegível, de situação, de responsáveis com papel; máscara de dia de vencimento; valores em centavos), `BadgeStatus` (situação via tokens `status.matricula.*`), `BadgeStatus` de impedimento (`status.impedimento.*` — PIL-06), `Dialog` de override com justificativa, `Timeline` (histórico de situação/atendimento).
- **Dados/endpoints** (doc 06 / SDD-API 03 §4):
  - `GET/POST/PATCH /api/v1/enturmacoes` · `/{id}` — vínculo central. Override de impedimento exige `justificativa` no payload (auditado — PIL-07).
  - `POST /api/v1/enturmacoes/{id}/trocas-turma` — troca de turma (entra na ocupação projetada da destino — invariante 4).
  - `POST /api/v1/enturmacoes/{id}/cancelamentos` · `/{id}/reativacoes` — MAT-07 (reativação só se a situação for `reativável`).
  - Vagas/elegibilidade da turma validadas na criação pela API (a UI reflete).
- **Estados**: vazio (criação); carregando (detalhe: skeleton); erro por `codigo` (ex.: turma sem vaga, situação não reativável, `vinculo_inexistente`).
- **Ações & permissões** (POR-01): criar/editar enturmação (`modulo=matricula`); cancelar/reativar; trocar turma. **Impedimentos aplicáveis** (PIL-06): se houver impedimento, criar/efetivar exige override com justificativa (modal) — a UI nunca decide o bloqueio, lê do contrato e oferece o override auditado; **responsável legal nunca perde acesso aos dados do filho** (PES-03 — regra fixa refletida pelo cliente, doc 02 §4).
- **Regras de UX**: valores em **centavos**/exibição em Real (doc 02 §8); número de matrícula é gerado pela API (PLT-21) — somente-leitura; troca de situação respeita a semântica de seed (corta cobrança/reativável vêm da situação — TELA-055); cancelamento mantém acesso do parente até a data efetiva (propriedade declarativa da situação — MAT-07); aluno deve pertencer a ≥1 turma (a UI impede remover a última — invariante 3).
- **a11y**: combobox de turma/responsável acessível; Dialog de override com foco preso; badges com texto.
- **Mock-first**: enturmação ativa; criação em pré-matrícula com plano específico; turma sem vaga → erro; criação com impedimento ativo → fluxo de override com justificativa; cancelamento reativável vs finalizado.
- **Rastreabilidade**: BP MAT-01/02/07, PIL-04/06/07, PES-03, PLT-21, invariantes 3/4/11/13; UI-10/12; tokens doc 01 §1.3. Endpoints SDD-API 03 §4 (canônico) + doc 06.

---

## TELA-059 — Hub 360º do aluno — shell (UI-13)

- **Rota**: `/alunos/:id` → redireciona para a aba padrão `/alunos/:id/cadastro` (privada; visibilidade de abas por autorização — POR-01)
- **Persona(s)**: Secretaria (operação centrada no aluno), Coordenação/Direção; portais reusam o mesmo padrão para responsável/aluno (doc 09).
- **Padrão de página** (UI-10): **Detalhe/Hub** com **abas persistentes na URL** (`HubAbas` — UI-13)
- **Objetivo**: Materializar o **padrão-chave** do produto: um registro de aluno, múltiplas abas (cadastro, ficha médica, turmas/atendimento, ocorrências, histórico, descontos/cobranças, diário — BP §9). A **shell** carrega o cabeçalho do aluno e orquestra as abas; cada aba carrega dados sob demanda (lazy) e tem seus próprios três estados.
- **Componentes** (doc 01): `HubAbas` (`compostos/HubAbas` — abas na URL, contexto de período/ano na ContextBar), `Avatar` (binário autorizado — doc 02 §1.4), `BadgeStatus` (situação atual da enturmação + situação financeira), barra de identificação (nome, nome social, idade, matrícula vigente — **dados pessoais detalhados ficam na aba Cadastro, doc 04**), `BadgeStatus` de impedimento agregado (PIL-06).
- **Abas** (cada uma é uma `TELA-059x` abaixo): Cadastro · Ficha médica · Turmas e atendimento · Ocorrências · Histórico e boletins · Descontos e cobranças · Diário. A visibilidade de cada aba deriva de `useAutorizacao` (esconde o que será negado) e do segmento do aluno (ex.: aba Diário só faz sentido em turma de presença diária; aba Histórico/boletins no seriado).
- **Dados/endpoints** (doc 06 §3.3): `GET /api/v1/alunos/{id}` — cabeçalho: dados pessoais + bloco de atendimento (unidade, curso, agrupamento, turno, permanência, horário) + **vínculo do sujeito** (`responsavel_legal`, `responsavel_financeiro`, atribuições). Cada aba consome seu sub-recurso (ver fichas). Query key `[academico, aluno, id]`.
- **Estados** (RQ-UI): vazio não aplicável à shell (aluno existe); carregando = skeleton de cabeçalho + aba ativa; erro = `<EstadoErro>` (incl. `404`/`403`: aluno fora do alcance do sujeito não vaza existência — doc 06 §1.2).
- **Ações & permissões** (POR-01): a shell não escreve; cada aba define suas ações. Impedimentos (PIL-06) badge agregado no cabeçalho com link para o detalhe; **responsável legal nunca perde acesso aos dados do filho** (PES-03 — quando o hub é aberto no portal do responsável, doc 09).
- **Regras de UX**: aba persiste na URL (recarregar mantém a aba); a ContextBar preserva o período/ano selecionado entre abas; CPF e dados sensíveis seguem mascaramento/auditoria (RQ-SEG-05) — revelar é ação explícita (na aba Cadastro, doc 04); avatar por fetch autenticado (nunca `<img src>` por ID — doc 02 §1.4).
- **a11y**: `HubAbas` segue APG _tabs_ (setas, `aria-selected`); foco volta ao conteúdo ao trocar de aba; cabeçalho com landmark.
- **Mock-first**: aluno seriado (todas as abas), aluno infantil (com Diário, sem Histórico de boletins); aluno com impedimento ativo; aluno fora do alcance → `404`.
- **Rastreabilidade**: BP §9 (Hub 360º), UI-13 (HubAbas), PIL-06, PES-03, RQ-SEG-05; endpoints doc 06 §3.3.

---

## TELA-0590 — Hub · aba Cadastro

- **Rota**: `/alunos/:id/cadastro` (aba do hub; privada)
- **Persona(s)**: Secretaria, Coordenação
- **Padrão de página**: Aba do Hub (UI-13) — **contêiner; conteúdo de dados pessoais é dono do doc 04 (Pessoas)**
- **Objetivo**: Apresentar o **cadastro pessoal do aluno e seus parentes/atribuições** dentro do contexto do hub. Esta ficha especifica a aba como **contêiner**; os campos de Pessoa (PES-01: nome/nome social/CPF/RG/endereço/contatos), parentes e atribuições (PES-02), CPF mascarado e revelação auditada (RQ-SEG-05) são **especificados no doc 04 — Pessoas e acesso** e aqui **referenciados, não duplicados**.
- **Componentes** (doc 01): reusa os componentes de pessoa do doc 04 (`Form/*`, lista de parentes com papéis, `BadgeStatus` de papel legal/financeiro/pedagógico, `Avatar`).
- **Dados/endpoints** (doc 06 §3.3 / SDD-API 03 §1): `GET /api/v1/alunos/{id}` (cabeçalho/dados); `GET/POST/PATCH /api/v1/alunos/{id}/parentes` · `/parentes/{id}`; `PUT /api/v1/parentes/{id}/atribuicoes` (rejeita remover acesso do responsável legal — PES-03); `PUT /api/v1/alunos/{id}/avatar`. CRUD administrativo de pessoa/parente detalhado no **doc 04**.
- **Estados**: carregando skeleton de cadastro; erro por `codigo`; (vazio não aplicável).
- **Ações & permissões**: editar dados pessoais e vínculos (`colaborador:modulo=cadastros`); revelar CPF é ação auditada (RQ-SEG-05). **A especificação completa de ações/regras é do doc 04.**
- **Regras de UX**: CPF mascarado por padrão (doc 02 §8); a UI **não pode** remover atribuição que viola PES-03 (reflete a rejeição do contrato).
- **a11y**: herdada dos componentes de pessoa (doc 04).
- **Mock-first**: aluno com 2 responsáveis (legal+financeiro distintos); revelação de CPF auditada; tentativa de remover acesso do responsável legal → erro.
- **Rastreabilidade**: BP PES-01/02/03, RQ-SEG-05; UI-13. **Dono: doc 04**; endpoints doc 06 §3.3 + SDD-API 03 §1.

---

## TELA-0591 — Hub · aba Ficha médica *(nativa deste domínio)*

- **Rota**: `/alunos/:id/ficha-medica` (aba do hub; privada; escopo de **dados sensíveis** — RQ-SEG-05)
- **Persona(s)**: Secretaria/Coordenação (escopo sensível); responsável legal/parente edita conforme toggle de portal (POR-07, no portal — doc 09)
- **Padrão de página**: Aba do Hub (UI-13) — Formulário
- **Objetivo**: Manter a **ficha médica estruturada** 1:1 com o aluno (ROT-07): tipo sanguíneo, SUS, plano de saúde, médico e hospital de remoção, **alergias**, **restrições alimentares**, doenças, deficiências (com laudo), medicação específica, contato de emergência, remédio para febre — com campos-texto dependentes de flags. Alimenta a rotina de refeições/medicações (ROT-02) e o Educacenso (deficiências).
- **Componentes** (doc 01): `Form/*` (switches que revelam campos-texto dependentes; upload de laudo via recurso binário autenticado — doc 02 §1.4), `BadgeStatus` (alerta de alergia/restrição), `Alert` informativo de leitura auditada.
- **Dados/endpoints** (doc 06 §3.14 / SDD-API 03 §6): `GET/PUT /api/v1/alunos/{id}/ficha-medica`. Leitura é **auditada** (acesso sob escopo de dados sensíveis — RQ-SEG-05); PUT pelo responsável condicionado ao toggle POR-07 (portal, doc 09). Laudo de deficiência por endpoint binário autenticado.
- **Estados**: vazio «Ficha médica ainda não preenchida» (ação Preencher); carregando skeleton; erro por `codigo`.
- **Ações & permissões** (POR-01): editar (`colaborador:modulo=rotina`, escopo sensível) ou responsável legal (PUT condicionado a POR-07); upsert auditado com `dados_antes/depois`.
- **Regras de UX**: campos sensíveis (saúde) **segregados** e leitura registrada (RQ-SEG-05); alergias/restrições destacadas com token de status; restrições alimentares **alimentam alerta na rotina de refeições** (ROT-02) — a aba apenas sinaliza o vínculo; flags revelam campos dependentes (TEC-12, efeito resolvido).
- **a11y**: switches com nome; campos dependentes anunciados ao revelar; upload com rótulo (RQ-A11Y-01/03).
- **Mock-first**: ficha vazia; ficha com alergia grave + restrição alimentar; deficiência com laudo anexo; edição auditada (antes/depois).
- **Rastreabilidade**: BP ROT-07, RQ-SEG-05, POR-07; UI-13. Endpoints doc 06 §3.14 + SDD-API 03 §6.

---

## TELA-0592 — Hub · aba Turmas e atendimento *(nativa deste domínio)*

- **Rota**: `/alunos/:id/atendimento` (aba do hub; privada; `colaborador:modulo=matricula`)
- **Persona(s)**: Secretaria, Coordenação
- **Padrão de página**: Aba do Hub (UI-13) — Detalhe + histórico
- **Objetivo**: Apresentar e editar o **atendimento** do aluno (MAT-02 — conjunto acadêmico vigente: unidade, curso, agrupamento/série, nível, turno, permanência, horário, turmas, serviços) e as **enturmações** (atual + histórico), com **detecção de mudança crítica** (confirmação ao alterar serviços) e recálculo financeiro do período. Ponto de entrada para criar/editar enturmação (TELA-058), trocar turma, cancelar/reativar.
- **Componentes** (doc 01): bloco de atendimento vigente, `DataTable`/lista de enturmações por período, `Timeline` (histórico de atendimento — PIL-07), `BadgeStatus` (situação por período), `Dialog` de **confirmação de mudança crítica**, ações de troca de turma/cancelamento/reativação.
- **Dados/endpoints** (doc 06 / SDD-API 03 §4):
  - `GET/PATCH /api/v1/alunos/{id}/atendimento` · `GET /atendimento/historico` — MAT-02; PATCH com `confirmar_mudanca_critica`.
  - `GET/POST/PATCH /api/v1/enturmacoes` · `/{id}` · `POST /{id}/trocas-turma` · `/{id}/cancelamentos` · `/{id}/reativacoes` (detalhe pleno em TELA-058).
  - `GET /api/v1/turmas/{id}/ocupacao` (para validar troca).
- **Estados**: vazio «Aluno sem atendimento neste período»; carregando skeleton; erro por `codigo`.
- **Ações & permissões** (POR-01): editar atendimento; trocar turma; cancelar/reativar (`modulo=matricula`); override de impedimento com justificativa (PIL-06/07). Aluno ≥1 turma (invariante 3 — UI impede remover a última).
- **Regras de UX**: alterar **serviços** dispara confirmação de mudança crítica (envia `confirmar_mudanca_critica`) e avisa do **recálculo financeiro** do período (doc 08); troca de turma aprovada entra na ocupação projetada da destino (invariante 4); histórico de atendimento preservado (Timeline); valores em centavos.
- **a11y**: Dialog de mudança crítica com foco preso; Timeline navegável; badges com texto.
- **Mock-first**: atendimento vigente + histórico de 2 períodos; mudança de serviço crítica → confirmação + aviso de recálculo; troca de turma para turma com vaga inclusiva; tentativa de remover última turma → erro.
- **Rastreabilidade**: BP MAT-01/02, PIL-06/07, invariantes 3/4/12; UI-12/13. Endpoints SDD-API 03 §4 + doc 06 §3.3.

---

## TELA-0593 — Hub · aba Ocorrências

- **Rota**: `/alunos/:id/ocorrencias` (aba do hub; privada)
- **Persona(s)**: Secretaria, Coordenação
- **Padrão de página**: Aba do Hub (UI-13) — **contêiner; dono é o doc 09 — Comunicação e portais**
- **Objetivo**: Listar/registrar **ocorrências** do aluno dentro do hub. Esta ficha define a aba apenas como **contêiner que monta a lista de ocorrências no contexto do aluno**; tipos, fluxo, anexos e regras de ocorrência são **especificados no doc 09** e aqui referenciados.
- **Componentes** (doc 01): reusa os componentes de ocorrência do doc 09 (`DataTable`/Timeline de ocorrências, `BadgeStatus`).
- **Dados/endpoints** (doc 06 §3.14): `GET /api/v1/alunos/{id}/ocorrencias` (origem doc 05 da API §1.3). Criação/edição/fluxo: **doc 09**.
- **Estados**: vazio «Nenhuma ocorrência registrada»; carregando; erro por `codigo`.
- **Ações & permissões**: definidas no doc 09; a aba reflete autorização (POR-01).
- **Regras de UX**: contexto do aluno preservado na ContextBar; demais regras no doc 09.
- **a11y**: herdada dos componentes do doc 09.
- **Mock-first**: lista vazia; ocorrências com tipos distintos; erro de carga.
- **Rastreabilidade**: UI-13; **dono: doc 09**; endpoint doc 06 §3.14 (`/alunos/{id}/ocorrencias`).

---

## TELA-0594 — Hub · aba Histórico e boletins

- **Rota**: `/alunos/:id/historico` (aba do hub; privada)
- **Persona(s)**: Secretaria, Coordenação (segmentos seriados)
- **Padrão de página**: Aba do Hub (UI-13) — **contêiner; dono é o doc 07 — Rotina e pedagógico**
- **Objetivo**: Apresentar, no contexto do aluno, o **boletim publicado** e o **histórico escolar** (AVA-08/09). Esta aba é **contêiner**; a especificação de boletim, regras de publicação, protocolo de recebimento e histórico é **do doc 07** e aqui referenciada.
- **Componentes** (doc 01): reusa visualizadores de boletim/histórico do doc 07; binário (PDF) por fetch autenticado (doc 02 §1.4).
- **Dados/endpoints** (doc 06 §3.14 / SDD-API 03 §8): `GET/POST /api/v1/alunos/{id}/boletins`; `POST /api/v1/boletins/{id}/protocolos-recebimento`; `GET /api/v1/alunos/{id}/historico-escolar` (PDF por endpoint binário autenticado). Regras de publicação e gate de impedimento (invariante 14): **doc 07**.
- **Estados**: vazio «Sem boletins publicados neste período» (segmento sem avaliação por nota → aba pode não aparecer); carregando; erro por `codigo` (incl. boletim bloqueado por impedimento — PIL-06).
- **Ações & permissões**: visualizar/baixar (responsável legal/parente conforme atribuição); registrar protocolo de recebimento (doc 07). Boletim só exibe conforme **regras de publicação + gate de impedimento** (invariante 14) — a UI reflete o bloqueio do contrato.
- **Regras de UX**: contexto de período na ContextBar; PDF autorizado; impedimento exibido como badge/disclaimer (doc 02 §5).
- **a11y**: herdada do doc 07.
- **Mock-first**: boletim publicado; boletim bloqueado por impedimento; histórico gerado ao concluir turma; segmento infantil (sem aba).
- **Rastreabilidade**: BP AVA-08/09, PIL-06, invariante 14; UI-13; **dono: doc 07**; endpoints doc 06 §3.14 + SDD-API 03 §8.

---

## TELA-0595 — Hub · aba Descontos e cobranças

- **Rota**: `/alunos/:id/financeiro` (aba do hub; privada; `colaborador:modulo=financeiro` ∨ atribuição financeira)
- **Persona(s)**: Secretaria, Financeiro/Tesouraria
- **Padrão de página**: Aba do Hub (UI-13) — **contêiner; dono é o doc 08 — Financeiro**
- **Objetivo**: Apresentar, no contexto do aluno, os **títulos/cobranças, descontos e situação financeira**. Esta aba é **contêiner**; títulos, Regra de Cobrança, descontos, impedimentos financeiros, boleto/PIX e negociação são **especificados no doc 08** e aqui referenciados.
- **Componentes** (doc 01): reusa componentes financeiros do doc 08 (`DataTable` de títulos, `BadgeStatus` `status.boleto.*`/`status.financeiro.*`, badge de impedimento `status.impedimento.*`).
- **Dados/endpoints** (doc 06 §3.8 / §3.14): `GET /api/v1/alunos/{id}/titulos?situacao=`; `GET /api/v1/titulos/{id}/boleto/pdf` (binário autorizado); `GET /api/v1/titulos/{id}/linha-digitavel`; `GET /api/v1/titulos/{id}/valor-atualizado`; `POST /api/v1/titulos/{id}/pix`; `GET /api/v1/alunos/{id}/impedimentos`. Descontos/negociação: **doc 08**.
- **Estados**: vazio «Sem títulos para este aluno»; carregando; erro por `codigo`.
- **Ações & permissões**: definidas no doc 08; **responsável legal nunca perde acesso aos dados financeiros do filho** (PES-03); impedimentos com override auditado (PIL-06/07).
- **Regras de UX**: valores em **centavos**/exibição em Real (doc 02 §8); boleto/PDF autorizado; impedimento por canal exibido com disclaimer legal (doc 02 §5).
- **a11y**: herdada do doc 08.
- **Mock-first**: títulos em aberto/pago/vencido; aluno com impedimento financeiro ativo; desconto aplicado; aluno sem títulos.
- **Rastreabilidade**: BP FIN (doc 03 do BP), PIL-06/07, PES-03; UI-13; **dono: doc 08**; endpoints doc 06 §3.8/§3.14.

---

## TELA-0596 — Hub · aba Diário

- **Rota**: `/alunos/:id/diario` (aba do hub; privada; segmento de presença diária — infantil)
- **Persona(s)**: Secretaria, Coordenação (consulta); operação de sala é do portal do professor (doc 09)
- **Padrão de página**: Aba do Hub (UI-13) — **contêiner; dono é o doc 07 — Rotina e pedagógico**
- **Objetivo**: Apresentar, no contexto do aluno, o **diário de rotina diária infantil** (ROT-01: presença, refeições, sono, medicações, trocas de fralda, comunicados, com `presença parcial`). Esta aba é **contêiner**; o lançamento e as regras da rotina são **especificados no doc 07** e aqui referenciados.
- **Componentes** (doc 01): reusa visualizadores de diário do doc 07 (timeline do dia, cards de refeição/sono/medicação), seletor de data na ContextBar, `BadgeStatus` de presença parcial.
- **Dados/endpoints** (doc 06 §3.4): `GET /api/v1/alunos/{id}/diario?data=` (agregador do dia — ROT-01); `GET /api/v1/alunos/{id}/medicacoes?data=`. Lançamentos (refeições/repousos/trocas/medicações/ministrações): **doc 07** (e operação de sala no portal — doc 09).
- **Estados**: vazio «Sem registros para a data» (segmento sem rotina infantil → aba não aparece); carregando; erro por `codigo`.
- **Ações & permissões**: consulta no hub administrativo; lançamento conforme `colaborador:modulo=rotina` ou atribuição `diario`/`diario completo` (doc 07). Todo registro carrega o derivado `presenca_parcial` (invariante 5).
- **Regras de UX**: seletor de data na ContextBar; presença parcial sinalizada (invariante 5); contexto do aluno preservado; binários (receita/anexo) autorizados.
- **a11y**: timeline navegável; data com rótulo; badges com texto.
- **Mock-first**: dia com refeições + sono + medicação ministrada; dia com presença parcial; sem registros na data; segmento seriado (sem aba).
- **Rastreabilidade**: BP ROT-01/02/03, invariante 5; UI-13; **dono: doc 07**; endpoints doc 06 §3.4.

---

## Lacunas de contrato

Registradas também em [PENDENCIAS.md](../PENDENCIAS.md); enquanto não houver contrato, a tela usa handler MSW provisório marcado `// LACUNA: SIG-…` (ADR-W-002).

| # | Lacuna | Tela(s) | Encaminhamento |
|---|---|---|---|
| L-05-1 | **Turno e permanência sem endpoint CRUD dedicado**: aparecem como dimensões de atendimento/turma (ACA-04/09) mas o doc 06 e o SDD-API 03 §3 só expõem CRUD de `tipos-horario`, não de turno nem de permanência. Necessário definir se são cadastros próprios (`/api/v1/turnos`, `/api/v1/permanencias`) ou enums de plataforma. | TELA-053, TELA-057 | Levar ao dono da API; provisoriamente tratados como cadastros auxiliares mockados. |
| L-05-2 | **PDF/leitura consolidada de circular por lote de turma** (`/turmas/{id}/circulares`) com comportamento de lote a definir — já marcado `[LACUNA]` no doc 06 §3.6. Toca a aba de comunicação do aluno se exposta no hub. | (referência; doc 09) | Acompanhar a pendência do doc 06 §3.6. |
| L-05-3 | **Edição de notas no histórico escolar** — quem autoriza não definido no BP; SDD-API 03 §8 assume `colaborador:modulo=secretaria` com auditoria (`[LACUNA]` declarada lá). | TELA-0594 (contêiner) | Confirmar autorização com a escola-piloto; dono do detalhe é o doc 07. |
| L-05-4 | **Avaliação por competência** — BP não detalha índices/planilha; SDD-API 03 §8 declara `[LACUNA]`. Não tem tela própria neste doc; afeta o que a aba Histórico/boletim exibe. | TELA-0594 (contêiner) | Detalhar com a escola-piloto; dono é o doc 07. |

> As lacunas acima não impedem a navegabilidade mock (ADR-W-002): cada tela afetada permanece percorrível com handler provisório até a API publicar o contrato.

---

## Adições à NavSidebar

Conforme o registro declarativo por persona (doc 03 §3), filtrado por perfil/papel (`useAutorizacao`):

**Administração da escola** — categoria **Configurações** (`modulo=estrutura`, visível a Administrador/Coordenação):
- Acadêmico → Períodos letivos (TELA-050) · Cursos (TELA-051) · Agrupamentos e séries (TELA-052) · Turnos e horários (TELA-053) · Disciplinas e grade (TELA-054) · Situações do aluno (TELA-055).

**Administração da escola** — categoria **Acadêmico** (`modulo=matricula`/`estrutura`, visível a Secretaria/Coordenação):
- Turmas (TELA-056) · Enturmações (TELA-058) · Alunos (busca → Hub 360º, TELA-059).

O **Hub do aluno** (TELA-059) é alcançado pela **busca global** (AppHeader, doc 03 §4) e por links das listas (turmas, enturmação, financeiro). As abas (TELA-0590..0596) não entram na NavSidebar — são navegação interna do hub (URL). Badges de status na NavSidebar (ex.: turmas com lotação/erro) consomem tokens de domínio (doc 01 §1.3).

---

## Cobertura (ID do BP → TELA)

| ID do BP | Capacidade | TELA |
|---|---|---|
| ACA-03/04 | Estrutura configurável por template; espinha dorsal | TELA-051/052/053/054 |
| ACA-05 | Período letivo, corrente único, calendário/feriados | TELA-050 |
| ACA-06 | Curso | TELA-051 |
| ACA-07 | Agrupamento etário + nível (infantil) | TELA-052 |
| ACA-08 | Série, prefixo, serviço padrão, próxima série | TELA-052 |
| ACA-09 | Turma: vagas regulares/inclusivas, elegibilidade, ocupação | TELA-056, TELA-057 |
| ACA-10 | Disciplina e grade curricular (TreeView) | TELA-054 |
| ACA-11 | Tipo de horário | TELA-053 |
| ACA-13 (C5) | Modo de frequência da turma | TELA-057 (config); operação doc 07 |
| MAT-01 | Enturmação (entidade central) | TELA-058, TELA-0592 |
| MAT-02 | Atendimento e mudanças críticas | TELA-0592 |
| MAT-07 | Cancelamento/reativação | TELA-058, TELA-0592 |
| MAT-10 | Situação do aluno (meta-modelo) | TELA-055 |
| ROT-01/02/03 | Diário de rotina infantil (consulta no hub) | TELA-0596 (contêiner → doc 07) |
| ROT-07 | Ficha médica estruturada | TELA-0591 |
| AVA-08/09 | Boletim e histórico (no hub) | TELA-0594 (contêiner → doc 07) |
| PES-01/02/03 | Pessoa, parentes, atribuições, responsável legal | TELA-0590 (contêiner → doc 04) |
| PIL-03 | Seeds protegidos | TELA-055 (e selos em 050–054) |
| PIL-04 | Situação como meta-modelo | TELA-055, TELA-058 |
| PIL-06 | Impedimento por canal | TELA-058, TELA-0592/0594/0595 |
| PIL-07 | Auditoria/override | TELA-058, TELA-0591, TELA-0592 |
| PIL-10 | Soft delete com motivo | TELA-050..056, TELA-058 |
| PIL-11 | Encadeamento temporal (próximo período/série) | TELA-050, TELA-052 |
| PLT-21 | Número de matrícula por sequencial | TELA-058 |
| TEC-12 | Parametrização em camadas (UI lê efeito resolvido) | TELA-050..055, TELA-057, TELA-0591 |
| RQ-SEG-05 | Dados sensíveis segregados/CPF mascarado | TELA-0590 (→ doc 04), TELA-0591 |
| UI-13 | Hub 360º (HubAbas) | TELA-059 + TELA-0590..0596 |
| UI-10 | DataTable/Lista/TreeView/KpiCard | TELA-050..056, TELA-054 |
| UI-11 | Wizard/Stepper, Form, Calendário | TELA-057, TELA-050 |
| Invariantes acad. 1–6,11–14 | (períodos, agrupamento, turma, frequência, situação, boletim) | TELA-050/052/055/056/057/058/0594 |

> Abas-contêiner (Cadastro/Ocorrências/Histórico/Cobranças/Diário) apontam ao doc dono (04/07/08/09) para a especificação plena do conteúdo; este doc especifica a **shell** do hub (TELA-059) e as abas **nativas** deste domínio (Ficha médica, Turmas/atendimento).
