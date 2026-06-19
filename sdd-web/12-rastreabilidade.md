# 12 — Rastreabilidade

> Documento 12 do SDD do frontend. Audita a cobertura: cada **ID de interface do blueprint (UI-, RQ-A11Y/CSS/TOK)** e cada **capacidade funcional** com superfície de tela tem um destino (`TELA-xxx` / componente) neste SDD — meta análoga ao doc 09 do SDD da API ("zero IDs sem destino"). Consolida também as **lacunas de contrato** levantadas pelos catálogos (docs 04–10), que são o trabalho cruzado a alinhar com o dono da API.

---

## 1. Inventário de telas (TELA-xxx)

| Faixa | Doc | Domínio | Telas |
|---|---|---|---|
| 040–0497 | [04](telas/04-pessoas.md) | Pessoas e acesso | 18 (pessoa PF/PJ, parentes/atribuições, colaboradores, prospects, usuários/convites, senha, autosserviço) |
| 050–0596 | [05](telas/05-academico-estrutura.md) | Estrutura acadêmica + Hub do aluno | 17 (períodos, cursos, agrupamentos/séries, turnos/permanência, disciplinas/grade, situações, turmas, enturmação, Hub 360º + abas) |
| 060–0690 | [06](telas/06-matricula.md) | Matrícula, captação, contratos | 17 (visita, ficha pública, matrícula online, funil, procedimentos, requerimentos, contratos, renovação/promoção em lote, acompanhamento) |
| 070–0792 | [07](telas/07-rotina-pedagogico.md) | Rotina e pedagógico | 13 (diário de rotina infantil, frequência, diário de classe, planilha de notas/faltas, motor de avaliação, boletim, histórico, lote de notas) |
| 080–0899 | [08](telas/08-financeiro.md) | Financeiro | ~40 (títulos/cotas, Regra de Cobrança, régua, CNAB/PIX, caixa, contas a pagar, contábil, NFS-e, negociação, impedimentos) |
| 090–0997 | [09](telas/09-comunicacao-portais.md) | Comunicação e portais | ~25 (comunicados, circulares, ocorrências, fotos/dupla aprovação, caixa de saída, notificações, termos; portais responsável/aluno/professor) |
| 100–138 | [10](telas/10-plataforma-backoffice.md) | Plataforma, backoffice, config, relatórios | ~39 (config do tenant, white-label, flags, parâmetros, backoffice do SaaS, onboarding, monitoramento, impersonação, KPIs, relatórios, Educacenso) |

**Total: ~170 telas catalogadas**, todas com ficha do template (doc 03 §5) e critério de navegabilidade mock.

---

## 2. Cobertura dos IDs de interface (BP doc 05) e qualidade

| ID | Onde se realiza |
|---|---|
| UI-01 shadcn/ui stack única | doc 00 §1; doc 01 §3; gate RQ-CSS-06 (doc 11 §2) |
| UI-02 orçamentos de CSS | doc 01 §5.2; Stylelint (doc 11 §2) |
| UI-03 App Shell 5 áreas | doc 01 §2 (`app/shell/AppShell`) |
| UI-04 NavSidebar por persona | doc 01 §2; doc 03 §3 |
| UI-05 AppHeader (perfil/busca/tema/notificações) | doc 01 §2; doc 02 §3; doc 03 §4 |
| UI-06 ContextBar | doc 01 §2 (`shell/ContextBar`) |
| UI-07 Painel lateral (reservado v1) | doc 01 §2 (`shell/PainelLateral`) |
| UI-08 MainContent fluido | doc 01 §2 |
| UI-09 tokens 3 camadas + white-label + dark | doc 01 §1; doc 00 ADR-W-005; TELA-108 (white-label) |
| UI-10 estruturais/dados (DataTable, Grid, TreeView, KPI) | doc 01 §3.1; usados em todos os docs de tela |
| UI-11 entrada/fluxo (Form, Wizard, RichText, Calendário) | doc 01 §3.2 |
| UI-12 feedback/overlay (Dialog, Toast, Badge, Progress) | doc 01 §3.3 |
| UI-13 Hub 360º | doc 01 §3.4; TELA-059.. (aluno), hub de colaborador/responsável (docs 04/09) |
| UI-14 semântica de estados | doc 01 §1.3, §4 |
| RQ-A11Y-01..06 | doc 01 §5.1; gate axe (doc 11 §2) |
| RQ-CSS-01..06 | doc 01 §5.2; Stylelint (doc 11) |
| RQ-TOK-01..04 | doc 01 §1 (Style Dictionary, dark mode, tokens de domínio) |
| RQ-UI estados empty/erro/carregando | doc 01 §4 (`core/states`); teste por tela (doc 11) |
| RQ-LOC pt-BR/centavos/datas | doc 02 §8 |
| RQ-SEG-01/03/04/05/06/07 | doc 00 §7; doc 02 §1/§4/§8; doc 11 §5; telas LGPD (docs 06/09/10) |
| RQ-PAR-01/02/03 | doc 00 §7 (grep CI); telas de parâmetros/calendário (doc 10) |

