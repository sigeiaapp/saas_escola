# SDD do novo SIGE — Especificação de Software do Frontend Web

> **Documento de Especificação de Software (SDD) do frontend web** do novo SIGE. Traduz o blueprint funcional (`refs/bp/bp_sige_novo`, com ênfase no **doc 05 — Interface e Design System**) e o contrato exposto pelo **SDD da API** (`refs/sdd`, doc 06) em especificação técnica vinculante para a construção da interface web em **React + Vite + TypeScript sobre shadcn/ui**.
>
> O blueprint define **o que** a interface mostra e permite; o SDD da API define **o contrato** que o frontend consome; este SDD define **como o frontend é construído** — stack, arquitetura de pastas, design system e pipeline de tokens, sessão/segurança no browser, estratégia _mock-first_, catálogo exaustivo de telas por domínio e os gates de qualidade (acessibilidade e CSS). A decisão de stack do frontend, que o BP doc 07 (TEC-06) delega a esta etapa, é fixada aqui.

## Escopo

**Frontend web completo da v1**, cobrindo **as cinco personas no canal web** (BP doc 05, UI-04): secretaria/direção, professor/colaborador, responsável/parente, aluno e operador do SaaS (backoffice) — além das telas públicas (prospect: visita, ficha de inscrição, matrícula online). Cobre todos os domínios do blueprint: plataforma/backoffice, pessoas e acesso, estrutura acadêmica, matrícula e contratos, rotina e pedagógico, financeiro, comunicação e portais, relatórios e indicadores.

**Princípio _mock-first_ (vinculante, ADR-W-002).** O frontend é construído e **navegável de ponta a ponta sem a API** — toda tela pode ser criada, percorrida e validada contra dados simulados (MSW) derivados do **contrato** (OpenAPI/doc 06), inclusive endpoints ainda **não implementados** na API. A conexão com a API real é uma troca de _transport_, não de código de tela. Isso desacopla o cronograma do frontend do da API (que segue em desenvolvimento) e permite que **outro programador** construa o frontend em paralelo, dirigindo o Claude Code pelo `plano/` e `prompts/` deste SDD.

**Fora do escopo deste SDD:**
- **App mobile Flutter/iOS/Android** — não é contemplado por este SDD (decisão do usuário, 2026-06-19). Os endpoints do contrato que o BP descreve como "do app" (doc 06 §3) são consumidos também pelos **portais web** das personas responsável/aluno/professor, que **estão** no escopo.
- **Implementação da API** — especificada em `refs/sdd`. Aqui entra apenas o que o frontend consome do contrato e os poucos endpoints que a UI exige da API (tema/white-label, validação de contraste da paleta — BP doc 05 UI-09).
- **Backend de qualquer natureza** — o frontend é SPA estática servida pelo nginx (sem BFF/SSR; ver ADR-W-001).

## Relação com os outros documentos

Este SDD vive em `refs/sdd-web/`, como **irmão** do SDD da API (`refs/sdd/`) e do blueprint (`refs/bp/`). A divisão de autoridade:

| Pergunta | Documento canônico |
|---|---|
| O que a interface mostra/permite; regras de UX; design system; a11y | **BP doc 05** + este SDD |
| Personas, pilares, requisitos de qualidade, glossário | **BP doc 00** |
| Regra de negócio do domínio (o que cada situação/fluxo significa) | **BP docs 01–04** + **SDD da API docs 01–05** |
| Contrato consumido (path, método, autorização, envelope, schema) | **SDD da API doc 06** (canônico para todo endpoint) |
| Como o frontend é construído (stack, pastas, sessão, mocks, telas) | **este SDD** |

Todo requisito citado aqui referencia o **ID do BP** (`PLT-`, `PES-`, `ACA-`, `MAT-`, `ROT-`, `AVA-`, `FIN-`, `COM-`, `POR-`, `LGP-`, `UI-`, `RQ-`, `PIL-`, `TEC-`) e/ou o **endpoint do doc 06 da API**. O doc [12 — Rastreabilidade](12-rastreabilidade.md) audita a cobertura: **nenhum ID de interface (UI-) e nenhuma capacidade funcional do blueprint fica sem uma tela/componente de destino**.

## Estrutura

