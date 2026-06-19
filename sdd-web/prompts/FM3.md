# Prompts — FM3 (Estrutura acadêmica e Hub do aluno)

> Pré-condição: FM0 e FM1 concluídos (esqueleto, shell, router/guardas, MSW, componentes compostos — DataTable, Form, Wizard, TreeView, Calendário, HubAbas, BadgeStatus, KpiCard, Timeline). Um prompt por sessão, na ordem. Toda tela é navegada contra MSW (mock-first, ADR-W-002) antes de qualquer integração. Onde faltar endpoint (lacunas L-05-*), handler MSW provisório marcado `// LACUNA: SIG-…`.

## FM3.1 — Feature `academico`: scaffolding, rotas, nav e chaves de query

```
Implemente a tarefa FM3.1 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 §Adições à NavSidebar/§Índice; doc 03 §2/§3; doc 02 §6) antes de codar.
Crie a feature features/academico/ respeitando os boundaries (importável só pelo index.ts). nav.ts declarativo com as duas categorias (Configurações→Acadêmico: TELA-050..055; Acadêmico: TELA-056/058/059) filtrado por useAutorizacao — item sem permissão não aparece. Registre TELA-050..0596 em core/tela. Sub-árvore de rotas lazy com páginas placeholder (/config/academico/*, /academico/turmas, /academico/enturmacoes, /alunos/:id e abas). Padronize as query keys ([academico, periodos], [academico, aluno, id], …) e o cenário MSW base academico com store em memória coerente (criar reflete na lista). NÃO especifique conteúdo das telas aqui — só o esqueleto navegável.
Ao final: aceites verdes + pnpm check; navegabilidade mock das rotas placeholder; axe sem critical/serious; mova a issue no Linear para Concluído com evidência, marque [x] no plano e commite citando SIG-….
```

## FM3.2 — Períodos letivos e calendário (TELA-050)

```
Implemente a tarefa FM3.2 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-050; doc 06 §3.11; SDD-API 03 §3; BP ACA-05, PIL-11, RQ-PAR-01/02, invariante acad. 1) antes de codar.
Lista (DataTable) + Formulário (sigla, nome, datas, janela de renovação, próximo período via Combobox — encadeamento PIL-11) + Calendario de dias letivos/feriados em painel de detalhe. BadgeStatus corrente/encerrado/futuro. Dias/semanas letivas são EXIBIDOS (cálculo é da API; a UI não recalcula — RQ-PAR-01). POST /{id}/corrente troca o corrente em transação atômica com Dialog explicando o impacto na ContextBar (muda o contexto de toda a app); só um corrente por vez (invariante 1). Cópia de feriados origem→destino (POST /feriados/copias, RQ-PAR-02). Inativação é soft delete com motivo (PIL-10). Nada de ano/data em código.
Ao final: aceites verdes + pnpm check; navegabilidade mock (vazio; corrente+futuro; segundo corrente→erro; conflito de cópia); calendário por teclado (APG) e Dialog com foco preso; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.3 — Cursos (TELA-051)

```
Implemente a tarefa FM3.3 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-051; SDD-API 03 §3; BP ACA-06/03/04, PLT-04, PIL-03/10) antes de codar.
Lista (DataTable com filtro modalidade/oficial na URL) + Formulário (nome, código, modalidade, flag oficial, portaria, coordenador via Combobox de colaborador — doc 04 leitura, serviço financeiro via Combobox — doc 08 leitura, código de integração). A flag oficial torna a portaria obrigatória (validação espelha o contrato); a UI NÃO infere modalidade — lê o catálogo resolvido (TEC-12). Sinalize itens de template (PLT-04) e respeite seeds protegidos (PIL-03). Inativação = soft delete com motivo (PIL-10). BadgeStatus oficial/livre.
Ao final: aceites verdes + pnpm check; navegabilidade mock (vazio; oficial com portaria; livre; inativação com motivo); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.4 — Agrupamentos, séries e níveis (TELA-052)

