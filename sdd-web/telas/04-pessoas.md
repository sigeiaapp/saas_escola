# 04 — Telas: Pessoas e Acesso

> Documento 04 do SDD do frontend — **catálogo exaustivo de telas** do domínio **Pessoas e Acesso**. Cobre o cadastro de Pessoa única (PF/PJ), busca/listagem de pessoas, parentes e atribuições granulares por aluno, vínculos de responsável (legal/financeiro/pedagógico), colaboradores (cadastro, função, alocação/disponibilidade), prospects (cadastro e funil de captação — só o cadastro; o funil→matrícula é do doc 06), a gestão de usuários/convites e senha (RQ-SEG-03), e a **aba Cadastro** do Hub 360° da pessoa/aluno (UI-13) na parte de dados pessoais. As demais abas do hub do aluno (ficha médica, turmas, ocorrências, histórico, descontos, cobranças, diário) ficam no **doc 05** — aqui são apenas referenciadas, não duplicadas.
>
> **Fontes.** Funcional: **BP doc 02 §1–2** (`PES-01..06`, `ACA-01/02`) e BP doc 00 (personas §3, pilares, RQ-SEG, glossário). Services/fluxos: **SDD-API doc 03 §1–2**. **Contrato canônico de endpoint: SDD-API doc 06** (§3.1 auth/conta, §3.3 alunos/cadastro/parentes/avatar, §3.12 perfil) — esta é a única autoridade para path/método/autorização/envelope. Convenções de tela, shell, componentes e estados: **este SDD docs 00–03** (template em 03 §5).
>
> **Precedência (README §54).** (1) Contrato de endpoint = SDD-API doc 06; endpoint inexistente vira `[LACUNA]` (seção final) + handler mock provisório. (2) Design/a11y = BP doc 05 + docs 00–01 deste SDD. (3) Regra de negócio = BP doc 02 + SDD-API doc 03. (4) ADRs do front (doc 00) prevalecem.
>
> **Herdado de todas as fichas (03 §5, não repetido):** envelope/erros desembrulhados pelo cliente (02 §2); valores em centavos e datas formatadas só na borda (02 §8); binários por fetch autenticado + `blob:` (00 §1.4 / 02 §1.4); os três estados de página obrigatórios (01 §4); a11y como gate de release, zero critical/serious (01 §5.1); navegabilidade no modo `mock` como critério de pronto (02 §9); idempotência em escrita sensível com `Idempotency-Key` (02 §2.3).
>
> **Regras transversais deste domínio (aplicadas em cada ficha quando cabíveis):** CPF mascarado em telas de consulta com revelar auditado (RQ-SEG-05); convite + definição de senha pelo usuário, política moderna sem teto curto (RQ-SEG-03); atribuições granulares por parente×aluno (PES-02); regra fixa inviolável do responsável legal (PES-03 / invariante 13); soft delete com motivo/comentário/destino (PIL-10); auditoria onipresente com timeline (PIL-07).

---

## Índice das telas

| TELA | Nome | Rota | Padrão |
|---|---|---|---|
| TELA-040 | Lista de pessoas (busca global do cadastro) | `/pessoas` | Lista |
| TELA-041 | Cadastro/edição de Pessoa (PF/PJ) | `/pessoas/novo` · `/pessoas/:id/editar` | Formulário |
| TELA-042 | Hub 360° da pessoa — aba Cadastro | `/pessoas/:id` · `/pessoas/:id/cadastro` | Detalhe/Hub |
| TELA-043 | Aba Cadastro do Hub 360° do aluno (dados pessoais) | `/alunos/:id/cadastro` | Detalhe/Hub |
| TELA-044 | Parentes e vínculos do aluno (papéis legal/financeiro/pedagógico) | `/alunos/:id/parentes` | Lista/Detalhe |
| TELA-045 | Editor de atribuições granulares parente×aluno | `/alunos/:id/parentes/:parenteId/atribuicoes` (drawer) | Formulário |
| TELA-046 | Lista de colaboradores | `/pessoas/colaboradores` | Lista |
| TELA-047 | Hub do colaborador (cadastro, função, acesso, disponibilidade) | `/pessoas/colaboradores/:id` | Detalhe/Hub |
| TELA-048 | Importação em lote de colaboradores | `/pessoas/colaboradores/importacao` | Wizard |
| TELA-049 | Funil de prospects (captação) | `/pessoas/prospects` | Lista |
| TELA-0490 | Cadastro/edição de prospect | `/pessoas/prospects/novo` · `/pessoas/prospects/:id/editar` | Formulário |
| TELA-0491 | Hub do prospect (dados, interações, inativação) | `/pessoas/prospects/:id` | Detalhe/Hub |
| TELA-0492 | Gestão de usuários e convites de acesso | `/pessoas/usuarios` | Lista |
| TELA-0493 | Convite individual e reenvio (drawer) | `/pessoas/usuarios/convidar` (drawer) | Formulário |
| TELA-0494 | Aceite de convite e definição de senha (público) | `/convite/:token` | Wizard (público) |
| TELA-0495 | Recuperação de senha (público) | `/recuperar-senha` | Wizard (público) |
| TELA-0496 | Troca de senha autenticada | `/conta/senha` | Formulário |
| TELA-0497 | Meus dados pessoais (autosserviço do perfil) | `/conta/dados-pessoais` | Formulário |

> Faixa 040–049 + 0490–0497 (sem colisão com outras faixas). `TELA-040..049` são dez; `TELA-0490+` continua a sequência conforme a convenção do README §66.

---

### TELA-040 — Lista de pessoas (busca global do cadastro)

- **Rota**: `/pessoas` — `<RotaPrivada>` + `<RotaPorPerfil acao="pessoas:ler">` (módulo `cadastros`).
- **Persona(s)**: Secretaria, Administrador (perfil colaborador com módulo `cadastros`).
- **Padrão de página** (UI-10): **Lista** (`PaginaLista`).
- **Objetivo**: localizar qualquer pessoa do tenant (alunos, parentes, colaboradores, fornecedores PJ — PES-01 é cadastro único) por nome/CPF/CNPJ; ponto de entrada para abrir o hub (TELA-042) ou criar nova pessoa (TELA-041).
- **Componentes** (doc 01): `DataTable` (busca, filtro por tipo/papel na URL, paginação server-side, ordenação por query, linha clicável); `BadgeStatus` (papéis: aluno/parente/colaborador/fornecedor, ativo/inativo); `Avatar`; botão primário **Nova pessoa**; `Combobox` de filtro de papel.
- **Dados/endpoints** (doc 06 §3.3 + SDD-API doc 03 §1): `GET /api/v1/pessoas?busca=&papel=&situacao=&pagina=&tamanho=` (lista; busca por nome/CPF/CNPJ; query key `[pessoas, lista, params]`). Avatar por `GET /api/v1/pessoas/{id}/avatar` (binário autorizado, §3.3). **Sem ação de escrita nesta tela** além de navegar para criar/editar.
- **Estados** (RQ-UI): **vazio** — sem pessoas para o filtro: `<EstadoVazio>` com ação "Nova pessoa" (nunca como alerta); **carregando** — skeleton de tabela com a contagem de colunas-alvo; **erro** — `<EstadoErro>` do `codigo` + retry.
- **Ações & permissões** (POR-01): listar/buscar exige `colaborador:modulo=cadastros`; criar idem; abrir hub respeita o alcance do sujeito (a API devolve `404` para fora de alcance, não vaza). Impedimentos: n/a nesta tela (PIL-06 atua no financeiro/comunicação).
- **Regras de UX**: **CPF/CNPJ exibido mascarado** na coluna (RQ-SEG-05); revelar é ação por linha, explícita e **auditada** (registra leitura) — `[LACUNA: endpoint de leitura auditada de CPF]`. Busca com debounce; o termo, o papel e a paginação vivem na **query string** (UI-10 / ADR-W-007). Distinção visual entre pessoas inativas (soft delete, PIL-10) e ativas. Nenhum PII em URL (RQ-SEG-04): busca por CPF roda como query param `busca=`, mas o frontend nunca coloca CPF cru em rota de navegação — a navegação usa o `id` (UUID).
- **a11y** (RQ-A11Y): tabela semântica (`table`/`th` com escopo); linha clicável com `role`/`tabindex` e nome acessível; filtros com rótulos; ícone de revelar CPF com `aria-label` ("Revelar CPF — ação auditada"); foco visível.
- **Mock-first** (ADR-W-002): cenários — lista populada (mix de papéis), **lista vazia**, **erro 5xx**, pessoa inativa com motivo, página 2 (paginação). Navegável sem API; clicar abre TELA-042.
- **Rastreabilidade**: BP **PES-01** (cadastro único PF/PJ), **RQ-SEG-05** (CPF mascarado/auditado), **RQ-SEG-04** (PII fora de URL), **PIL-10** (soft delete); UI-10 (DataTable). Endpoints: doc 06 §3.3 (`/pessoas`, `/pessoas/{id}/avatar`); SDD-API doc 03 §1 (`PessoaService`).

---

### TELA-041 — Cadastro/edição de Pessoa (PF/PJ)

