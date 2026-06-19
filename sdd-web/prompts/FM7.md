# Prompts — FM7 (Comunicação e portais)

> Um prompt por sessão, na ordem. Cada sessão roda dentro do repo do frontend (`/Users/jonathan/Projetos/SIGE/web`) com `../refs` acessível. Pré-condição: **FM3** concluída (hub/dados do aluno); abas-contêiner dependem dos respectivos milestones (FM4 renovação, FM5 pedagógico, FM6 financeiro) — sem eles, a aba degrada a placeholder. Ritual de toda sessão embutido (ler tarefa + só as specs citadas → issue Linear **Em andamento** → implementar conforme `CLAUDE.md` → `pnpm check` + telas navegáveis em `mock` + a11y sem critical/serious → `[x]` no plano + issue **Concluído** com evidência → commit citando `SIG-…`). Endpoint ausente → `[LACUNA]` + handler mock provisório `// LACUNA: SIG-…`; pendência `produto` aberta → **para e pergunta**.

## FM7.1 — Comunicados (lista + composer) (TELA-090)

```
Implemente a tarefa FM7.1 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs citadas (telas/09 TELA-090; doc 06 §3.5/§3.14; BP COM-01, PIL-05, PLT-12, UI-11) antes de codar.
Crie a feature comunicacao: lista (DataTable, situação na URL: ativo|pendente|excluído/lixeira) + composer em drawer-cheio com RichText (Tiptap) e merge-fields (nome do aluno, matrícula, parentesco), saída SANITIZADA. Audiência estruturada (multi-select turmas × situação × visibilidade), agendamento por DatePicker (badge "agendado"), Timeline de leitura. Situação inicial pelo papel do token (professor→pendente, coordenação→aprovado); aprovar/arquivar só coordenação, editar só autor, excluir = lixeira. Destinatários MATERIALIZADOS na publicação (snapshot — avise no resumo). Confirmar publicação que dispara e-mail; a publicação NÃO fala com conector — registra na caixa de saída.
Ao final: aceites verdes + pnpm check; navegável em mock (vazio, pendente, agendado, excluído, erro 422 de audiência vazia); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.2 — Circulares (lote + confirmação de leitura) (TELA-091)

```
Implemente a tarefa FM7.2 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-091; doc 06 §3.6; BP COM-02, invariante 4, PLT-11, DF-4) antes de codar.
Wizard de criação com PASSO DE SIMULAÇÃO OBRIGATÓRIO (filtrar turmas → conteúdo RichText+merge-fields → data de envio → simular → enviar). Detalhe do lote: DataTable de exemplares (destinatário, situação de entrega, lido/lido em) + KpiCard de % de leitura; PDF por binário autorizado (core/api/binario, blob:, fallback de download rotulado — nunca <img/href> público). Reenvio aos NÃO CONFIRMADOS (abre lote: filtra → simula → processa; cada reenvio loga na caixa de saída, DF-4).
A criação do lote (POST /api/v1/circulares) NÃO está explícita no doc 06 §3.6 — registre [LACUNA] L-091 e siga com handler mock provisório marcado // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (lote com não confirmados → reenvio, 100% lido, item em falha); stepper com aria-current; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.3 — Ocorrências (registro + aprovação + liberação) (TELA-092)

```
Implemente a tarefa FM7.3 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-092; doc 06 §3.5-adj/§3.14; BP COM-03, FIN-22, POR-07, PLT-19) antes de codar.
Lista (DataTable, filtro tipo/situação na URL) + detalhe com RichText, comentários ENCADEADOS (respostas), Combobox de tipo (pedagógica/disciplinar/financeira/psicológica), DatePicker de data de liberação, Switch gera_impedimento e visibilidade por categoria. A ocorrência fica INVISÍVEL ao responsável antes da data de liberação; avise que liberar publica ocorrencia.liberada (notificação à família). A flag gera_impedimento é só repassada — o financeiro materializa o impedimento (doc 08 é dono); aqui não materialize.
O CRUD raiz de ocorrências (GET/POST /api/v1/ocorrencias, PATCH/DELETE, /comentarios) está no SDD-API doc 05 mas não no catálogo do doc 06 §3 — registre [LACUNA] L-092 e use handler mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (não liberada, liberada, com gera_impedimento, com comentários, erro 422); árvore de comentários por teclado; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.4 — Fotos: fila de dupla aprovação (DF-3) (TELA-093)

```
Implemente a tarefa FM7.4 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-093; doc 06 §3.7; BP COM-04, LGP-02, DF-3, PIL-05, RQ-SEG-04, RQ-TOK-04) antes de codar.
Galeria/fila com filtro de situação na URL (pendente|aprovada|lixeira; autor=eu|unidade), BadgeStatus com tokens status.foto.pendente|aprovada|recusada, upload MULTIPART (sem câmera no web — PW-020), Combobox de menções. Painel de aprovação mostra "1ª/2ª aprovação" e atores; ESCONDA o botão de aprovar para o ator que já aprovou (reflete 409/422 — defesa em profundidade). A foto só vira PUBLICADA após 2 aprovações distintas + consentimento de imagem vigente de TODOS os alunos envolvidos.
O bloqueio por consentimento ausente assume a opção MAIS RESTRITIVA (bloqueia a publicação) — doc 05 §1.4 está em aberto: registre [LACUNA] L-093, mostre os alunos sem termo com link à TELA-097, e marque o ponto com // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (0/2, 1/2 mesmo ator não reaprova, 2/2 publicada, recusada, bloqueada por consentimento, lixeira); foto com alt e contagem anunciada; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.5 — Caixa de saída (trilha universal DF-4) (TELA-094)

