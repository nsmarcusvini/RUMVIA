# BACKLOG — RUMVIA v1

**Base:** PRD RUMVIA v1.1 · **Data:** 07/08/2026
**Executor:** agente Claude, em sessões
**Product owner:** Marcus

---

## 0. Como usar este backlog

O executor é um agente que **começa cada sessão sem memória da anterior**. Isso muda como as tarefas foram escritas: cada uma é uma ordem de serviço autocontida, com contexto suficiente para ser executada friamente, e um critério de aceite que pode ser verificado por comando — não por opinião.

### Protocolo de sessão

Abra cada sessão assim:

```
Anexe: PRD-RUMVIA-MVP.md + BACKLOG-RUMVIA.md
Diga:  "Execute D-04. Se as dependências não estiverem prontas, pare e me diga."
```

Uma tarefa por sessão, ou um bloco pequeno de tarefas irmãs (ex: `D-05, D-06, D-07`). Não peça um marco inteiro de uma vez — a qualidade cai e a revisão fica impossível.

Ao fim de cada tarefa o agente deve entregar: os arquivos, a saída do comando de aceite, e uma linha sobre o que ficou pendente ou o que ele decidiu por conta própria.

### Convenções

| Prefixo | Trilha |
|---|---|
| **H-** | Marcus. Bloqueia o agente. Ver §1 — leia primeiro. |
| **F-** | Fundação — repo, schema, ambiente |
| **D-** | Dados — ingestão e extração |
| **M-** | Motor — gap analysis |
| **P-** | Produto — telas e fluxos |
| **L-** | Loop — candidatura, check-in, instrumentação |

**Estimativas** são de tempo de agente, não de calendário. `~2h` significa uma sessão de trabalho razoável.

**Definição de pronto** para toda tarefa de código: o comando de aceite passa, o código está commitado com mensagem descritiva, e há teste onde a tarefa pede.

**Prioridade:** 🔴 bloqueante · 🟡 importante · 🟢 pode escorregar

---

## 1. Trilha H — o que só Marcus pode fazer

> Leia esta seção antes de mandar o agente codar qualquer coisa. Três destas tarefas bloqueiam marcos inteiros, e uma delas decide se o produto deve existir.

### H-01 · Validação manual da tese 🔴
**Quando:** ANTES de qualquer código. Sem exceção.
**Esforço:** 6–8h suas, ao longo de uma semana.

Colete 30 vagas de DevOps à mão. Extraia as skills numa planilha. Calcule a frequência. Monte o Diagnóstico de 3 devs reais que você conhece — no papel mesmo, sem produto. Mostre para eles.

**Critério de aprovação:** surpresa genuína. *"Cara, era isso que eu precisava saber."* Reação educada e morna significa que a tese está errada e você acabou de economizar oito semanas.

**Se falhar:** não parta para o código. Volte e me traga o que os devs disseram — a tese precisa mudar, não a execução.

> O agente pode montar a planilha e ajudar no cálculo. O agente **não pode** conversar com os devs nem julgar a reação deles. Esta é a tarefa mais importante do projeto inteiro e ela é sua.

---

### H-02 · Contas e credenciais 🔴
**Bloqueia:** F-01 em diante.

Criar e me entregar as chaves em `.env.local`:

- [ ] GitHub — repositório privado `rumvia`
- [ ] Neon ou Supabase — Postgres com pgvector habilitado
- [ ] Vercel — projeto conectado ao repo
- [ ] Anthropic API — chave para extração e geração
- [ ] Clerk ou Supabase Auth
- [ ] PostHog
- [ ] Resend ou similar — e-mail transacional (check-in semanal)

### H-03 · Domínio e marca 🟡
`rumvia.com.br` e `rumvia.com`. Handles no LinkedIn, Instagram e GitHub. Busca de anterioridade no INPI **antes** de investir em identidade visual — descobrir conflito depois da marca pronta é caro.

### H-04 · Decisão sobre fontes de vagas 🔴
**Bloqueia:** D-02.

