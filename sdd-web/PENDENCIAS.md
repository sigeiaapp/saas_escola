# Pendências do SDD do frontend

> Fonte única das `[LACUNA]` (fontes omissas), `[SUPOSIÇÃO]` (premissa declarada) e decisões de produto em aberto **específicas do frontend**. Pendências de regra de negócio/contrato pertencem ao SDD da API (`refs/sdd/PENDENCIAS.md`) — aqui ficam as de UI/UX e as **dependências cruzadas que a API precisa atender** para o frontend operar em modo `live`.
>
> Tipos: `produto` (decisão de negócio — a sessão **para e pergunta**), `contrato` (endpoint/campo ausente no doc 06 — segue com mock provisório), `ux` (decisão de design — segue com a melhor prática shadcn, registra), `api-cross` (requisito que a API precisa expor para o frontend). Status: `Aberta` / `Resolvida` / `Suposição aceita`.

## Dependências cruzadas com a API (`api-cross`)

| ID | Pendência | Status | Decisão/Nota |
|---|---|---|---|
| PW-001 | A API precisa emitir o **refresh em cookie httpOnly+Secure+SameSite** e operar `login`/`refresh`/`logout` por cookie, com **CORS `Allow-Credentials`** para o subdomínio do tenant (ADR-W-003). | Aberta | Sem isso, o modo `live` não funciona; modos `mock`/`hybrid` não dependem. Levar ao dono da API. |
| PW-002 | A API precisa emitir **cookie CSRF** (não-httpOnly) e validar `X-CSRF-Token` nas escritas. | Aberta | Par do PW-001. |
| PW-003 | Endpoint de **tema/white-label do tenant** (`GET /api/v1/tenant/tema`: cor de marca, logomarca, favicon) e validação de **contraste** ao salvar a paleta (BP doc 05 UI-09). | Aberta | Confirmar path/forma no doc 06; enquanto isso, mock provisório. |
| PW-004 | Confirmar o catálogo de **`codigo` de erro** estável da API (`core/http/erros.py`) para o mapa pt-BR do cliente (doc 02 §2). | Aberta | Espelhar quando publicado; genérico até lá. |

## Endpoints/campos ausentes no contrato (`contrato`)

> Lacunas de contrato do domínio financeiro (telas doc 08). Segue com handler mock provisório marcado `// LACUNA: SIG-…`; levar ao dono da API.

| ID | Pendência | Status | Decisão/Nota |
|---|---|---|---|
| PW-030 | **PIX — listagem/painel de conciliação**: contrato só expõe `POST /titulos/{id}/pix`, linha-digitável e webhook; falta `GET` de cobranças PIX e estado de fila/conciliação (TELA-088, L-01). | Aberta | Mock de listagem por `txid`; pedir `GET /api/v1/pix` + estado de conciliação. |
| PW-031 | **NFS-e — download de PDF/XML** da nota emitida por rota autenticada (RQ-SEG-04); hoje só número/status (TELA-0898, L-02). | Aberta | Mock `GET /api/v1/nfse/{id}/pdf` (blob:); registrar rota faltante. |
| PW-032 | **Exportação contábil — listagem + download** do arquivo; hoje só `POST` → `job_id` (TELA-0897c, L-03). | Aberta | Mock `GET /exportacoes-contabeis` + `/{id}/arquivo`. |
| PW-033 | **Negociação — `/simulacoes`** ausente; PLT-11 exige passo simular (TELA-0893, L-04). | Aberta | Mock `POST /negociacoes/simulacoes`; padronizar com PLT-11. |
| PW-034 | **Telecobrança — campos do contato** (resultado, canal, tipos de interação) — herda `[LACUNA]` do doc 04 §8 (TELA-0894, L-05). | Aberta | Form mínimo; confirmar cadastro PLT-19. |
| PW-035 | **Conciliação — formato do extrato** (OFX/CSV/CNAB 240) — herda `[LACUNA]` doc 04 §10 / conector (TELA-0897a, L-06). | Aberta | Upload genérico no mock; restringir quando o conector definir. |
| PW-036 | **Liquidação — valores-limite FIN-12** e devolução rastreada — herda `[LACUNA]` doc 04 §7 (TELA-087/089, L-07). | Aberta | UI lê da parametrização; nunca hardcoda. |
| PW-037 | **Impedimentos — texto dos disclaimers legais** (Lei 9.870/1999/ECA) como conteúdo de contrato (TELA-0899, L-08). | Aberta | Mock do texto; confirmar campo na config de impedimentos. |
| PW-038 | **Detalhe do título** `GET/PATCH /titulos/{id}`: no doc 04, ausente da §15 do doc 06 (canônico) — confirmar consolidação (TELA-081b, L-09). | Aberta | Seguir doc 04; pedir reflexo no doc 06. |

## Decisões de UX em aberto (`ux`)

| ID | Pendência | Status | Decisão/Nota |
|---|---|---|---|
| PW-010 | Densidade padrão da `DataTable` (compacta × confortável) e colunas _default_ por listagem crítica. | Aberta | Seguir confortável + colunas mínimas do contrato; refinar com o usuário. |
| PW-011 | Conteúdo exato e ordenação da **NavSidebar por persona** (doc 03) — categorias e sub-itens. | Aberta | Derivado das telas catalogadas; validar com secretaria/direção. |
| PW-012 | Biblioteca do **editor rich-text** (Tiptap assumido) e conjunto de _merge-fields_ por tipo de documento. | Suposição aceita | Tiptap (substitui CKEditor 4 EOL — UI-11). |

## Decisões de produto (`produto`) — a sessão para e pergunta

| ID | Pendência | Status | Decisão/Nota |
|---|---|---|---|
| PW-020 | Escopo das telas **mobile-only** (push, câmera) ao serem trazidas ao portal web: quais funções do "contrato do app" não fazem sentido no web e viram _no-op_/ocultas. | Aberta | App Flutter fora do escopo (2026-06-19); mapear por tela no doc 09. |

> Convenção: ao encontrar nova pendência durante uma sessão, registre-a aqui com ID `PW-xxx`, tipo e status, e referencie no código/doc com o ID. Endpoint ausente vira `[LACUNA]` aqui + comentário `// LACUNA: SIG-…` no handler mock.