```
Implemente a tarefa FM7.5 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-094; SDD-API doc 05 §2; BP COM-05, DF-4, PIL-07, PLT-11, RQ-TOK-04) antes de codar.
DataTable rica com filtros NA URL (tipo/canal/destinatário/estado/período) e AÇÕES EM LOTE (selecionar falhas → reenviar); BadgeStatus status.job.* para estado de entrega; detalhe com Timeline do log (inserido→enviando→enviado→entregue|falha; aberto/bounce). Reenvio em lote: filtrar → simular → processar (PLT-11). É LEITURA/AUDITORIA — sem edição de envio; exiba a chave de referência ao fato de origem; push aparece como canal mesmo sem tela de push web (PW-020).
Ao final: aceites verdes + pnpm check; navegável em mock (todos os estados — entregue/falha/aberto/bounce/agendado; seleção de falhas + reenvio; vazio); barra de ação em lote anunciada; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.6 — Centro de notificações + campanhas push (TELA-095)

```
Implemente a tarefa FM7.6 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-095; doc 06 §3.2 / SDD-API doc 05 §3; BP COM-06, invariante 5, UI-05, PW-020) antes de codar.
Centro do sino: overlay no AppHeader (doc 03 §4) + página /conta/notificacoes — lista com metadados de vínculo (aluno+boleto…), marcar lida/todas, badge de contagem com aria-live, foco retornado ao fechar. Campanhas push (administrador): /comunicacao/campanhas-push (+ /nova + /:id) — multi-select de alunos/turmas + filtro por atribuição do parente (push), título+corpo, envio em lote com confirmação, DataTable de log individual. A campanha SEMPRE espelha notificação interna (invariante 5) e registra o push na caixa de saída (canal push).
POST /api/v1/dispositivos (token de dispositivo) é MOBILE → no web é no-op/ausente (PW-020); deixe claro que o disparo nativo é do app.
Ao final: aceites verdes + pnpm check; navegável em mock (lidas/não lidas com vínculo, contagem, campanha com log por destinatário, vazio); Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.7 — Templates de e-mail (TELA-096)

```
Implemente a tarefa FM7.7 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-096; SDD-API doc 05 §3; BP COM-07, PLT-09, UI-11) antes de codar.
DataTable de templates por codigo (seeds: cobrança, circular, comunicado, ocorrência, convite, recuperação, prospect…) + editor HTML/RichText com merge-fields das VARIÁVEIS DECLARADAS POR TEMPLATE e cabeçalho/rodapé white-label (PLT-09); botão Prévia (POST …/{codigo}/previa, render de teste SEM PII real). O render valida variáveis declaradas (só insere merge-fields válidos do template); saída sanitizada.
A listagem GET /api/v1/templates-email não está explícita no doc 05 §3 — registre [LACUNA] L-096 e use handler mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (template seed editado, prévia, erro de variável inválida); editor rotulado; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.8 — Termos LGPD + matriz de configuração de portais (POR-07) (TELA-097)

```
Implemente a tarefa FM7.8 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-097; SDD-API doc 05 §5 / doc 06 §3.14; BP LGP-01, LGP-02, POR-07, PES-03, RQ-SEG-07) antes de codar.
Termos (/comunicacao/termos): RichText do termo, DataTable de versões e de aceites DATADOS POR TITULAR (GET/POST /api/v1/termos, GET /termos/vigente?tipo=, POST /termos/{id}/aceites, GET /pessoas/{id}/aceites); editar termo cria NOVA VERSÃO (aceites referenciam a versão). Matriz POR-07 (/config/portais, só Administrador): grade TreeView/Switch persona × situação × recurso (financeiro/boletim/frequência/comunicados/ocorrências por categoria/ficha médica/lista de turma/agendamento; edição cadastral por campo; descontos ocultáveis).
EXCEÇÃO FIXA PES-03: a UI NÃO oferece toggle que desligue o acesso do responsável legal aos dados do filho — exiba nota. GET /api/v1/conta/permissoes expõe o efeito resolvido (consumido pelos portais).
A escrita da parametrização (PUT /api/v1/parametros/portais) é do domínio plataforma/config (doc 10) e não está no doc 06 §3 — registre [LACUNA] L-097 e use handler mock provisório // LACUNA: SIG-….
Ao final: aceites verdes + pnpm check; navegável em mock (termo com 2 versões + aceites, matriz com toggles, tentativa bloqueada de desligar dados do filho do resp. legal); grade com cabeçalhos linha/coluna associados; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.9 — Portal do responsável: home + hub do aluno (TELA-0980/0981)

