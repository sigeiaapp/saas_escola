# Prompts — FM1 (Conta, navegação e design system)

> Depende de FM0 concluído. Um prompt por sessão, na ordem. Cada tarefa lê o plano ([../refs/sdd-web/plano/FM1.md](plano/FM1.md)) e **só** as specs citadas antes de codar; sem endpoint no contrato → `[LACUNA]` em PENDENCIAS.md + handler mock provisório `// LACUNA: SIG-…` (nunca inventar rota).

## FM1.1 — Feature `conta`: login + bootstrap de sessão completo

```
Implemente a tarefa FM1.1 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 02 §1/§1.2/§3; doc 03 §2; doc 06 §3.1) antes de codar.
Crie a feature features/conta/ com routes.tsx e a tela pública /login com a marca do tenant (white-label, doc 01 §1.2): identificação por e-mail OU CPF (máscara do core/format) + senha + mostrar/ocultar + link recuperar. useLogin (POST /auth/login do doc 06 §3.1) põe o access SÓ em memória (sessionStore) e deixa a API setar o cookie de refresh — nunca localStorage. Complete o bootstrap do AuthProvider (doc 02 §1.2): tenta /auth/refresh, hidrata useSessao() de /conta/sessao, agenda renovação proativa, splash com <EstadoCarregando> de página inteira; preserve redirect; logout limpa memória e cache. Não invente endpoint — cite o doc 06.
Ao final: aceites verdes + pnpm check; navegável em mock; axe sem critical/serious no login (claro/escuro); mova a issue no Linear para Concluído com evidência, marque [x] no plano e commite citando SIG-….
```

## FM1.2 — Recuperação de senha + aceite de convite e definição de senha

```
Implemente a tarefa FM1.2 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (telas/04 TELA-0495 e TELA-0494; RQ-SEG-03; doc 06 §3.1; lacuna L-04G) antes de codar.
TELA-0495 /recuperar-senha: Wizard de 3 passos (identificação e-mail/CPF + canal e-mail/SMS → código OTP 6 dígitos com contador de validade 1h e reenvio com cooldown → nova senha + confirmação + medidor de força sem teto curto), usando /auth/recuperacao, /auth/recuperacao/verificacao, /auth/recuperacao/senha (doc 06 §3.1). Mensagem GENÉRICA ao solicitar (não vaza existência); trate 429 (rate-limit) e código inválido/expirado. TELA-0494 /convite/:token: wizard curto (validar token → definir senha → concluído) com marca do tenant e medidor de força — os endpoints de convite são LACUNA L-04G (doc 06 não os define): handler mock provisório // LACUNA: SIG-… (análogo /auth/recuperacao/senha) e registre em PENDENCIAS.md. Ao concluir, ambos emitem sessão (ADR-W-003).
Ao final: aceites verdes + pnpm check; cenários navegáveis em mock (feliz e-mail/SMS, código expirado/inválido, 429, token expirado, senha fraca/divergente); medidor com texto + aria-live; OTP por teclado; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.3 — Troca de senha + meus dados pessoais

```
Implemente a tarefa FM1.3 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (telas/04 TELA-0496 e TELA-0497; doc 06 §3.1 e §3.12; doc 02 §8; RQ-SEG-05) antes de codar.
TELA-0496 /conta/senha (RotaPrivada): Form/* com senha atual + nova + confirmação e medidor de força; senha atual incorreta → credenciais_invalidas. TELA-0497 /conta/dados-pessoais: Form/* de dados pessoais + endereço (máscaras CPF/telefone/CEP do core/format, lookup de CEP na borda — ViaCEP/BrasilAPI, não pela API do SIGE; valor limpo no submit), upload de avatar via PUT /conta/avatar (preview blob:), e cartão de resumo do perfil ativo em leitura. CPF mascarado na LEITURA (RQ-SEG-05). Nenhum id de ator no body (invariante 4): identidade vem do token. Endpoints: doc 06 §3.1 (/conta/senha) e §3.12 (/conta/perfil, /conta/dados-pessoais, /conta/avatar). Registre os itens de NavSidebar Conta (doc 03 §3: Meus dados, Trocar senha).
Ao final: aceites verdes + pnpm check; navegável em mock; validação por campo (erros[].campo) volta ao RHF (CEP inválido, senha fraca/divergente, senha atual incorreta); avatar troca com preview; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.4 — Seletor de perfil/visão + autorização efetiva + guardas de rota

```
Implemente a tarefa FM1.4 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 02 §3/§4/§6; doc 06 §3.1) antes de codar.
Seletor de perfil/visão no AppHeader: o selecionado é estado de UI (Zustand), mas a FONTE DE VERDADE de permissão é o token. Trocar dispara POST /conta/perfil-ativo, atualiza o sessionStore com o novo access e RESETA o cache do TanStack Query (queryClient.clear() — dados são por perfil), trocando rotas e NavSidebar. core/auth/useAutorizacao() → pode(acao, recurso?) lê GET /conta/permissoes (efetivas do perfil ativo + recursos por aluno). Guardas EFETIVAS: <RotaPrivada> (sem sessão → /login com redirect) e <RotaPorPerfil perfis acao> (falha → EstadoErro 403, NÃO vaza existência). Regra fixa em código PES-03: o responsável legal nunca perde acesso aos dados do próprio filho — implemente e teste; o 403/404 da API continua sendo a barreira real (a UI só reflete).
Ao final: aceites verdes + pnpm check; trocar de perfil reseta o cache e muda rotas/itens (teste); rota sem permissão → 403 gracioso; teste da regra fixa do respLegal; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.5 — NavSidebar por persona montada do registro

```
Implemente a tarefa FM1.5 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 03 §3; doc 01 §3.1 e §1.3; doc 02 §4; telas/04 "Adições à NavSidebar") antes de codar.
core/nav agrega features/*/nav.ts e monta a NavSidebar por PERFIL ATIVO + permissões (useAutorizacao): item sem permissão NÃO aparece. Estrutura por persona do doc 03 §3 (Administração da escola: Início·Pessoas·Acadêmico·Matrícula·Rotina/Pedagógico·Financeiro·Comunicação·Relatórios·Configurações; Portal do professor; Portal do responsável; Portal do aluno; Backoffice). Item ativo derivado da rota; sub-itens; badges de status consumindo TOKENS de domínio (doc 01 §1.3 — ex.: prospects atrasados em âmbar, convites expirados em vermelho), nunca cor crua. Teclado completo (APG tree/disclosure). O colapso 290↔80 já vem de FM0.8.
Ao final: aceites verdes + pnpm check; NavSidebar muda conforme perfil ativo; item sem permissão ausente (teste do filtro); badges resolvem token; navegação por teclado; axe sem critical/serious expandida e colapsada; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.6 — AppHeader: busca global, centro de notificações, alternador de tema