- **Rota**: `/pessoas/novo` (criar) · `/pessoas/:id/editar` (editar) — `<RotaPrivada>` + `acao="pessoas:escrever"` (módulo `cadastros`).
- **Persona(s)**: Secretaria, Administrador.
- **Padrão de página** (UI-10): **Formulário** (`PaginaFormulario`).
- **Objetivo**: criar/editar a Pessoa única (PES-01) com toggle **PF/PJ**, validação algorítmica de CPF/CNPJ, unicidade por tenant, listas N:M de e-mails/telefones/endereços com lookup de CEP, nome social, cor/raça censitária e avatar.
- **Componentes** (doc 01): `Form/*` (RHF + Zod); `Switch`/`RadioGroup` **PF↔PJ** (alterna o conjunto de campos); máscaras CPF/CNPJ, telefone, CEP (`core/format`); `Combobox` com busca para UF/naturalidade/nacionalidade/estado civil (cadastros auxiliares); **toggle "possui diferença entre nome social e civil"** revela campo de nome social; repetidores (field arrays) para **e-mails**, **telefones** e **endereços** (entidade 1:N, com botão "adicionar"); `ColorPicker` n/a; upload de **avatar** (multipart). Para PJ: razão social, nome fantasia, inscrições estadual/municipal.
- **Dados/endpoints** (doc 06 §3.3 + SDD-API doc 03 §1): `POST /api/v1/pessoas` (criar → 201); `PATCH /api/v1/pessoas/{id}` (editar); `GET /api/v1/pessoas/{id}` (carregar para edição). Avatar: `PUT /api/v1/pessoas/{id}/avatar` é o canônico de aluno (§3.3 `/alunos/{id}/avatar` é específico do aluno) — **para avatar de pessoa genérica** usar multipart no recurso de pessoa `[LACUNA: PUT de avatar de pessoa genérica — doc 06 só define /alunos/{id}/avatar e /conta/avatar]`. Lookup de CEP é da **borda** (ViaCEP/BrasilAPI, INT-08 — não passa pela API do SIGE; SDD-API doc 03 §1). Envia `Idempotency-Key` no POST de criação (escrita sensível com risco de duplicidade — TEC-13).
- **Estados** (RQ-UI): **vazio** — n/a (formulário sempre renderiza); criar parte de campos vazios; **carregando** — skeleton de formulário ao carregar para edição; **erro** — `<EstadoErro>` ao carregar; erros de validação (`400`/`422`) voltam **por campo** (`erros[].campo`) ao RHF, incluindo `cpf_duplicado`/`cnpj_duplicado` e CPF inválido por algoritmo.
- **Ações & permissões** (POR-01): salvar exige `colaborador:modulo=cadastros`. Sem permissão → ação oculta/desabilitada + barreira real da API. Não há exclusão aqui (inativação é PIL-10, feita no hub TELA-042).
- **Regras de UX**: validação de CPF/CNPJ **no cliente** (espelho do contrato — algoritmo) antes do submit, mas a unicidade é da API. Máscara na entrada, **valor limpo no submit** (02 §8). CEP dispara preenchimento de logradouro/bairro/cidade/UF (editáveis). Toggle PF/PJ limpa/oculta campos do outro tipo com confirmação se já houver dados. CPF do próprio cadastro **não** é mascarado durante a edição (é a entrada do dado), mas a tela de consulta (TELA-040/042) mascara. Avatar via upload multipart, preview por `blob:`.
- **a11y** (RQ-A11Y): cada campo com `label` (RQ-A11Y-01); grupos PF/PJ como `fieldset`/`legend`; repetidores com botões "remover" rotulados; erros associados por `aria-describedby`; foco move ao primeiro campo inválido no submit.
- **Mock-first**: cenários — criar PF válida, criar PJ válida, **CPF duplicado (422 `cpf_duplicado`)**, **CPF inválido (algoritmo)**, CEP encontrado vs. não encontrado, salvar com sucesso retornando ao hub. Store em memória reflete a nova pessoa na TELA-040.
- **Rastreabilidade**: BP **PES-01** (todos os campos, nome social, cor/raça, endereço 1:N, CEP, unicidade, validação algorítmica), **TEC-13** (idempotência). Endpoints: doc 06 §3.3 (`/pessoas`, `/pessoas/{id}`); SDD-API doc 03 §1 (`PessoaService` — dedup por CPF, unicidade por tenant).

---

### TELA-042 — Hub 360° da pessoa — aba Cadastro

- **Rota**: `/pessoas/:id` (redireciona à aba default) · `/pessoas/:id/cadastro` — `<RotaPrivada>` + `acao="pessoas:ler"`.
- **Persona(s)**: Secretaria, Administrador.
- **Padrão de página** (UI-10): **Detalhe/Hub** (`HubAbas`, UI-13).
- **Objetivo**: visão 360° de uma Pessoa genérica (não necessariamente aluno) — dados cadastrais, papéis que ela exerce (aluno/parente/colaborador/fornecedor), ações de ciclo de vida. A **aba Cadastro** mostra os dados pessoais em modo leitura, com botão para editar (TELA-041).
- **Componentes** (doc 01): `HubAbas` com **abas persistentes na URL**; aba **Cadastro** (este doc): cartões de dados pessoais, contatos, endereços, avatar (`Avatar`), `BadgeStatus` de situação (ativo/inativo). Abas de papel (**Como aluno** → referencia o hub do aluno doc 05; **Como parente** → TELA-044/045; **Como colaborador** → TELA-047) aparecem **condicionalmente** conforme os vínculos existentes. `Timeline` de auditoria (PIL-07). `Dialog` de inativação (motivo).
- **Dados/endpoints** (doc 06 §3.3): `GET /api/v1/pessoas/{id}` (cadastro). Papéis vinculados derivados da resposta de pessoa ou consultas auxiliares (alunos/parentes/colaboradores). Timeline de auditoria: `[LACUNA: endpoint de trilha de auditoria por entidade — doc 06 não expõe GET de auditoria]`. Inativação: `DELETE /api/v1/pessoas/{id}` (soft delete com envelope — §1.2 / PIL-10) `[LACUNA: corpo com motivo/comentário/destino — doc 06 define DELETE genérico soft, mas não o schema de motivo de pessoa]`.
- **Estados** (RQ-UI): **vazio** — aba sem registros (ex.: sem endereços) com microcopy; **carregando** — skeleton do hub (cabeçalho + abas + cartões); **erro** — `<EstadoErro>`; `404` fora de alcance trata como sem-permissão (não vaza).
- **Ações & permissões** (POR-01): visualizar exige `cadastros`; editar abre TELA-041; **inativar** (soft delete) exige `cadastros` e confirma com motivo (PIL-10); reativar onde aplicável. Trocar de aba não recarrega o hub inteiro (lazy por aba).
- **Regras de UX**: **CPF mascarado** na aba Cadastro (RQ-SEG-05) com revelar auditado; aba ativa na URL (`?aba=cadastro`); contexto (período) preservado na ContextBar ao alternar abas; inativação **nunca apaga** (PIL-10) — exige motivo de cadastro + comentário + destino quando aplicável (ex.: fornecedor); confirmação de ação irreversível-aparente.
- **a11y** (RQ-A11Y): abas APG (`tablist`/`tab`/`tabpanel`), navegáveis por teclado; cartões com headings; botão de revelar CPF rotulado; diálogo de inativação com foco preso e retorno.
- **Mock-first**: cenários — pessoa só-aluno, pessoa multi-papel (aluno+parente), pessoa colaborador, pessoa inativa, aba vazia (sem endereço), erro ao carregar. Abas navegáveis sem API.
- **Rastreabilidade**: BP **PES-01**, **PIL-10** (soft delete com motivo), **PIL-07** (auditoria/timeline), **RQ-SEG-05** (CPF mascarado), UI-13 (Hub 360°). Endpoints: doc 06 §3.3 (`/pessoas/{id}`).

---

### TELA-043 — Aba Cadastro do Hub 360° do aluno (dados pessoais)