```
Implemente a tarefa FM7.9 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-0980/0981; doc 06 §3.3/§3.6/§3.11; BP POR-02/03, PES-02, PES-03, POR-01, UI-13) antes de codar.
Feature portais, raiz /portal/responsavel/* (sessão de parente). Home/Meus alunos /portal/responsavel (RotaPorPerfil perfis=[parente]): cards por aluno CONTEXTUALIZADOS POR ATRIBUIÇÃO (PES-02 — só recursos liberados), Avatar por binário autorizado, atalhos (última circular, próximas aulas, notificações). Hub do aluno /portal/responsavel/alunos/:id (HubAbas, aba na URL ?aba=, gate POR-01 por aba, lazy + estados próprios).
Este doc é dono APENAS das abas de comunicação (comunicados/circulares/ocorrências/fotos → apontam FM7.10). As demais são ABAS-CONTÊINER que COMPÕEM o doc dono SEM duplicar regra: dados pessoais (doc 05, CPF mascarado), diário/frequência/boletim/ficha médica (doc 07), financeiro/boletos (doc 08, impedimentos por canal), requerimentos/renovação (doc 06). Aba cujo recurso ainda não está pronto degrada a placeholder.
RESP. LEGAL nunca perde os dados do filho (PES-03). GET /api/v1/conta/permissoes é a fonte do efeito (useAutorizacao reflete, a API decide).
Ao final: aceites verdes + pnpm check; navegável em mock (1 aluno só comunicados, outro com tudo, resp. legal, vazio; hub com abas variando, aba financeira com impedimento, aba sem permissão não renderiza); APG tabs com foco gerenciado; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.10 — Portal do responsável: comunicação + fotos (TELA-0982/0983)

```
Implemente a tarefa FM7.10 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-0982/0983; doc 06 §3.5/§3.6/§3.7/§3.14; BP COM-01/02/03/04, LGP-02, POR-01, invariante 4, RQ-SEG-04) antes de codar.
Comunicação /portal/responsavel/comunicados (+ abas do hub ?aba=comunicados|circulares|ocorrencias, gate parente:atribuicao=comunicados): resumo por aluno (não lidas); MARCAR leitura de comunicado é AÇÃO EXPLÍCITA (GET não tem efeito colateral) via POST /comunicados/{id}/leituras; CONFIRMAR leitura de circular (lido/lido em, datada) via POST /circulares/{id}/leituras; PDF de circular por binário autorizado; ocorrências liberadas por categoria visível (GET /alunos/{id}/ocorrencias) e responder (POST …/comentarios).
Fotos /portal/responsavel/fotos (+ ?aba=fotos, gate parente:atribuicao=fotos ou fotos_nao_resp): galeria de fotos APROVADAS, visualizador por blob:, registrar visualização/compartilhamento (POST …/visualizacoes, …/compartilhamentos). Nunca expor foto/PDF por ID público.
Ao final: aceites verdes + pnpm check; navegável em mock (comunicado não lido → marcar; circular não confirmada → confirmar → confirmada; ocorrência liberada com comentário; galeria incl. fotos_nao_resp; vazios); status por texto, confirmação anunciada; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.11 — Portal do responsável: documentos + avaliação institucional (TELA-0984/0985)