O agente levanta os candidatos (D-01), mas a decisão sobre o que é aceitável é sua, porque o risco é do negócio. Escolha as 3–5 fontes iniciais e confirme para cada uma: base legal, estabilidade e volume. Regra do PRD §8.1 que não se negocia: **nada de LinkedIn ou plataforma fechada**.

### H-05 · Curadoria da taxonomia de skills 🔴
**Bloqueia:** qualidade de M-01 em diante. **Recorrente: ~30 min/semana.**

O agente gera a taxonomia inicial (D-05) e a fila de skills novas. Você decide o que entra, o que é sinônimo do que, e qual o nível esperado por senioridade. **É aqui que seu domínio de DevOps vira vantagem competitiva** — nenhum agente sabe se "Terraform" e "OpenTofu" devem ser a mesma skill ou não em 2026, ou se ArgoCD e Flux competem pelo mesmo slot mental do recrutador. Você sabe.

### H-06 · Revisão semanal de precisão 🟡
**Recorrente durante M1–M2.**

Amostra de 50 vagas processadas por semana. Marque cada extração como certa ou errada. Meta do PRD: >90%. Abaixo disso, me traga os erros — o problema costuma ser dicionário ou prompt, e ambos são corrigíveis rápido.

### H-07 · Recrutamento do beta 🟡
**Quando:** semana 5.

20 devs DevOps dispostos a usar e dar retorno. Comunidades, seu networking, grupos. Sem eles o marco P fica sem validação.

### H-08 · Julgamento de design 🟡
O agente entrega a tela do Diagnóstico. **Você decide se ela tem o peso certo.** Ela precisa passar a sensação de relatório de consultoria feito sob medida (PRD §4.4), não de dashboard genérico. Isso é gosto e contexto — não delegue para mim a decisão final, só a execução.

---

## 2. Marco F — Fundação
**Objetivo:** repositório rodando com schema aplicado e um dado atravessando a stack.

### F-01 · Scaffold do projeto 🔴
**Depende de:** H-02 · **Estimativa:** ~1h

Next.js 15 App Router + TypeScript strict. Tailwind. ESLint + Prettier. Estrutura:

```
/src/app          rotas
/src/lib/db       drizzle client + schema
/src/lib/sources  conectores de vaga
/src/lib/engine   motor de gap analysis
/src/lib/llm      abstração de provider
/src/jobs         workers de fila
/tests
```

**Aceite:** `pnpm dev` sobe · `pnpm build` passa sem erro de tipo.

### F-02 · Banco e migrations 🔴
**Depende de:** F-01 · **Estimativa:** ~3h

Drizzle ORM. Traduzir o schema do PRD §10 **inteiro** — inclusive as tabelas do v2 (`skill_demand_snapshot`, `career_target.type`, `user_progress`). Elas custam quase nada agora e evitam migração dolorosa no v2 (PRD §7.3).

Índices obrigatórios: `job(track_id, market_code, seniority, posted_at DESC)`, `job(dedup_hash)` UNIQUE, `skill_demand_snapshot(track_id, market_code, skill_id, period_start)`.

**Aceite:** migration aplica em banco limpo · `pgvector` habilitado · script de seed insere `market='BR'` e `track='devops'` sem erro.

### F-03 · Guarda das invariantes de expansão 🔴
**Depende de:** F-02 · **Estimativa:** ~2h

As cinco regras do PRD §11.1 são fáceis de violar sem perceber e caras de corrigir depois. Transformar em teste automatizado:

- toda query em `job` filtra por `market_code`
- nenhum literal `'devops'` fora de seed e migrations (regra de ESLint)
- todo campo de dinheiro tem `currency` e `salary_period` não-nulos (constraint no banco)
- skill referenciada por ID, nunca por string

**Aceite:** `pnpm test:invariants` passa · o teste **falha** quando eu introduzo uma violação de propósito.

### F-04 · Abstração de LLM 🔴
**Depende de:** F-01 · **Estimativa:** ~2h

Interface única, provider trocável. Extração e geração são chamadas distintas (podem usar modelos diferentes — extração aceita modelo mais barato). Retry com backoff, timeout, log estruturado de custo por chamada.