- **Rota**: `/alunos/:id/cadastro` (uma aba do hub do aluno `/alunos/:id/*`, doc 05) — `<RotaPrivada>` + autorização `Parente(dados) ∨ Colab ∨ RespLegal` refletida no cliente.
- **Persona(s)**: Secretaria, Coordenação; Responsável legal e parente com atribuição **dados** (leitura/edição limitada via portal — doc 09).
- **Padrão de página** (UI-10): **Detalhe/Hub** (aba do `HubAbas` do aluno — UI-13). **Esta ficha cobre apenas a aba Cadastro/dados pessoais**; as demais abas (ficha médica, turmas/atendimento, ocorrências, histórico, descontos, cobranças, diário) são do **doc 05** — referenciadas aqui, não duplicadas.
- **Objetivo**: ver/editar os **dados pessoais do aluno** (a Pessoa por trás do aluno: nome, nome social, nascimento, sexo, cor/raça, documentos, contatos, endereços, avatar) dentro do hub centrado no aluno (BP §9). É a porta de entrada da secretaria para o registro do aluno.
- **Componentes** (doc 01): `HubAbas` (cabeçalho com nome/foto/situação do aluno + abas); aba Cadastro com cartões de dados pessoais (reusa os blocos da TELA-041 em modo leitura/edição); `Avatar` do aluno; `BadgeStatus` de situação de matrícula (`status.matricula.*`, token doc 01 §1.3); botão **Editar dados** (abre o formulário de pessoa, TELA-041, escopado ao aluno).
- **Dados/endpoints** (doc 06 §3.3): `GET /api/v1/alunos/{id}` (dados pessoais + bloco de atendimento + **vínculo do sujeito** — `responsavel_legal`, `responsavel_financeiro`, atribuições). Avatar do aluno: `GET .../avatar` (leitura, binário) e `PUT /api/v1/alunos/{id}/avatar` (multipart — autorização `Parente(dados) ∨ RespLegal`). Edição administrativa dos dados pessoais é via `PATCH /api/v1/pessoas/{id}` (a Pessoa do aluno; SDD-API doc 03 §1 rege o CRUD administrativo).
- **Estados** (RQ-UI): **vazio** — n/a (sempre há dados do aluno); **carregando** — skeleton do hub; **erro** — `<EstadoErro>`; sem-permissão → barreira graciosa.
- **Ações & permissões** (POR-01): leitura por `Parente(dados) ∨ Colab ∨ RespLegal`; **edição de avatar** por `Parente(dados) ∨ RespLegal`; **edição administrativa de dados** por `colaborador:modulo=cadastros`. **Regra fixa (PES-03 / invariante 13):** o responsável legal **nunca** perde a visão dos dados do próprio filho — o cliente nunca oculta esta aba para o respLegal por impedimento (02 §4); reflete a exceção que a API aplica.
- **Regras de UX**: **CPF mascarado** na leitura (RQ-SEG-05); o **vínculo do sujeito** (responsável legal/financeiro, atribuições) é exibido como chips informativos no cabeçalho da aba; situação de matrícula via token de domínio. Contexto de período na ContextBar. Para o portal do responsável (doc 09), a edição respeita o toggle de portal.
- **a11y** (RQ-A11Y): abas APG; cabeçalho do hub como `header`/`h1` com o nome do aluno; foto com `alt`; chips de vínculo legíveis por leitor de tela; revelar CPF rotulado.
- **Mock-first**: cenários — aluno com respLegal (sujeito é o respLegal: aba sempre visível), aluno cujo sujeito é parente sem atribuição `dados` (campos sensíveis ocultos/`403` gracioso), aluno com situação inativa, erro ao carregar. Navegável sem API.
- **Rastreabilidade**: BP **PES-01** (dados pessoais), **PES-02** (atribuição `dados`), **PES-03** (regra fixa do respLegal, invariante 13), **RQ-SEG-05** (CPF mascarado), UI-13. Endpoints: doc 06 §3.3 (`/alunos/{id}`, `/alunos/{id}/avatar`, `/pessoas/{id}/avatar`); SDD-API doc 03 §1. **As demais abas do hub do aluno: doc 05.**

---

### TELA-044 — Parentes e vínculos do aluno (papéis legal/financeiro/pedagógico)

- **Rota**: `/alunos/:id/parentes` — `<RotaPrivada>` + `Parente(dados) ∨ Colab ∨ RespLegal` (escrita: `colaborador:modulo=cadastros`).
- **Persona(s)**: Secretaria, Administrador (gestão); Responsável legal (leitura do círculo familiar).
- **Padrão de página** (UI-10): **Lista/Detalhe** (lista de vínculos com painel/drawer de detalhe).
- **Objetivo**: gerenciar os parentes vinculados a um aluno (PES-02): adicionar/remover vínculo, definir **parentesco** (cadastro configurável), marcar **papéis do vínculo** — responsável **legal** (acesso pleno, regra fixa), **financeiro** (pagador) e **pedagógico** (destinatário pedagógico) — e abrir o editor de atribuições granulares (TELA-045).
- **Componentes** (doc 01): `DataTable`/lista de vínculos (parente, parentesco, badges de papel legal/financeiro/pedagógico, resumo de atribuições); `BadgeStatus` para papéis; botão **Vincular parente** (busca a Pessoa existente por TELA-040 ou cria nova TELA-041); `Combobox` de parentesco; `Switch`es de papel por vínculo; `Drawer` de detalhe do vínculo; link **Atribuições** → TELA-045; `Dialog` de remoção de vínculo (motivo, PIL-10).
- **Dados/endpoints** (doc 06 §3.3 + SDD-API doc 03 §1): `GET /api/v1/alunos/{id}/parentes` (lista com parentesco, contatos, endereço); `POST /api/v1/alunos/{id}/parentes` (criar vínculo — SDD-API doc 03 §1, CRUD administrativo, `colaborador:modulo=cadastros`); `PATCH /api/v1/parentes/{id}` (editar papéis/parentesco). Atribuições: `PUT /api/v1/parentes/{id}/atribuicoes` (substitui o conjunto — TELA-045). Remoção de vínculo: `DELETE /api/v1/parentes/{id}` (soft delete) `[LACUNA: schema de motivo na remoção de vínculo de parente — doc 06/03 não detalham]`.
- **Estados** (RQ-UI): **vazio** — aluno sem parentes vinculados: `<EstadoVazio>` com ação "Vincular parente"; **carregando** — skeleton de lista; **erro** — `<EstadoErro>`.
- **Ações & permissões** (POR-01): listar por `Parente(dados) ∨ Colab ∨ RespLegal`; criar/editar/remover vínculo por `colaborador:modulo=cadastros`. **Regra fixa PES-03 (invariante 13):** ao definir um parente como **responsável legal**, o sistema **nunca** permite remover-lhe o acesso aos dados do filho — o cliente reflete: o conjunto de atribuições do respLegal não pode ser esvaziado pelo editor (TELA-045 reflete a rejeição `422` da API — SDD-API doc 03 §1 "ParenteService… nunca permite remover o acesso do responsável legal — curto-circuito"). Marcar/desmarcar respLegal é o gatilho dessa garantia.
- **Regras de UX**: papéis **independentes** (uma pessoa pode ser legal **e** financeiro; outra só pedagógico). Vincular um parente busca primeiro a Pessoa existente (evita duplicar PES-01). **Remoção é soft delete com motivo** (PIL-10), nunca exclusão física. Mudança de papel/atribuição **invalida o cache de autorização** (02 §4 — `useAutorizacao`). Aviso visual quando o aluno fica sem responsável legal (estado a evitar). CPF dos parentes mascarado na lista (RQ-SEG-05).
- **a11y** (RQ-A11Y): lista/tabela semântica; switches de papel com rótulo e estado lido (RQ-A11Y-03); badges com texto, não só cor (UI-14); diálogos com foco preso.
- **Mock-first**: cenários — aluno com 1 respLegal + 1 financeiro, aluno sem parentes (vazio), tentativa de esvaziar atribuições do respLegal (**422 rejeitado**), remoção com motivo, erro de carga. Criar numa tela aparece na lista (store em memória).
- **Rastreabilidade**: BP **PES-02** (parente, parentesco, papéis), **PES-03** (regra fixa respLegal, invariante 13), **PIL-10** (soft delete), **PIL-19→parentesco** (cadastro configurável). Endpoints: doc 06 §3.3 (`/alunos/{id}/parentes`, `/parentes/{id}`, `/parentes/{id}/atribuicoes`); SDD-API doc 03 §1 (`ParenteService`).

---

### TELA-045 — Editor de atribuições granulares parente×aluno

