# 03 — Acesso e Navegação por Persona

> Documento 03 do SDD do frontend. Define como as personas do BP (doc 00 §3) se traduzem em **áreas de navegação**, a árvore de rotas, as guardas, a NavSidebar por persona (UI-04), a busca global e o centro de notificações (UI-05). Estabelece também o **template de especificação de tela (`TELA-xxx`)** que os docs 04–10 seguem — base da rastreabilidade (doc 12).

---

## 1. Personas → áreas de navegação

O canal web atende as cinco frentes da shell (UI-04). Agrupamento por área de produto (a NavSidebar e as rotas disponíveis derivam do **perfil ativo** — doc 02 §3):

| Área | Personas (doc 00 §3) | Raiz de rota | Acesso |
|---|---|---|---|
| **Administração da escola** | Administrador, Secretaria, Financeiro/Tesouraria, Coordenação/Direção | `/` (app autenticada do tenant) | Sessão de colaborador; itens da NavSidebar filtrados por papéis/módulos (POR-01) |
| **Portal do professor** | Professor / colaborador de sala | `/portal/professor` | Sessão de colaborador com vínculo de turma (acesso derivado da alocação) |
| **Portal do responsável** | Responsável / parente | `/portal/responsavel` | Sessão de parente; recursos por atribuição parente×aluno (PES-02) |
| **Portal do aluno** | Aluno | `/portal/aluno` | Sessão de aluno |
| **Backoffice do SaaS** | Operador do SaaS | `/backoffice` (host/subdomínio de operação) | Sessão de operador; impersonação auditada (PLT-06) |
| **Público** | Prospect | `/p/...` | Sem auth; tenant pelo subdomínio |

> Um usuário com perfis acumulados alterna a **área** pelo seletor de perfil/visão (AppHeader, UI-05): trocar de perfil troca o conjunto de rotas e a NavSidebar. A **Administração da escola** é uma só app com NavSidebar **filtrada por papel** — não há quatro apps separadas para admin/secretaria/financeiro/direção; o que muda é a visibilidade dos itens (autorização, doc 02 §4).

---

## 2. Árvore de rotas (visão de topo)

```
/                                   App da escola (RotaPrivada + perfil colaborador)
  /inicio                           Dashboard/KPIs por papel (PLT-16)
  /pessoas/*                        doc 04 (pessoas, parentes, colaboradores, prospects, usuários)
  /academico/*                      doc 05 (estrutura, turmas, enturmação, grade; hub do aluno)
  /alunos/:id/*                     doc 05 — Hub 360° do aluno (abas)
  /matricula/*                      doc 06 (captação, matrícula online interna, requerimentos, contratos, renovação)
  /rotina/*                         doc 07 (diário de rotina infantil, frequência)
  /pedagogico/*                     doc 07 (avaliação, diário de classe, notas, boletim, histórico)
  /financeiro/*                     doc 08 (títulos, regra de cobrança, régua, CNAB/PIX, caixa, contábil, NFS-e, impedimentos)
  /comunicacao/*                    doc 09 (comunicados, circulares, ocorrências, fotos, caixa de saída)
  /relatorios/*                     doc 10 (central de relatórios, KPIs, Educacenso)
  /config/*                         doc 10 (estrutura configurável, situações, parâmetros em camadas, white-label, flags do tenant)
  /conta/*                          login/perfil/senha/troca de perfil (feature conta)

/portal/professor/*                 doc 09 — portal do professor (diário, chamada, notas da própria alocação)
/portal/responsavel/*               doc 09 — portal do responsável (alunos por atribuição, comunicados, fotos, financeiro)
/portal/aluno/*                     doc 09 — portal do aluno (boletim, horários, atividades, carteirinha)

/backoffice/*                       doc 10 — operador do SaaS (tenants, onboarding, flags, impersonação, monitoramento)

/p/visita                           doc 06 — agendamento de visita (público)
/p/inscricao                        doc 06 — ficha de inscrição (público)
/p/matricula                        doc 06 — matrícula online (wizard público)
/login  /recuperar-senha  /convite/:token   feature conta (público)
```