```
Implemente a tarefa FM7.11 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-0984/0985; SDD-API doc 05 §3 / doc 06 §3.14; BP COM-08, COM-09, MAT-03) antes de codar.
Documentos/porta-arquivos /portal/responsavel/documentos (gate POR-01): lista/acordeão de capítulos ORDENÁVEIS de documentos institucionais (visualizador de binário autorizado) + porta-arquivos do aluno (upload MULTIPART sem câmera — PW-020; GET/POST /api/v1/alunos/{id}/arquivos). A leitura de documentos institucionais não tem path no doc 06 §3 — registre [LACUNA] L-098 e use handler mock provisório // LACUNA: SIG-….
Avaliação institucional /portal/responsavel/avaliacoes (+ /:id, gate POR-01): lista de pesquisas abertas + Form/* (RHF+Zod) para responder (GET /avaliacoes-institucionais, POST …/{id}/respostas), uma resposta por titular, confirmar envio.
Acréscimos POR-02 (agendamento de reunião, contato por setor, declaração de IR) NÃO entram aqui — donos doc 07/08; se aparecerem como atalho, registre [LACUNA] L-0980.
Ao final: aceites verdes + pnpm check; navegável em mock (capítulos com documentos, porta-arquivos com upload, vazio; pesquisa respondível, já respondida, vazio); lista/upload/formulário rotulados; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.12 — Portal do aluno (TELA-0990/0991/0992)

```
Implemente a tarefa FM7.12 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-0990/0991/0992; doc 06 §3.14/§3.11/§3.5/§3.3; BP POR-06, POR-07) antes de codar.
Raiz /portal/aluno/* (sessão de aluno; RotaPorPerfil perfis=[aluno]; HABILITADO POR SEGMENTO via POR-07 — sem habilitação não rende, ex.: infantil). Home/Boletim /portal/aluno (?aba=boletim): KpiCard + tabela de boletim CONTÊINER (doc 07 dono — não hardcode escala/casas; BadgeStatus status.academico.*). Horários + Carteirinha /portal/aluno/horarios e /carteirinha: Calendario/grade de horários e card de carteirinha (Avatar autorizado). Atividades + Comunicados + Documentos /portal/aluno/atividades, /comunicados, /documentos: lista de atividades avaliativas (contêiner doc 07), comunicados (GET /comunicados?aluno=, POST …/leituras), porta-arquivos (GET/POST /alunos/{id}/arquivos).
Carteirinha digital, quadro de horários e lista de atividades avaliativas não têm endpoint dedicado no doc 06 §3 — registre [LACUNA] L-099 e use handlers mock provisórios // LACUNA: SIG-… (derivados parciais de /alunos/{id}/calendário/boletins).
Ao final: aceites verdes + pnpm check; navegável em mock (boletim com notas / sem boletim por segmento; horário e carteirinha; atividades, comunicados não lidos, porta-arquivos; vazios e erro); tabelas com cabeçalhos, downloads rotulados; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.13 — Portal do professor (TELA-0995/0996/0997)

```
Implemente a tarefa FM7.13 do plano (../refs/sdd-web/plano/FM7.md), lendo a tarefa e as specs (telas/09 TELA-0995/0996/0997; doc 06 §3.10/§3.5/§3.7; BP POR-04/05, PES-05, COM-01/03/04, DF-3, LGP-02, PIL-05) antes de codar.
Raiz /portal/professor/* (sessão de colaborador; RotaPorPerfil perfis=[colaborador] acao=alocacao; ATIVADO PELA ALOCAÇÃO DIDÁTICA PES-05 — sem alocação, sem portal). Minhas turmas /portal/professor + /turmas/:id?aba=: DataTable de turmas (GET /api/v1/turmas?refeicao=) + HubAbas por turma — abas diário/chamada, notas, alunos/rotina são CONTÊINERES que apontam doc 07; comunicação → TELA-0996, fotos → TELA-0997.
Comunicação do professor /portal/professor/comunicacao (?aba=comunicacao): criar/editar/excluir comunicados das turmas (professor → situação inicial PENDENTE, aprovação por coordenação — PIL-05) com RichText+merge-fields e Combobox de destinatários/menções; registrar ocorrências. Fotos do professor /portal/professor/fotos (?aba=fotos): upload MULTIPART (sem câmera — PW-020), BadgeStatus status.foto.*, Combobox de menções, fila própria (autor=eu) e lixeira — o professor NÃO conclui sozinho (dupla aprovação operada na TELA-093 pela coordenação).
Ao final: aceites verdes + pnpm check; navegável em mock (turmas com abas, sem alocação → sem portal, turma vazia; comunicado próprio pendente/aprovado/excluído + ocorrência; foto própria pendente/aprovada/recusada/lixeira + upload); APG tabs; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM7.14 — Verificação de FM7

```
Rode a verificação de fim de FM7 (../refs/sdd-web/plano/FM7.md, tarefa FM7.14): pnpm check + pnpm e2e verdes; confirme as telas TELA-090..0997 navegáveis em modo mock com os três estados e a11y sem critical/serious. Verifique que as abas-contêiner de outros domínios (financeiro doc 08, renovação doc 06, pedagógico doc 07, dados/carteirinha doc 05) APONTAM o doc dono sem duplicar regra e degradam a placeholder quando o recurso não está pronto; que as funções mobile-only (PW-020: push nativo, token de dispositivo, câmera, deep links, versão mínima, login social do app) são no-op/ocultas; e que as lacunas L-091, L-092, L-093, L-096, L-097, L-098, L-099, L-0980 estão com handler mock marcado // LACUNA: SIG-…. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM7 no Linear. Não commite direto em stg/main.
```