- **Rota**: `/alunos/:id/parentes/:parenteId/atribuicoes` — apresentada como **drawer** sobre TELA-044; `<RotaPrivada>` + `acao="cadastros:escrever"`.
- **Persona(s)**: Secretaria, Administrador.
- **Padrão de página** (UI-10): **Formulário** (drawer com checkboxes).
- **Objetivo**: editar o **conjunto de atribuições** que um parente tem **sobre um aluno específico** (PES-02 — privacidade familiar granular, DF-3). Atribuições são por parente×aluno: a mesma pessoa pode ter conjuntos diferentes para filhos diferentes.
- **Componentes** (doc 01): grupo de **checkboxes** das atribuições-seed (catálogo PES-02 / doc 06 §3.3): **diário** (leitura), **comunicados**, **diário completo** (edição), **financeiro**, **dados** do aluno, **renovação** de matrícula (sazonal), **fotos**, **fotos para não responsáveis**, **receber push**; `TreeView`/grupo simples com agrupamento por área; `Switch` de "responsável legal" (espelha o papel, mas em modo somente leitura aqui se já for legal); botão **Salvar atribuições** (substituição do conjunto); microcopy explicando cada atribuição.
- **Dados/endpoints** (doc 06 §3.3 / SDD-API doc 03 §1): `PUT /api/v1/parentes/{id}/atribuicoes` — **substitui o conjunto completo** (PES-02); o body é o conjunto desejado de atribuições (kebab-case pt-BR: `diario|comunicados|diario_completo|financeiro|dados|renovacao|fotos|fotos_nao_resp|push`). Carregamento prévio vem do `GET /api/v1/alunos/{id}/parentes` (campo de atribuições) ou de `GET /api/v1/parentes/{id}` `[LACUNA: doc 06 não expõe GET dedicado de atribuições de um parente — reaproveitar o bloco da lista de parentes]`.
- **Estados** (RQ-UI): **vazio** — n/a (sempre há o catálogo de checkboxes); **carregando** — skeleton do conjunto de checkboxes; **erro** — `<EstadoErro>` ao carregar; `422 vinculo_inexistente` ou rejeição PES-03 voltam como erro de regra.
- **Ações & permissões** (POR-01): editar por `colaborador:modulo=cadastros`. **Regra fixa PES-03 (invariante 13):** se o parente for **responsável legal**, a API **rejeita a remoção implícita** das atribuições que dão acesso aos dados do filho (`PUT … atribuicoes` "rejeita remoção implícita da regra PES-03" — doc 06 §3.3 / SDD-API doc 03 §1). O cliente reflete: para respLegal, as atribuições de acesso pleno aparecem **travadas/desabilitadas** (não desmarcáveis), com microcopy "Responsável legal tem acesso pleno por lei (regra fixa)"; o `422` da API é a barreira real.
- **Regras de UX**: PUT é **substituição total** (não merge) — a UI envia o conjunto inteiro marcado; estado *dirty* e confirmação ao fechar com mudanças não salvas. Atribuições sazonais (`renovacao`) com nota de que valem só na janela. Mudança **invalida cache de autorização** (02 §4). Cada checkbox tem descrição (o usuário entende o efeito).
- **a11y** (RQ-A11Y): checkboxes com rótulo e descrição (`aria-describedby`); itens travados com `aria-disabled` + explicação; drawer APG (foco preso, ESC, retorno); grupo com `fieldset`/`legend`.
- **Mock-first**: cenários — parente comum (todas as atribuições editáveis), **responsável legal (atribuições de acesso travadas)**, salvar parcial, **rejeição 422 ao tentar esvaziar atribuição do respLegal**, erro de carga. Navegável sem API.
- **Rastreabilidade**: BP **PES-02** (atribuições granulares por parente×aluno, catálogo de seeds), **PES-03** (regra fixa, invariante 13), **DF-3** (privacidade familiar granular). Endpoints: doc 06 §3.3 (`/parentes/{id}/atribuicoes`); SDD-API doc 03 §1 (`ParenteService` — substitui conjunto, curto-circuito respLegal).

---

### TELA-046 — Lista de colaboradores

- **Rota**: `/pessoas/colaboradores` — `<RotaPrivada>` + `acao="rh:ler"` (módulo `rh`).
- **Persona(s)**: Administrador, RH/Secretaria com módulo `rh`.
- **Padrão de página** (UI-10): **Lista** (`PaginaLista`).
- **Objetivo**: listar e localizar colaboradores (PES-04): função, unidades de acesso, situação (ativo/demitido), e abrir o hub do colaborador (TELA-047) ou iniciar importação em lote (TELA-048).
- **Componentes** (doc 01): `DataTable` (busca, filtro por função/unidade/situação na URL, paginação server-side, ordenação); `BadgeStatus` (ativo/demitido — soft delete); `Avatar`; botões **Novo colaborador** e **Importar em lote**; filtros `Combobox` (função, unidade).
- **Dados/endpoints** (doc 06 §3.3 / SDD-API doc 03 §1): `GET /api/v1/colaboradores?busca=&funcao=&unidade=&situacao=&pagina=&tamanho=` (query key `[colaboradores, lista, params]`).
- **Estados** (RQ-UI): **vazio** — sem colaboradores para o filtro: `<EstadoVazio>` com "Novo colaborador"; **carregando** — skeleton de tabela; **erro** — `<EstadoErro>` + retry.
- **Ações & permissões** (POR-01): listar/criar/importar exige `colaborador:modulo=rh`. Sem permissão → itens ocultos/desabilitados + barreira da API.
- **Regras de UX**: **CPF mascarado** na coluna (RQ-SEG-05) com revelar auditado; filtros e paginação na URL; colaboradores demitidos (soft delete, PIL-10) visualmente distintos; flag "visível para parentes" pode aparecer como ícone. Salário/VT **não** aparecem na lista (dado sensível segregado — RQ-SEG-05; só no hub com permissão).
- **a11y** (RQ-A11Y): tabela semântica; filtros rotulados; ações por linha com `aria-label`; foco visível.
- **Mock-first**: cenários — lista populada, **vazia**, **erro**, colaborador demitido, página 2. Navegável; clicar abre TELA-047.
- **Rastreabilidade**: BP **PES-04** (colaborador), **RQ-SEG-05** (CPF/salário segregados), **PIL-10** (demissão = soft delete), UI-10. Endpoints: doc 06 §3.3 (`/colaboradores`); SDD-API doc 03 §1 (`ColaboradorService`, autorização `colaborador:modulo=rh`).

---

### TELA-047 — Hub do colaborador (cadastro, função, acesso, disponibilidade)

- **Rota**: `/pessoas/colaboradores/:id` (aba default) — `<RotaPrivada>` + `acao="rh:ler"`; abas na URL.
- **Persona(s)**: Administrador, RH.
- **Padrão de página** (UI-10): **Detalhe/Hub** (`HubAbas`, UI-13).
- **Objetivo**: gerir o colaborador (PES-04) em abas: **Cadastro** (dados da pessoa + admissão/demissão, jornada, salário base, vale-transporte em centavos, dados bancários, foto); **Função e acesso** (função, **unidades de acesso**, **módulos de acesso**, flags: assina contrato como representante, assina como testemunha, altera vencimento de boleto, visível para parentes); **Segmento seriado** (formação acadêmica/escolaridade, disciplinas habilitadas, dados INEP/gestor Educacenso); **Disponibilidade** (quadro de slots turno×dia que alimenta a criação automática de aulas — AVA-06).
- **Componentes** (doc 01): `HubAbas`; `Form/*` por aba; máscaras de **moeda em centavos** (salário base, VT) e dados bancários; `TreeView` com checkboxes tri-state para **unidades** e **módulos de acesso** (perfis de permissão — doc 01 §3.1); `Switch`es para as flags; `Combobox` de função (cadastro) e de disciplinas habilitadas (multi); **`GridEditavel`/grade de disponibilidade** (turno×dia, slots por tipo de horário — ACA-11); `BadgeStatus` (ativo/demitido); `Timeline` de auditoria (PIL-07); `Dialog` de **demissão** (motivo + data — soft delete).
- **Dados/endpoints** (doc 06 §3.3 / SDD-API doc 03 §1): `GET /api/v1/colaboradores/{id}` (carregar); `PATCH /api/v1/colaboradores/{id}` (editar cadastro/função/acesso/flags); `PUT /api/v1/colaboradores/{id}/disponibilidade` (quadro turno×dia). Dados pessoais da Pessoa subjacente via `PATCH /api/v1/pessoas/{id}`. Demissão = soft delete com motivo: `DELETE /api/v1/colaboradores/{id}` (envelope, §1.2) `[LACUNA: schema de motivo/data de demissão no DELETE — doc 06/03 dizem "demissão = soft delete com motivo" mas não detalham o corpo]`.
- **Estados** (RQ-UI): **vazio** — aba sem registros (ex.: sem disciplinas habilitadas) com microcopy; **carregando** — skeleton do hub/aba; **erro** — `<EstadoErro>`.
- **Ações & permissões** (POR-01): tudo por `colaborador:modulo=rh`. Dados sensíveis (salário, VT, bancários) **segregados** (RQ-SEG-05) — visíveis só com a permissão; leitura auditada. As flags de assinatura habilitam o colaborador como signatário (MAT-05, doc 06). Alterar vetores de acesso (unidades/módulos) **invalida o cache de autorização** (02 §4).
- **Regras de UX**: **moeda em centavos** na entrada (02 §8); **CPF/dados bancários mascarados** na leitura, revelar auditado (RQ-SEG-05); disponibilidade como grade clicável (slots) com validação de conflito; flags com efeitos explicados; demissão **nunca apaga** (PIL-10), exige motivo + data efetiva. Abas lazy; contexto preservado.
- **a11y** (RQ-A11Y): abas APG; `GridEditavel` navegável por teclado (setas/Tab/Enter — UI-10); checkboxes tri-state com `aria-checked`; campos monetários e bancários rotulados; diálogo de demissão com foco preso.
- **Mock-first**: cenários — colaborador infantil (sem aba seriada relevante), colaborador seriado (disciplinas + disponibilidade + INEP), colaborador signatário (flags), demissão com motivo, sem permissão para salário (campo oculto), erro de carga. Navegável sem API.
- **Rastreabilidade**: BP **PES-04** (todos os campos, dois vetores de acesso, flags, dados seriado, disponibilidade), **PES-05** (acesso de professor ativado pela alocação — referenciado; alocação didática é doc 05), **RQ-SEG-05** (dados sensíveis), **PIL-10** (demissão), **PIL-07** (auditoria), **ACA-11**/**AVA-06** (disponibilidade alimenta aulas), UI-13. Endpoints: doc 06 §3.3 (`/colaboradores/{id}`, `/colaboradores/{id}/disponibilidade`); SDD-API doc 03 §1 (`ColaboradorService`).

---

### TELA-048 — Importação em lote de colaboradores

- **Rota**: `/pessoas/colaboradores/importacao` — `<RotaPrivada>` + `acao="rh:escrever"`.
- **Persona(s)**: Administrador, RH.
- **Padrão de página** (UI-10): **Wizard** (`Wizard`/`PaginaWizard` — framework de lote PLT-11).
- **Objetivo**: importar colaboradores em massa (PES-04 / PLT-11) seguindo o framework único de lote: **carregar/mapear → editar/validar → simular → processar**, com fila assíncrona visível, log por item e retry (PIL-08).
- **Componentes** (doc 01): `Wizard` com stepper; passo 1 upload da planilha + mapeamento de colunas; passo 2 `GridEditavel`/`DataTable` de pré-validação (erros por linha); **passo 3 simulação obrigatória** (resumo do que será criado/atualizado, conflitos); passo 4 processar; `Progress`/`Loader` da fila (PLT-12) com `status.job.*` (token doc 01 §1.3); resultado por item.
- **Dados/endpoints** (doc 06 §3.3 / SDD-API doc 03 §1): `POST /api/v1/colaboradores/lotes-importacao/simulacoes` (simulação → resultado) e `POST /api/v1/colaboradores/lotes-importacao` (processar → `job_id`). Acompanhamento do job/lote: consulta de estado e log por item `[LACUNA: doc 06 §3 do app não expõe GET de estado de lote de colaboradores; a API pública tem GET /lotes/{id} (§4), mas o catálogo do app não lista um equivalente para colaboradores]`.
- **Estados** (RQ-UI): **vazio** — nenhum arquivo carregado: estado inicial do wizard; **carregando** — processando simulação/lote (Progress); **erro** — `<EstadoErro>` por falha do lote + retry por item; linhas inválidas destacadas no passo 2.
- **Ações & permissões** (POR-01): por `colaborador:modulo=rh`. **Simulação obrigatória antes de processar** (PLT-11 / invariante 15): processar sem simulação registrada → `422 simulacao_obrigatoria` (a UI não habilita o botão processar sem simulação).
- **Regras de UX**: framework de lote com **passo de simulação não pulável** (sem simulação → não processa — doc 01 §3.2 do design system); dados sintéticos em mock; valores monetários em centavos; CPF mascarado nas pré-visualizações de leitura. Job assíncrono visível com retry por item (PIL-08/PLT-12). Idempotência no submit (TEC-13).
- **a11y** (RQ-A11Y): stepper com `aria-current`; grade de validação navegável por teclado; progresso com `aria` (RQ-A11Y-03); erros por linha associados.
- **Mock-first**: cenários — planilha válida (simula N criações), planilha com erros de validação por linha, **tentativa de processar sem simular (422)**, lote concluído com item em erro (retry), lote em processamento. Navegável sem API.
- **Rastreabilidade**: BP **PES-04** (importação em lote), **PLT-11**/**PIL-08** (framework de lote com simulação), **PLT-12** (fila), invariante 15. Endpoints: doc 06 §3.3 (`/colaboradores/lotes-importacao/simulacoes`, `/colaboradores/lotes-importacao`); SDD-API doc 03 §1.