**Aceite:** teste com provider mockado passa · custo por chamada aparece no log.

### F-05 · Fila de jobs 🟡
**Depende de:** F-02 · **Estimativa:** ~2h
pg-boss sobre o Postgres existente. Não introduzir Redis.
**Aceite:** job de teste enfileira, processa e registra resultado.

### F-06 · Auth 🟡
**Depende de:** F-01, H-02 · **Estimativa:** ~2h
Login e sessão. Rota protegida de exemplo.

### F-07 · CI 🟢
**Depende de:** F-03 · **Estimativa:** ~1h
GitHub Actions: typecheck, lint, testes, invariantes. Bloqueia merge.

---

## 3. Marco D — Dados
**Objetivo do marco:** 300+ vagas ativas, deduplicadas, com skills extraídas a >85% de precisão.
> Este é o gargalo real do produto (PRD §8). Se ele falhar, nada depois importa.

### D-01 · Levantamento de fontes 🔴
**Depende de:** F-01 · **Estimativa:** ~3h

Mapear empresas de tecnologia no Brasil que contratam DevOps e usam ATS com job board público (Greenhouse, Lever, Ashby, Workable). Para cada uma: endpoint, formato, volume estimado, `robots.txt`, termos de uso.

**Entregável:** `docs/fontes.md` com tabela e recomendação das 5 melhores.
**Aceite:** ≥ 20 fontes candidatas mapeadas com endpoint verificado respondendo.
**Saída:** vai para H-04 — Marcus decide.

### D-02 · Interface JobSource 🔴
**Depende de:** D-01, H-04 · **Estimativa:** ~2h
Implementar a interface do PRD §8.3 + registry de conectores + `healthCheck`.
**Aceite:** conector fake implementa a interface e o registry o descobre.

### D-03 · Conector Greenhouse 🔴
**Depende de:** D-02 · **Estimativa:** ~3h
Rate limit conservador, User-Agent identificando a RUMVIA, respeito a `robots.txt`, paginação, tratamento de erro.
**Aceite:** coleta ≥ 50 vagas reais de ≥ 5 empresas · `healthCheck` reporta corretamente.

### D-04 · Conectores Lever e Ashby 🔴
**Depende de:** D-03 · **Estimativa:** ~3h
**Aceite:** ≥ 100 vagas adicionais coletadas.

### D-05 · Taxonomia seed de skills 🔴
**Depende de:** F-02 · **Estimativa:** ~4h

~150 skills de DevOps/Platform com: nome canônico, categoria, aliases em pt-BR e en-US (incluindo erros de digitação frequentes — `kubernets`, `terrafom`), `base_effort_hours`, hierarquia pai/filho.

Cobrir: containers e orquestração, IaC, cloud (AWS/GCP/Azure), CI/CD, observabilidade, redes, segurança, linguagens de automação, bancos, metodologia.

**Aceite:** ≥ 150 skills no seed · sem duplicata canônica · toda skill com ≥ 2 aliases.
**Saída:** vai para H-05 — Marcus revisa.

### D-06 · Extração camada 1 — dicionário 🔴
**Depende de:** D-05 · **Estimativa:** ~3h
Casamento determinístico por alias. Normalização (case, acento, pontuação). Deve pegar `K8s`, `k8s`, `Kubernetes`, `kubernets` → `skill:kubernetes`.
**Aceite:** teste com 20 descrições reais anotadas à mão · recall ≥ 75% · **zero falso positivo** (falso positivo aqui corrompe o cálculo de frequência).

### D-07 · Extração camada 2 — LLM 🔴
**Depende de:** D-06, F-04 · **Estimativa:** ~4h

Roda **uma vez por vaga, resultado cacheado**. Extrai: skills fora do dicionário, classificação **obrigatória vs. desejável** (crítico — é o peso do §9.2), senioridade normalizada **a partir do corpo, não do título** (títulos mentem), faixa salarial.

Saída estruturada e validada com Zod. Skills desconhecidas vão para fila de curadoria.