---

## 3. Cobertura por domínio funcional (resumo das tabelas dos docs 04–10)

Cada doc de tela traz sua própria tabela "Cobertura" (ID do BP → TELA). Consolidado dos prefixos cobertos:

| Prefixo (BP) | Docs de tela que realizam |
|---|---|
| **PES-01..06** (pessoas, atribuições, responsável legal) | 04; abas do hub em 05/09 |
| **ACA-03..13** (estrutura, frequência) | 05; 07 (frequência) |
| **MAT-01..10** (matrícula, requerimentos, renovação) | 06 |
| **ROT-01..03, 07** (rotina infantil, frequência) | 07 |
| **AVA-01..09** (motor de avaliação, boletim, histórico) | 07 |
| **FIN-01..24** (títulos, cobrança, caixa, contábil, fiscal, impedimentos) | 08 |
| **COM-01..09** (comunicados, circulares, ocorrências, fotos, caixa de saída) | 09 |
| **POR-01..08** (permissões em camadas, portais) | 09 (POR-08 fora do escopo — PW-020) |
| **LGP-01..03** (termos, consentimento, imagem) | 09; 06 (públicas); 10 (config) |
| **PLT-01..21** (plataforma, backoffice, onboarding, white-label, flags, KPIs) | 10 |
| **PIL-04..14, DF-1..6** (pilares e diferenciais com superfície de UI) | distribuídos; DF-1 (07), DF-2 (06), DF-3/DF-4 (09), DF-6 (08) |

> Itens do BP **sem superfície de tela** (regras de servidor, eventos de domínio internos PLT-13, invariantes de escrita PIL-09) não têm `TELA-xxx` por natureza — registrados como "sem tela (servidor)" nas tabelas dos docs, para a auditoria ser explícita.

---

## 4. Lacunas de contrato (trabalho cruzado com a API)

Os catálogos identificaram capacidades de UI que **dependem de endpoints ainda ausentes ou não-canônicos no doc 06**. Estão em [PENDENCIAS.md](PENDENCIAS.md) (tipo `contrato`/`api-cross`). Não bloqueiam o desenvolvimento (modo `mock` segue), mas bloqueiam o modo `live` das telas afetadas. Síntese por domínio:

| Domínio | Lacunas principais |
|---|---|
| Pessoas (04) | **Gestão de usuários/convites ausente** do doc 06 (PES-06/RQ-SEG-03); **prospects** só no SDD-API doc 03, não no §3; CPF auditado; trilha de auditoria; soft delete com motivo |
| Acadêmico (05) | CRUD de turno/permanência; autorização de edição de histórico; avaliação por competência |
| Matrícula (06) | `GET /lotes/{id}` interno; detalhe de contrato + signatários; template de contrato/merge-fields; KPI de funil |
| Rotina/Pedagógico (07) | Gravação consolidada de rotina por turma; estado/log de job interno; escrita de nota no histórico; leitura de fases p/ professor |
| Financeiro (08) | Listagem/conciliação PIX; download de NFS-e; listagem/arquivo de exportação contábil; `/simulacoes` de negociação; formato de extrato; disclaimers |
| Comunicação/Portais (09) | POST de lote de circular; CRUD de ocorrências do staff; templates de e-mail; escrita da config POR-07; documentos institucionais; carteirinha/horários/atividades do aluno |
| Plataforma/Backoffice (10) | **A maioria das telas de plataforma/config/backoffice depende de endpoints citados no SDD-API doc 01 mas sem path no doc 06**: CRUD de unidades/situações/cadastros/campos/sequenciais; **escrita de white-label + validação de contraste**; flags; perfis; auditoria; jobs; catálogo/transições de tenant; onboarding; rollups; **impersonação**; KPIs; relatórios; Educacenso |
| Sessão (cross) | Cookie httpOnly + CSRF + CORS credenciais (PW-001/PW-002); tema do tenant (PW-003); catálogo de erros (PW-004) |

**Ação recomendada:** consolidar estas lacunas como uma pauta única com o dono da API; cada item vira (a) `[LACUNA]` no doc 06 quando for endpoint novo, ou (b) confirmação de path quando já existir em outro doc do SDD-API. Enquanto isso, o frontend prossegue _mock-first_ (ADR-W-002) sem bloqueio.

---

## 5. Como manter esta rastreabilidade

- Toda nova tela nasce com `TELA-xxx` (registrada em `src/core/tela/` no código e na tabela do seu doc de domínio).
- Toda tarefa do plano cita os `TELA-xxx` que entrega (label `tela:` no Linear).
- Ao publicar mudança de contrato, revisar as lacunas afetadas aqui e em PENDENCIAS.md.