---

### TELA-049 — Funil de prospects (captação)

- **Rota**: `/pessoas/prospects` — `<RotaPrivada>` + `acao="captacao:ler"` (módulo `captacao`).
- **Persona(s)**: Secretaria/Comercial, vendedor de captação.
- **Padrão de página** (UI-10): **Lista** (`PaginaLista`, com visão de funil por status). *Apenas o cadastro/funil de captação — a jornada prospect→matrícula (wizard, ficha pública, conversão) é do doc 06.*
- **Objetivo**: gerir o funil de captação (ACA-01): listar prospects por **status** (novo, em contato, proposta, matriculado, desistência), filtrar por unidade/agrupamento/ano pretendido/colaborador responsável, e abrir o hub do prospect (TELA-0491) ou criar novo (TELA-0490).
- **Componentes** (doc 01): `DataTable` (busca, **filtro por status na URL**, paginação, ordenação) **ou** visão de colunas por status (kanban leve — opcional, mesma fonte de dados); `BadgeStatus` por status do funil (tokens de domínio); `KpiCard`s de funil (ganhas/perdidas — APRIMORAR ACA-01) com link à lista-alvo (PLT-16); botão **Novo prospect**; filtros `Combobox`.
- **Dados/endpoints** (doc 06 — *o catálogo do app não lista prospects*; **SDD-API doc 03 §2** é a fonte): `GET /api/v1/prospects?status=&unidade=&ano=&responsavel=&pagina=&tamanho=` (`colaborador:modulo=captacao`). KPIs de funil via agregadores `[LACUNA: endpoint de KPIs de funil ganhas/perdidas — SDD-API doc 03 §2 cita "KPIs via agregadores PLT-16" mas não path; doc 06 não cataloga prospects]`. **Nota de contrato:** prospects **não constam no catálogo do app do doc 06 §3** — vêm do SDD-API doc 03 §2; registrado em lacunas.
- **Estados** (RQ-UI): **vazio** — sem prospects para o filtro: `<EstadoVazio>` com "Novo prospect"; **carregando** — skeleton; **erro** — `<EstadoErro>`.
- **Ações & permissões** (POR-01): listar/criar por `colaborador:modulo=captacao`. Inativação motivada do prospect é ação do hub (TELA-0491).
- **Regras de UX**: status do funil via tokens de domínio (pendência/atenção em âmbar; perdas em vermelho — UI-14); filtro de status e paginação na URL; **agrupamento calculado pela idade** (mesma função de ACA-07) é exibido como informação derivada, nunca editável aqui; prospects "por nascer" (gestação) marcados. CPF/e-mail mascarados na consulta quando presentes (RQ-SEG-05). KPIs linkam à lista filtrada (PLT-16).
- **a11y** (RQ-A11Y): tabela/kanban semântico; colunas de status com headings; badges com texto; filtros rotulados.
- **Mock-first**: cenários — funil populado (todos os status), **vazio**, **erro**, prospect "por nascer", prospect desistência inativado. Navegável; clicar abre TELA-0491.
- **Rastreabilidade**: BP **ACA-01** (prospect e funil, status, agrupamento por idade, por nascer, KPIs), **PLT-16** (KPI com link), **RQ-SEG-05**. Endpoints: SDD-API doc 03 §2 (`ProspectService`, `/prospects`); **lacuna de contrato no doc 06** (prospects ausentes do catálogo do app).

---

### TELA-0490 — Cadastro/edição de prospect

- **Rota**: `/pessoas/prospects/novo` · `/pessoas/prospects/:id/editar` — `<RotaPrivada>` + `acao="captacao:escrever"`.
- **Persona(s)**: Secretaria/Comercial, vendedor de captação.
- **Padrão de página** (UI-10): **Formulário** (`PaginaFormulario`).
- **Objetivo**: cadastrar/editar um interessado (ACA-01): pessoa do prospect (reusa PES-01), unidade/agrupamento pretendidos, ano pretendido, permanência/turno/horário desejados, primeiro atendimento, necessidades especiais, flag **"por nascer"** (gestação — diferencial infantil), meio de conhecimento/atendimento, colaborador responsável.
- **Componentes** (doc 01): `Form/*` (RHF + Zod); bloco de Pessoa (reusa campos da TELA-041 ou vincula Pessoa existente); `Combobox` para unidade, agrupamento pretendido (com agrupamento **calculado** pela data de nascimento como sugestão — ACA-07), ano pretendido, turno/permanência/horário, meio de conhecimento, colaborador responsável; `Switch` **"por nascer"** (revela data prevista de nascimento, oculta exigência de nascimento real); campo de necessidades especiais.
- **Dados/endpoints** (SDD-API doc 03 §2): `POST /api/v1/prospects` (criar → 201); `PATCH /api/v1/prospects/{id}` (editar); `GET /api/v1/prospects/{id}` (carregar). Idempotência no POST (escrita com risco de duplicidade; alerta de duplicidade por CPF/e-mail é da API — `InteracaoService`, SDD-API doc 03 §2). **Contrato:** ausente do doc 06 §3 (lacuna).
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — skeleton ao editar; **erro** — `<EstadoErro>`; validação por campo (`erros[].campo`), incluindo **alerta de duplicidade** (mesmo CPF/e-mail de prospect ativo).
- **Ações & permissões** (POR-01): por `colaborador:modulo=captacao`.
- **Regras de UX**: **"por nascer"** alterna a obrigatoriedade de data de nascimento (usa data prevista); agrupamento pretendido **calculado** pela idade exibido como sugestão editável; alerta de duplicidade (mesmo CPF/e-mail de prospect ativo) mostrado de forma não-bloqueante com link ao prospect existente. Máscaras de CPF/telefone; valor limpo no submit.
- **a11y** (RQ-A11Y): campos rotulados; toggle "por nascer" com efeito anunciado; alerta de duplicidade como `status`/`alert` apropriado.
- **Mock-first**: cenários — prospect comum, prospect "por nascer", **duplicidade detectada**, salvar e voltar ao funil, erro. Novo prospect aparece na TELA-049.
- **Rastreabilidade**: BP **ACA-01** (todos os campos), **ACA-07** (agrupamento por idade). Endpoints: SDD-API doc 03 §2 (`/prospects`); **lacuna no doc 06**.

---

### TELA-0491 — Hub do prospect (dados, interações, inativação)