| Doc | Conteúdo | Fonte | Status |
|---|---|---|---|
| [00 — Arquitetura](00-arquitetura.md) | Stack vinculante (Vite SPA + TS + shadcn/ui), estilo arquitetural _feature-first_, layout do projeto, ADRs do frontend (SPA sem BFF, mock-first, sessão por cookie, cliente gerado, tokens via Style Dictionary, repos/branches), mapeamento TEC/UI | BP 05/07, SDD-API 00 | Em revisão |
| [01 — Design system e tokens](01-design-system.md) | Shell de 5 áreas, tokens DTCG em 3 camadas + pipeline Style Dictionary, white-label e dark mode, catálogo de componentes compostos (UI-10..14), linguagem de estados, gates de a11y (RQ-A11Y) e orçamentos de CSS (RQ-CSS) | BP 05 | Em revisão |
| [02 — Fundações da aplicação](02-fundacoes.md) | Sessão no browser (cookie httpOnly + access em memória + CSRF), seletor de perfil/visão, cliente de API (orval → TanStack Query), **estratégia mock-first/MSW**, roteamento (React Router), estado de UI (Zustand), formatação (centavos/datas/máscaras), autorização em camadas no cliente, impedimentos, estados empty/erro/carregando | BP 00/05, SDD-API 00/01/06 | Em revisão |
| [03 — Acesso e navegação por persona](03-navegacao.md) | Mapa de navegação da NavSidebar por persona, árvore de rotas, guardas de rota, troca de perfil, busca global, centro de notificações | BP 00 §3, 05 UI-04/05 | Em revisão |
| [04 — Pessoas e acesso](telas/04-pessoas.md) | Telas: pessoa única, parentes/atribuições, colaboradores, prospect, convites/usuários, hub 360° (cadastro) | BP 02 §2, SDD-API 03 | Em revisão |
| [05 — Estrutura acadêmica e hub do aluno](telas/05-academico-estrutura.md) | Telas: períodos, cursos, agrupamentos/séries, turmas, enturmação, disciplinas/grade, **hub 360° do aluno** (UI-13) | BP 02, SDD-API 03 | Em revisão |
| [06 — Matrícula e contratos](telas/06-matricula.md) | Telas: funil/captação, ficha pública, matrícula online (wizard), procedimentos documentais, requerimentos, contratos/assinatura, renovação em lote | BP 02, SDD-API 03 | Em revisão |
| [07 — Rotina e pedagógico](telas/07-rotina-pedagogico.md) | Telas: diário de rotina infantil, frequência (2 modos), motor de avaliação, diário de classe, planilha de notas/faltas, boletim, histórico | BP 02, SDD-API 03 | Em revisão |
| [08 — Financeiro](telas/08-financeiro.md) | Telas: títulos/cotas, Regra de Cobrança, régua, CNAB+PIX, caixa físico, contas a pagar, contábil, NFS-e, negociação, impedimentos | BP 03, SDD-API 04 | Em revisão |
| [09 — Comunicação e portais](telas/09-comunicacao-portais.md) | Telas: comunicados, circulares, ocorrências, fotos (dupla aprovação), notificações, caixa de saída, portais responsável/aluno/professor, LGPD/termos | BP 04, SDD-API 05 | Em revisão |
| [10 — Plataforma, backoffice e relatórios](telas/10-plataforma-backoffice.md) | Telas: backoffice do operador, onboarding, white-label, flags, impersonação, monitoramento, central de relatórios, KPIs, Educacenso | BP 01, SDD-API 01 | Em revisão |
| [11 — Qualidade e operação](11-qualidade-e-operacao.md) | Pirâmide de testes (Vitest/Testing Library/Playwright+axe/snapshots visuais), MSW, gates de CI (a11y, orçamentos de CSS, lint, type-check, build, contrato), deploy estático (nginx, ADR-006), observabilidade no browser | BP 05, SDD-API 08 | Em revisão |
| [12 — Rastreabilidade](12-rastreabilidade.md) | Mapa ID do BP → tela/componente deste SDD (resultado-meta: zero UI-/capacidade sem destino) | BP 09 | Em revisão |
| [PENDENCIAS.md](PENDENCIAS.md) | Fonte única das `[LACUNA]`/`[SUPOSIÇÃO]`/decisões de produto do frontend | todos | Vivo |
| [plano/](plano/README.md) | Plano de implementação fatiado em tarefas de 1 sessão (FM0–FM…), com refs de spec e aceites — cada tarefa vira issue Linear `SIG-…` | este SDD + BP 10 | Vivo |
| [prompts/](prompts/README.md) | Um prompt pronto por tarefa do plano, em sequência, para o Claude Code | este SDD | Vivo |
| [dev/](dev/) | Artefatos do repo `sige_web`: [CLAUDE-web.md](dev/CLAUDE-web.md) (copiar como `CLAUDE.md`), [linear.md](dev/linear.md) (norma de Linear/GitHub do frontend), [contrato.md](dev/contrato.md) (geração do cliente/mocks a partir do OpenAPI), [setup-mac.md](dev/setup-mac.md) (ambiente) | — | Vivo |

## Precedência entre documentos (em caso de divergência)

1. **Contrato de endpoint** (path, método, autorização, envelope, schema): o **doc 06 do SDD da API** é canônico. O frontend nunca inventa endpoint; se um endpoint necessário não existe no doc 06, é uma `[LACUNA]` registrada em [PENDENCIAS.md](PENDENCIAS.md) e levada ao dono da API.
2. **Design system e a11y**: **BP doc 05** é canônico para tokens, shell, componentes e gates; este SDD detalha a implementação React/shadcn.
3. **Regra de negócio de domínio**: BP docs 01–04 + SDD-API docs 01–05.
4. **Decisões de arquitetura do frontend**: ADRs do doc [00](00-arquitetura.md) prevalecem sobre qualquer outro texto deste SDD.
5. **Pendências**: toda `[LACUNA]`/`[SUPOSIÇÃO]` está consolidada em [PENDENCIAS.md](PENDENCIAS.md) — o status de lá é o vigente.

## Convenções

- Marcadores herdados do BP: `[LACUNA]`, `[SUPOSIÇÃO]`, `[SUGESTÃO ALÉM DAS FONTES]`, `(exemplo)`.
- **ADR-W-xxx** (Architecture Decision Record do Web): decisões de arquitetura do frontend registradas no doc 00 com contexto, alternativas e consequências; status `Proposta → Aceita`.
- **TELA-xxx**: identificador estável de cada tela/rota catalogada nos docs 03–10, usado pela rastreabilidade (doc 12) e pelo plano.
- Trechos de código/TSX neste SDD são normativos quanto à forma (nomes de arquivo, assinaturas de hooks, contratos de props, estrutura de pastas), ilustrativos quanto ao corpo.
- **Idioma do código**: nomes de domínio em **português** (rotas, slugs, chaves de tradução, nomes de feature) acompanham o vocabulário do BP/API; primitivas técnicas do shadcn/ui permanecem como a biblioteca as nomeia. UI 100% **pt-BR** (`lang="pt-BR"`).
