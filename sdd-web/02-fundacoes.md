# 02 — Fundações da Aplicação

> Documento 02 do SDD do frontend. Especifica o núcleo transversal (`src/core/`) sobre o qual toda feature é construída: sessão e segurança no browser (ADR-W-003), seletor de perfil/visão, cliente de API e desembrulho do envelope (ADR-W-004), **estratégia mock-first/MSW** (ADR-W-002), roteamento e guardas, estado de UI, formatação (centavos/datas/máscaras), autorização em camadas no cliente (POR-01) e impedimentos (PIL-06). Onde citado, o **contrato é o doc 06 do SDD da API**.

---

## 1. Sessão e segurança no browser (ADR-W-003)

### 1.1 Modelo de token

- **Access JWT**: vive **apenas em memória** (`core/auth/sessionStore` — módulo, não Zustand persistido). Carrega claims `sujeito`, `tenant`, `perfil_ativo`, `escopos` (SDD-API doc 00 §5). Renovado proativamente antes da expiração.
- **Refresh opaco**: nunca tocado por JS — vive em **cookie `httpOnly; Secure; SameSite=Strict`** escopado ao subdomínio do tenant, emitido/rotacionado pela API. Reuso de refresh revogado ⇒ a API derruba a família ⇒ logout forçado no cliente.
- **CSRF**: _double-submit_ — a API emite cookie `csrf` (não-httpOnly); o cliente o envia em `X-CSRF-Token` em toda escrita (POST/PUT/PATCH/DELETE).
- **Nada em `localStorage`/`sessionStorage`** (RQ-SEG-04). Preferências não sensíveis (tema, colapsos) podem usar `localStorage` por chave _namespaced_ — nunca token/PII.

### 1.2 Ciclo de vida

```
bootstrap → POST /auth/refresh (cookie) ─ ok ─→ sessão restaurada → renovação agendada
                                        └ falha → rota pública / login
login → access em memória + cookie de refresh setado pela API
interceptor 401 → tenta 1 refresh + replay; falha → limpa sessão → /login
logout → POST /auth/logout (revoga sessão; ?todas=true opcional) → limpa memória
```

`core/auth/AuthProvider` expõe `useSessao()` → `{ pessoa, perfilAtivo, perfisDisponiveis, escopos, autenticado }`, alimentado por `GET /api/v1/conta/sessao` (doc 06 §3.1). O _splash_ de bootstrap usa `<EstadoCarregando>` de página inteira.

### 1.3 Tenant por subdomínio

`core/tenancy/tenantAtual()` lê o subdomínio de `window.location.host` (nunca de path — RQ-SEG-04). É enviado implicitamente (cookie/claim); o claim `tenant` do token **deve** concordar com o subdomínio (a API rejeita divergência). Em `localhost`, o subdomínio de dev vem de `VITE_TENANT_DEV` (config, não segredo).

### 1.4 Recursos binários autorizados

PDFs (boleto, circular, contrato), fotos e avatares são buscados por `core/api/binario.ts` (`fetch` com credenciais + access), recebidos como `Blob` e exibidos por `blob:` URL (revogada ao desmontar). **Proibido** `<img src="/.../{id}">` por ID público (RQ-SEG-04). Download delegado usa URL assinada de curta duração quando a API a fornecer.

---

## 2. Cliente de API e envelope (ADR-W-004)

### 2.1 Geração (orval)

`orval.config.ts` lê o `openapi.json` da API (versão fixada/baixada — ver [dev/contrato.md](dev/contrato.md)) e gera, em `core/api/gen/`, por _tag_ (= domínio): _hooks_ TanStack Query (`useListarAlunos`, `useCriarMatricula`…), modelos TS dos schemas e _handlers_ MSW. **Saída é gerada — nunca editada à mão**; regeneração no CI detecta _drift_ (doc 11).

### 2.2 Mutator e desembrulho do envelope

Todas as chamadas passam pelo `core/api/mutator.ts` (instância axios única):
- injeta `Authorization: Bearer <access>` e `X-CSRF-Token` em escritas;
- desembrulha `EnvelopeResposta`: `sucesso:true` ⇒ retorna `dados`; `sucesso:false` ⇒ lança `ErroApi` tipado com `erros[]` (cada `{codigo, mensagem, campo}`);
- bloco `paginacao` (irmão de `dados`) é exposto à `DataTable`;
- 401 → fluxo de refresh (§1.2); demais códigos → `ErroApi` (mapa `codigo`→mensagem pt-BR em `core/api/erros.ts`, espelhando o catálogo da API).