**Aceite:** processa 50 vagas · custo real ≤ R$ 0,03/vaga · saída valida contra o schema em 100% dos casos · re-execução usa cache e não chama a API.

### D-08 · Deduplicação 🔴
**Depende de:** D-07 · **Estimativa:** ~3h

> Bug mais caro possível neste produto: vaga duplicada infla a frequência de skill e corrompe todo o motor.

Chave composta `(empresa_normalizada, título_normalizado, região)` + similaridade de embedding do corpo > 0.92.

**Aceite:** conjunto de teste com duplicatas conhecidas → precisão ≥ 98% · alerta dispara se a taxa de duplicata passar de 2%.

### D-09 · Pipeline de ingestão 🔴
**Depende de:** D-08, F-05 · **Estimativa:** ~3h
Orquestração: coleta → dedup → extração → persistência. Idempotente. Agendado. Expiração de 45 dias que **preserva o histórico** (alimenta a série temporal do v2).
**Aceite:** roda ponta a ponta · segunda execução não duplica nada · vaga expirada sai da janela mas permanece na tabela.

### D-10 · Snapshot de demanda 🟡
**Depende de:** D-09 · **Estimativa:** ~2h
Job semanal populando `skill_demand_snapshot`. **Não tem UI no v1** — existe para acumular a série temporal que o Radar de Defasagem do v2 exige (PRD §7.2c). Começar agora é o que torna o v2 possível.
**Aceite:** snapshot gerado com frequências e percentis salariais corretos.

### D-11 · Painel de saúde das fontes 🟡
**Depende de:** D-09 · **Estimativa:** ~2h
Página interna: vagas por fonte, última execução, taxa de erro, taxa de duplicata, fila de curadoria.
**Aceite:** conector quebrado fica visível em menos de 24h.

### D-12 · Fila de curadoria 🟡
**Depende de:** D-07 · **Estimativa:** ~2h
UI interna para H-05: skill nova, frequência, exemplos de vaga. Ações: aprovar, marcar como alias, descartar.
**Aceite:** Marcus processa 20 skills em menos de 10 min.

**🚩 Portão do marco D:** 300+ vagas ativas · precisão >85% em amostra de 50 (H-06) · duplicatas <2%. **Não avance sem isso.**

---

## 4. Marco M — Motor
**Objetivo:** gerar um Diagnóstico defensável para 5 perfis reais.

### M-01 · Importação de currículo 🔴
**Depende de:** F-02, D-05 · **Estimativa:** ~4h
Upload de PDF → extração de texto → LLM estrutura experiências, formação e skills → casamento com a taxonomia canônica → confirmação editável pelo usuário.
**Aceite:** 5 currículos reais em formatos diferentes · ≥ 80% dos campos corretos.

### M-02 · Perfil e nível de skill 🔴
**Depende de:** M-01 · **Estimativa:** ~3h
Nível 0–4 e tipo de evidência por skill (`declared` / `experience` / `project` / `certification`) → deriva `confidence` conforme PRD §9.2.
**Aceite:** confidence calculado corretamente para os 4 tipos.

### M-03 · Definição de meta 🔴
**Depende de:** M-02 · **Estimativa:** ~2h
`career_target` com cargo-alvo, senioridade, modalidade, região, salário, prazo e horas/semana. Campo `type` já gravado como `'job_search'`.
**Aceite:** meta persiste e seleciona corretamente o pool de vagas.

### M-04 · Cálculo de peso e cobertura 🔴
**Depende de:** M-03, D-09 · **Estimativa:** ~3h
Passos 1–3 do PRD §9.2. `w(s) = f_req + 0.35·f_nice`; cobertura = nível × confiança.
**Aceite:** testes unitários com fixtures conhecidas · **perfil vazio = 0%** · **perfil completo com certificação = 100%** · valor sempre em [0,1].

### M-05 · Classificação e priorização de gaps 🔴
**Depende de:** M-04 · **Estimativa:** ~3h

> Atenção: esta é a parte que estava errada na v1.0 do PRD e foi corrigida. Leia §9.2 passos 4–6 com cuidado.

