# 10 — Telas: Plataforma, Backoffice, Configuração e Relatórios

> Documento 10 do SDD do frontend. Catálogo **exaustivo** das telas de três frentes do produto: **(A) Configuração do tenant** (área `/config`, persona Administrador da escola), **(B) Backoffice do operador do SaaS** (área `/backoffice`) e **(C) Relatórios & Indicadores** (área `/relatorios`). Fonte de domínio: BP doc 01 (`PLT-xx`), BP doc 00 (personas/pilares), SDD-API doc 01 (fundações de plataforma) e doc 06 (contrato). Cada tela segue o **template `TELA-xxx`** do doc 03 §5 e herda as regras gerais de toda tela (envelope/erros, centavos/datas na borda, binários autorizados, três estados de página, a11y como gate, navegabilidade mock como critério de pronto — não repetidas por ficha).
>
> **Invariantes de borda deste domínio** (do doc 00 §1.2 e doc 01 §1.2/§1.3):
> - **White-label**: o frontend **nunca** _hardcoda_ a cor de uma escola; lê o tema do tenant (`GET /api/v1/tema`, doc 06 §3.13) e injeta na camada primitiva de tokens em runtime (doc 01 §1.2). A **validação de contraste** WCAG 1.4.3 é da **API** ao salvar a paleta — o frontend apenas **exibe o resultado** e impede salvar marca reprovada; nunca decide contraste.
> - **Parametrização em camadas** (PLT-18/TEC-12): a UI **edita camadas** e **mostra a regra resolvida + a camada de origem** que a API retorna; **nunca decide** qual regra prevalece.
> - **Auditoria** (PIL-07/PLT-14): impersonação, overrides, mudança de flag/parâmetro/cadastro auxiliar e transição de estado de tenant são **auditados pela API**; o frontend coleta justificativa quando exigida e exibe a trilha.
> - **Lote** (PLT-11): toda operação em massa passa por **simular antes de processar** (sem simulação não processa — Wizard de lote, doc 01 §3.2).
> - **Nada de data/ano/ID _hardcoded_** (RQ-PAR-01): tudo vem do contrato/parametrização.
>
> **Faixa de IDs deste doc: TELA-100..TELA-138.**

---

## 0. Mapa de telas e cobertura de área

| Bloco | Faixa | Raiz de rota | Persona | Guarda |
|---|---|---|---|---|
| A — Configuração do tenant | TELA-100..117 | `/config/*` | Administrador (alguns itens Secretaria/Direção) | `<RotaPorPerfil perfis={['colaborador']} acao="config.*">` |
| B — Backoffice do SaaS | TELA-120..130 | `/backoffice/*` | Operador do SaaS | `<RotaPorPerfil perfis={['operador']} acao="backoffice.*">` (host/subdomínio de operação) |
| C — Relatórios & Indicadores | TELA-131..138 | `/relatorios/*`, `/inicio` | Admin/Secretaria/Tesouraria/Direção | por papel/módulo (POR-01) |

> A área **Configurações** da NavSidebar só aparece para Administrador (doc 03 §3). A área **Backoffice** é uma NavSidebar e árvore de rotas próprias, disponíveis apenas ao perfil `operador` (doc 03 §1), resolvidas no host/subdomínio de operação.

---

# Bloco A — Configuração do Tenant (`/config`)

### TELA-100 — Hub de Configurações
- **Rota**: `/config` (guarda perfil Administrador; ação `config.ver`)
- **Persona(s)**: Administrador da escola
- **Padrão de página** (UI-10): Dashboard (índice de cartões de configuração)
- **Objetivo**: ponto de entrada das configurações do tenant; cartões agrupados (Estrutura · Situações & cadastros · Parâmetros · Marca · Flags · Permissões · Calendário · Auditoria · Jobs), cada um com atalho e _badge_ de pendência (ex.: paleta reprovada, parâmetro sem valor, jobs em erro).
- **Componentes** (doc 01): `PaginaDashboard`, `KpiCard`/cartões de atalho, `BadgeStatus` (tokens de domínio).
- **Dados/endpoints** (doc 06): nenhum agregado próprio — cada cartão consome a contagem da sua tela. `[LACUNA: endpoint agregador de "saúde da configuração do tenant" inexistente no doc 06]`.
- **Estados** (RQ-UI): vazio (configuração recém-provisionada → orienta primeiros passos) · carregando (skeleton de cartões) · erro (retry).
- **Ações & permissões** (POR-01): só navegação; cada cartão herda a permissão da tela-alvo.
- **Regras de UX**: cartão desabilitado quando o papel não alcança a sub-tela (não oculta a categoria, esclarece a ausência de permissão).
- **a11y**: cartões como lista navegável por teclado; _badge_ com rótulo textual além da cor.
- **Mock-first**: cenários — configuração nova (vazia), configuração com pendências (badges), erro.
- **Rastreabilidade**: BP UI-04/UI-08, PLT-18/19; endpoints — vários (por cartão).

---

### TELA-101 — Estrutura acadêmica configurável (atalho)
- **Rota**: `/config/estrutura` → redireciona/embute as telas de estrutura do **doc 05** (`telas/05-academico-estrutura.md`: períodos, cursos, agrupamentos/séries, turmas, grade)
- **Persona(s)**: Administrador, Secretaria
- **Padrão de página** (UI-10): Hub (abas) / atalho
- **Objetivo**: dar acesso, a partir de Configurações, à estrutura acadêmica editável (PLT-01/PLT-19 ACA). Esta tela é um **atalho** — a especificação canônica das telas de estrutura é o doc 05.
- **Componentes** (doc 01): `HubAbas`, `Tabs`; conteúdo delegado ao doc 05.
- **Dados/endpoints** (doc 06): os do doc 05 (estrutura acadêmica vive no contrato de `academico` — fora deste doc).
- **Estados** (RQ-UI): herdados das telas do doc 05.
- **Ações & permissões**: criar/editar estrutura (Administrador); ações irreversíveis (finalizar turma) exigem confirmação explícita (PLT-11/doc 05).
- **Regras de UX**: herança de unidade (`estende_unidade`) sinalizada (doc 01 §1.3 do SDD-API); não duplica a UI do doc 05.
- **a11y**: do doc 05.
- **Mock-first**: navega para o doc 05 em mock.
- **Rastreabilidade**: BP PLT-01, ACA; doc 05.

---

### TELA-102 — Unidades e Empresas (multi-tenancy 3 níveis)
- **Rota**: `/config/unidades`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista (unidades) → Detalhe/Hub (unidade com empresas)
- **Objetivo**: gerir a hierarquia **Instituição → Unidade (campus) → Empresa (CNPJ de faturamento)** (PLT-01): criar/editar unidades, marcar herança (`estende_unidade`), cadastrar empresas (CNPJ) por unidade, definir aglutinação fiscal multi-empresa (referência ao financeiro).
- **Componentes** (doc 01): `DataTable` (unidades), `HubAbas` (unidade: dados, empresas, herança), `Form` (CNPJ com máscara), `TreeView` (árvore unidade→empresa).
- **Dados/endpoints** (doc 06): `[LACUNA: o doc 06 (contrato do app) não expõe CRUD de unidades/empresas — PLT-01 vive no banco do tenant (SDD-API doc 01 §1.3) mas sem endpoints `/api/v1/unidades` nem `/api/v1/empresas` no catálogo §3]`. Mock provisório `// LACUNA: SIG-…`.
- **Estados** (RQ-UI): vazio (só a unidade-sede criada no onboarding) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar/inativar unidade e empresa — Administrador; inativação é soft delete com motivo (PIL-10); herança de estrutura confirmada com aviso.
- **Regras de UX**: CNPJ mascarado e validado; herança não cria ciclo; segregação por unidade é autorização (não isolamento físico).
- **a11y**: árvore APG (`tree`); formulários com rótulos.
- **Mock-first**: cenários — só sede, multi-unidade com herança, empresa em validação fiscal pendente.
- **Rastreabilidade**: BP PLT-01/PLT-02; SDD-API doc 01 §1.3; endpoints — **LACUNA**.

---

### TELA-103 — Situações de aluno (meta-modelo PIL-04)
- **Rota**: `/config/situacoes`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: cadastrar/editar as **situações de aluno** da escola — cada situação é mapeada a **domínios fixos** (sistema: ativo/inativo; acadêmico; Educacenso) + **flags de comportamento** (digita nota, assina contrato, mantém acesso, corta cobrança). Seeds de sistema são **protegidos** (não removíveis, semântica imutável — invariante 3).
- **Componentes** (doc 01): `DataTable` (situações com badge de domínio), `Form` (mapeamento de domínio via Select; flags via Switch), `BadgeStatus` (`status.matricula.*`).
- **Dados/endpoints** (doc 06): `[LACUNA: cadastro de situações de aluno (PIL-04, PLT-19) não tem endpoint no doc 06 — é cadastro auxiliar do tenant sem rota `/api/v1/configuracoes/situacoes`]`. Mock provisório.
- **Estados** (RQ-UI): vazio (impossível na prática — seeds já existem) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar situação — Administrador; **seed bloqueia exclusão e edição de semântica** (campo desabilitado + tooltip); toda alteração é auditada (botão Auditoria — TELA-116).
- **Regras de UX**: ao mapear uma situação ao domínio "inativo" o sistema avisa que ela corta acesso/cobrança conforme flags; validação de duplicidade/normalização do nome (PLT-19).
- **a11y**: switches com rótulo e estado lido; seed sinalizado por texto, não só ícone.
- **Mock-first**: cenários — seeds protegidos (edição bloqueada), situação customizada, tentativa de excluir seed (erro de regra `seed_protegido`).
- **Rastreabilidade**: BP PIL-04, PLT-19; endpoints — **LACUNA**.

---