### 2.3 Query keys, cache e invalidação

_Query keys_ geradas seguem `[dominio, recurso, params]`. Convenções: leitura é `useQuery`; ação de domínio é `useMutation` que **invalida** as _keys_ afetadas no `onSuccess`. Erros de validação (`400`/`422`) voltam ao formulário por `campo`. Escritas sensíveis enviam header `Idempotency-Key` (uuid v4 por tentativa de submit — TEC-13), tornando _retry_ seguro.

---

## 3. Seletor de perfil/visão (UI-05, doc 06 §3.1)

Um usuário acumula perfis (parente, colaborador, aluno, operador). O AppHeader expõe o **seletor de visão**: trocar dispara `POST /api/v1/conta/perfil-ativo`, recebe novo access token (escopos do novo perfil), atualiza `sessionStore` e **reseta o cache do TanStack Query** (dados são por perfil). A NavSidebar e as rotas disponíveis derivam do perfil ativo (doc 03). O perfil ativo selecionado é estado de UI (Zustand), mas a **fonte de verdade de permissão é o token**.

---

## 4. Autorização em camadas no cliente (POR-01 / PES-03)

A autorização **efetiva é da API** (o frontend nunca decide acesso); o cliente apenas **reflete** para não oferecer o que será negado. Fonte: `GET /api/v1/conta/permissoes` (doc 06 §3.1) — permissões efetivas do perfil ativo + conjunto de recursos por aluno vinculado (composição POR-01/POR-07).

- `core/auth/useAutorizacao()` → `pode(acao, recurso?)`; usado para esconder/desabilitar ações e em guardas de rota.
- **Regra fixa em código** (PES-03 / PIL-06): o **responsável legal nunca perde acesso aos dados do próprio filho** — o cliente nunca oculta dados do filho de um responsável legal por causa de impedimento; reflete a exceção que a API aplica. Documentado e testado.
- Um `403`/`404` da API ainda é a barreira real (defesa em profundidade): a UI degrada graciosamente (`<EstadoErro>` de sem-permissão), nunca confia só no _hide_.

---

## 5. Impedimentos por canal (PIL-06)

`core/impedimentos/` lê os impedimentos aplicáveis ao contexto (do contrato do domínio financeiro/comunicação) e renderiza:
- **Badge de impedimento** (`status.impedimento.*`, token §1.3 do doc 01) no recurso bloqueado;
- **Disclaimer legal** exibido pelo produto quando exigido (Lei 9.870/1999) — texto vindo do contrato/parametrização, nunca _hardcoded_;
- **Override auditado**: ação de _override_ exige justificativa (modal), registrada via endpoint de override (auditoria — PIL-07).
Os impedimentos **bloqueiam por canal** (ex.: boletim liberado, mas comunicação cortada) — a UI respeita o canal informado pelo contrato; nunca infere bloqueio por conta própria.

---

## 6. Roteamento e guardas (React Router — doc 03 detalha o mapa)

- Rotas _lazy_ por feature; `app/router.tsx` compõe a árvore. Cada feature exporta `routes.tsx`.
- **Guarda de autenticação**: wrapper `<RotaPrivada>` exige sessão; sem sessão → `/login` preservando `redirect`.
- **Guarda de perfil/autorização**: `<RotaPorPerfil perfis={[...]} acao="...">` usa `useAutorizacao`; falha → `<EstadoErro>` 403 (não vaza existência).
- **Rotas públicas** (matrícula online, ficha de inscrição, visita, login, recuperação) resolvem o tenant pelo subdomínio sem auth.
- **Filtros/paginação/aba/status na URL** (UI-10, ADR-W-007): `useSearchParams`; a `DataTable` lê e escreve a query string.

---

## 7. Estado de UI (Zustand — ADR-W-007)

`core/ui/store.ts`: tema (claro/escuro/sistema), colapso da NavSidebar e do painel lateral, perfil ativo selecionado, _toasts_ pendentes. Preferências não sensíveis persistem em `localStorage` _namespaced_. **Proibido** copiar dado de servidor para cá (fonte dupla de verdade) — isso é do TanStack Query.