Cada feature exporta `routes.tsx`; `app/router.tsx` compõe a árvore com _lazy import_ por feature (code splitting). Guardas: `<RotaPrivada>` (sessão), `<RotaPorPerfil perfis acao>` (autorização — doc 02 §4/§6). Rotas públicas resolvem tenant pelo subdomínio.

---

## 3. NavSidebar por persona (UI-04)

A NavSidebar é montada a partir de um **registro declarativo** (`features/*/nav.ts` agregados em `core/nav`), filtrado por perfil ativo e permissões (`useAutorizacao`). Cada item: ícone (com rótulo acessível — RQ-A11Y-03), label, rota, badge de status opcional, sub-itens. Estrutura por persona (conteúdo definitivo refinado por tela — pendência PW-011):

- **Administração da escola** (categorias): Início · Pessoas · Acadêmico · Matrícula · Rotina/Pedagógico · Financeiro · Comunicação · Relatórios · Configurações. Sub-itens conforme papel (ex.: Financeiro só para Tesouraria; Configurações só para Administrador).
- **Portal do professor**: Minhas turmas · Diário/Chamada · Notas · Comunicação · Fotos.
- **Portal do responsável**: Meus alunos (hub por aluno) · Comunicados/Circulares · Fotos · Financeiro/Boletos · Requerimentos · Documentos.
- **Portal do aluno**: Boletim · Horários · Atividades · Carteirinha · Comunicados.
- **Backoffice**: Tenants · Onboarding · Flags · Monitoramento · Impersonação.

Indicadores de status na NavSidebar (badges) consomem tokens de domínio (doc 01 §1.3): ex. aprovações pendentes (âmbar), itens em erro de fila (vermelho).

---

## 4. AppHeader: busca global, notificações, troca de perfil (UI-05)

- **Busca global**: combobox (APG) que consulta endpoints de busca do contrato (pessoas/alunos/títulos…) com _debounce_; resultados agrupados por tipo; navega ao recurso. Respeita autorização (só retorna o que o sujeito alcança).
- **Centro de notificações**: lista `GET /api/v1/notificacoes` (doc 06 §3.2), contagem de não lidas (`/contagem`), marcar lida (`/leituras`); _badge_ no ícone. Estados empty/erro/carregando.
- **Seletor de perfil/visão**: doc 02 §3.
- **Alternador claro/escuro**: tema (Zustand) → `data-theme`.

---

## 5. Template de especificação de tela (`TELA-xxx`) — normativo

Cada tela catalogada nos docs 04–10 é especificada com esta ficha. O `TELA-xxx` é estável e referenciado pela rastreabilidade (doc 12), pelo plano e pelas labels do Linear.

```
### TELA-xxx — <Nome da tela>
- **Rota**: <caminho> (público? guarda de perfil/ação)
- **Persona(s)**: <quem usa>
- **Padrão de página** (UI-10): Lista | Detalhe/Hub | Wizard | Formulário | Dashboard
- **Objetivo**: <o que o usuário realiza aqui>
- **Componentes** (doc 01): <DataTable, Wizard, HubAbas, GridEditavel, RichText, …>
- **Dados/endpoints** (doc 06): <GET/POST … — query keys; ações de domínio>
- **Estados** (RQ-UI): vazio <…> · carregando <…> · erro <…>
- **Ações & permissões** (POR-01): <criar/editar/aprovar/exportar — quem pode; impedimentos aplicáveis (PIL-06)>
- **Regras de UX**: <máscaras, simulação obrigatória em lote (PLT-11), confirmação de irreversível, CPF mascarado, dupla aprovação, …>
- **a11y** (RQ-A11Y): <foco, teclado, rótulos, leitura de status>
- **Mock-first** (ADR-W-002): <cenários: vazio, erro de regra, item com impedimento; navegável sem API>
- **Rastreabilidade**: BP <UI-…, PLT-…/PES-…/…>; endpoints <doc 06 §…>
```

Regras gerais que **toda** tela herda (não repetir na ficha, valem sempre): envelope/erros pelo cliente (doc 02 §2); valores em centavos e datas formatadas na borda (doc 02 §8); binários autorizados (doc 02 §1.4); os três estados de página obrigatórios (doc 01 §4); a11y como gate (doc 01 §5.1); navegabilidade mock como critério de pronto (doc 02 §9).