### TELA-104 — Cadastros auxiliares configuráveis
- **Rota**: `/config/cadastros` (sub-rotas por vocabulário: `/parentescos`, `/funcoes`, `/ocorrencias`, `/motivos`, `/refeicoes`, …)
- **Persona(s)**: Administrador, Secretaria
- **Padrão de página** (UI-10): Lista (por vocabulário, em abas) → Formulário
- **Objetivo**: editar os **vocabulários da escola** (PLT-19): parentescos, funções de colaborador, tipos de interação/atendimento, tipos de refeição, tipos de ocorrência (com categoria e flags), motivos de inativação/cancelamento, cotas de cobrança, classificações contábeis, formas de entrega — com seeds protegidos e validação de duplicidade.
- **Componentes** (doc 01): `Tabs` (vocabulários), `DataTable`, `Form` (flags por tipo).
- **Dados/endpoints** (doc 06): `[LACUNA: cadastros auxiliares (PLT-19) não têm endpoints no doc 06 — sem `/api/v1/cadastros/{vocabulario}`]`. Mock provisório.
- **Estados** (RQ-UI): vazio (só seeds) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar/inativar item — Administrador; **seed não removível**; auditado.
- **Regras de UX**: normalização e bloqueio de duplicata na entrada (lição dos dados sujos da referência); inativação preserva histórico (soft delete).
- **a11y**: abas APG; tabela com cabeçalhos associados.
- **Mock-first**: cenários — vocabulário só com seeds, item duplicado (erro `duplicidade`), seed protegido.
- **Rastreabilidade**: BP PLT-19; endpoints — **LACUNA**.

---