Separar **aprender** (nível insuficiente) de **comprovar** (nível ok, evidência fraca). Calcular impacto e ROI. Piso de exibição em `impacto < 0.05`.

**Aceite:** duas listas separadas · teste que reproduz o caso de calibração do PRD — o gap de maior impacto aparece na manchete mesmo quando não é o de maior ROI · skill quase dominada **não** encabeça o plano.

### M-06 · Simulação de cenário 🔴
**Depende de:** M-05 · **Estimativa:** ~2h
Recalcular o score projetado para qualquer subconjunto de gaps. É o que alimenta o *"54% → 71%"*.
**Aceite:** simulação bate com o recálculo real do score.

### M-07 · Calibração de realismo 🟡
**Depende de:** M-05 · **Estimativa:** ~2h
PRD §9.3. Se `semanas_necessárias > prazo × 1.3`, o produto **diz isso**, com número, e oferece três saídas.
**Aceite:** meta impossível dispara o aviso com as opções · meta viável não dispara.

### M-08 · Rastro de evidência 🔴
**Depende de:** M-05 · **Estimativa:** ~3h

> Regra de produto do PRD §4.3, não detalhe técnico: **nenhum número existe sem as vagas que o geraram.**

Toda métrica carrega a lista de `job_id` que a produziu, consultável.

**Aceite:** para qualquer número exibido, a API devolve as vagas concretas por trás dele.

### M-09 · Persistência da análise 🟡
**Depende de:** M-08 · **Estimativa:** ~2h
Gravar `gap_analysis` + `gap_item` + ponto em `user_progress`. Histórico preservado para medir evolução.
**Aceite:** duas análises em datas diferentes produzem série temporal consultável.

### M-10 · Ranking de vagas por match 🟡
**Depende de:** M-04 · **Estimativa:** ~3h
Score por vaga individual + os gaps específicos daquela vaga.
**Aceite:** feed ordenado por match, cada vaga mostrando o que falta.

**🚩 Portão do marco M:** rodar 5 perfis reais (o seu incluso) e considerar o output **defensável**. Se algum resultado te fizer torcer o nariz, o motor ainda não está pronto.

---

## 5. Marco P — Produto
**Objetivo:** 10 usuários completam o onboarding sozinhos.
> Todo o marco é regido pelo PRD §4. Releia antes de começar.

### P-01 · Design system 🔴
**Depende de:** F-01 · **Estimativa:** ~4h

Tom de consultor sênior (§4.1): tipografia séria, muito espaço em branco, paleta sóbria. **Proibido:** confete, badge, streak, mascote, contagem regressiva, badge vermelho de urgência.

Componentes: `EvidenceNumber` (número clicável — o componente mais importante do produto), `GapCard`, `MatchScore`, `Callout`.

**Aceite:** storybook com todos os componentes em claro e escuro · contraste AA.

### P-02 · Landing 🟡
**Depende de:** P-01 · **Estimativa:** ~3h
Uma promessa só. Compromisso explícito e visível: *"não vendemos seu perfil para empresas"* (§14.2). CTA para o Diagnóstico gratuito.

### P-03 · Onboarding em menos de 5 minutos 🔴
**Depende de:** P-01, M-01, M-03 · **Estimativa:** ~5h

Upload de currículo → 3 perguntas de meta → confirmação editável → amostra de escrita. Progresso salvo a cada etapa. **Sem formulário de 40 campos** (§4.4).

**Aceite:** 5 pessoas completam sem ajuda em < 5 min, cronometrado.

### P-04 · Captura de voz 🔴
**Depende de:** P-03 · **Estimativa:** ~2h
*"Descreva em 3 linhas algo que você entregou e tem orgulho."* Gera `voice_profile` para o §9.4.
**Aceite:** perfil de voz gerado e persistido.

### P-05 · ⭐ Tela do Diagnóstico 🔴
**Depende de:** P-01, M-06, M-08 · **Estimativa:** ~6h

> **A tela mais importante do produto.** Se ela não provocar reação forte, nada depois importa. Vale duas ou três iterações.