```
Implemente a tarefa FM3.4 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-052; SDD-API 03 §3; BP ACA-07/08/04, PIL-11, invariante acad. 2) antes de codar.
Página com Tabs por dimensão (Agrupamentos · Séries · Níveis), DataTable + Form/* por aba. Agrupamento: faixa etária mín/máx em MESES + ordenação (no infantil a classificação por idade é da API — invariante 2; a tela só configura faixas). Série: nome, código, prefixo de matrícula, serviço financeiro padrão, próxima série via Combobox (encadeamento PIL-11; UI bloqueia ciclo refletindo a validação do contrato; editável só no mesmo curso), código Educacenso, flags (matrícula repetida, dependências, utiliza nota/meta/relatório, rotina infantil, saída sozinho), situações default → FK situações (TELA-055). As flags ATIVAM dimensões do modelo lendo o efeito resolvido — a UI mostra/oculta campos dependentes sem decidir a regra (TEC-12). Empty próprio por aba.
Ao final: aceites verdes + pnpm check; navegabilidade mock (infantil: agrupamentos+níveis sem séries; seriado: séries encadeadas; terminal sem próxima; ciclo→erro); abas APG e combobox acessível; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.5 — Turnos, permanência e tipos de horário (TELA-053)

```
Implemente a tarefa FM3.5 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-053; SDD-API 03 §3 tipos-horario; BP ACA-11/04, PES-04, invariante acad. 3) antes de codar.
Página com Tabs (Turnos · Permanência · Tipos de horário), DataTable + Form/*. Tipo de horário: malha de até 8 slots de aula por turno + tolerância de atraso em minutos (sem hardcode); horário inicial < final (invariante 3 — UI impede submit inconsistente). CRUD /tipos-horario. ATENÇÃO L-05-1: turno e permanência NÃO têm endpoint CRUD no doc 06 nem no SDD-API 03 §3 — trate-os como cadastros auxiliares com handler MSW provisório marcado // LACUNA: SIG-… e registre a lacuna na issue e em PENDENCIAS.md. Soft delete.
Ao final: aceites verdes + pnpm check; navegabilidade mock (4 slots manhã; integral×parcial; noturno; início≥fim→erro); slots editáveis por teclado; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.6 — Disciplinas e grade curricular (TreeView) (TELA-054)

```
Implemente a tarefa FM3.6 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-054; SDD-API 03 §3; BP ACA-10/04; doc 01 §3.1) antes de codar.
Lista (DataTable) de disciplinas (nome, sigla, tipo normal/composta, agrupamento de área BNCC, ordem, código MEC/Educacenso; compostas mãe+componentes; pseudo-disciplina de frequência — tipos LIDOS do contrato, não decididos na UI). TreeView com checkboxes tri-state (série → área BNCC → disciplina → componentes; pai/indeterminado/filho — APG aria-checked, navegação por setas, doc 01 §3.1) para compor a Grade Curricular = disciplina×série×período, com Form/* por item (carga anual/semanal, requer nota, usa conceito, ordem no boletim, exibe em boletim/ata/histórico, conteúdo, disciplina alternativa, itinerários NEM). usa conceito/requer nota são flags resolvidas que ativam dimensões de boletim (TEC-12). Grade é por série E período — seletor de período na ContextBar. CRUD /disciplinas e /grades-curriculares. Empty «Este segmento não usa grade curricular» (infantil).
Ao final: aceites verdes + pnpm check; navegabilidade mock (fundamental com BNCC + composta mãe+2 componentes; alternativa; itinerário NEM; infantil sem grade); TreeView APG por teclado; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.7 — Situações do aluno (meta-modelo, PIL-04) (TELA-055)

```
Implemente a tarefa FM3.7 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-055; SDD-API 03 §5; BP MAT-10, PIL-03/04, invariante acad. 11; tokens doc 01 §1.3) antes de codar.
Lista (DataTable com coluna de origem seed/escola) + Form/*. Cada situação mapeia domínios fixos (situação de sistema/acadêmica/Educacenso) e flags de comportamento (digita nota/falta, assinatura eletrônica, mantém acesso do parente, corta cobrança, reativável). Os domínios fixos e as flags vêm RESOLVIDOS do contrato (TEC-12) — a UI não enumera valores em código; cada flag tem explicação inline do efeito. BadgeStatus consome tokens status.matricula.*. SEEDS PROTEGIDOS (PIL-03): seeds de sistema não removíveis e com semântica imutável — campos de domínio fixo da seed ficam somente-leitura, exibe selo «sistema — protegida», a UI desabilita DELETE de seed e, se tentado, mostra o codigo (422). Situações da escola: criar/editar flags + soft delete (PIL-10).
Ao final: aceites verdes + pnpm check; navegabilidade mock (seeds Ativo/Cursando, Cancelado reativável, Finalizado; criar «Lista de espera»; DELETE de seed→422; «corta cobrança» sinalizada); switches com nome acessível e selo lido por leitor de tela; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.8 — Turmas: lista e ocupação (TELA-056)

```
Implemente a tarefa FM3.8 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-056; doc 06 §3.10; SDD-API 03 §3; BP ACA-09, invariante acad. 4, PLT-16) antes de codar.
Lista (DataTable com filtros curso/série/turno/situação na URL + paginação server-side) com ocupação projetada: vagas regulares × inclusivas, ocupadas × projetadas. NÃO some regulares + inclusivas — o diferencial de inclusão é preservado (invariante 4). A projeção inclui trocas aprovadas ainda não implementadas, com rótulo explicando. BadgeStatus lotada/disponível/inclusiva. KpiCard opcional (ocupação total) com link para a lista-alvo (PLT-16). GET /turmas e GET /turmas/{id}/ocupacao. Seletor de período na ContextBar. Entrada Nova turma (→ FM3.9). Finalização de turma é irreversível e ocorre via lote, FORA desta tela de leitura.
Ao final: aceites verdes + pnpm check; navegabilidade mock (lotada regular com vaga inclusiva; troca projetada; vazia; erro de carga); cabeçalhos associados e badge com texto; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.9 — Turmas: wizard de cadastro (TELA-057)

```
Implemente a tarefa FM3.9 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-057; SDD-API 03 §3; BP ACA-09/13 C5, invariantes acad. 3/6; UI-11; doc 02 §2.3) antes de codar.
Wizard (passos navegáveis, validação por passo, draft recuperável, resumo final), 5 passos: 1) Identificação (nome, sigla/código, curso, agrupamento/série, período, sala); 2) Capacidade (vagas regulares e inclusivas em campos DISTINTOS, turno, permanência, tipo de horário de FM3.5, datas início/fim, modo de frequência presença diária × por aula — propriedade da turma, invariante 6); 3) Elegibilidade (nascimento mín/máx, sexo, exigir vínculo em outra turma, código INEP); 4) Equipe e serviços (colaboradores/coordenador ≥1 — invariante 3, serviço de mensalidade, modelo de contrato, tipos de refeição — só infantil, efeito resolvido TEC-12); 5) Resumo & confirmação. POST/PATCH /turmas · /{id} com Idempotency-Key (doc 02 §2.3). Validação por passo impede avançar com horário início≥fim ou sem colaborador (espelha invariante 3); foco move ao primeiro erro do passo; stepper com aria-current.
Ao final: aceites verdes + pnpm check; navegabilidade mock (infantil com refeições+presença diária; seriada por aula; salvar sem colaborador→erro; edição; draft recuperado); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.10 — Enturmação (TELA-058)

```
Implemente a tarefa FM3.10 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-058; doc 06; SDD-API 03 §4; BP MAT-01/02/07, PIL-04/06/07, PES-03, PLT-21, invariantes acad. 3/4/11/13; tokens doc 01 §1.3) antes de codar.
Formulário/Detalhe da enturmação (entidade central MAT-01): número de matrícula GERADO pela API (prefixo da série, somente-leitura — PLT-21), datas matrícula/efetivação/início, situação (Combobox FK situações TELA-055), responsáveis do vínculo com papel, dados financeiros (responsável financeiro, plano/forma, dia de vencimento — valores em CENTAVOS, exibição em Real), serviços contratados, tipos de refeição, turmas (uma por tipo de serviço); planos distintos para pré-matrícula × efetivada. BadgeStatus situação (status.matricula.*) e impedimento (status.impedimento.*). Timeline de histórico. GET/POST/PATCH /enturmacoes · /{id}; POST /{id}/trocas-turma (entra na ocupação projetada da destino — invariante 4); /cancelamentos e /reativacoes (reativação só se a situação for reativável — MAT-07). IMPEDIMENTO (PIL-06): a UI nunca decide o bloqueio — lê do contrato e, se houver, oferece override com justificativa em Dialog auditado (PIL-07, justificativa no payload). Responsável legal NUNCA perde acesso (PES-03). Aluno ≥1 turma — UI impede remover a última (invariante 3).
Ao final: aceites verdes + pnpm check; navegabilidade mock (ativa; pré-matrícula com plano específico; turma sem vaga→erro; impedimento ativo→override com justificativa; cancelamento reativável vs finalizado); combobox e Dialog com foco preso; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.11 — Hub 360º: shell HubAbas (TELA-059)

```
Implemente a tarefa FM3.11 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-059; doc 06 §3.3; BP §9, UI-13, PIL-06, PES-03, RQ-SEG-05; doc 02 §1.4) antes de codar.
Shell do Hub 360º com HubAbas (abas PERSISTENTES na URL — recarregar mantém a aba; a ContextBar preserva período/ano entre abas). /alunos/:id redireciona para a aba padrão /cadastro. Cabeçalho: Avatar por fetch autenticado (NUNCA <img src> por id — doc 02 §1.4), nome, nome social, idade, matrícula vigente (dados pessoais detalhados ficam na aba Cadastro), BadgeStatus de situação da enturmação + financeira + impedimento agregado (PIL-06) com link ao detalhe. GET /alunos/{id} (query key [academico, aluno, id]). A shell NÃO escreve. Visibilidade de cada aba deriva de useAutorizacao (esconde o que será negado) + segmento (Diário só em presença diária; Histórico no seriado). Cada aba é lazy com seus 3 estados. 404/403 (aluno fora do alcance) NÃO vaza existência — cai em EstadoErro. HubAbas segue APG tabs (setas, aria-selected); foco volta ao conteúdo ao trocar de aba; cabeçalho com landmark.
Ao final: aceites verdes + pnpm check; navegabilidade mock (seriado com todas as abas; infantil com Diário sem Histórico; impedimento ativo; fora do alcance→404); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.12 — Hub: aba Ficha médica (nativa) (TELA-0591)

```
Implemente a tarefa FM3.12 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-0591; doc 06 §3.14; SDD-API 03 §6; BP ROT-07, RQ-SEG-05, POR-07; doc 02 §1.4) antes de codar.
Aba Formulário: ficha médica estruturada 1:1 com o aluno (tipo sanguíneo, SUS, plano de saúde, médico/hospital de remoção, alergias, restrições alimentares, doenças, deficiências com laudo, medicação específica, contato de emergência, remédio para febre). Switches que REVELAM campos-texto dependentes (efeito resolvido — TEC-12). Upload de laudo por recurso binário autenticado (doc 02 §1.4). BadgeStatus de alerta de alergia/restrição; Alert informativo de leitura auditada. GET/PUT /alunos/{id}/ficha-medica — a LEITURA é auditada (dados sensíveis — RQ-SEG-05); upsert com dados_antes/depois; PUT pelo responsável condicionado ao toggle POR-07 (portal, doc 09). Restrições alimentares apenas SINALIZAM o vínculo com a rotina de refeições (ROT-02, dono doc 07) — a aba não lança rotina. Empty «Ficha médica ainda não preenchida».
Ao final: aceites verdes + pnpm check; navegabilidade mock (vazia; alergia grave + restrição; deficiência com laudo; edição auditada antes/depois); switches com nome, campos dependentes anunciados ao revelar, upload com rótulo; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.13 — Hub: aba Turmas e atendimento (nativa) (TELA-0592)

```
Implemente a tarefa FM3.13 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-0592; doc 06; SDD-API 03 §4; BP MAT-01/02, PIL-06/07, invariantes acad. 3/4/12; UI-12/13) antes de codar.
Aba Detalhe + histórico: bloco de atendimento vigente (unidade, curso, agrupamento/série, nível, turno, permanência, horário, turmas, serviços), lista/DataTable de enturmações por período, Timeline do histórico de atendimento (PIL-07), BadgeStatus por período. Ações: criar/editar enturmação (REUSA a tela de FM3.10, não reimplemente), trocar turma, cancelar/reativar. Alterar SERVIÇOS dispara Dialog de confirmação de mudança crítica (envia confirmar_mudanca_critica) avisando do RECÁLCULO FINANCEIRO do período (doc 08). GET/PATCH /alunos/{id}/atendimento · GET /atendimento/historico; endpoints de enturmação (FM3.10); GET /turmas/{id}/ocupacao para validar troca (entra na ocupação projetada da destino — invariante 4). Aluno ≥1 turma — UI impede remover a última (invariante 3). Override de impedimento com justificativa (PIL-06/07). Valores em centavos.
Ao final: aceites verdes + pnpm check; navegabilidade mock (atendimento vigente + histórico de 2 períodos; mudança de serviço crítica→confirmação + aviso de recálculo; troca para turma com vaga inclusiva; remover última turma→erro); Dialog com foco preso, Timeline navegável, badges com texto; axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-….
```

## FM3.14 — Hub: abas-contêiner (Cadastro/Ocorrências/Histórico/Cobranças/Diário) (TELA-0590/0593/0594/0595/0596)

```
Implemente a tarefa FM3.14 do plano (../refs/sdd-web/plano/FM3.md), lendo a tarefa e as specs (doc 05 TELA-0590/0593/0594/0595/0596; doc 06 §3.3/§3.4/§3.8/§3.14) antes de codar.
Cinco abas como CONTÊINERES que montam o conteúdo no contexto do aluno e APONTAM ao doc dono (não duplicar a especificação — referencie):
- Cadastro → dono doc 04 (Pessoas): GET /alunos/{id}, /parentes, PUT /avatar; CPF mascarado por padrão (RQ-SEG-05), revelação auditada; a UI NÃO remove atribuição que viola PES-03 (reflete a rejeição do contrato).
- Ocorrências → dono doc 09: GET /alunos/{id}/ocorrencias (criação/fluxo no doc 09).
- Histórico e boletins → dono doc 07: GET/POST /alunos/{id}/boletins, POST /boletins/{id}/protocolos-recebimento, GET /alunos/{id}/historico-escolar (PDF autorizado); boletim só exibe conforme regras de publicação + gate de impedimento (invariante 14, PIL-06).
- Descontos e cobranças → dono doc 08: GET /alunos/{id}/titulos, boleto/PDF/linha-digitavel/valor-atualizado/PIX, GET /alunos/{id}/impedimentos; valores em CENTAVOS; PES-03 (responsável legal nunca perde acesso financeiro do filho); impedimento com disclaimer legal (doc 02 §5).
- Diário → dono doc 07: GET /alunos/{id}/diario?data= e /medicacoes?data=; seletor de data na ContextBar; presença parcial (invariante 5).
Cada aba: 3 estados próprios + visibilidade por autorização/segmento (Histórico/Diário podem não aparecer conforme o segmento). Use conteúdo mock provisório rico onde o dono (FM4/FM5/FM6/FM7) ainda não foi implementado, marcado para integração futura (encadeamento PIL-11). a11y herdada dos componentes referenciados.
Ao final: aceites verdes + pnpm check; navegabilidade mock por aba (Cadastro: 2 responsáveis legal+financeiro, revelação de CPF, bloqueio PES-03; Ocorrências: vazia + tipos; Histórico: publicado, bloqueado por impedimento, infantil sem aba; Cobranças: aberto/pago/vencido + impedimento financeiro; Diário: refeições+sono+medicação, presença parcial, seriado sem aba); axe sem critical/serious; Linear Concluído; [x] no plano; commit citando SIG-… (referencie os docs donos nas issues).
```

## FM3.15 — Verificação de FM3

```
Rode a verificação de fim de FM3 (../refs/sdd-web/plano/FM3.md, tarefa FM3.15): pnpm check + pnpm e2e verdes; confirme a feature academico navegável em mock — as 6 telas de configuração (TELA-050..055), turmas + wizard (056/057), enturmação (058) e o Hub completo (059 + abas nativas 0591/0592 + contêineres 0590/0593..0596), todas com os 3 estados e a11y sem critical/serious. Confira as lacunas L-05-1..4 registradas em PENDENCIAS.md com handler provisório // LACUNA: SIG-…. Considere um /code-review da branch dev. Abra o PR dev→stg listando as issues entregues (SIG-…) — fecha o Project do milestone FM3 no Linear. Não commite direto em stg/main.
```