### TELA-105 — Campos dinâmicos (extensão de cadastro)
- **Rota**: `/config/campos-dinamicos`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: definir **campos customizados** por escola para aluno e unidade (PLT-20): tipo, obrigatoriedade, visibilidade em portal/fichas — exibidos no hub do aluno e disponíveis em relatórios. Extensão **sem migração**.
- **Componentes** (doc 01): `DataTable`, `Form` (tipo de campo via Select; flags de visibilidade via Switch).
- **Dados/endpoints** (doc 06): `[LACUNA: campos dinâmicos (PLT-20) sem endpoint de definição no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhum campo extra) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar/desativar campo — Administrador; alterar tipo de campo em uso pede confirmação (impacto em dados existentes); auditado.
- **Regras de UX**: prévia de onde o campo aparece (ficha/portal/hub); obrigatoriedade não retroage a registros existentes sem aviso.
- **a11y**: formulário com rótulos; preview anunciado.
- **Mock-first**: cenários — sem campos, campo obrigatório em ficha, campo só-portal.
- **Rastreabilidade**: BP PLT-20; endpoints — **LACUNA**.

---

### TELA-106 — Sequenciais nomeados (numeradores)
- **Rota**: `/config/sequenciais`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: configurar **numeradores por contexto** (PLT-21): matrícula por unidade/ano, títulos, requerimentos — com prefixo e valor inicial.
- **Componentes** (doc 01): `DataTable`, `Form` (prefixo, valor inicial, contexto).
- **Dados/endpoints** (doc 06): `[LACUNA: sequenciais (PLT-21) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (só seeds da migração) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar sequencial — Administrador; **não permite retroceder** o próximo valor abaixo do já emitido (regra da API; UI reflete erro `sequencial_retrocesso`); auditado.
- **Regras de UX**: o valor inicial nunca é _hardcoded_ na UI (RQ-PAR-01); prévia do próximo número formatado com prefixo.
- **a11y**: campos numéricos com rótulo e descrição de formato.
- **Mock-first**: cenários — sequencial novo, tentativa de retroceder (erro).
- **Rastreabilidade**: BP PLT-21; endpoints — **LACUNA**.

---

### TELA-107 — Editor de parâmetros em camadas (PLT-18/TEC-12)
- **Rota**: `/config/parametros` (filtro de escopo e chave na URL)
- **Persona(s)**: Administrador (alguns parâmetros por unidade: Direção da unidade)
- **Padrão de página** (UI-10): Lista (catálogo de chaves) → Formulário/editor por escopo
- **Objetivo**: editar os **parâmetros do tenant em camadas** — precedência **global → tenant → unidade → série×período → turma → diário** (PLT-18). Para cada chave do catálogo, a UI permite **definir/sobrescrever o valor numa camada** e exibe o **valor efetivo resolvido + a camada de origem** retornados pela API (invariante 7: origem sempre identificável). **A UI nunca decide a regra de resolução** — apenas edita camadas e mostra o que a API resolveu (TEC-12).
- **Componentes** (doc 01): `DataTable` (catálogo de chaves: chave, tipo, valor efetivo, camada-origem, badge), seletor de **escopo/contexto** na ContextBar (camada + referência: qual unidade/série/turma/diário), `Form` por tipo de parâmetro (número, booleano, JSON validado), `BadgeStatus` para indicar camada-origem.
- **Dados/endpoints** (doc 06): leitura do valor efetivo + origem e escrita por camada — `[LACUNA: o doc 06 não expõe um endpoint genérico de parâmetros (resolver/listar/gravar por camada). O SDD-API doc 01 §4 descreve `parametros.resolver(chave, contexto)` retornando valor + camada de origem e diz que a origem é "exposta na API para a UI exibir", mas nenhum path consta no doc 06]`. Mock provisório que devolve `{ valor, camada_origem }`.
- **Estados** (RQ-UI): vazio (catálogo nunca é vazio — chaves declaradas em código) · carregando · erro.
- **Ações & permissões** (POR-01): definir/limpar valor numa camada — Administrador (camada `tenant`); Direção (camada `unidade`); camadas mais finas conforme papel. **Mudança de parâmetro é auditada** (invariante 6 — botão Auditoria).
- **Regras de UX**: ao definir valor numa camada mais específica, a UI mostra que ela **passa a prevalecer** sobre as superiores, mas **a resolução vem da API** (a UI reexibe o efetivo após salvar, não calcula localmente); limpar a sobrescrita volta à camada superior; valores de limite operacional (paginação, tamanho de lote, TTL, SLA) são chaves deste catálogo, **nunca constantes** (RQ-PAR-03).
- **a11y**: seletor de camada/contexto como combobox APG; valor efetivo e origem lidos juntos.
- **Mock-first**: cenários — valor herdado da camada global, sobrescrita por unidade (origem = unidade), JSON inválido (erro `parametro_invalido`).
- **Rastreabilidade**: BP PLT-18, TEC-12, RQ-PAR-03; SDD-API doc 01 §4; endpoints — **LACUNA**.

---

### TELA-108 — White-label / Identidade visual do tenant (UI-09/PLT-09)
- **Rota**: `/config/marca`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Formulário + preview ao vivo
- **Objetivo**: configurar a **marca da escola** (PLT-09): **logomarca** (versão clara/escura), **favicon**, **paleta** (cor primária + derivadas geradas pela camada de tokens) e nome de exibição. **Preview claro/escuro** ao vivo. Exibe o **resultado da validação de contraste** (WCAG 1.4.3) que a **API** retorna ao salvar; **impede salvar uma paleta reprovada** (doc 01 §1.2, invariante 4 do design system).
- **Componentes** (doc 01): `Form`, **`ColorPicker`** (cor de marca — UI-11), upload de imagem (logomarca clara/escura, favicon) por binário autorizado, **preview do AppShell em claro e escuro lado a lado**, painel de **resultado de contraste** (par fundo/texto com razão e aprovado/reprovado por token afetado).
- **Dados/endpoints** (doc 06): leitura do tema atual — `GET /api/v1/tema` (doc 06 §3.13, público por subdomínio). **Gravação da paleta/logo/favicon + validação de contraste**: `[LACUNA: o doc 06 só expõe leitura (`GET /api/v1/tema`); não há endpoint de **escrita** de white-label nem de **validação de contraste**. O SDD-API doc 01 §10 afirma "upload autorizado; validação de contraste WCAG 1.4.3 no backend; paleta que falha é rejeitada", mas nenhum path de PUT/POST consta no doc 06. Ver PENDENCIAS PW-003]`. Mock provisório que devolve aprovado/reprovado por par de cor.
- **Estados** (RQ-UI): vazio (sem marca custom → usa tema-base) · carregando · erro (incl. **contraste reprovado** como bloqueio de salvar, com a razão por token).
- **Ações & permissões** (POR-01): editar marca — Administrador; **salvar bloqueado** enquanto a API marca a paleta como reprovada; ação auditada.
- **Regras de UX**: **o frontend nunca _hardcoda_ cor de escola** — a cor vem do `ColorPicker` e é validada pela API; as rampas semânticas são derivadas em runtime (doc 01 §1.2); o resultado da validação de contraste é **exibido**, não calculado pela UI; aplicação anunciada (web, portais, e-mails, PDFs, telas públicas — PLT-09); favicon/logo trocam o preview imediatamente.
- **a11y**: o próprio gate de contraste protege a a11y do produto white-label; `ColorPicker` operável por teclado e por valor hexadecimal/HSL digitado.
- **Mock-first**: cenários — sem marca (tema-base), paleta aprovada (preview claro/escuro), **paleta reprovada por contraste** (salvar bloqueado com motivo), upload de favicon inválido.
- **Rastreabilidade**: BP PLT-09/PLT-10, UI-09, RQ-A11Y; SDD-API doc 01 §10; endpoints — leitura `GET /api/v1/tema`; escrita/validação — **LACUNA (PW-003)**.

---

### TELA-109 — Feature flags do tenant (PLT-05)
- **Rota**: `/config/flags`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista
- **Objetivo**: ativar/desativar **flags de escopo tenant e por perfil/persona** (PLT-05): módulos opcionais por escola (caixa físico, secretaria digital) e _gates_ de funcionalidades. Flags **não** implementam tiers comerciais na v1.
- **Componentes** (doc 01): `DataTable` (flag, escopo, estado, descrição), `Switch` por flag, filtro por escopo (tenant/perfil) na URL.
- **Dados/endpoints** (doc 06): `[LACUNA: feature flags (PLT-05) sem endpoint no doc 06 — nem leitura nem escrita de `flag_tenant`/`flag_perfil`]`. Mock provisório.
- **Estados** (RQ-UI): vazio (improvável — catálogo declarado) · carregando · erro.
- **Ações & permissões** (POR-01): alternar flag de tenant/perfil — Administrador; **flag global é somente leitura aqui** (gerida no Backoffice — TELA-122); **toda mudança auditada** (invariante 6).
- **Regras de UX**: o estado efetivo da flag combina global→tenant→perfil (precedência da API — doc 01 §9 SDD-API); a UI exibe a origem efetiva; ligar uma flag de módulo revela/oculta itens da NavSidebar.
- **a11y**: switches com rótulo e estado anunciado; origem da flag em texto.
- **Mock-first**: cenários — flag de módulo desligada (item some do menu), flag herdada de global (read-only), flag por perfil.
- **Rastreabilidade**: BP PLT-05; SDD-API doc 01 §9; endpoints — **LACUNA**.

---

### TELA-110 — Perfis e permissões (TreeView)
- **Rota**: `/config/perfis`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista (perfis) → Detalhe (matriz de permissão em árvore)
- **Objetivo**: definir **perfis de permissão** e seus vetores de acesso (POR-01): unidades de acesso × módulos × ações, com a **TreeView de checkboxes tri-state** (módulo → recurso → ação). Reflete a autorização em camadas que a API aplica.
- **Componentes** (doc 01): `DataTable` (perfis), **`TreeView`** com checkboxes tri-state (pai/indeterminado/filho), seletor de unidades de acesso.
- **Dados/endpoints** (doc 06): leitura das **permissões efetivas do perfil ativo** existe (`GET /api/v1/conta/permissoes`, doc 06 §3.1), mas é do **sujeito logado**, não administração de perfis de terceiros. `[LACUNA: administração de perfis/papéis e atribuição de permissões (POR-01) não tem endpoint no doc 06 — `GET /api/v1/conta/permissoes` é a leitura do próprio sujeito, não CRUD de perfis]`. Mock provisório.
- **Estados** (RQ-UI): vazio (só seeds de papel) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar perfil e marcar permissões — Administrador; **regra fixa exibida e não-editável**: responsável legal sempre acessa dados do filho (PES-03/PIL-06 — mostrada como invariável); auditado.
- **Regras de UX**: tri-state coerente (marcar pai propaga; filho parcial = indeterminado); o cliente **reflete** a autorização, mas a barreira real é a API (defesa em profundidade — doc 02 §4); segregação por unidade de acesso.
- **a11y**: `TreeView` APG (`tree` + `aria-checked` tri-state, navegação por teclado).
- **Mock-first**: cenários — perfil novo, perfil com unidade restrita, exibição da regra fixa do responsável legal.
- **Rastreabilidade**: BP POR-01, PES-03/PES-04/PES-05, PIL-06; SDD-API doc 01 §2.4; endpoints — leitura própria `GET /api/v1/conta/permissoes`; administração — **LACUNA**.

---

### TELA-111 — Calendário escolar e feriados (RQ-PAR-02)
- **Rota**: `/config/calendario`
- **Persona(s)**: Administrador, Secretaria
- **Padrão de página** (UI-10): Calendário (mensal) + Formulário de evento
- **Objetivo**: administrar **calendário e feriados** (RQ-PAR-02): dias letivos e não letivos, feriados, eventos com **efeitos tipados** (financeiro etc.) e **cópia entre períodos**. Fonte do ano letivo corrente — nenhuma data/ano _hardcoded_ (RQ-PAR-01).
- **Componentes** (doc 01): **`Calendario`** (visão mensal com eventos/feriados), `Form` (evento: data, tipo, efeito), ação de **copiar calendário** entre períodos (Wizard de lote — simular antes).
- **Dados/endpoints** (doc 06): **leitura** existe — `GET /api/v1/calendario/dias-letivos?ano=&turma=&alunos=&cursos=` e `GET /api/v1/calendario/proxima-aula` (doc 06 §3.11). **Administração** (criar/editar feriado/evento, copiar entre períodos): `[LACUNA: doc 06 §3.11 só expõe leitura de dias-letivos/próxima-aula; não há POST/PUT/DELETE de feriado/evento de calendário nem ação de cópia entre períodos]`. Mock provisório.
- **Estados** (RQ-UI): vazio (período sem calendário definido → orienta criar/copiar) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar/excluir evento; copiar calendário — Administrador; cópia entre períodos é **lote com simulação** (PLT-11); auditado.
- **Regras de UX**: dias letivos derivam do calendário real (sem exceções de fim de semana fixas — invariante do contrato §3.11); efeito financeiro do feriado sinalizado; datas em DD/MM/AAAA.
- **a11y**: `Calendario` navegável por teclado (dias como células com rótulo); eventos com texto além da cor.
- **Mock-first**: cenários — período vazio, calendário copiado (simulação), feriado com efeito financeiro.
- **Rastreabilidade**: BP RQ-PAR-02, RQ-PAR-01; endpoints — leitura §3.11; administração — **LACUNA**.

---

### TELA-112 — Termos LGPD e de uso de imagem (configuração)
- **Rota**: `/config/termos`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista (termos/versões) → Editor rich-text
- **Objetivo**: editar os **termos de consentimento LGPD e de uso de imagem** por escola (RQ-SEG-07) — texto versionado com vigência; usados em matrícula online, reserva, captação e alteração cadastral, com **aceite datado por titular**. (A coleta de aceite e a consulta de aceites por pessoa vivem no domínio de comunicação/portais — doc 09.)
- **Componentes** (doc 01): `DataTable` (termos e versões), **`RichText`** (editor com merge-fields), `Form` (vigência).
- **Dados/endpoints** (doc 06): existe gestão de termos no contrato — `GET/POST /api/v1/termos`, `GET /api/v1/termos/vigente`, `POST /api/v1/termos/{id}/aceites`, `GET /api/v1/pessoas/{id}/aceites` (doc 06 §3.14, origem doc 05 da API). Esta tela usa `GET/POST /api/v1/termos` para **criar/listar** versões; edição/retirada de vigência: `[LACUNA: doc 06 §3.14 lista GET/POST de termos e GET de vigente, mas não PUT/DELETE para editar versão/encerrar vigência]`.
- **Estados** (RQ-UI): vazio (só termos-modelo do seed de onboarding) · carregando · erro.
- **Ações & permissões** (POR-01): criar nova versão de termo — Administrador; publicar/vigência; auditado.
- **Regras de UX**: nova versão **não** invalida aceites passados (versionamento); saída do editor sanitizada; merge-fields do contexto da escola.
- **a11y**: editor acessível (Tiptap com toolbar rotulada); lista com versões e datas.
- **Mock-first**: cenários — termo-modelo, nova versão publicada, sem termo vigente.
- **Rastreabilidade**: BP RQ-SEG-07, PLT-04 (seed de termos); endpoints — `/api/v1/termos*` (§3.14); edição de versão — **LACUNA parcial**.

---

### TELA-113 — Integrações e clientes de API pública do tenant
- **Rota**: `/config/integracoes`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: gerir os **clientes OAuth2 da API pública** por tenant (PUB-02): cadastrar `client_id`, gerar/rotacionar segredo (exibido uma vez), conceder **escopos** (`cadastros:read`, `financeiro:write`, `dados_sensiveis:read`, `notas:write`, `frequencia:write`), ativar/revogar; e exibir estado dos **conectores** do tenant (assinatura, fiscal, bancário, e-mail/SMS/push) — sem expor segredos (vivem só na API).
- **Componentes** (doc 01): `DataTable` (clientes/conectores), `Form` (escopos via checkboxes), `Dialog` de segredo gerado (copiar uma vez).
- **Dados/endpoints** (doc 06): o contrato descreve a **API pública** e seus escopos (doc 06 §4, PUB-02) e o **registro de clientes "por tenant (tela de integrações)"**, mas `[LACUNA: não há endpoint no doc 06 para **administrar** clientes da API pública pelo tenant (criar client, rotacionar segredo, conceder escopo) nem para listar saúde de conectores do tenant]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhum parceiro — PUB-01 nasce sem parceiros) · carregando · erro.
- **Ações & permissões** (POR-01): criar/rotacionar/revogar cliente — Administrador; **segredo nunca persiste no browser** (RQ-SEG-02/04 — exibido só no momento da geração); auditado.
- **Regras de UX**: segredo mostrado uma vez com aviso; escopos sensíveis (`dados_sensiveis:read`) com confirmação reforçada; o frontend **não guarda segredo** (doc 00 §1 — toda credencial na API).
- **a11y**: diálogo de segredo com foco preso e botão copiar rotulado.
- **Mock-first**: cenários — sem clientes, cliente ativo com escopos, segredo rotacionado.
- **Rastreabilidade**: BP PLT-05 (flag de tenant da API pública), PUB-01/PUB-02; SDD-API doc 06 §4; endpoints — **LACUNA**.

---

### TELA-114 — Régua de cobrança / templates de comunicação (atalho de config)
- **Rota**: `/config/comunicacao` → atalho para régua/templates (doc 08 financeiro e doc 09 comunicação)
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): atalho/Hub
- **Objetivo**: ponto de entrada, a partir de Configurações, para **régua de cobrança** (offset × canal × texto) e **templates de e-mail/circular** — cuja especificação canônica está nos docs 08 (financeiro) e 09 (comunicação). Esta tela é **atalho de navegação**; não duplica a UI.
- **Componentes** (doc 01): cartões de atalho.
- **Dados/endpoints** (doc 06): os dos docs 08/09 (régua/templates — fora deste doc).
- **Estados** (RQ-UI): herdados.
- **Ações & permissões**: editar — Administrador; conforme docs 08/09.
- **Regras de UX**: white-label aplicado a templates (cabeçalho/rodapé — PLT-09) vem de TELA-108.
- **a11y**: cartões navegáveis.
- **Mock-first**: navega aos docs 08/09 em mock.
- **Rastreabilidade**: BP PLT-09, FIN (régua), COM (templates); docs 08/09.

---

### TELA-115 — Notificações de plataforma do tenant (banner/avisos)
- **Rota**: `/config/avisos`
- **Persona(s)**: Administrador, Direção
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: criar/editar **banner de aviso da tela inicial** com **vigência** (PLT-17) — mensagem da escola aos seus usuários (distinto da mensagem do operador, TELA-129). Centro de notificações por usuário já vive no AppHeader (doc 03 §4).
- **Componentes** (doc 01): `DataTable` (avisos e vigências), `Form` (texto, vigência, público-alvo), `RichText` opcional.
- **Dados/endpoints** (doc 06): `[LACUNA: banner/aviso de plataforma com vigência (PLT-17) não tem endpoint no doc 06 — o contrato cobre o **centro de notificações por usuário** (§3.2) mas não a publicação de banner pela escola]`. Mock provisório.
- **Estados** (RQ-UI): vazio (sem aviso vigente) · carregando · erro.
- **Ações & permissões** (POR-01): publicar/editar/encerrar aviso — Administrador/Direção; auditado.
- **Regras de UX**: vigência com início/fim; público-alvo (perfis); datas DD/MM/AAAA; nunca _hardcoda_ texto.
- **a11y**: banner resultante com `role="status"`/dispensável; formulário rotulado.
- **Mock-first**: cenários — sem aviso, aviso vigente, aviso agendado.
- **Rastreabilidade**: BP PLT-17; endpoints — **LACUNA**.

---

### TELA-116 — Auditoria / trilha por entidade (PIL-07)
- **Rota**: `/config/auditoria` (e **drawer** "botão Auditoria" reutilizável em telas de config/financeiro)
- **Persona(s)**: Administrador, Direção (Tesouraria nas entidades financeiras)
- **Padrão de página** (UI-10): Lista + Timeline
- **Objetivo**: consultar a **trilha de auditoria** (PLT-14/PIL-07): ator (usuário/sistema/agente; **ator real** em impersonação), ação, entidade, registro, dados antes/depois, justificativa (em overrides), data/hora, unidade. Acessível como **tela** (filtros) e como **drawer por entidade** ("botão Auditoria" das telas de configuração e financeiras).
- **Componentes** (doc 01): `DataTable` (eventos de auditoria, filtros por entidade/ator/data na URL), **`Timeline`** (sequência por entidade), `Dialog` de diff (antes/depois).
- **Dados/endpoints** (doc 06): existe API genérica de trilha por entidade no SDD-API doc 01 §3 — `GET /api/v1/auditoria?entidade=…&registro=…`. `[LACUNA: o doc 06 (catálogo do contrato) **não lista** `GET /api/v1/auditoria` em §3 — o path é citado apenas no SDD-API doc 01 §3. Confirmar inclusão no contrato/OpenAPI]`. Mock provisório seguindo a forma de §3.
- **Estados** (RQ-UI): vazio (entidade sem eventos) · carregando · erro.
- **Ações & permissões** (POR-01): ler trilha — Administrador/Direção; **exportar trilha** por tenant (job de exportação — PLT-15); **a escola vê o histórico de impersonações no seu tenant** (PLT-06, ver TELA-117); revelar dado sensível na trilha exige ação auditada.
- **Regras de UX**: impersonação exibida como `operador X como usuário Y`; diff antes/depois com PII mascarada por padrão; datas/horas em America/Sao_Paulo.
- **a11y**: `Timeline` semântica (lista ordenada); diff com regiões rotuladas.
- **Mock-first**: cenários — trilha vazia, override com justificativa, evento de impersonação, exportação enfileirada.
- **Rastreabilidade**: BP PLT-14, PIL-07; SDD-API doc 01 §3; endpoints — `GET /api/v1/auditoria` (no SDD-API doc 01, **ausente do doc 06** — LACUNA).

---

### TELA-117 — Histórico de impersonações no tenant (visão da escola)
- **Rota**: `/config/impersonacoes`
- **Persona(s)**: Administrador
- **Padrão de página** (UI-10): Lista + Timeline
- **Objetivo**: a **escola visualiza o histórico de impersonações** ocorridas no seu tenant (PLT-06): operador, usuário-alvo, justificativa, prazo, início/fim e ações realizadas. Transparência exigida pela invariante 4 (toda impersonação tem autor, alvo, justificativa, prazo e trilha).
- **Componentes** (doc 01): `DataTable` (impersonações), `Timeline` (ações da sessão impersonada), link para a trilha (TELA-116).
- **Dados/endpoints** (doc 06): a impersonação é criada no Backoffice (`POST /backoffice/tenants/{slug}/impersonacoes` — SDD-API doc 01 §2.5) e seu registro é "**consultável pela escola no seu tenant**". `[LACUNA: o doc 06 não expõe endpoint para a **escola** listar as impersonações do seu tenant; SDD-API doc 01 §1.1 coloca a tabela `impersonacao` no plano de controle "consultável pela escola", mas sem path no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhuma impersonação — esperado) · carregando · erro.
- **Ações & permissões** (POR-01): ler — Administrador; somente leitura (a escola não cria/encerra impersonação).
- **Regras de UX**: ator sempre `operador X como usuário Y`; prazo e expiração visíveis; ações da sessão linkam à auditoria.
- **a11y**: lista e timeline acessíveis.
- **Mock-first**: cenários — sem impersonações, impersonação ativa, impersonação expirada com ações.
- **Rastreabilidade**: BP PLT-06, PIL-07, invariante 4; SDD-API doc 01 §1.1/§2.5; endpoints — **LACUNA**.

---

### TELA-118 — Fila/jobs do tenant (estado e retry — PLT-12)
- **Rota**: `/config/jobs`
- **Persona(s)**: Administrador, Direção, Tesouraria (jobs do seu domínio)
- **Padrão de página** (UI-10): Lista (jobs) → Detalhe (itens do job)
- **Objetivo**: a escola consulta a **fila de processamento visível** do seu tenant (PLT-12): jobs assíncronos com estado `inserido → processando → concluído | erro`, contexto (entidade alvo), log e **erro por item**, com **retry manual (item e em lote)**. Também as **rotinas agendadas** por domínio (Cobrança, Conciliação, Fiscal, Matrícula, Contratos, Presença, Ocupação, Funil) com última execução.
- **Componentes** (doc 01): `DataTable` (jobs com `BadgeStatus` dos **tokens de status de job** `status.job.inserido/.processando/.concluido/.erro` — doc 01 §1.3), `Progress` (job em processamento), Detalhe com itens e botão de retry.
- **Dados/endpoints** (doc 06): o SDD-API doc 01 §7 prevê "API de consulta para o usuário da escola (estado, log por item)" e retry manual, mas `[LACUNA: o doc 06 **não lista** endpoints de fila/jobs do tenant (listar jobs, ver itens, retry item/lote) — `/api/v1/jobs` e `/api/v1/jobs/{id}/itens`/`/reprocessamentos` não constam em §3]`. Mock provisório. (A API pública tem `GET /api/publica/v1/lotes/{id}` para parceiros — §4 — mas não é a fila do usuário da escola.)
- **Estados** (RQ-UI): vazio (nenhum job no período) · carregando · erro.
- **Ações & permissões** (POR-01): ver jobs do seu domínio; **retry** de item/lote — papel correspondente; ações auditadas.
- **Regras de UX**: estado por **token de status de job** (PLT-12), nunca cor crua; retry seguro/idempotente; contagem sucesso/erro; log por item; sem PII em log de browser (RQ-SEG-06).
- **a11y**: `Progress` com `aria` de progresso; estado lido como texto.
- **Mock-first**: cenários — sem jobs, job em processamento, job com itens em erro + retry, rotina pausada.
- **Rastreabilidade**: BP PLT-12; SDD-API doc 01 §7; endpoints — **LACUNA**.

---

# Bloco B — Backoffice do operador do SaaS (`/backoffice`)

> Área de NavSidebar e rotas próprias (doc 03 §1/§3), guarda `<RotaPorPerfil perfis={['operador']}>`. **Importante**: o **doc 06 (contrato do app `/api/v1`)** especifica apenas o catálogo do app/portais; os endpoints **`/backoffice/*`** são citados no SDD-API doc 01 (ex.: `POST /backoffice/tenants/{slug}/impersonacoes`) mas **não constam no doc 06** — todas as telas deste bloco operam com **mock provisório** e LACUNA de contrato, salvo a impersonação cujo único path conhecido vem do SDD-API doc 01 §2.5.

### TELA-120 — Catálogo de tenants
- **Rota**: `/backoffice/tenants`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista
- **Objetivo**: listar todos os **tenants** (escolas) com: subdomínio, nome, **estado** (`provisionando | ativo | suspenso | desativado` — PLT-03), **versão de schema** corrente, datas. Filtros por estado e busca por nome/subdomínio.
- **Componentes** (doc 01): `DataTable` (filtros/estado na URL, paginação server-side), `BadgeStatus` (estado do tenant).
- **Dados/endpoints** (doc 06): `[LACUNA: catálogo de tenants (`GET /backoffice/tenants`) não consta no doc 06 — o SDD-API doc 01 §1.1 descreve a tabela `tenant` no plano de controle, sem path no contrato]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhuma escola — só no início) · carregando · erro.
- **Ações & permissões** (POR-01): ler — Operador; abre o detalhe (TELA-121).
- **Regras de UX**: estado por token; versão de schema sinalizada (tenant fora da versão esperada destacado — não recebe tráfego de escrita, doc 01 §1.4 SDD-API); nenhum dado de um tenant cruza para outro (invariante 1).
- **a11y**: tabela acessível; filtros rotulados.
- **Mock-first**: cenários — lista com estados variados, tenant provisionando, tenant fora da versão de schema.
- **Rastreabilidade**: BP PLT-03; SDD-API doc 01 §1.1; endpoints — **LACUNA**.

---

### TELA-121 — Detalhe do tenant (ciclo de vida e ações)
- **Rota**: `/backoffice/tenants/:slug`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Detalhe/Hub
- **Objetivo**: visão do tenant com abas (dados, unidades/empresas, versão de schema, jobs/rollup, impersonações, redirects de subdomínio) e **ações de ciclo de vida**: `ativar`/`suspender`/`desativar` (PLT-03), exportação de dados (no desativado), gestão de **redirecionamento de subdomínio** (`tenant_redirect`, invariante 8).
- **Componentes** (doc 01): `HubAbas`, `BadgeStatus`, `Dialog` de confirmação de transição com justificativa.
- **Dados/endpoints** (doc 06): `[LACUNA: detalhe e **transições de estado** do tenant (suspender/desativar/ativar), exportação e `tenant_redirect` não constam no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (aba sem dados) · carregando · erro.
- **Ações & permissões** (POR-01): transição de estado — Operador com permissão; **toda transição auditada** (PLT-03/PIL-07); suspensão **bloqueia login da escola** mas preserva dados; desativação congela (somente leitura); nada apagado fisicamente (PIL-10).
- **Regras de UX**: transição irreversível pede confirmação explícita + justificativa; troca de subdomínio preserva redirecionamento temporário (vigência).
- **a11y**: confirmações com foco preso; estado anunciado.
- **Mock-first**: cenários — tenant ativo, suspensão (com justificativa), desativação congelada, redirect configurado.
- **Rastreabilidade**: BP PLT-03, invariante 8, PIL-10; endpoints — **LACUNA**.

---

### TELA-122 — Onboarding de escola (wizard/checklist — PLT-04)
- **Rota**: `/backoffice/onboarding` (e `/backoffice/onboarding/:jobId` para acompanhar)
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): **Wizard** (stepper) + checklist de ativação
- **Objetivo**: provisionar uma escola em etapas (PLT-04): **(1) Instituição** (razão social, fantasia, subdomínio, contato do admin) → **(2) Unidades e Empresas** (≥1 unidade, ≥1 CNPJ) → **(3) Template de estrutura** (Infantil/Fundamental/Médio, multi-seleção) → **(4) Seeds** (situações, motivos, cotas, multa/juros default, régua default, templates de e-mail, termos LGPD modelo) → **(5) Usuário inicial** (convite por e-mail, senha definida pelo admin — RQ-SEG-03) → **(6) Ativação** (checklist de pendências mínimas, ex.: período letivo). **Simulação/preview antes de ativar** (PIL-08).
- **Componentes** (doc 01): **`Wizard`** com Stepper (validação por passo, _draft_ recuperável, resumo final), `Form` por passo, checklist de ativação, `Progress` (job de onboarding).
- **Dados/endpoints** (doc 06): `[LACUNA: onboarding (PLT-04) é job de plataforma (SDD-API doc 01 §1.4) sem endpoint no doc 06 — sem `POST /backoffice/onboarding` nem acompanhamento `/backoffice/jobs/{id}`]`. Mock provisório que simula o job por etapas.
- **Estados** (RQ-UI): vazio (nenhum onboarding em curso) · carregando (job processando, por etapa) · erro (etapa falhou — retry da etapa, PLT-12).
- **Ações & permissões** (POR-01): provisionar/ativar — Operador; **ativação só após checklist mínimo**; subdomínio **único** (invariante 8 — valida disponibilidade); convite com senha do próprio admin (nunca derivada — RQ-SEG-03); auditado.
- **Regras de UX**: **simulação/preview obrigatória antes de ativar** (PLT-11/PIL-08); cada etapa do job tem estado e **retry** (PLT-12); nada _hardcoded_ (template/seed vêm do catálogo).
- **a11y**: Stepper APG; cada passo é uma região rotulada; erros por campo.
- **Mock-first**: cenários — onboarding novo, etapa de seeds falha (retry), subdomínio em uso (erro), preview antes de ativar.
- **Rastreabilidade**: BP PLT-04, PIL-08, RQ-SEG-03, invariante 8; SDD-API doc 01 §1.4; endpoints — **LACUNA**.

---

### TELA-123 — Feature flags globais (PLT-05)
- **Rota**: `/backoffice/flags`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista
- **Objetivo**: gerir **flags de escopo global** (plataforma — PLT-05): lançamento gradual de funcionalidades e _gates_ da v2 (agentes). Define o piso de precedência global→tenant→perfil.
- **Componentes** (doc 01): `DataTable`, `Switch` por flag, filtro por categoria.
- **Dados/endpoints** (doc 06): `[LACUNA: flags globais (`flag_global`, plano de controle — SDD-API doc 01 §9) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (catálogo declarado — improvável) · carregando · erro.
- **Ações & permissões** (POR-01): alternar flag global — Operador; **toda mudança auditada** (invariante 6); afeta todos os tenants (aviso de impacto).
- **Regras de UX**: distinguir flag global (aqui) de flag de tenant/perfil (TELA-109); impacto global confirmado; flags **não** são tiers comerciais (PLT-08).
- **a11y**: switches rotulados; impacto descrito em texto.
- **Mock-first**: cenários — flag global ligada/desligada, gate de v2.
- **Rastreabilidade**: BP PLT-05/PLT-08; SDD-API doc 01 §9; endpoints — **LACUNA**.

---

### TELA-124 — Monitoramento operacional (rollups/heartbeats — PLT-07)
- **Rota**: `/backoffice/monitoramento`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Dashboard
- **Objetivo**: painel de saúde por tenant (PLT-07): **estado das filas e rotinas agendadas** (últimas execuções, erros, itens pendentes — PLT-12), **saúde das integrações** (conector fiscal, assinatura, e-mail/SMS/push), versão mínima do app em vigor e tenants suspensos. Ações: **reprocessar item de fila, reexecutar rotina, pausar rotina por tenant**.
- **Componentes** (doc 01): `PaginaDashboard`, `KpiCard` (filas/erros/integrações por tenant), `DataTable` (rotinas com última execução e `BadgeStatus`), `Progress`.
- **Dados/endpoints** (doc 06): existe **leitura** de versão mínima (`GET /api/v1/app/versao-minima?plataforma=`, doc 06 §3.13). Rollups/heartbeats, saúde de integrações, reprocessar/reexecutar/pausar rotina: `[LACUNA: `tenant_rollup` (SDD-API doc 01 §1.1) e ações do PLT-07 não têm endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (tudo saudável → estado positivo, **não** alerta) · carregando · erro.
- **Ações & permissões** (POR-01): reprocessar/reexecutar/pausar — Operador; ações auditadas; impacto por tenant.
- **Regras de UX**: estados por **token de status de job/fila** (doc 01 §1.3); KPI de integração linka ao log de pendências (INT-10); nunca cor crua; saúde verde não usa o componente de alerta (RQ-UI).
- **a11y**: KPIs com rótulo e variação textual; `Progress` com `aria`.
- **Mock-first**: cenários — tudo saudável, fila com erros, integração fiscal fora do ar, rotina pausada.
- **Rastreabilidade**: BP PLT-07, PLT-12; SDD-API doc 01 §1.1/§7; endpoints — leitura `versao-minima`; rollups/ações — **LACUNA**.

---

### TELA-125 — Impersonação auditada (iniciar — PLT-06)
- **Rota**: `/backoffice/tenants/:slug/impersonar` (ou ação no detalhe do tenant)
- **Persona(s)**: Operador do SaaS (com permissão específica)
- **Padrão de página** (UI-10): Formulário (modal de início) → sessão impersonada com **banner persistente**
- **Objetivo**: o operador **assume a visão de um usuário** de um tenant (PLT-06), mediante **permissão específica**, **justificativa obrigatória**, **prazo de expiração** da sessão e **registro integral**. Substitui a senha-mestre do legado (RQ-SEG-02) — **único** caminho de suporte assistido.
- **Componentes** (doc 01): `Form` (selecionar usuário-alvo, justificativa, prazo), `Dialog` de confirmação, **banner global persistente** durante a sessão impersonada (`status.impedimento`-like, com contagem regressiva e botão "encerrar impersonação").
- **Dados/endpoints** (doc 06): **único path conhecido** — `POST /backoffice/tenants/{slug}/impersonacoes` (SDD-API doc 01 §2.5: exige justificativa, emite token com `imp.ator_real` + prazo curto). `[LACUNA: este path está no SDD-API doc 01 §2.5 mas **não consta no catálogo do doc 06** — confirmar inclusão; encerrar impersonação e listar não têm path]`. Mock provisório.
- **Estados** (RQ-UI): vazio (n/a) · carregando (emitindo token) · erro (sem permissão / justificativa ausente — `justificativa_obrigatoria`).
- **Ações & permissões** (POR-01): iniciar impersonação — **só Operador com permissão**; **justificativa e prazo obrigatórios** (campos do schema — invariante 4); toda ação na sessão impersonada é auditada como `operador X como usuário Y`; encerrar a qualquer momento.
- **Regras de UX**: **banner sempre visível** na sessão impersonada (não há impersonação "silenciosa"); prazo expira a sessão; o operador vê exatamente o que o usuário-alvo vê (visão do tenant), respeitando a autorização do alvo; nenhuma escrita fora deste caminho.
- **a11y**: banner com `role="status"` e contraste forte; contagem regressiva acessível; botão de encerrar sempre alcançável por teclado.
- **Mock-first**: cenários — início com justificativa, sessão ativa (banner + contagem), expiração, tentativa sem permissão (403), justificativa ausente (422).
- **Rastreabilidade**: BP PLT-06, RQ-SEG-02, PIL-07, invariante 4; SDD-API doc 01 §2.5; endpoints — `POST /backoffice/tenants/{slug}/impersonacoes` (no SDD-API doc 01, **ausente do doc 06** — LACUNA); encerrar/listar — **LACUNA**.

---

### TELA-126 — Jobs de plataforma (runner de migrations)
- **Rota**: `/backoffice/jobs`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista → Detalhe (itens por tenant)
- **Objetivo**: jobs do **plano de controle** (SDD-API doc 01 §1.1/§1.4): **runner de migrations** (aplica revisão alvo a cada banco de tenant, registra versão, **para no primeiro erro**, expõe estado por tenant), onboarding e exportações. Estado por tenant, log e retry.
- **Componentes** (doc 01): `DataTable` (jobs de plataforma), Detalhe com itens por tenant e `BadgeStatus` (`status.job.*`), `Progress`.
- **Dados/endpoints** (doc 06): `[LACUNA: jobs de plataforma (`job`/`job_item` do plano de controle, runner de migrations) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhum job) · carregando · erro.
- **Ações & permissões** (POR-01): disparar runner, retry — Operador; **para no primeiro erro** (tenant em erro destacado, sem tráfego de escrita até resolver — doc 01 §1.4); auditado.
- **Regras de UX**: estado por token; runner halt-on-error explícito; versão de schema por tenant; sem PII em log.
- **a11y**: estados textuais; `Progress` com `aria`.
- **Mock-first**: cenários — migration ok em todos, halt no tenant N (erro + retry), onboarding em curso.
- **Rastreabilidade**: BP PLT-12; SDD-API doc 01 §1.1/§1.4; endpoints — **LACUNA**.

---

### TELA-127 — Catálogo de templates de estrutura (modelos de partida)
- **Rota**: `/backoffice/templates-estrutura`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista → Formulário/preview
- **Objetivo**: gerir os **modelos de partida** da estrutura acadêmica oferecidos no onboarding (PLT-04 etapa 3 / `template_estrutura`): Infantil (agrupamentos etários), Fundamental seriado, Médio (com itinerários). A escola ajusta depois (doc 05).
- **Componentes** (doc 01): `DataTable`, preview da estrutura do template, `Form`.
- **Dados/endpoints** (doc 06): `[LACUNA: `template_estrutura` (SDD-API doc 01 §1.1) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (sem templates — improvável) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar template — Operador; auditado.
- **Regras de UX**: preview da árvore de estrutura; templates não _hardcodam_ ano/série (RQ-PAR-01).
- **a11y**: árvore/preview acessível.
- **Mock-first**: cenários — três templates-base, template custom.
- **Rastreabilidade**: BP PLT-04; SDD-API doc 01 §1.1; endpoints — **LACUNA**.

---

### TELA-128 — Operadores do backoffice (papéis)
- **Rota**: `/backoffice/operadores`
- **Persona(s)**: Operador do SaaS (com permissão de gestão de operadores)
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: gerir os **usuários do backoffice** e seus papéis de operador (`operador`, SDD-API doc 01 §1.1), incl. a permissão de impersonação (TELA-125).
- **Componentes** (doc 01): `DataTable`, `Form` (papéis via checkboxes), `TreeView` se houver granularidade.
- **Dados/endpoints** (doc 06): `[LACUNA: tabela `operador` (plano de controle) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (só o operador inicial) · carregando · erro.
- **Ações & permissões** (POR-01): criar/editar operador — Operador com permissão; convite com senha definida (RQ-SEG-03); auditado.
- **Regras de UX**: permissão de impersonação destacada (sensível); soft delete (PIL-10).
- **a11y**: formulário rotulado.
- **Mock-first**: cenários — um operador, operador com permissão de impersonar.
- **Rastreabilidade**: BP PLT-06 (permissão de impersonar), RQ-SEG-03; SDD-API doc 01 §1.1; endpoints — **LACUNA**.

---

### TELA-129 — Notificações de plataforma do operador (banner global)
- **Rota**: `/backoffice/avisos`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista → Formulário
- **Objetivo**: o **operador** publica **banner/aviso com vigência** (PLT-17) para tenants (todos ou selecionados) — distinto do aviso da escola (TELA-115). Ex.: janela de manutenção.
- **Componentes** (doc 01): `DataTable`, `Form` (texto, vigência, escopo de tenants), `RichText` opcional.
- **Dados/endpoints** (doc 06): `[LACUNA: banner de plataforma do operador (PLT-17) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (sem aviso) · carregando · erro.
- **Ações & permissões** (POR-01): publicar/encerrar — Operador; auditado.
- **Regras de UX**: vigência início/fim; escopo (todos/seleção de tenants); datas DD/MM/AAAA.
- **a11y**: banner resultante dispensável e anunciado.
- **Mock-first**: cenários — sem aviso, manutenção agendada para todos, aviso para um tenant.
- **Rastreabilidade**: BP PLT-17; endpoints — **LACUNA**.

---

### TELA-130 — Pendências de integração (webhooks/conectores — INT-10)
- **Rota**: `/backoffice/integracoes-pendencias`
- **Persona(s)**: Operador do SaaS
- **Padrão de página** (UI-10): Lista → Detalhe
- **Objetivo**: fila de **webhooks com falha/assinatura inválida** e payloads brutos retidos para **reprocessamento manual** (doc 06 §5 / INT-10): assinatura, fiscal, bancário/PIX, e-mail/SMS/push. Por tenant.
- **Componentes** (doc 01): `DataTable` (eventos retidos, `BadgeStatus`), Detalhe com payload bruto (sem PII real em mock — RQ-SEG-04) e ação de reprocessar.
- **Dados/endpoints** (doc 06): a entrada de webhooks existe (`POST /api/v1/webhooks/{conector}/{provedor}`, doc 06 §3.13/§5), mas `[LACUNA: a **tela de pendências** (listar webhooks retidos, reprocessar manualmente — INT-10) não tem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhuma pendência — esperado) · carregando · erro.
- **Ações & permissões** (POR-01): reprocessar evento — Operador; idempotente (redelivery é no-op — §5); auditado.
- **Regras de UX**: assinatura inválida sinalizada; reprocesso seguro; payload bruto exibido como dado técnico (sem PII em log de browser — RQ-SEG-06).
- **a11y**: estados textuais; detalhe técnico em região rotulada.
- **Mock-first**: cenários — sem pendências, webhook com assinatura inválida, reprocesso de evento.
- **Rastreabilidade**: BP INT-10; SDD-API doc 06 §5; endpoints — entrada §5; tela de pendências — **LACUNA**.

---

# Bloco C — Relatórios & Indicadores (`/relatorios`, `/inicio`)

### TELA-131 — Dashboard de KPIs acionáveis (Início)
- **Rota**: `/inicio` (home da escola, por papel)
- **Persona(s)**: Administrador, Secretaria, Tesouraria, Direção
- **Padrão de página** (UI-10): Dashboard
- **Objetivo**: home com **KPIs acionáveis** (PLT-16): matrículas/cancelamentos/prospects no período, ocupação de turmas (vagas regulares × inclusivas), inadimplência em R$, títulos com pendência, contratos aguardando assinatura há mais de N dias (**parâmetro**, nunca _hardcoded_), funil de captação (ganhas/perdidas). Cada KPI **linka para a lista-alvo**. Filtros por unidade e período.
- **Componentes** (doc 01): `PaginaDashboard`, **`KpiCard`** (valor + variação + **link para a lista-alvo** — UI-10/PLT-16), seletor de unidade/período na ContextBar.
- **Dados/endpoints** (doc 06): o SDD-API doc 01 §11 prevê "endpoints agregadores por tenant com filtros de unidade/período; cada KPI retorna também a referência da lista-alvo", mas `[LACUNA: o doc 06 **não lista** endpoints de KPI/dashboard (`/api/v1/indicadores/*` ou similar) em §3]`. Mock provisório que retorna `{ valor, variacao, lista_alvo }`.
- **Estados** (RQ-UI): vazio (período sem dados → estado positivo, não alerta) · carregando (skeleton de KpiCards) · erro (retry por card).
- **Ações & permissões** (POR-01): ver KPIs do seu papel; navegar à lista-alvo respeita a autorização do destino; valores monetários em centavos→Real na borda.
- **Regras de UX**: cada `KpiCard` **deve** linkar à lista-alvo (PLT-16 — navegabilidade exigida); "N dias" do KPI de contratos é parâmetro (RQ-PAR-01); filtros na URL.
- **a11y**: `KpiCard` com valor e variação lidos; link com rótulo descritivo.
- **Mock-first**: cenários — período cheio, período vazio, erro em um card, navegar à lista-alvo.
- **Rastreabilidade**: BP PLT-16, RQ-PAR-01; SDD-API doc 01 §11; endpoints — **LACUNA**.

---

### TELA-132 — Central de relatórios (catálogo)
- **Rota**: `/relatorios`
- **Persona(s)**: Administrador, Secretaria, Tesouraria, Direção
- **Padrão de página** (UI-10): Lista (catálogo por domínio)
- **Objetivo**: **catálogo de relatórios** por domínio (PLT-15) com **filtros padronizados** (período, unidade, situação), **favoritos por usuário**, e acesso à **fila de exportação** e ao **histórico de exportados**. Relatórios da base preservados (alunos por unidade, pais/mães por faixa etária, exportação CSV de contatos — **condicionada a consentimento**).
- **Componentes** (doc 01): `DataTable`/grade de cartões de relatório, filtros, marcação de favorito, atalho para Geração (TELA-133) e Histórico (TELA-134).
- **Dados/endpoints** (doc 06): `[LACUNA: catálogo de relatórios (PLT-15) sem endpoint no doc 06 — relatórios são "declarados em código por domínio" (SDD-API doc 01 §11) mas sem path no contrato]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhum relatório no domínio filtrado) · carregando · erro.
- **Ações & permissões** (POR-01): ver relatórios do seu papel/domínio; favoritar (por usuário); **exportação de contatos só com consentimento** (RQ-SEG-07 — botão bloqueado/avisa quando o consentimento não cobre).
- **Regras de UX**: filtros padronizados; favoritos persistem por usuário; relatório pesado vira **job de exportação** (PLT-12, TELA-133); sem PII em URL.
- **a11y**: catálogo navegável; favorito como toggle rotulado.
- **Mock-first**: cenários — catálogo cheio, domínio sem relatório, exportação de contatos sem consentimento (bloqueada).
- **Rastreabilidade**: BP PLT-15, RQ-SEG-07; SDD-API doc 01 §11; endpoints — **LACUNA**.

---

### TELA-133 — Geração/exportação de relatório (fila)
- **Rota**: `/relatorios/:slug` (formulário de filtros) → enfileira exportação
- **Persona(s)**: Administrador, Secretaria, Tesouraria, Direção
- **Padrão de página** (UI-10): Formulário → acompanhamento de job
- **Objetivo**: parametrizar e **gerar** um relatório; relatórios pesados executam como **job de exportação** (PLT-15/PLT-12) com estado consultável e arquivo ao final.
- **Componentes** (doc 01): `Form` (filtros: período, unidade, situação), `Progress` (job), `BadgeStatus` (`status.job.*`), download de arquivo (binário autorizado).
- **Dados/endpoints** (doc 06): `[LACUNA: geração/exportação de relatório como job (PLT-15) sem endpoint no doc 06; download de arquivo gerado também ausente]`. Mock provisório; binário por `core/api/binario.ts` (doc 02 §1.4).
- **Estados** (RQ-UI): vazio (n/a) · carregando (gerando) · erro (falha do job — retry).
- **Ações & permissões** (POR-01): gerar — papel/domínio; **exportação de contatos condicionada a consentimento** (RQ-SEG-07); arquivo baixado por binário autorizado (nunca ID público — RQ-SEG-04).
- **Regras de UX**: relatório leve pode renderizar inline; pesado enfileira (PLT-12); arquivo via `blob:`/URL assinada curta; datas/centavos na borda.
- **a11y**: `Progress` com `aria`; download anunciado.
- **Mock-first**: cenários — geração leve inline, geração pesada (job), falha + retry, consentimento ausente.
- **Rastreabilidade**: BP PLT-15, PLT-12, RQ-SEG-04/07; endpoints — **LACUNA**.

---

### TELA-134 — Histórico de exportações
- **Rota**: `/relatorios/historico`
- **Persona(s)**: Administrador, Secretaria, Tesouraria, Direção
- **Padrão de página** (UI-10): Lista
- **Objetivo**: **histórico de arquivos gerados** (PLT-15): relatório, filtros usados, data, estado e link de download (enquanto disponível).
- **Componentes** (doc 01): `DataTable` (exportações, `BadgeStatus`), download autorizado.
- **Dados/endpoints** (doc 06): `[LACUNA: histórico de exportações (PLT-15) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhuma exportação) · carregando · erro.
- **Ações & permissões** (POR-01): ver as próprias exportações (e do domínio, conforme papel); baixar arquivo autorizado.
- **Regras de UX**: arquivo expira (sinaliza indisponível); sem PII em URL; datas na borda.
- **a11y**: tabela acessível; download rotulado.
- **Mock-first**: cenários — sem exportações, exportação concluída (download), arquivo expirado.
- **Rastreabilidade**: BP PLT-15; endpoints — **LACUNA**.

---

### TELA-135 — Educacenso: exportação e conferência
- **Rota**: `/relatorios/educacenso`
- **Persona(s)**: Administrador, Secretaria, Direção
- **Padrão de página** (UI-10): Wizard (conferência → exportação) + Lista de inconsistências
- **Objetivo**: **conferir e exportar** dados para o **Educacenso** (BP doc 00 §1: compliance). A situação do aluno carrega o **domínio Educacenso** (PIL-04), base do preenchimento. Conferência item a item das inconsistências antes de exportar.
- **Componentes** (doc 01): **`Wizard`** (filtrar → conferir → exportar), `DataTable` (inconsistências por aluno/turma com `BadgeStatus`), download do arquivo de exportação (binário autorizado), `Progress` (job).
- **Dados/endpoints** (doc 06): `[LACUNA: Educacenso (exportação/conferência) não tem endpoint no doc 06 — citado como compliance no BP doc 00, sem contrato; mapeia ao domínio Educacenso da situação (PIL-04), mas sem path]`. Mock provisório.
- **Estados** (RQ-UI): vazio (sem dados no período/unidade) · carregando (conferindo/exportando) · erro.
- **Ações & permissões** (POR-01): conferir/exportar — Administrador/Secretaria/Direção; exportação como job (PLT-12); auditado.
- **Regras de UX**: conferência **antes** de exportar (jornada, não tela-ilha — PIL-14); inconsistências navegáveis ao registro de origem; arquivo no layout oficial; nada _hardcoded_ (ano vem do calendário).
- **a11y**: Wizard APG; inconsistências como lista com links ao registro.
- **Mock-first**: cenários — sem inconsistências (pronto a exportar), com inconsistências (bloqueia/avisa), exportação enfileirada.
- **Rastreabilidade**: BP doc 00 §1 (Educacenso), PIL-04, PLT-12, PIL-14; endpoints — **LACUNA**.

---

### TELA-136 — Relatório: alunos por unidade (base preservada)
- **Rota**: `/relatorios/alunos-por-unidade`
- **Persona(s)**: Administrador, Secretaria, Direção
- **Padrão de página** (UI-10): Formulário → tabela/exportação
- **Objetivo**: relatório herdado da base (PLT-15): alunos por unidade, com filtros padronizados (período, unidade, situação).
- **Componentes** (doc 01): `Form` (filtros), `DataTable` (resultado), exportação (TELA-133).
- **Dados/endpoints** (doc 06): `[LACUNA: relatório específico sem endpoint no doc 06 (catálogo de relatórios é LACUNA — TELA-132)]`. Mock provisório.
- **Estados** (RQ-UI): vazio (filtro sem resultado) · carregando · erro.
- **Ações & permissões** (POR-01): ver/exportar — papel; conforme TELA-133.
- **Regras de UX**: filtra por **situação** (PIL-04); sem PII em URL; CPF mascarado em consulta (RQ-SEG-05).
- **a11y**: tabela acessível; filtros rotulados.
- **Mock-first**: cenários — com resultado, vazio, exportação.
- **Rastreabilidade**: BP PLT-15, PIL-04, RQ-SEG-05; endpoints — **LACUNA**.

---

### TELA-137 — Relatório: pais/mães por faixa etária (base preservada)
- **Rota**: `/relatorios/responsaveis-faixa-etaria`
- **Persona(s)**: Administrador, Secretaria
- **Padrão de página** (UI-10): Formulário → tabela/exportação
- **Objetivo**: relatório herdado da base (PLT-15): responsáveis por faixa etária — uso comercial/comunicação.
- **Componentes** (doc 01): `Form` (filtros), `DataTable`, exportação.
- **Dados/endpoints** (doc 06): `[LACUNA: relatório sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio · carregando · erro.
- **Ações & permissões** (POR-01): ver/exportar — papel; CPF mascarado (RQ-SEG-05).
- **Regras de UX**: agregação por faixa; sem PII em URL.
- **a11y**: tabela acessível.
- **Mock-first**: cenários — com resultado, vazio.
- **Rastreabilidade**: BP PLT-15, RQ-SEG-05; endpoints — **LACUNA**.

---

### TELA-138 — Exportação CSV de contatos (consentimento)
- **Rota**: `/relatorios/contatos`
- **Persona(s)**: Administrador, Secretaria
- **Padrão de página** (UI-10): Formulário → exportação condicionada
- **Objetivo**: exportar **CSV de contatos** (PLT-15) — **condicionada a consentimento** (RQ-SEG-07): só inclui titulares cujo consentimento cobre a finalidade; os demais ficam de fora, com a contagem explicada.
- **Componentes** (doc 01): `Form` (filtros + finalidade), `DataTable` (prévia com elegíveis × não-elegíveis), exportação (TELA-133).
- **Dados/endpoints** (doc 06): `[LACUNA: exportação de contatos com guarda de consentimento (RQ-SEG-07 — "guarda no service", SDD-API doc 01 §11) sem endpoint no doc 06]`. Mock provisório.
- **Estados** (RQ-UI): vazio (nenhum contato elegível) · carregando · erro (consentimento insuficiente para a finalidade — `consentimento_insuficiente`).
- **Ações & permissões** (POR-01): exportar — Administrador/Secretaria; **guarda de consentimento é da API** — a UI **reflete** e explica a exclusão (RQ-SEG-07); auditado.
- **Regras de UX**: prévia mostra elegíveis × excluídos por falta de consentimento; finalidade declarada; CSV via binário autorizado; sem PII em URL/log.
- **a11y**: prévia com contagem textual; finalidade como combobox rotulado.
- **Mock-first**: cenários — todos elegíveis, parte excluída por consentimento, nenhum elegível.
- **Rastreabilidade**: BP PLT-15, RQ-SEG-07; SDD-API doc 01 §11; endpoints — **LACUNA**.

---

## Lacunas de contrato (consolidado)

Endpoints exigidos por estas telas que **não constam no doc 06** (catálogo do contrato do app). Cada um vira `[LACUNA]` em [PENDENCIAS.md](../PENDENCIAS.md) com handler mock provisório (`// LACUNA: SIG-…`) até a API publicar. Vários são citados no **SDD-API doc 01** (plano de controle / serviços de plataforma) mas **sem path no doc 06** — o contrato canônico para o frontend é o doc 06 (README, precedência 1).

| # | Tela(s) | Capacidade ausente | Onde é citada (mas sem path no doc 06) |
|---|---|---|---|
| L-01 | TELA-102 | CRUD de **unidades/empresas** do tenant (PLT-01) | SDD-API doc 01 §1.3 |
| L-02 | TELA-103 | Cadastro de **situações de aluno** (PIL-04/PLT-19) | BP PIL-04; SDD-API doc 01 §5 |
| L-03 | TELA-104 | **Cadastros auxiliares** por vocabulário (PLT-19) | SDD-API doc 01 §5 |
| L-04 | TELA-105 | Definição de **campos dinâmicos** (PLT-20) | SDD-API doc 01 §5 |
| L-05 | TELA-106 | **Sequenciais nomeados** (PLT-21) | SDD-API doc 01 §5 |
| L-06 | TELA-107 | **Parâmetros em camadas**: resolver (valor+origem), listar catálogo, gravar por camada (PLT-18/TEC-12) | SDD-API doc 01 §4 ("origem exposta na API para a UI exibir") |
| L-07 | TELA-108 | **Escrita de white-label** (paleta/logo/favicon) + **validação de contraste** (PLT-09/UI-09). Só há leitura `GET /api/v1/tema`. | SDD-API doc 01 §10; PENDENCIAS **PW-003** |
| L-08 | TELA-109, TELA-123 | **Feature flags** (tenant/perfil e global) — leitura e escrita (PLT-05) | SDD-API doc 01 §9 |
| L-09 | TELA-110, TELA-128 | **Administração de perfis/permissões** e de **operadores** (POR-01) — distinta de `GET /api/v1/conta/permissoes` (leitura do próprio sujeito) | SDD-API doc 01 §2.4/§1.1 |
| L-10 | TELA-111 | **Administração de calendário/feriados** (criar/editar/excluir, copiar entre períodos — RQ-PAR-02). Só há leitura §3.11. | BP RQ-PAR-02 |
| L-11 | TELA-112 | **Editar versão / encerrar vigência** de termo (LACUNA parcial — GET/POST existem em §3.14) | SDD-API doc 06 §3.14 |
| L-12 | TELA-113 | **Administração de clientes da API pública** pelo tenant (criar/rotacionar/revogar, escopos) e saúde de conectores (PUB-02) | SDD-API doc 06 §4 |
| L-13 | TELA-115, TELA-129 | **Banner/aviso de plataforma com vigência** (escola e operador — PLT-17) | BP PLT-17 |
| L-14 | TELA-116 | **Trilha de auditoria** `GET /api/v1/auditoria?entidade=&registro=` — citada no SDD-API doc 01 §3, **ausente do catálogo do doc 06**; exportação da trilha | SDD-API doc 01 §3 |
| L-15 | TELA-117 | **Listar impersonações do tenant** (visão da escola — PLT-06) | SDD-API doc 01 §1.1/§2.5 |
| L-16 | TELA-118, TELA-126 | **Fila/jobs do tenant** e **jobs de plataforma** (listar, itens, retry; runner de migrations — PLT-12) | SDD-API doc 01 §7/§1.4 |
| L-17 | TELA-120, TELA-121 | **Catálogo de tenants**, **detalhe** e **transições de estado** (ativar/suspender/desativar), exportação, `tenant_redirect` (PLT-03) | SDD-API doc 01 §1.1 |
| L-18 | TELA-122 | **Onboarding** (disparar wizard, acompanhar job — PLT-04) | SDD-API doc 01 §1.4 |
| L-19 | TELA-124 | **Monitoramento/rollups** (`tenant_rollup`) e ações (reprocessar/reexecutar/pausar rotina — PLT-07). Só há leitura `versao-minima`. | SDD-API doc 01 §1.1/§7 |
| L-20 | TELA-125 | **Impersonação** `POST /backoffice/tenants/{slug}/impersonacoes` — citada no SDD-API doc 01 §2.5, **ausente do doc 06**; encerrar impersonação | SDD-API doc 01 §2.5; PENDENCIAS PW (a registrar) |
| L-21 | TELA-127 | **Templates de estrutura** (`template_estrutura`) — CRUD pelo operador (PLT-04) | SDD-API doc 01 §1.1 |
| L-22 | TELA-130 | **Pendências de integração** (listar webhooks retidos, reprocessar — INT-10). Só há a **entrada** de webhook (§5). | SDD-API doc 06 §5 |
| L-23 | TELA-131 | **KPIs/indicadores** agregadores com referência da lista-alvo (PLT-16) | SDD-API doc 01 §11 |
| L-24 | TELA-132..138 | **Central de relatórios** (catálogo), **geração/exportação como job**, **histórico**, **Educacenso**, e guarda de **consentimento** na exportação de contatos (PLT-15/RQ-SEG-07) | SDD-API doc 01 §11; BP doc 00 §1 (Educacenso) |

> **Observação de precedência** (README §"Precedência" item 1): a existência da capacidade no **SDD-API doc 01** (plano de controle/serviços) **não** equivale a contrato — o canônico para o frontend é o **doc 06**. Todos os itens acima seguem com **mock provisório** (ADR-W-002) e só passam a `live` quando o doc 06/OpenAPI publicar o path. Itens L-07 e L-20 já têm correspondência parcial em PENDENCIAS (PW-003 e impersonação) — os demais (L-01..L-06, L-08..L-19, L-21..L-24) devem ser **registrados em PENDENCIAS.md** como `contrato`.

---

## Adições à NavSidebar

### Configurações (Administração da escola — visível só ao Administrador; doc 03 §3)

Categoria **Configurações** (`/config`), sub-itens (filtrados por papel):

- **Estrutura acadêmica** → `/config/estrutura` (atalho ao doc 05) — TELA-101
- **Unidades e empresas** → `/config/unidades` — TELA-102
- **Situações de aluno** → `/config/situacoes` — TELA-103
- **Cadastros auxiliares** → `/config/cadastros` — TELA-104
- **Campos dinâmicos** → `/config/campos-dinamicos` — TELA-105
- **Sequenciais** → `/config/sequenciais` — TELA-106
- **Parâmetros** → `/config/parametros` — TELA-107
- **Marca (white-label)** → `/config/marca` — TELA-108
- **Feature flags** → `/config/flags` — TELA-109
- **Perfis e permissões** → `/config/perfis` — TELA-110
- **Calendário e feriados** → `/config/calendario` — TELA-111
- **Termos LGPD** → `/config/termos` — TELA-112
- **Integrações** → `/config/integracoes` — TELA-113
- **Régua e templates** → `/config/comunicacao` (atalho) — TELA-114
- **Avisos da escola** → `/config/avisos` — TELA-115
- **Auditoria** → `/config/auditoria` — TELA-116 (+ "botão Auditoria" reutilizável)
- **Impersonações no tenant** → `/config/impersonacoes` — TELA-117
- **Fila / jobs** → `/config/jobs` (badge âmbar/vermelho de itens em erro — doc 03 §3) — TELA-118

> A categoria **Relatórios** (`/relatorios`) e o **Início** (`/inicio`) já existem na NavSidebar da Administração (doc 03 §3); o Bloco C povoa essas rotas (TELA-131..138).

### Backoffice (área do Operador do SaaS — `/backoffice`; doc 03 §1/§3)

NavSidebar própria do perfil `operador` (substitui as categorias da escola):

- **Tenants** → `/backoffice/tenants` — TELA-120 (→ detalhe TELA-121)
- **Onboarding** → `/backoffice/onboarding` — TELA-122
- **Templates de estrutura** → `/backoffice/templates-estrutura` — TELA-127
- **Flags globais** → `/backoffice/flags` — TELA-123
- **Monitoramento** → `/backoffice/monitoramento` (badge de filas/integrações em erro) — TELA-124
- **Impersonação** → iniciada no detalhe do tenant — TELA-125 (banner global persistente durante a sessão)
- **Jobs de plataforma** → `/backoffice/jobs` — TELA-126
- **Operadores** → `/backoffice/operadores` — TELA-128
- **Avisos** → `/backoffice/avisos` — TELA-129
- **Pendências de integração** → `/backoffice/integracoes-pendencias` — TELA-130

> Refinamento de ordenação/conteúdo é a pendência **PW-011** (doc 03 / PENDENCIAS).

---

## Cobertura

**IDs do BP cobertos** por este doc (destino de tela):

| ID BP | Tela(s) |
|---|---|
| PLT-01 (tenancy 3 níveis) | TELA-102 |
| PLT-02 (resolução de tenant) | herdado (subdomínio — doc 02); TELA-120/121 (estado) |
| PLT-03 (ciclo de vida do tenant) | TELA-120, TELA-121 |
| PLT-04 (onboarding) | TELA-122 (+ TELA-127 templates) |
| PLT-05 (feature flags 3 escopos) | TELA-109 (tenant/perfil), TELA-123 (global) |
| PLT-06 (impersonação auditada) | TELA-125 (iniciar), TELA-117 (visão da escola), TELA-128 (permissão) |
| PLT-07 (monitoramento) | TELA-124 |
| PLT-08 (fora da v1 — billing/tiers) | registrado (flags não são tiers — TELA-109/123) |
| PLT-09/PLT-10 (white-label) | TELA-108 |
| PLT-11 (lotes com simulação) | TELA-122 (onboarding), TELA-111 (cópia de calendário), TELA-133/135 (exportações) |
| PLT-12 (filas/jobs) | TELA-118 (tenant), TELA-126 (plataforma), TELA-124 (monitor), TELA-133 (exportação) |
| PLT-13 (eventos de domínio) | indireto (consumidos por notificações/caixa de saída — doc 09); sem tela própria |
| PLT-14 (auditoria) | TELA-116 (+ botão Auditoria em telas de config/financeiro) |
| PLT-15 (central de relatórios) | TELA-132, TELA-133, TELA-134, TELA-136, TELA-137, TELA-138 |
| PLT-16 (KPIs acionáveis) | TELA-131 |
| PLT-17 (notificações de plataforma) | TELA-115 (escola), TELA-129 (operador) |
| PLT-18 (parametrização em camadas) | TELA-107 |
| PLT-19 (cadastros auxiliares) | TELA-103 (situações), TELA-104 |
| PLT-20 (campos dinâmicos) | TELA-105 |
| PLT-21 (sequenciais) | TELA-106 |
| PIL-04 (situação meta-modelo) | TELA-103, TELA-135 (Educacenso), TELA-136 |
| PIL-06 (impedimentos) | regra fixa exibida em TELA-110; mecanismo em doc 02 §5 |
| PIL-07 (auditoria onipresente) | TELA-116, TELA-117, TELA-125 |
| PIL-08 (lote com simulação) | TELA-122; framework em todo lote |
| PIL-14 (jornadas) | TELA-122, TELA-135 (wizards) |
| UI-09 (white-label/tokens) | TELA-108 |
| UI-10 (KpiCard/DataTable/TreeView) | TELA-131 (KpiCard), TELA-110 (TreeView), listas em geral |
| UI-11 (ColorPicker/Wizard/RichText/Calendario) | TELA-108 (ColorPicker), TELA-122/135 (Wizard), TELA-112 (RichText), TELA-111 (Calendario) |
| RQ-PAR-01 (sem hardcode) | transversal; explícito em TELA-106, TELA-107, TELA-111, TELA-131 |
| RQ-PAR-02 (calendário administrável) | TELA-111 |
| RQ-PAR-03 (limites como parâmetro) | TELA-107 |
| RQ-SEG-02 (sem senha-mestre/segredo) | TELA-125 (impersonação substitui), TELA-113 (segredo só na API) |
| RQ-SEG-03 (convite/senha) | TELA-122, TELA-128 |
| RQ-SEG-04/05 (PII/CPF) | TELA-116, TELA-133, TELA-136..138 |
| RQ-SEG-07 (consentimento na exportação) | TELA-132, TELA-133, TELA-138 |
| Educacenso (BP doc 00 §1) | TELA-135 |
| PUB-01/PUB-02 (API pública) | TELA-113 |
| INT-10 (pendências de integração) | TELA-130 |

**Não-objetivos / fora deste doc**: implementação da API e dos jobs (SDD-API); telas de estrutura acadêmica (doc 05, atalho em TELA-101); régua/templates (docs 08/09, atalho em TELA-114); centro de notificações por usuário (AppHeader — doc 03 §4); coleta de aceite de termos e consulta por pessoa (doc 09). PLT-13 (eventos) não tem tela dedicada (mecanismo interno).

**Estado de contrato**: das ~30 telas catalogadas, a maioria depende de endpoints **ausentes do doc 06** (ver Lacunas de contrato — 24 itens). Apenas leituras pontuais têm path no contrato hoje: `GET /api/v1/tema` (TELA-108, leitura), `GET /api/v1/calendario/*` (TELA-111, leitura), `GET /api/v1/app/versao-minima` (TELA-124, parcial), `GET/POST /api/v1/termos*` (TELA-112, parcial), `GET /api/v1/conta/permissoes` (TELA-110, leitura do próprio sujeito). Todas as demais seguem **mock-first** (ADR-W-002) até o doc 06/OpenAPI publicar os paths de plataforma/backoffice/configuração/relatórios.