Sensação de relatório de consultoria sob medida, não dashboard. Manchete com o gap de maior impacto. Match score com evidência clicável. Três maiores gaps. Simulação *"fechando estes dois: X% → Y%"*. Vagas que já batem hoje. Aviso de realismo se aplicável.

**Aceite:** todo número é clicável até as vagas · carrega em < 3s · aprovada por H-08.

### P-06 · Plano de Evolução 🔴
**Depende de:** P-05 · **Estimativa:** ~4h
Duas seções separadas: **"O que estudar"** e **"O que comprovar"** (§9.2 passo 4). Cada item com evidência, esforço e impacto. Busca dinâmica de conteúdo — **sem catálogo curado** (§5.2).
**Aceite:** as duas listas renderizam separadas e ordenadas por ROI.

### P-07 · Feed de vagas 🟡
**Depende de:** P-01, M-10 · **Estimativa:** ~4h
Ordenado por match, não por recência. Cada vaga mostra o gap específico. Filtros.

### P-08 · Página de skill 🟢
**Depende de:** P-06 · **Estimativa:** ~3h
Frequência no mercado, evolução, vagas que pedem, salário mediano, como comprovar.

### P-09 · Privacidade em dois cliques 🔴
**Depende de:** F-06 · **Estimativa:** ~3h
Exportar tudo e apagar tudo, **visíveis, não escondidos no rodapé** (§4.9). Consentimento granular por finalidade.
**Aceite:** exportação devolve JSON completo · exclusão remove tudo de verdade, verificável no banco.

### P-10 · Diagnóstico em PDF 🟡
**Depende de:** P-05 · **Estimativa:** ~3h
Artefato guardável e compartilhável (§4.1). É a alavanca de aquisição orgânica.

### P-11 · Estados vazios e de erro 🟡
**Depende de:** P-05 · **Estimativa:** ~2h
Pool pequeno demais, meta sem vagas, currículo ilegível. **Tom honesto, nunca falso-positivo** — inventar dado aqui destrói a confiança que é o produto.

### P-12 · Responsivo 🟡
**Depende de:** P-05, P-06, P-07 · **Estimativa:** ~3h
Web responsivo. Sem app nativo.

**🚩 Portão do marco P:** 10 usuários completam o onboarding sem assistência e o Diagnóstico passa em H-08.

---

## 6. Marco L — Loop e candidatura
**Objetivo:** 20 usuários beta ativos e a primeira candidatura enviada.

### L-01 · Key achievements com método C-A-R 🔴
**Depende de:** P-04 · **Estimativa:** ~4h
Contexto → Ação → Resultado quantificado. **O sistema insiste em "qual foi o número?" até obter um** — conquista sem métrica não convence recrutador.
**Aceite:** usuário produz 3 conquistas com resultado quantificado.

### L-02 · Gerador de currículo 🔴
**Depende de:** L-01, M-10 · **Estimativa:** ~5h
Monta a partir das conquistas do usuário (§9.4) — **não gera do zero**. Seleção por relevância à vaga. Vocabulário alinhado sem keyword stuffing. Formato por `market` (pt-BR: sem foto, sem CPF, sem estado civil).
**Aceite:** currículo gerado para 3 vagas diferentes, visivelmente adaptado a cada uma.

### L-03 · Diff da IA 🔴
**Depende de:** L-02 · **Estimativa:** ~3h

> Regra do §4.8: **a IA nunca sobrescreve texto humano em silêncio.**

Diff visível, aceite ou rejeite item a item.

**Aceite:** toda alteração aparece como diff · rejeitar preserva o texto original exato.

### L-04 · Ajuste de voz 🟡
**Depende de:** L-02, P-04 · **Estimativa:** ~3h
Passagem final reescrevendo no registro do usuário. Currículo que soa como ChatGPT é rejeitado por recrutador.
**Aceite:** teste cego — 3 pessoas avaliam se soa como IA. Meta: nenhuma aponta.

### L-05 · Exportação do currículo 🟡
**Depende de:** L-03 · **Estimativa:** ~3h
PDF e DOCX, formato brasileiro, legível por ATS.