- **Rota**: `/pessoas/prospects/:id` — `<RotaPrivada>` + `acao="captacao:ler"`; abas na URL.
- **Persona(s)**: Secretaria/Comercial, vendedor.
- **Padrão de página** (UI-10): **Detalhe/Hub** (`HubAbas`, UI-13).
- **Objetivo**: visão do prospect com abas: **Dados** (cadastro pretendido — TELA-0490 em leitura/edição), **Interações** (registro de contatos com tipo, data/hora, anexos, próximo contato, status derivado pendente/atrasada/concluída — ACA-02; botão de WhatsApp do consultor registrado no CRM), **Inativação** (encerrar o prospect com motivo — funil de desistência). Conversão para matrícula é **link para o doc 06** (não é desta ficha).
- **Componentes** (doc 01): `HubAbas`; `Timeline` de interações (PIL-07); `Form/*` para nova interação (tipo, data/hora, anexo multipart, próximo contato); `BadgeStatus` do status da interação (pendente/atrasada/concluída — tokens) e do prospect; botão **WhatsApp do consultor** (abre link e exige registrar a interação no CRM); `Dialog` de **inativação motivada**; CTA **Converter em matrícula** → fluxo do doc 06.
- **Dados/endpoints** (SDD-API doc 03 §2): `GET /api/v1/prospects/{id}` (dados); `GET /api/v1/prospects/{id}/interacoes` e `POST /api/v1/prospects/{id}/interacoes` (interações); `POST /api/v1/prospects/{id}/inativacoes` (inativação motivada). Anexos por recurso binário autenticado. **Contrato:** ausente do doc 06 §3 (lacuna).
- **Estados** (RQ-UI): **vazio** — sem interações: `<EstadoVazio>` com "Registrar interação"; **carregando** — skeleton do hub/timeline; **erro** — `<EstadoErro>`.
- **Ações & permissões** (POR-01): por `colaborador:modulo=captacao`. Inativação é **soft delete motivado** (PIL-10) — funil de desistência; reativável conforme regra.
- **Regras de UX**: status de interação **derivado** (pendente/atrasada/concluída) — a rotina de Funil marca atrasadas (SDD-API doc 03 §2); a UI só exibe. WhatsApp do consultor **não integra** na v1 (`[SUPOSIÇÃO]` registro manual — SDD-API doc 03 §2); o botão abre o link e abre o formulário de interação para registrar. Inativação exige motivo de cadastro (PLT-19). Datas formatadas na borda.
- **a11y** (RQ-A11Y): abas APG; timeline com itens legíveis; botão WhatsApp com `aria-label`; diálogo de inativação com foco preso.
- **Mock-first**: cenários — prospect com interações (uma atrasada), prospect sem interações (vazio), inativação por desistência, anexo em interação, erro de carga. Navegável sem API.
- **Rastreabilidade**: BP **ACA-01** (funil/inativação motivada), **ACA-02** (interações, agendamento, status derivado, WhatsApp do consultor), **PIL-10** (inativação), **PIL-07** (timeline/auditoria), **PLT-19** (motivo de cadastro). Endpoints: SDD-API doc 03 §2 (`/prospects/{id}`, `/prospects/{id}/interacoes`, `/prospects/{id}/inativacoes`); **lacuna no doc 06**. (Agendamento público "agende uma visita" e conversão→matrícula: **doc 06**.)

---

### TELA-0492 — Gestão de usuários e convites de acesso

- **Rota**: `/pessoas/usuarios` — `<RotaPrivada>` + `acao="acesso:gerir"` `[LACUNA: módulo/permissão de gestão de usuários — não nomeado no doc 06/03; assumido módulo de administração de acesso]`.
- **Persona(s)**: Administrador.
- **Padrão de página** (UI-10): **Lista** (`PaginaLista`).
- **Objetivo**: gerir o **provisionamento de acesso** (PES-06 / RQ-SEG-03): listar pessoas com/sem login, ver estado do convite (pendente/aceito/expirado), **enviar convite** (definição de senha pelo usuário — nunca senha derivada de CPF), **reenviar/revogar convite**, e disparar convites/redefinições em massa (PLT-11).
- **Componentes** (doc 01): `DataTable` (pessoa, perfil, estado do convite via `BadgeStatus`, último acesso; filtro por estado na URL; **ações em lote**: enviar/reenviar convites a múltiplos selecionados); botão **Convidar** (drawer TELA-0493); ação em lote com barra de seleção; `Dialog` de confirmação de revogação.
- **Dados/endpoints**: lista de usuários/estado de convite e ações de convite **não constam no doc 06**. `[LACUNA: endpoints de gestão de usuários e convites — listar usuários, criar convite, reenviar, revogar, convidar em massa; o BP PES-06/RQ-SEG-03 e SDD-API doc 03 §4 (convites na conversão de matrícula via job) descrevem o efeito, mas o doc 06 §3 não cataloga rotas de convite/usuário]`. Handler mock provisório (`// LACUNA: SIG-…`). Login social e recuperação existem (doc 06 §3.1), mas a **emissão de convite** não.
- **Estados** (RQ-UI): **vazio** — todos já têm acesso / nenhuma pessoa elegível: `<EstadoVazio>`; **carregando** — skeleton; **erro** — `<EstadoErro>`.
- **Ações & permissões** (POR-01): por perfil administrador. Convite/reenvio/revogação são escritas auditadas (PIL-07). Convite em massa segue o framework de lote (PLT-11) com simulação quando aplicável.
- **Regras de UX**: **convite com definição de senha pelo usuário** (RQ-SEG-03) — a tela **nunca** define senha pela escola; envia link/token. Estado do convite com token de domínio (pendente=âmbar, expirado=vermelho/muted, aceito=verde). CPF mascarado (RQ-SEG-05). Em massa, dados sintéticos no mock; envio é assíncrono visível (PLT-12). Nenhum segredo/token exposto em URL de navegação.
- **a11y** (RQ-A11Y): tabela com seleção acessível; ações em lote anunciadas; estados com texto; diálogos com foco preso.
- **Mock-first**: cenários — usuários mistos (com login, convite pendente, expirado), convite individual, reenvio, **convite em massa (lote)**, vazio, erro. Navegável sem API (handler provisório).
- **Rastreabilidade**: BP **PES-06** (provisionamento por convite, envio em massa), **RQ-SEG-03** (convite + senha pelo usuário, política moderna), **PLT-11** (massa), **PIL-07** (auditoria). Endpoints: **lacuna no doc 06** (gestão de usuários/convites). Relacionado: doc 06 §3.1 (auth/recuperação), SDD-API doc 03 §4 (convites enfileirados na conversão).

---

### TELA-0493 — Convite individual e reenvio (drawer)

- **Rota**: `/pessoas/usuarios/convidar` — **drawer** sobre TELA-0492; `<RotaPrivada>` + `acao="acesso:gerir"`.
- **Persona(s)**: Administrador.
- **Padrão de página** (UI-10): **Formulário** (drawer).
- **Objetivo**: emitir um convite de acesso a uma Pessoa (RQ-SEG-03): escolher a pessoa, o **perfil** a conceder (parente/colaborador/aluno), e o **canal** (e-mail/SMS), gerando um link/token de definição de senha. Suporta reenvio.
- **Componentes** (doc 01): `Form/*`; `Combobox` de pessoa (busca em PES-01); `RadioGroup`/`Select` de perfil a conceder; `RadioGroup` de canal (e-mail/SMS); preview do que será enviado; botão **Enviar convite**.
- **Dados/endpoints**: `[LACUNA: POST de criação de convite (pessoa, perfil, canal) e POST de reenvio — ausentes do doc 06]`. Canal e-mail/SMS espelham os canais de recuperação (doc 06 §3.1 usa `canal: email|sms` em `/auth/recuperacao`), mas o **convite** é outro fluxo. Handler mock provisório.
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — enviando; **erro** — validação (pessoa sem e-mail/telefone para o canal) por campo; falha de envio com retry.
- **Ações & permissões** (POR-01): por administrador; ação auditada (PIL-07).
- **Regras de UX**: **nunca** define senha pela escola (RQ-SEG-03) — só dispara o convite; o usuário define a senha em TELA-0494. Validar que a pessoa tem o contato do canal escolhido. Confirmação de reenvio. Token/link não exposto na UI de quem convida (segurança).
- **a11y** (RQ-A11Y): drawer APG (foco preso, ESC, retorno); campos rotulados; canal como grupo de rádio rotulado.
- **Mock-first**: cenários — convite por e-mail, convite por SMS, pessoa sem contato do canal (erro de validação), reenvio, falha de envio. Navegável sem API.
- **Rastreabilidade**: BP **PES-06**, **RQ-SEG-03**, **PIL-07**. Endpoints: **lacuna no doc 06**; canais espelham doc 06 §3.1 (`/auth/recuperacao` `canal`).

---

### TELA-0494 — Aceite de convite e definição de senha (público)