```
Implemente a tarefa FM1.6 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 03 §4; doc 01 §3.2 e §3.3; doc 06 §3.2) antes de codar.
Busca global como Combobox (APG) com debounce, resultados AGRUPADOS por tipo (pessoas/alunos/títulos…), navega ao recurso, respeitando autorização (só o alcançável) — se o doc 06 não definir a rota de busca, marque [LACUNA] em PENDENCIAS.md + handler provisório. Centro de notificações: popover lista GET /notificacoes, contagem de não lidas (/notificacoes/contagem) como badge no ícone, marcar lida (/notificacoes/leituras), com os 3 estados (vazio/carregando/erro). Alternador claro/escuro (Zustand → data-theme, persistido). Plugue tudo nos slots do AppHeader (FM0.8) ao lado do seletor de perfil (FM1.4). Cite doc 06 §3.2; não invente endpoint.
Ao final: aceites verdes + pnpm check; busca com debounce agrupa e navega; notificações listam/contam/marcam com 3 estados; tema troca sem reload; combobox e popover por teclado (APG); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.7 — Form composto (RHF + Zod, Field, máscaras, controles)

```
Implemente a tarefa FM1.7 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 01 §3.2; doc 02 §8; RQ-A11Y-01) antes de codar.
design-system/compostos/Form/* sobre RHF + Zod. Field (label + description + error associados por aria-describedby) NÃO renderiza sem rótulo acessível — falha em teste (RQ-A11Y-01). Inputs com máscaras do core/format: CPF/CNPJ, moeda em CENTAVOS exibindo R$ 1.234,56 (nunca float), data DD/MM/AAAA, telefone, CEP — entrada mascarada, valor LIMPO no submit. Controles: Combobox com busca (APG), DatePicker, Switch/Checkbox/RadioGroup, ColorPicker (tema da escola). Erros 400/422 voltam por campo (erros[].campo); foco move ao primeiro inválido no submit; suporte a field arrays (repetidores).
Ao final: aceites verdes + pnpm check; teste do Field falha sem rótulo; testes de máscara (centavos/data/CPF) com valor limpo no submit; Combobox/DatePicker por teclado; erro por campo (aria-describedby); axe sem critical/serious; snapshot; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.8 — Wizard/Stepper (com passo de simulação) + Dialog/Drawer

```
Implemente a tarefa FM1.8 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 01 §3.2 e §3.3) antes de codar.
compostos/Wizard: stepper navegável (aria-current), validação por passo, draft recuperável, resumo final. No framework de lote (filtrar→editar→simular→processar — PLT-11) o passo de SIMULAÇÃO é NÃO PULÁVEL: sem simulação registrada, o botão processar não habilita (reflete 422 simulacao_obrigatoria — invariante 15). compostos/Dialog e compostos/Drawer (Radix) tokenizados, via PORTAL + gerenciador de stacking (z-index ≤ 999 — RQ-CSS), foco preso, ESC, retorno de foco (APG dialog). PROIBIDO modal por iframe.
Ao final: aceites verdes + pnpm check; wizard valida por passo e bloqueia processar sem simulação (teste); draft recupera; Dialog/Drawer com foco preso/ESC/retorno (teste de teclado); z-index ≤ 999 (Stylelint); axe sem critical/serious; snapshot; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.9 — GridEditavel (planilha) + TreeView (tri-state)

```
Implemente a tarefa FM1.9 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e a spec (doc 01 §3.1) antes de codar.
compostos/GridEditavel: edição inline com navegação por TECLADO (setas/Tab/Enter), colar de planilha, validação por célula com destaque de erro, dirty state e salvar consolidado IDEMPOTENTE (Idempotency-Key) — base de notas/faltas/frequência em lote. compostos/TreeView: checkboxes TRI-STATE (pai/indeterminado/filho) com aria-checked="mixed", navegação APG tree — base de plano de contas, grade curricular, perfis de permissão.
Ao final: aceites verdes + pnpm check; GridEditavel navegável só por teclado, cola de planilha preenche células, célula inválida sinalizada, salvar consolidado idempotente; TreeView propaga tri-state (aria-checked mixed); axe sem critical/serious; snapshot; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.10 — RichText (Tiptap + merge-fields) + Calendário escolar

```
Implemente a tarefa FM1.10 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e a spec (doc 01 §3.2) antes de codar.
compostos/RichText sobre Tiptap/ProseMirror (substitui o CKEditor 4 EOL): toolbar acessível, inserção de MERGE-FIELDS do contexto (comunicados/contratos/templates de e-mail) e saída SANITIZADA (sem <script>). Sem dependência de outro framework de UI (RQ-CSS-06 — só shadcn). compostos/Calendario: visão mensal com eventos, feriados e horários; navegação por TECLADO entre dias/meses; célula de dia acessível — base de calendário/feriados e agenda.
Ao final: aceites verdes + pnpm check; RichText insere merge-field e sanitiza (teste sem <script>); toolbar por teclado; Calendário por teclado entre dias/meses; axe sem critical/serious; snapshot claro/escuro; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.11 — Toaster/Alert + Progress/Loader + Avatar/Timeline

```
Implemente a tarefa FM1.11 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 01 §3.3 e §1.3; doc 02 §1.4) antes de codar.
compostos/Toaster + Alert por ESTADO SEMÂNTICO (UI-14 — sucesso/erro/atenção/info via tokens, nunca cor crua); o onError global já encaminha ErroApi (FM0.6). compostos/Progress + Loader + Indicator com aria de progresso (RQ-A11Y-03 — nome acessível + aria-valuenow), usados na fila de processamento (PLT-12, status.job.*) e uploads. compostos/Avatar: foto por binário AUTORIZADO → blob: (core/api/binario.ts), nunca <img src="/.../{id}">; revoga blob: ao desmontar. compostos/Timeline: histórico/auditoria (PIL-07), datas formatadas na borda; renderiza vazia/placeholder onde a auditoria é lacuna (L-04C).
Ao final: aceites verdes + pnpm check; Alert/Toaster resolvem token (não cor crua); Progress com nome + aria-valuenow; Avatar busca binário autorizado e revoga blob:; Timeline ordena/formata datas; axe sem critical/serious; snapshot; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.12 — HubAbas (shell de hub com abas na URL)

```
Implemente a tarefa FM1.12 do plano (../refs/sdd-web/plano/FM1.md), lendo a tarefa e as specs (doc 01 §3.4; doc 03 §2; doc 02 §6) antes de codar.
compostos/HubAbas: cabeçalho (nome/foto/situação via BadgeStatus) + abas PERSISTENTES NA URL (?aba=…), APG tabs (tablist/tab/tabpanel + teclado), carga por aba LAZY com os 3 estados próprios, contexto (período/ano) preservado na ContextBar ao alternar, abas condicionais por vínculo. É o padrão das telas de hub (pessoa/aluno/colaborador/prospect — FM2/FM3). Monte uma rota-vitrine mínima em mock (ex.: /alunos/:id com 2–3 abas placeholder) para exercitar.
Ao final: aceites verdes + pnpm check; trocar de aba muda a URL e não recarrega o hub inteiro (lazy); abas por teclado (APG); estados por aba; contexto preservado; axe sem critical/serious; snapshot; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM1.13 — Verificação de FM1

```
Rode a verificação de fim de FM1 (../refs/sdd-web/plano/FM1.md, tarefa FM1.13): pnpm check + pnpm e2e verdes. Confirme em modo mock: login/recuperação/convite/senha navegáveis, bootstrap restaura a sessão no reload, o seletor de perfil reseta o cache e troca a NavSidebar por persona, o AppHeader com busca/notificações/tema, as guardas efetivas (sem sessão → /login; sem permissão → 403 gracioso), e todos os componentes compostos com teste de variantes/estados/teclado/axe. Confirme ZERO critical/serious (axe) nas telas tocadas. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM1 no Linear. Não commite direto em stg/main.
```