### L-06 · Check-in semanal 🔴
**Depende de:** M-09, P-06 · **Estimativa:** ~4h
5 minutos: o que mudou no mercado, o que você avançou, o que fazer nesta semana. Recalcula o match. **Semanal, nunca diário** (§4.6). E-mail no mesmo tom.
**Aceite:** o check-in gera de fato uma recomendação nova, não um resumo genérico.

### L-07 · Registro de candidatura 🔴
**Depende de:** L-05 · **Estimativa:** ~2h
Minimalista — **não é kanban** (§5.2). Existe só para medir a North Star: taxa de resposta por candidatura.
**Aceite:** taxa de resposta calculável por usuário e por coorte.

### L-08 · Instrumentação 🔴
**Depende de:** P-03, L-07 · **Estimativa:** ~3h
PostHog com todas as métricas do §12: funil de ativação, tempo até Diagnóstico, retorno em 7 dias, adesão ao check-in, delta de match em 60 dias, taxa de resposta.
**Aceite:** painel de coorte respondendo às 3 perguntas de ativação do §12.2.

---

## 7. Ordem de execução

```
H-01 ─────────────────────────────► PORTÃO DA TESE
  │  (não passe daqui sem aprovação)
  ▼
H-02 ──► F-01 ──┬──► F-02 ──┬──► F-03 ──► F-07
                │           ├──► F-05
                ├──► F-04   └──► D-05 ──► H-05 ──► D-06 ──┐
                └──► F-06                                  │
                                                           ▼
D-01 ──► H-04 ──► D-02 ──► D-03 ──► D-04 ─────────► D-07 ──► D-08 ──► D-09 ──┬──► D-10
                                                      └──► D-12              ├──► D-11
                                                                              │
                                          🚩 PORTÃO D (H-06) ◄────────────────┘
                                                     │
                    ┌────────────────────────────────┘
                    ▼
M-01 ──► M-02 ──► M-03 ──► M-04 ──┬──► M-05 ──┬──► M-06 ──┐
                                   │           ├──► M-07   │
                                   │           └──► M-08 ──► M-09
                                   └──► M-10              │
                                                  🚩 PORTÃO M
                                                          │
P-01 ──┬──► P-02                                          ▼
       ├──► P-03 ──► P-04 ────────────────────────► P-05 ──┬──► P-06 ──► P-08
       ├──► P-07                                            ├──► P-10
       └──► P-09                                            ├──► P-11
                                                            └──► P-12
                                          🚩 PORTÃO P (H-07, H-08)
                                                     │
                                                     ▼
L-01 ──► L-02 ──┬──► L-03 ──► L-05 ──► L-07 ──► L-08
                └──► L-04
        L-06 (depois de M-09 + P-06)
```

### Sugestão de sequência de sessões

| Bloco | Tarefas | Sessões |
|---|---|---|
| 1 | F-01 → F-07 | 3–4 |
| 2 | D-01, D-05 *(depois: H-04, H-05)* | 2 |
| 3 | D-02 → D-04 | 2–3 |
| 4 | D-06 → D-09 *(depois: H-06)* | 4–5 |
| 5 | D-10 → D-12 | 2 |
| 6 | M-01 → M-04 | 3–4 |
| 7 | M-05 → M-10 | 4–5 |
| 8 | P-01, P-03, P-04 | 3–4 |
| 9 | **P-05** — reserve 2 sessões, é a tela que decide o produto | 2–3 |
| 10 | P-06 → P-12 | 4–5 |
| 11 | L-01 → L-08 | 5–6 |

**Total: ~35–45 sessões de agente.**

---

## 8. Onde eu não substituo você

Sendo direto, porque isso decide o resultado: eu escrevo o código todo, mas as decisões que determinam se a RUMVIA dá certo não são de código.

**H-01** é a mais importante e é inteiramente sua — eu não consigo conversar com três devs e sentir se a reação deles foi entusiasmo real ou educação. Se essa conversa não acontecer, o risco não é escrever código ruim; é escrever oito semanas de código muito bom para um produto que ninguém queria.