- **Rota**: `/convite/:token` — **pública** (sem auth; tenant pelo subdomínio); feature `conta` (doc 03 §2).
- **Persona(s)**: qualquer convidado (parente, colaborador, aluno) — Prospect-convertido inclusive.
- **Padrão de página** (UI-10): **Wizard** curto (validar token → definir senha → concluído) / `PaginaFormulario` pública.
- **Objetivo**: o convidado **define a própria senha** a partir do token de convite (RQ-SEG-03), com política moderna (sem teto curto de caracteres, medidor de força), e entra na conta.
- **Componentes** (doc 01): tela pública com a marca do tenant (white-label, doc 01 §1.2); `Form/*`; campos **nova senha** + **confirmação**; **medidor de força de senha** (sem teto curto — RQ-SEG-03); requisitos exibidos; botão **Definir senha e entrar**.
- **Dados/endpoints**: validação do token e definição de senha de **convite** `[LACUNA: GET de validação de token de convite + POST de definição de senha por convite — ausentes do doc 06]`. **Análogo existente:** o fluxo de recuperação (doc 06 §3.1) define senha por `POST /api/v1/auth/recuperacao/senha` com token de redefinição — o convite deveria ter um par equivalente (`/auth/convite/...`). Handler mock provisório; em `live`, depende da API publicar o contrato de convite.
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — validando token (splash); **erro** — **token inválido/expirado** com mensagem clara e orientação (solicitar novo convite); senha fraca/divergente por campo.
- **Ações & permissões** (POR-01): pública sob token de convite; sem token válido não há acesso. Ao concluir, emite sessão (cookie de refresh + access — ADR-W-003).
- **Regras de UX**: **política moderna** (RQ-SEG-03): medidor de força, sem limite máximo curto, sem exigir senha derivada de dados pessoais; confirmação de senha; mostrar/ocultar senha; após sucesso, redireciona ao destino do perfil. Marca do tenant aplicada. Nenhum PII em URL além do token opaco.
- **a11y** (RQ-A11Y): campos rotulados; medidor de força com texto (não só cor) e `aria-live`; mostrar/ocultar com `aria-pressed`; erro de token anunciado.
- **Mock-first**: cenários — token válido (define senha, entra), **token expirado**, token inválido, senha fraca, senhas divergentes, sucesso. Navegável sem API (handler provisório).
- **Rastreabilidade**: BP **PES-06** (convite com definição de senha), **RQ-SEG-03** (política moderna), **ADR-W-003** (sessão). Endpoints: **lacuna no doc 06** (convite); análogo: doc 06 §3.1 (`/auth/recuperacao/senha`).

---

### TELA-0495 — Recuperação de senha (público)

- **Rota**: `/recuperar-senha` — **pública**; feature `conta`.
- **Persona(s)**: qualquer usuário com login.
- **Padrão de página** (UI-10): **Wizard** (solicitar código → verificar código → nova senha).
- **Objetivo**: recuperar acesso via código de 6 dígitos (validade 1h) por **e-mail ou SMS** (PES-06), depois definir nova senha com política moderna (RQ-SEG-03).
- **Componentes** (doc 01): `Wizard` de 3 passos; passo 1 identificação (e-mail ou CPF) + escolha de **canal** (e-mail/SMS); passo 2 entrada do **código de 6 dígitos** (input OTP) com contagem de validade; passo 3 nova senha + confirmação + medidor de força; marca do tenant.
- **Dados/endpoints** (doc 06 §3.1): `POST /api/v1/auth/recuperacao` (solicita código por `canal: email|sms`, rate-limit por identidade e IP); `POST /api/v1/auth/recuperacao/verificacao` (confere código → token de redefinição de uso único); `POST /api/v1/auth/recuperacao/senha` (define nova senha e autentica). Query keys n/a (mutations).
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — enviando/verificando; **erro** — identidade não encontrada (mensagem genérica para não vazar existência), **código inválido/expirado**, **rate-limit `429`**, senha fraca/divergente.
- **Ações & permissões** (POR-01): pública. Rate-limit é da API; a UI exibe o `429` com orientação. Ao concluir, autentica (emite sessão).
- **Regras de UX**: mensagem **genérica** ao solicitar (não revela se a identidade existe — RQ-SEG-04 espírito); contador de validade do código (1h); reenviar código com cooldown; política moderna de senha (RQ-SEG-03); canal e-mail/SMS. Nenhum PII em URL.
- **a11y** (RQ-A11Y): input de código acessível (campos OTP com rótulo, navegação por teclado); passos com `aria-current`; erros anunciados (`aria-live`); medidor de força com texto.
- **Mock-first**: cenários — fluxo feliz (e-mail), fluxo SMS, **código expirado**, **código inválido**, **rate-limit 429**, identidade inexistente (mensagem genérica), senha definida. Navegável sem API.
- **Rastreabilidade**: BP **PES-06** (recuperação por código 6 dígitos, e-mail/SMS), **RQ-SEG-03** (política), **RQ-SEG-04** (não vazar existência). Endpoints: doc 06 §3.1 (`/auth/recuperacao`, `/auth/recuperacao/verificacao`, `/auth/recuperacao/senha`).

---

### TELA-0496 — Troca de senha autenticada

- **Rota**: `/conta/senha` — `<RotaPrivada>` (qualquer sessão); feature `conta`.
- **Persona(s)**: qualquer usuário autenticado.
- **Padrão de página** (UI-10): **Formulário**.
- **Objetivo**: o próprio usuário troca a senha conferindo a atual (PES-06), com política moderna (RQ-SEG-03).
- **Componentes** (doc 01): `Form/*`; campos **senha atual**, **nova senha**, **confirmação**; medidor de força; mostrar/ocultar; botão **Salvar**.
- **Dados/endpoints** (doc 06 §3.1): `PUT /api/v1/conta/senha` (confere a atual; política RQ-SEG-03). Pode haver step-up por CPF (`POST /api/v1/conta/verificacao-cpf`) antes de fluxos sensíveis (doc 06 §3.1) — opcional.
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — salvando; **erro** — **senha atual incorreta** (`credenciais_invalidas`), senha fraca/divergente por campo.
- **Ações & permissões** (POR-01): só o próprio sujeito (identidade vem do token; nenhum `id` de ator no body — invariante 4 do contrato, doc 06 §2).
- **Regras de UX**: política moderna (RQ-SEG-03); confirmar nova senha; mostrar/ocultar; feedback de força; após sucesso, manter sessão (ou revogar outras sessões opcionalmente — fora do escopo desta ficha).
- **a11y** (RQ-A11Y): campos rotulados; medidor com texto + `aria-live`; erro associado ao campo; foco no primeiro inválido.
- **Mock-first**: cenários — troca bem-sucedida, **senha atual incorreta**, senha fraca, senhas divergentes. Navegável sem API.
- **Rastreabilidade**: BP **PES-06** (troca autenticada), **RQ-SEG-03** (política). Endpoints: doc 06 §3.1 (`/conta/senha`, opcional `/conta/verificacao-cpf`).

---

### TELA-0497 — Meus dados pessoais (autosserviço do perfil)

- **Rota**: `/conta/dados-pessoais` — `<RotaPrivada>` (qualquer sessão); feature `conta`.
- **Persona(s)**: qualquer usuário autenticado (parente, colaborador, aluno) editando o **próprio** registro.
- **Padrão de página** (UI-10): **Formulário** (com aba/seção de avatar).
- **Objetivo**: o usuário vê/edita os **próprios** dados pessoais e endereço (contrato único de perfil — doc 06 §3.12, elimina os pares `parentes/*`×`colaboradores/*`), troca o avatar, e consulta o resumo do perfil ativo. Complementa as telas administrativas (TELA-041/047): aqui é **autosserviço**.
- **Componentes** (doc 01): `Form/*` (dados pessoais + endereço, com máscaras e lookup de CEP); upload de **avatar** (`Avatar` + preview `blob:`); cartão de **resumo do perfil ativo** (função/parentesco, e-mail, telefone — leitura); seletor de perfil é do AppHeader (02 §3), não desta tela.
- **Dados/endpoints** (doc 06 §3.12): `GET /api/v1/conta/perfil` (resumo do perfil ativo); `GET /api/v1/conta/dados-pessoais` (dados completos do sujeito — **CPF mascarado na leitura**, RQ-SEG-05); `PUT /api/v1/conta/dados-pessoais` (atualiza dados+endereço do próprio sujeito; erro de validação com `campo`); `PUT /api/v1/conta/avatar` (substitui o avatar do próprio sujeito).
- **Estados** (RQ-UI): **vazio** — n/a; **carregando** — skeleton ao carregar; **erro** — `<EstadoErro>`; validação por campo no PUT.
- **Ações & permissões** (POR-01): só o próprio sujeito (identidade do token — invariante 4). Sem `id` de ator no body.
- **Regras de UX**: **CPF mascarado na leitura** (RQ-SEG-05) — durante a edição do próprio CPF não se mascara o que se digita, mas o valor já salvo é exibido mascarado até a edição; lista de UFs de cadastro auxiliar versionado (doc 06 §3.12 — não embutida); máscaras (CPF/telefone/CEP), valor limpo no submit; CEP preenche endereço; avatar via multipart com preview. Datas formatadas na borda.
- **a11y** (RQ-A11Y): campos rotulados; avatar com `alt`; erros associados; foco no primeiro inválido; máscara não atrapalha leitores de tela.
- **Mock-first**: cenários — carregar e editar dados, trocar avatar, **erro de validação por campo** (ex.: CEP inválido), CPF mascarado na leitura, erro de carga. Navegável sem API.
- **Rastreabilidade**: BP **PES-01** (dados pessoais), **PES-06** (perfil/autosserviço), **RQ-SEG-05** (CPF mascarado), **RQ-SEG-04** (sem `id` de ator). Endpoints: doc 06 §3.12 (`/conta/perfil`, `/conta/dados-pessoais`, `/conta/avatar`).