---

## 8. Formatação e localização (RQ-LOC, TEC-11)

`core/format/` + `core/i18n/` — a borda de exibição é a **única** que converte:

| Item | Regra |
|---|---|
| **Dinheiro** | Contrato trafega `valor_centavos` (inteiro). `centavosParaReal`/`realParaCentavos`; input de moeda opera centavos e exibe `R$ 1.234,56` (`Intl.NumberFormat pt-BR`). Nunca _float_. |
| **Datas** | Instantes ISO-8601 UTC → exibição `DD/MM/AAAA HH:MM` em `America/Sao_Paulo` (date-fns-tz). Datas civis (`YYYY-MM-DD`) sem fuso → `DD/MM/AAAA`. |
| **Máscaras** | CPF/CNPJ, telefone, CEP — em `core/format/mascaras.ts`; entrada mascarada, valor limpo no submit. |
| **CPF mascarado** | Em telas de consulta, CPF exibido mascarado (RQ-SEG-05); revelar é ação explícita/auditada. |
| **Números/percentuais** | `Intl` pt-BR; notas conforme escala do contrato (não _hardcoda_ casas). |
| **Idioma** | Dicionário pt-BR único; chaves por feature; `lang="pt-BR"`. |

---

## 9. Estratégia mock-first / MSW (ADR-W-002) — operacional

### 9.1 Modos de transport

`VITE_API_MODE ∈ {mock, hybrid, live}` (config, doc 00 §4):
- **`mock`** (padrão de dev/teste): `main.tsx` inicia o _worker_ MSW antes de renderizar; nenhuma requisição sai.
- **`hybrid`**: MSW só intercepta endpoints listados em `src/test/mocks/pendentes.ts` (ainda não na API real); os demais vão à API.
- **`live`**: MSW desligado.

### 9.2 Handlers e cenários

`src/test/mocks/` = _handlers_ gerados pelo orval (resposta padrão sintética) + **overrides de cenário** por endpoint: lista vazia (→ `<EstadoVazio>`), erro de regra (`422` com `codigo` — → `<EstadoErro>`), item com impedimento, item em recuperação, etc. Cenários são selecionáveis em teste (Playwright/Vitest) e por um _dev panel_ oculto. **Dados sintéticos sempre** — zero PII real (RQ-SEG-04). Um _store_ em memória dá coerência entre telas (criar numa tela aparece na lista).

### 9.3 Navegabilidade como critério de pronto

Toda `TELA-xxx` deve, no modo `mock`: renderizar, navegar seus fluxos, e demonstrar os três estados de página — **antes** de qualquer integração `live`. Verificado pelo teste de fluxo da tela (doc 11). Endpoint inexistente no contrato ⇒ `[LACUNA]` em PENDENCIAS.md + handler provisório marcado `// LACUNA: SIG-…`.

---

## 10. Providers (ordem de composição) — `app/providers.tsx`

```
<ErrorBoundary>                      # captura erro de render → <EstadoErro> de app
  <QueryClientProvider>              # TanStack Query (config: retry, staleTime padrão)
    <ThemeProvider>                  # data-theme + white-label (tokens do tenant)
      <AuthProvider>                 # bootstrap de sessão (§1.2)
        <TooltipProvider> + <Toaster>
          <RouterProvider/>          # rotas (doc 03)
```

`QueryClient`: `retry` só em idempotentes (GET); `staleTime` por tipo de dado; `onError` global encaminha `ErroApi` ao Toaster quando não tratado localmente.

---

## 11. Variáveis de ambiente (públicas — nunca segredo)

| Var | Uso |
|---|---|
| `VITE_API_BASE_URL` | Base da API (por ambiente); em prod é o mesmo host/subdomínio do tenant |
| `VITE_API_MODE` | `mock` \| `hybrid` \| `live` |
| `VITE_TENANT_DEV` | Subdomínio de tenant para desenvolvimento local |

Toda var começa com `VITE_` (exposta ao browser por design) — por isso **nenhum segredo** entra aqui (RQ-SEG-02). Credenciais de conector, chaves de assinatura, etc. vivem **só na API**.