**H-05** é onde seu domínio de DevOps vira vantagem competitiva de verdade. Eu gero a taxonomia, mas não sei se Terraform e OpenTofu devem ocupar o mesmo nó em 2026, nem se um recrutador brasileiro trata ArgoCD e Flux como intercambiáveis. Você sabe, e essa curadoria é literalmente o que ninguém consegue copiar de você.

**H-08** é gosto. Eu construo a tela do Diagnóstico quantas vezes forem necessárias, mas se ela transmite ou não o peso de "isso foi feito para mim" é julgamento humano sobre uma reação humana.

O resto — schema, conectores, extração, motor, telas, testes — pode vir para mim.

---

## 9. Status atual

> Atualizado por sessão de agente em 07/08/2026. Ao abrir uma nova sessão, leia esta seção primeiro para saber exatamente onde a última execução parou — não repita trabalho nem assuma tarefas concluídas sem conferir.

**F-01 · Scaffold do projeto — concluído ✅**

Feito:
- `create-next-app` rodado (Next 16, React 19, TypeScript strict, Tailwind, ESLint) — gerado fora da pasta e movido manualmente, porque o nome da pasta ("Rumvia", com maiúscula) é inválido como nome de pacote npm.
- `pnpm install` rodado direto na pasta de destino (não moveu `node_modules` inteiro — trava ao cruzar fronteira WSL ext4 → `/mnt/c` drvfs).
- Critério de aceite validado: `pnpm dev` sobe e responde 200 · `pnpm build` passa sem erro de tipo.
- Estrutura de pastas do backlog criada (`/src/lib/db`, `/src/lib/sources`, `/src/lib/engine`, `/src/lib/llm`, `/src/jobs`, `/tests`), com `.gitkeep` como placeholder — ainda sem conteúdo, é trabalho de F-02+.
- `git init` feito · primeiro commit `5ad25e8` com o scaffold, config e a estrutura de pastas.
- Decidido por conta própria: `BACKLOG-RUMVIA.md` e `docs/` ficaram de fora desse commit porque a sessão paralela (D-01) estava escrevendo neles ao mesmo tempo — evitar capturar escrita no meio. Ainda não commitados; próxima sessão deve incluí-los num commit separado.

**Em andamento agora: nenhuma tarefa de código.** Próxima da fila é **F-02 · Banco e migrations** (depende de F-01, que está pronto).

**D-01 · Levantamento de fontes — concluído ✅** (rodado em paralelo com F-01, sem conflito de arquivos).

- 22 fontes verificadas com endpoint respondendo (meta era ≥20) nas 4 ATS permitidas (Greenhouse, Lever, Ashby, Workable).
- Entregável: [`docs/fontes.md`](docs/fontes.md) — tabela completa + recomendação das top 5 (Truelogic, CI&T, Encora, VTEX, Workana Premium).
- Pendências conhecidas: Hotmart usa instância `.eu.greenhouse.io` que não respondeu — não conta pra meta, vale retestar depois. Loft/QuintoAndar/Beep Saúde/Warren usam ATS fora da regra (Teamtailor/Gupy/portal próprio) — descartadas.
- **Próximo passo é do Marcus:** H-04 — decidir as 3–5 fontes finais a partir da lista. 3 das 5 recomendadas são staffing/consultoria (não produto próprio); isso está sinalizado no documento para ele julgar.
- Depois de H-04, a fila de código é D-02 (interface JobSource) → D-03 (conector Greenhouse) → D-04 (Lever/Ashby), e essas sim dependem de F-01 estar pronto.

---

## 10. Próxima sessão

Se H-01 já estiver aprovada:

```
Anexe: PRD-RUMVIA-MVP.md + BACKLOG-RUMVIA.md
Diga:  "Execute o bloco 1: F-01 a F-07."
```

Se H-01 ainda não aconteceu, o próximo passo não é uma sessão comigo. São as três conversas.

---

*Backlog vivo. Reavaliar a cada portão de marco.*