---

## Lacunas de contrato

Endpoints necessários a estas telas que **não existem no doc 06** (registrar em [PENDENCIAS.md](../PENDENCIAS.md) como `contrato`/`api-cross`; handler mock provisório `// LACUNA: SIG-…` até a API publicar). Numeração proposta `PW-04x` (este domínio).

| # | Lacuna | Tela(s) | Nota |
|---|---|---|---|
| L-04A | **PUT de avatar de pessoa genérica** (`/api/v1/pessoas/{id}/avatar`): o doc 06 só define `PUT /alunos/{id}/avatar` (§3.3) e `PUT /conta/avatar` (§3.12); falta o de pessoa não-aluno. | TELA-041 | GET do avatar de pessoa **existe** (§3.3 `/pessoas/{id}/avatar`); falta o PUT. |
| L-04B | **Leitura auditada de CPF** (revelar CPF mascarado em consulta registrando a leitura — RQ-SEG-05): nenhum endpoint expõe o "revelar" auditado. | TELA-040, 042, 043, 046 | A UI mascara por padrão; o "revelar" precisa de rota/escopo auditado. |
| L-04C | **Trilha de auditoria por entidade** (`GET` de timeline/auditoria de pessoa/parente/colaborador — PIL-07): o contrato do app não expõe consulta de auditoria. | TELA-042, 0491, 047 | Timeline renderiza vazia/placeholder no mock. |
| L-04D | **Schema de soft delete com motivo** para Pessoa, vínculo de parente e colaborador (PIL-10): o doc 06 §1.2 define DELETE soft, mas não o corpo `{motivo, comentario, destino}`. | TELA-042, 044, 047 | Necessário para "inativa com motivo" (PIL-10). |
| L-04E | **GET dedicado de atribuições de um parente** (`/parentes/{id}/atribuicoes`): há o `PUT` (§3.3), mas não um `GET` próprio; hoje só vêm no bloco da lista de parentes. | TELA-045 | Reaproveitar `/alunos/{id}/parentes`; ideal ter GET próprio. |
| L-04F | **Catálogo de prospects ausente do contrato do app (doc 06 §3)**: `GET/POST/PATCH /prospects`, `/prospects/{id}/interacoes`, `/prospects/{id}/inativacoes` e **KPIs de funil** existem só no **SDD-API doc 03 §2**, não no doc 06. | TELA-049, 0490, 0491 | O doc 06 cataloga só o público "agende uma visita" (doc 03 §2). Promover prospects ao catálogo canônico do doc 06. |
| L-04G | **Gestão de usuários e convites**: listar usuários/estado de convite; **criar convite** (pessoa, perfil, canal), **reenviar**, **revogar**, **convidar em massa** (PES-06/RQ-SEG-03); **validar token de convite** e **definir senha por convite**. O doc 06 §3.1 tem login/recuperação, mas **não** o fluxo de convite. | TELA-0492, 0493, 0494 | Análogo: `/auth/recuperacao/senha` (§3.1). Definir o par `/auth/convite/...` + rotas de gestão. SDD-API doc 03 §4 cita "convites via job" na conversão, sem rota de UI. |
| L-04H | **Módulo/permissão de gestão de acesso** (`acao="acesso:gerir"`): o doc 06/03 não nomeia o módulo de autorização que governa usuários/convites. | TELA-0492, 0493 | Assumido administrador; confirmar nome do módulo. |

> Todas as lacunas seguem ADR-W-002: a tela é construída e navegável no modo `mock` com handler provisório; integração `live` espera a API publicar o contrato. A precedência do README §54 manda registrá-las e levá-las ao dono da API.

---

## Adições à NavSidebar (doc 03 §3)

Itens que este domínio acrescenta à categoria **Pessoas** da NavSidebar da **Administração da escola** (filtrados por papel/módulo — POR-01; conteúdo definitivo é a pendência PW-011):

| Item | Sub-itens | Rota | Visível para (módulo) |
|---|---|---|---|
| **Pessoas** | Todas as pessoas | `/pessoas` | `cadastros` |
| | Colaboradores | `/pessoas/colaboradores` | `rh` |
| | Prospects (captação) | `/pessoas/prospects` | `captacao` |
| | Usuários e convites | `/pessoas/usuarios` | administrador (`acesso:gerir` — L-04H) |
| **Conta** (AppHeader → perfil/conta, doc 03 §4) | Meus dados | `/conta/dados-pessoais` | qualquer sessão |
| | Trocar senha | `/conta/senha` | qualquer sessão |

- Parentes e atribuições (TELA-044/045) e a aba Cadastro do aluno (TELA-043) **não** são itens de topo da NavSidebar: chegam-se pelo **Hub 360° do aluno** (doc 05) e pelo hub da pessoa (TELA-042). No **Portal do responsável** (doc 03 §3 / doc 09), "Meus alunos" leva ao hub por aluno com as abas que a atribuição permite.
- Convites em massa e importação de colaboradores são ações **dentro** das respectivas telas-lista (não itens de menu).
- Badges de status na NavSidebar (doc 03 §3): "Prospects" pode exibir contagem de interações **atrasadas** (âmbar — token `status.requerimento.em_analise`/atenção); "Usuários" pode exibir convites **expirados** (vermelho).

---

## Cobertura (ID do BP → TELA que o realiza)

| ID do BP | Descrição | Realizado por |
|---|---|---|
| **PES-01** | Pessoa única (PF/PJ), campos, endereço 1:N, CEP, unicidade, validação algorítmica | TELA-040, **041**, 042, 043, 0497 |
| **PES-02** | Parente, parentesco, **atribuições granulares** por aluno (catálogo de seeds), papéis legal/financeiro/pedagógico | TELA-044, **045**, 043 (atribuição `dados`) |
| **PES-03** | Responsável legal — regra fixa inviolável (acesso pleno ao filho) | TELA-043, 044, **045** (atribuições travadas) |
| **PES-04** | Colaborador: função, unidades/módulos, flags, dados seriado, disponibilidade, importação em lote | TELA-046, **047**, 048 |
| **PES-05** | Acesso derivado de vínculo (parente por atribuição; professor por alocação) | TELA-047 (flags/disponibilidade; alocação ref. doc 05), 044 (atribuições) |
| **PES-06** | Autenticação, recuperação (6 dígitos e-mail/SMS), **provisionamento por convite**, troca de perfil | TELA-0492, 0493, 0494, 0495, 0496 (troca de perfil: AppHeader, 02 §3) |
| **ACA-01** | Prospect e funil (status, agrupamento por idade, "por nascer", KPIs) | TELA-049, **0490**, 0491 |
| **ACA-02** | Interações, agendamento, status derivado, WhatsApp do consultor | TELA-0491 (público "agende visita": doc 06) |
| **RQ-SEG-03** | Convite + definição de senha pelo usuário; política moderna sem teto curto | TELA-0492, 0493, **0494**, 0495, 0496 |
| **RQ-SEG-04** | Zero PII em URL; sem `id` de ator no body; binários autorizados | TELA-040, 0496, 0497 (e herdado por todas) |
| **RQ-SEG-05** | CPF mascarado em consulta; dados sensíveis (salário/bancários) segregados; revelar auditado | TELA-040, 042, 043, 046, **047**, 0497 |
| **PIL-06** | Impedimento por canal; exceção fixa do respLegal (dados do filho) | TELA-043, 044, 045 (reflexo PES-03; impedimentos plenos: doc 08) |
| **PIL-07** | Auditoria onipresente / timeline; overrides com autor+motivo | TELA-042, 047, 0491 (timeline; L-04C lacuna) |
| **PIL-08 / PLT-11** | Operações em lote com simulação obrigatória | TELA-048 (colaboradores), 0492 (convites em massa) |
| **PIL-10** | Soft delete com motivo/comentário/destino; reativação | TELA-042, 044, 047, 0491 (L-04D lacuna de schema) |
| **PLT-12** | Fila assíncrona visível (jobs) com log por item | TELA-048, 0492 |
| **PLT-16** | KPI acionável com link à lista-alvo | TELA-049 (KPIs de funil) |
| **PLT-19** | Cadastros auxiliares (parentesco, motivos de inativação) | TELA-044 (parentesco), 0491 (motivo de inativação) |
| **DF-3** | Privacidade familiar granular (atribuições por parente×aluno) | TELA-044, **045** |
| **UI-13** | Hub 360° (abas persistentes na URL) | TELA-042, 043, 047, 0491 |
| **UI-10** | DataTable (filtro por status na URL, paginação server-side, ações em lote) | TELA-040, 046, 049, 0492 |

> Abas do hub do aluno além de **Cadastro** (ficha médica, turmas/atendimento, ocorrências, histórico, descontos, cobranças, diário): **doc 05**. Jornada prospect→matrícula, ficha pública, conversão e contratos: **doc 06**. Impedimentos financeiros/comunicação plenos: **docs 08/09**.
