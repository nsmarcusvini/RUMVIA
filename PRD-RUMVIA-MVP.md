# PRD — RUMVIA
### Inteligência de carreira baseada em demanda real de mercado

**Versão:** 1.1 · **Data:** 07/08/2026 · **Autor:** Marcus
**Status:** Draft para validação

---

## 1. Resumo executivo

A RUMVIA compara **o perfil real de um profissional** contra a **demanda real do mercado**, extraída de vagas efetivamente publicadas, e transforma essa diferença em duas coisas: um plano de evolução priorizado por retorno de empregabilidade, e material de candidatura fundamentado em evidência.

A tese central é que o valor não está em gerar currículos — isso é commodity — mas em **saber, com dado, o que separa a pessoa do emprego que ela quer**. Todo o resto do produto é consequência dessa resposta.

O produto atende dois perfis com o mesmo motor:

| | **Buscador** | **Construtor** |
|---|---|---|
| Situação | Quer trocar de emprego | Já empregado, quer evoluir |
| Alvo da comparação | Mercado externo | Próximo cargo (interno ou externo) |
| Dor | Aguda — urgente, diária | Crônica — importante, adiável |
| Entregável central | Match + candidatura | Munição para promoção e salário |
| **Fase** | **v1 (MVP)** | **v2** |

O v1 lança apenas com o Buscador. O modelo de dados já nasce preparado para os dois.

**Escopo do MVP:** uma vertical (DevOps/Platform), um mercado (Brasil, remoto e São Paulo), um idioma (pt-BR) — sobre uma arquitetura projetada desde o dia 1 para receber novas verticais, mercados e idiomas sem reescrita.

---

## 2. O problema

Quatro dores conectadas, hoje resolvidas por quatro ferramentas diferentes que não conversam:

1. **"Onde encontrar vaga boa?"** — os agregadores otimizam para volume, não para adequação. O profissional afoga em vagas irrelevantes e perde as relevantes.
2. **"O que melhorar no meu perfil?"** — a resposta disponível hoje é opinião: listas genéricas de certificações, conselhos de LinkedIn, roadmaps que não sabem nada sobre a pessoa nem sobre o mercado dela.
3. **"Como montar o currículo certo para esta vaga?"** — trabalho manual, repetitivo, e feito no escuro.
4. **"Estou evoluindo ou estagnando?"** — sem referência externa, o profissional empregado só descobre que ficou defasado quando precisa procurar emprego.

O elo perdido entre as quatro é o mesmo: **ninguém tem o dado de o que o mercado realmente está pedindo, agora, para o cargo específico que a pessoa quer.**

### 2.1 Por que agora

Extrair estrutura de texto livre (descrições de vaga) em escala ficou barato o suficiente para viabilizar o produto. Há dois anos, montar o grafo de skills exigiria anotação manual. Hoje custa centavos por vaga e roda uma vez, cacheado.

---

## 3. Posicionamento

> **RUMVIA não escreve seu currículo. Ele te diz o que está faltando — e prova.**

**O que somos:** um sistema de evidência sobre a distância entre o profissional e o objetivo dele.

**O que não somos:** gerador de currículo com IA, catálogo de cursos, job board, rede social profissional.

### 3.1 O diferencial, em uma tela

A diferença entre a RUMVIA e as alternativas cabe em um contraste:

> ❌ **Todo mundo:** "Certificações recomendadas para DevOps: AWS SAA, CKA, Terraform Associate, RHCE."
>
> ✅ **RUMVIA:** "**Terraform** aparece em **68%** das 340 vagas de DevOps pleno no seu filtro nos últimos 30 dias, e em 81% das que pagam acima de R$ 12k. Você não tem. É seu maior gap único. **CKA** aparece em 11% — não é prioridade agora. Fechar o gap de Terraform eleva seu match médio de **54% → 71%**. Estimativa: 3 a 5 semanas no seu ritmo declarado. *(ver as 231 vagas)*"

Todo número no produto é clicável e leva à evidência que o gerou. Isso é regra de produto, não detalhe de implementação — ver §4.

### 3.2 Concorrência

| Player | O que faz bem | Onde deixa espaço |
|---|---|---|
| Teal, Huntr, Simplify | Tracker de candidatura, autofill | Não dizem o que estudar; sem dado de mercado agregado |
| Jobscan | Match currículo↔vaga por keyword | Uma vaga por vez; não vira plano de evolução |
| Job.ia, SuaVagAI, Emprega.AI (BR) | Currículo em pt-BR, ATS | Geradores — sem camada de inteligência de mercado |
| roadmap.sh, DIO, Alura | Trilhas de conteúdo | Genéricas — não sabem nada sobre a pessoa nem sobre a demanda local |

**Ninguém no Brasil está cruzando demanda real de vagas com perfil individual.** Essa é a janela.

---

## 4. Pilar de experiência

> Requisito do produto: a carreira da pessoa está em jogo. A experiência precisa refletir isso em cada decisão.

Isto não é seção de design — é restrição de produto. Nove princípios, cada um com consequência concreta:

**1. Tom de consultor sênior, não de aplicativo animado.**
Sem confete, sem badges, sem streaks, sem mascote. A pessoa pode estar desempregada e assustada. Gamificação infantil nesse contexto é desrespeito. Referência de tom: um mentor experiente que gosta dela e não tem tempo a perder.

**2. Honestidade calibrada — inclusive quando dói.**
O produto precisa ser capaz de dizer *"sua meta de sair de júnior para pleno-sênior em 6 meses estudando 4h por semana é irrealista; com esse ritmo, o dado aponta 14 meses. Quer ajustar a meta ou o ritmo?"* A maioria dos apps mente por educação. A honestidade é a fonte da confiança — e a confiança é o produto.

**3. Nenhum número sem evidência atrás.**
Todo score, percentual e recomendação é clicável e abre as vagas concretas que o produziram. Um match de 54% que a pessoa não consegue auditar é indistinguível de chute.

**4. O momento "isso foi feito para mim" acontece antes de 5 minutos.**
O onboarding não é um formulário de 40 campos. É upload de currículo (ou LinkedIn) + 3 perguntas sobre a meta. O output imediato é o **Diagnóstico** — um documento que parece relatório de consultoria feito sob medida, não um dashboard genérico com widgets.

**5. Zero ansiedade fabricada.**
Sem contagem regressiva, sem "23 pessoas já se candidataram", sem badge vermelho de urgência, sem notificação que sugere que a pessoa está ficando para trás. O mercado já é ansioso o bastante.

**6. Ritmo semanal, não diário.**
Carreira não muda em 24 horas. O loop de engajamento é um **check-in semanal** de 5 minutos — o que mudou no mercado, o que você avançou, o que fazer nesta semana. Notificação diária aqui é fadiga garantida e churn.

**7. Densidade calma.**
Tipografia séria, muito espaço em branco, uma decisão por tela. O produto lida com informação densa; a resposta não é comprimir tudo em uma dashboard, é sequenciar.

**8. A voz do usuário, não a voz da IA.**
Currículo que soa como ChatGPT é rejeitado por recrutador e humilha quem enviou. O produto captura amostras de escrita da pessoa no onboarding e gera conquistas **na voz dela**. Toda geração é editável, com diff visível do que a IA mudou — ela nunca sobrescreve texto humano em silêncio.

**9. Privacidade visível e reversível.**
Dado de carreira é íntimo — salário, insatisfação com o emprego atual, candidaturas em sigilo. Exportar tudo e apagar tudo são ações de dois cliques, visíveis, não escondidas no rodapé das configurações. Ver §14.2.

### 4.1 Exclusividade

"Único e exclusivo" se manifesta de três formas, em ordem de importância:

- **Derivação, não template.** Nenhuma tela de plano é preenchida a partir de um roteiro pré-escrito. Todo item vem do dado daquela pessoa cruzado com aquele recorte de mercado. Duas pessoas com a mesma meta e perfis diferentes veem planos diferentes.
- **Lançamento por convite.** Waitlist com onboarding assistido nas primeiras semanas. Isso não é marketing — é controle de qualidade do dado e do custo, e gera a base de casos que vira prova social.
- **Artefatos que a pessoa quer guardar.** O Diagnóstico e o relatório de progresso trimestral são PDFs bem feitos que a pessoa salva e eventualmente mostra para o gestor. Produto que gera artefato guardável tem retenção estrutural.

---

## 5. Escopo do MVP

### 5.1 Dentro

| # | Módulo | Descrição |
|---|---|---|
| M1 | Onboarding e Meta | Importa perfil, captura meta concreta, gera o Diagnóstico |
| M2 | Ingestão de vagas | Coleta e normaliza vagas de fontes legítimas |
| M3 | Extração de skills | Transforma texto de vaga em grafo de skills estruturado |
| M4 | Gap analysis | Compara perfil × demanda e produz o match score auditável |
| M5 | Plano de evolução | Ordena os gaps por ROI de empregabilidade |
| M6 | Feed de vagas | Vagas ordenadas por adequação real, não por recência |
| M7 | Gerador de currículo | Currículo por vaga, na voz do usuário, fundamentado no gap |
| M8 | Check-in semanal | O loop de retenção |

### 5.2 Fora — explicitamente

Cortado do v1 por decisão, não por esquecimento:

- ❌ **Catálogo curado de cursos.** Vira trabalho manual e apodrece em 3 meses. O valor está em saber *o que* estudar; o *onde* é busca dinâmica na tela do gap.
- ❌ **Cover letter.** Baixo impacto real no Brasil. v2.
- ❌ **Backend e Frontend.** Uma vertical só. Ver §5.3.
- ❌ **Tracker de candidatura (kanban).** É o que todo concorrente já faz e não é nosso diferencial. Entra no v1.5 se os usuários pedirem.
- ❌ **Modo Construtor.** v2 — ver §7.
- ❌ **Extensão de navegador / autofill.** v2.
- ❌ **App mobile.** Web responsivo resolve.
- ❌ **Simulação de entrevista.** v3.

### 5.3 Por que DevOps/Platform primeiro

- Vocabulário de vaga excepcionalmente padronizado (Kubernetes, Terraform, ArgoCD, Prometheus) — a extração de skills fica precisa com esforço baixo.
- Skills objetivamente verificáveis, com certificações reconhecidas e projetos demonstráveis.
- Público com alto poder aquisitivo e cultura de pagar por ferramenta.
- Faixa salarial pública e discutida abertamente — facilita o benchmark.
- **Marcus tem o domínio.** Você consegue julgar se o output está certo ou errado, e isso é decisivo na fase de calibração.

---

## 6. Jornada do usuário — v1

```
DESCOBERTA          Landing com uma promessa: "Descubra o que separa você
                    da vaga que você quer. Com dado, não com achismo."
                        ↓
ONBOARDING          Upload do currículo (PDF) ou LinkedIn
(< 5 min)           → 3 perguntas de meta: cargo-alvo, modalidade/local, prazo
                    → Confirmação do perfil extraído (edição inline)
                    → Amostra de escrita: "descreva em 3 linhas algo que
                      você entregou e tem orgulho" (captura de voz — §4.8)
                        ↓
⭐ DIAGNÓSTICO      O momento decisivo do produto.
                    "Analisamos 340 vagas que batem com sua meta.
                     Seu match médio hoje: 54%.
                     Seus 3 maiores gaps: Terraform, observabilidade, IaC em escala.
                     Fechando os dois primeiros: 54% → 71%.
                     11 vagas abertas já batem com seu perfil atual."
                        ↓
        ┌───────────────┴───────────────┐
        ↓                               ↓
PLANO DE EVOLUÇÃO               FEED DE VAGAS
"O que estudar" +                Ordenado por match, com o
"O que comprovar" (§9.2)         gap explícito em cada vaga
ordenados por ROI, com                  ↓
evidência e esforço
        ↓                        GERADOR DE CURRÍCULO
        └───────────────┬───────────────┘
                        ↓
CHECK-IN SEMANAL    5 min. O que mudou no mercado, o que você avançou,
(o loop)            o que fazer nesta semana. Recalcula o match.
```

**A tela do Diagnóstico é o produto.** Se ela não provocar reação forte, nada depois importa. Ela deve ser prototipada e testada com usuários reais **antes** de qualquer backend ser escrito.

---

## 7. Os dois perfis — arquitetura de um motor, dois modos

### 7.1 O princípio

Buscador e Construtor **não são dois produtos**. São o mesmo motor de gap analysis apontado para alvos diferentes. O que muda é a definição do alvo e a apresentação; o núcleo (§9) é idêntico.

```
                    ┌─────────────────────────────┐
                    │   MOTOR DE GAP ANALYSIS     │
                    │  perfil × demanda → gaps    │
                    │      (§9 — compartilhado)   │
                    └──────────────┬──────────────┘
                    ┌──────────────┴──────────────┐
                    ↓                             ↓
        ┌───────────────────┐        ┌────────────────────────┐
        │  MODO BUSCADOR    │        │   MODO CONSTRUTOR      │
        │       (v1)        │        │        (v2)            │
        ├───────────────────┤        ├────────────────────────┤
        │ Alvo: mercado     │        │ Alvo: próximo cargo    │
        │ externo           │        │                        │
        │ Saída: match,     │        │ Saída: dossiê de       │
        │ feed, currículo   │        │ promoção, benchmark    │
        │                   │        │ salarial, PDI pessoal  │
        └───────────────────┘        └────────────────────────┘
```

### 7.2 Modo Construtor — o que realmente entrega (v2)

O erro a evitar: enquadrar isso como "PDI". PDI é artefato corporativo que o RH já obriga a pessoa a preencher e que ela associa a burocracia. **O Construtor entrega munição, não dever de casa.**

Funcionalidades, em ordem de valor percebido:

**a) Benchmark salarial com evidência** — o gancho.
> "Vagas com seu stack, sua senioridade e sua região nos últimos 90 dias pagam mediana de **R$ 14.200**. Sua faixa declarada está **18% abaixo**. *(ver as 87 vagas)*"

**b) Dossiê de promoção** — o artefato guardável.
Documento que a pessoa leva para o 1:1 com o gestor: o que ela entregou no período, como isso se traduz em competências, o que o mercado paga por esse perfil, e o que ainda falta para o próximo nível — com fonte.

**c) Radar de defasagem** — o alerta que ninguém mais dá.
> "Nos últimos 6 meses, **OpenTelemetry** passou de 12% para 34% das vagas de DevOps sênior. Você não tem. É a skill que mais cresceu no seu recorte."

Este é o argumento de renovação mais forte do produto inteiro: a pessoa empregada não tem nenhuma outra forma de saber que está ficando obsoleta.

**d) PDI pessoal** — a trilha, derivada de (a), (b) e (c). Não é o produto, é a consequência dele.

### 7.3 Por que o Construtor não entra no v1

- Dor crônica não valida produto. Só a dor aguda prova que o motor funciona e que alguém paga.
- Duas propostas de valor na mesma landing page = nenhuma proposta de valor.
- O Construtor **depende** de dado histórico acumulado (o radar de defasagem precisa de série temporal de 6 meses). Você não tem esse dado no dia 1. Ele se constrói sozinho enquanto o v1 roda.

**Consequência de projeto:** o modelo de dados (§10) já contempla `career_target.type` e séries temporais de skill desde o v1, mesmo sem UI. Não custa quase nada agora e evita migração dolorosa depois.

### 7.4 Métricas de progresso e benchmark

Sobre "separar as métricas de todos os usuários em que eles vêm melhorando" — duas coisas distintas:

**✅ Analytics interno de coorte — construir desde o v1.**
Acompanhar por coorte: evolução do match score, gaps fechados, tempo até primeira entrevista, tempo até contratação. Isto é (a) como você sabe se o produto funciona, (b) sua prova social — *"usuários que fecharam 2 gaps aumentaram a taxa de resposta em X%"* — e (c) o ativo que vende para bootcamps e escolas no B2B.

**✅ Benchmark anônimo e agregado — no produto.**
> "Devs com perfil semelhante ao seu levaram em média **11 semanas** para fechar este gap."

Referência externa reduz ansiedade e calibra expectativa. Exige mínimo de 20 perfis na coorte para exibir (evita reidentificação — §14.2).

**❌ Ranking ou comparação nominal entre usuários — não fazer.**
Colocar carreiras em placar gera inveja e ansiedade, e contradiz frontalmente §4.5. Não há versão saudável disso. A linha é: **comparar com uma distribuição, nunca com uma pessoa.**

---

## 8. Ingestão de vagas — o gargalo real

> Esta é a parte difícil e a que define se o produto existe. Um gerador de currículo bonito sobre dado ruim não vale nada. Ataque isto na semana 1.

### 8.1 Princípio

**Não construir o negócio sobre scraping de LinkedIn ou Gupy.** Viola os termos de uso, quebra com frequência, e inviabiliza qualquer conversa de investimento ou parceria. Não é conservadorismo — é que o risco recai exatamente sobre o ativo central da empresa.

### 8.2 Fontes, em ordem de prioridade

| Prioridade | Fonte | Como | Volume est. (DevOps BR) |
|---|---|---|---|
| 1 | **Job boards de ATS** — Greenhouse, Lever, Ashby, Workable | Endpoints públicos e documentados por empresa. Legítimo e estável. | Alto — cobre boa parte das techs |
| 2 | **Páginas de carreira públicas** | Coleta respeitando `robots.txt`, rate limit conservador, User-Agent identificado | Médio |
| 3 | **Feeds e APIs de agregadores** | Onde houver API oficial ou feed publicado | Médio |
| 4 | **Parcerias diretas** | Empresas e comunidades que *querem* ser encontradas | Baixo no início, alto valor |
| 5 | **Submissão pela comunidade** | Usuário cola uma URL de vaga; o sistema processa | Cauda longa |

**Meta do v1: 300–500 vagas ativas no recorte DevOps BR.** É suficiente para significância estatística no cálculo de frequência de skill. Não precisa de dezenas de milhares.

### 8.3 Arquitetura de conectores

Cada fonte implementa uma interface comum. Adicionar fonte ou país = adicionar um conector, sem tocar no núcleo.

```ts
interface JobSource {
  id: string;
  market: MarketCode;              // 'BR' | 'PT' | 'US' | ...
  legalBasis: 'public_api' | 'partnership' | 'user_submitted';
  fetch(since: Date): AsyncIterable<RawJob>;
  healthCheck(): Promise<SourceHealth>;
}
```

**Deduplicação:** a mesma vaga aparece em várias fontes. Chave composta `(empresa_normalizada, título_normalizado, região)` + similaridade de embedding do corpo > 0.92. Vaga duplicada inflaciona artificialmente a frequência de skill e corrompe todo o cálculo — é o bug mais caro possível neste produto.

**Expiração:** vaga sem confirmação por 45 dias sai da janela de análise mas permanece no histórico (alimenta a série temporal do Radar de Defasagem, §7.2c).

---

## 9. O motor — especificação do algoritmo

### 9.1 Extração de skills (híbrido, por custo e precisão)

Três camadas, nesta ordem:

**Camada 1 — Dicionário canônico (determinístico, custo zero).**
Casamento por aliases contra a taxonomia. `K8s`, `k8s`, `Kubernetes`, `kubernets` (typo comum) → `skill:kubernetes`. Resolve ~80% dos casos, é instantâneo e auditável.

**Camada 2 — LLM (uma vez por vaga, cacheado).**
Faz o que o dicionário não faz:
- classifica cada skill como **obrigatória** vs. **desejável** (crítico — ver §9.2)
- normaliza senioridade a partir do texto, não do título (títulos mentem)
- extrai faixa salarial quando presente
- identifica skills fora do dicionário → fila de curadoria

**Camada 3 — Curadoria humana (semanal, ~30 min).**
Skills novas com frequência acima do limiar entram na taxonomia canônica. Skills espúrias são descartadas. Isto mantém a qualidade e é o que impede o grafo de degradar.

Custo: ~R$ 0,02 por vaga, uma única vez. 5.000 vagas/mês ≈ **R$ 100/mês**. Irrelevante.

### 9.2 Cálculo do match score

Dado uma meta `M` e o conjunto `J` de vagas ativas que a satisfazem:

**Passo 1 — Peso de cada skill.** Skill obrigatória pesa muito mais que desejável:

```
f_req(s)  = |{j ∈ J : s é obrigatória em j}| / |J|
f_nice(s) = |{j ∈ J : s é desejável   em j}| / |J|

w(s) = f_req(s) + 0.35 · f_nice(s)
```

**Passo 2 — Cobertura do usuário.** Nível declarado (0–4) contra o nível esperado pelo mercado, modulado pela força da evidência:

```
cobertura(s) = min(1, nivel_usuario(s) / nivel_esperado(s)) · confianca(s)

confianca(s) ∈ [0.5, 1.0]  — depende da evidência:
  auto-declarado sem evidência ....... 0.50
  + experiência profissional ......... 0.80
  + projeto público verificável ...... 0.90
  + certificação válida .............. 1.00
```

O fator de confiança é o que impede o score de virar autoavaliação inflada — problema que destrói produtos deste tipo.

**Passo 3 — Score:**

```
match_score = Σ w(s) · cobertura(s)  /  Σ w(s)          → [0, 1]
```

**Passo 4 — Classificação do gap.**

Um erro fácil aqui destrói as recomendações: tratar "não sei fazer" e "sei fazer mas não consigo provar" como o mesmo gap. São problemas diferentes com soluções diferentes — um se resolve estudando, o outro tirando certificação ou publicando projeto. Por isso a cobertura é decomposta:

```
gap de APRENDER   → nivel_usuario(s) < nivel_esperado(s)
                    esforço = base_effort(s) · (1 − nivel_usuario/nivel_esperado)

gap de COMPROVAR  → nível ok, mas confianca(s) < 1.0
                    esforço = custo fixo (certificação ou projeto público) ≈ 20h
```

O Plano de Evolução mostra as duas listas **separadas**: *"O que estudar"* e *"O que comprovar"*. Isso é bom produto além de bom algoritmo — a segunda lista costuma conter vitórias rápidas que o profissional não enxerga sozinho, porque ele já tem a competência e só não está sendo creditado por ela.

**Passo 5 — Priorização.**

```
impacto(s) = w(s) · (1 − cobertura(s))       quanto se ganha ao fechar
ROI(s)     = impacto(s) / esforço(s)         retorno por hora investida
```

Duas perguntas diferentes, dois lugares diferentes no produto:

| Pergunta | Ordenação | Onde aparece |
|---|---|---|
| "Qual é a coisa que mais me trava?" | **maior impacto** | Manchete do Diagnóstico |
| "Por onde eu começo na segunda-feira?" | **maior ROI** | Plano de Evolução |

Ordenar o plano por ROI é o que o torna executável em vez de intimidador — a diferença entre "estude estas 14 coisas" e "estas 3, nesta ordem, e aqui está o porquê". Mas o gap de maior impacto precisa aparecer com destaque próprio no Diagnóstico mesmo quando é caro: ele costuma ser justamente a skill que a pessoa vem evitando, e o produto perde a autoridade se não a nomear.

> ⚠️ **Nota de calibração (validado numericamente).** Sem a separação do Passo 4, o ROI premia skills que o usuário já quase domina — o esforço restante é minúsculo, então o ROI explode e o plano recomenda "melhorar Docker" em vez de "aprender Terraform". Em simulação com perfil DevOps sintético, Terraform tinha impacto **2,1× maior** que qualquer outro gap e ainda assim caía para 4º lugar na ordenação por ROI puro. Daí a separação em duas listas e a manchete por impacto.

**Passo 6 — Piso de exibição.** Gaps com `impacto < 0.05` não entram no plano, independentemente do ROI. São ruído e diluem a atenção.

**Passo 7 — Simulação.** Para qualquer subconjunto de gaps, recalcular o score projetado. É o que alimenta a frase *"fechando esses dois: 54% → 71%"* — e é a mecânica mais viciante do produto, porque converte estudo em número que se move.

### 9.3 Calibração e honestidade (§4.2 na prática)

O prazo declarado pela pessoa é confrontado com o esforço estimado e o ritmo semanal declarado:

```
semanas_necessarias = Σ esforço(gaps do plano) / horas_por_semana

se semanas_necessarias > prazo_declarado · 1.3:
    → o produto diz isso, com número, e oferece três saídas:
      (a) ajustar a meta   (b) aumentar o ritmo   (c) estender o prazo
```

Nenhum concorrente faz isso porque é desconfortável. É exatamente por isso que gera confiança.

### 9.4 Geração de currículo

O currículo **não** é gerado do zero. Ele é montado a partir de:

1. As **key achievements** do usuário, escritas por ele e refinadas com ajuda estruturada (método: contexto → ação → resultado quantificado). O sistema pergunta *"qual foi o número?"* até obter um.
2. Seleção e ordenação por **relevância para a vaga-alvo** — o motor de gap decide o que sobe e o que desce.
3. Vocabulário alinhado ao anúncio, sem keyword stuffing (isso é penalizado por ATS moderno e por recrutador humano).
4. Passagem final de **voz**: reescreve no registro capturado no onboarding (§4.8).
5. Formato por mercado: pt-BR sem foto, sem CPF, sem estado civil — configurável por `market` (§11).

Toda alteração da IA aparece como diff. A pessoa aceita ou rejeita item a item. O sistema nunca sobrescreve texto humano em silêncio.

---

## 10. Modelo de dados

Desenhado para expansão desde o v1. Dimensões que mudam com a escala — mercado, idioma, vertical, fonte — são **dados**, nunca código.

```sql
-- ══════════ DIMENSÕES DE EXPANSÃO (§11) ══════════

market            (code PK, name, currency, locale,
                   resume_format, salary_period, active)
                   -- 'BR','pt-BR','BRL','no_photo','monthly'

track             (id PK, slug, name_i18n JSONB, market_code FK, active)
                   -- 'devops' no v1; backend/frontend/data são LINHAS, não deploys

skill             (id PK, canonical_name, category, aliases_i18n JSONB,
                   base_effort_hours, parent_id FK)
                   -- taxonomia canônica, independente de idioma

-- ══════════ DEMANDA (mercado) ══════════

job_source        (id PK, name, market_code FK, legal_basis, adapter_key,
                   health_status, last_run_at)

job               (id PK, source_id FK, external_id, company_id FK,
                   title_raw, title_normalized, track_id FK,
                   seniority,               -- normalizada do corpo, não do título
                   modality,                -- remote | hybrid | onsite
                   region, market_code FK,
                   salary_min, salary_max, currency, salary_period,
                   description_raw, embedding VECTOR(1536),
                   dedup_hash, posted_at, expires_at, last_seen_at)

job_skill         (job_id FK, skill_id FK,
                   requirement,             -- required | preferred  ← peso do §9.2
                   level_expected,          -- 0..4
                   extraction_method,       -- dictionary | llm | curated
                   confidence)

skill_demand_snapshot                       -- série temporal → Radar (§7.2c)
                  (track_id FK, market_code FK, region, seniority,
                   skill_id FK, period_start,
                   freq_required, freq_preferred, job_count,
                   salary_p25, salary_p50, salary_p75)

-- ══════════ OFERTA (usuário) ══════════

user_profile      (id PK, user_id FK, market_code FK, locale,
                   headline, years_experience, current_track_id FK,
                   writing_sample,          -- captura de voz (§4.8)
                   voice_profile JSONB)

user_skill        (user_id FK, skill_id FK,
                   level,                   -- 0..4 auto-declarado
                   evidence_type,           -- declared|experience|project|certification
                   evidence_url, verified_at,
                   confidence)              -- derivada → §9.2 passo 2

user_experience   (id PK, user_id FK, company, role, start, end, description)

key_achievement   (id PK, user_id FK, experience_id FK,
                   context, action, result_metric,   -- método C-A-R
                   skill_ids UUID[], user_edited BOOLEAN)

career_target     (id PK, user_id FK,
                   type,                    -- 'job_search' (v1) | 'internal_growth' (v2)
                   track_id FK, seniority_target, market_code FK,
                   region, modality, salary_target,
                   deadline, hours_per_week,
                   is_realistic, realism_note)        -- §9.3

-- ══════════ ANÁLISE ══════════

gap_analysis      (id PK, user_id FK, target_id FK, computed_at,
                   match_score, job_pool_size, snapshot JSONB)

gap_item          (analysis_id FK, skill_id FK,
                   gap_type,                -- 'learn' | 'prove'   ← §9.2 passo 4
                   weight,
                   level_coverage,          -- componentes separados da cobertura:
                   confidence,              -- necessário para classificar o gap_type
                   impact, effort_hours, roi,
                   rank_by_roi, rank_by_impact)

user_progress     (user_id FK, recorded_at, match_score,
                   gaps_closed, applications_sent, responses_received,
                   interviews)              -- alimenta coorte + benchmark (§7.4)

-- ══════════ CANDIDATURA ══════════

application       (id PK, user_id FK, job_id FK, resume_version_id FK,
                   status, applied_at, first_response_at, interview_at)
                   -- minimalista no v1: existe só para medir a North Star (§12)

resume_version    (id PK, user_id FK, job_id FK, content JSONB,
                   ai_diff JSONB, accepted_at)
```

**Índices críticos:** `job(track_id, market_code, seniority, posted_at DESC)` para o cálculo de frequência; `job(dedup_hash)` único; `skill_demand_snapshot(track_id, market_code, skill_id, period_start)`.

---

## 11. Arquitetura expansível

> Requisito: "inicialmente Brasil, mas crie uma estrutura expansível."

Quatro dimensões de expansão. Todas resolvidas por dado, nenhuma por reescrita:

| Dimensão | Como expande | Custo de adicionar |
|---|---|---|
| **Mercado** (BR → PT, US, LATAM) | Nova linha em `market` + conectores de fonte daquele país | Dias |
| **Vertical** (DevOps → Backend, Frontend, Data) | Nova linha em `track` + seed de skills + curadoria | Dias |
| **Idioma** | Campos `_i18n JSONB` já existem; skills são **IDs canônicos**, não strings | Horas |
| **Fonte de vagas** | Novo adapter implementando `JobSource` (§8.3) | Horas |

### 11.1 Regras que preservam a expansibilidade

Cinco invariantes. Violar qualquer uma delas custa uma migração dolorosa depois:

1. **Skill é ID canônico, nunca string.** `skill:kubernetes` — os rótulos em pt-BR e en-US são aliases. Sem isso, expandir de idioma exige reprocessar toda a base.
2. **Nada de `if (track === 'devops')` no código.** Comportamento por vertical vive em `track.config`.
3. **Toda consulta ao pool de vagas é filtrada por `market_code`.** Sempre, desde a primeira query. É o erro mais fácil de cometer e o mais caro de corrigir.
4. **Dinheiro sempre com moeda e período.** `salary_min` sem `currency` e `salary_period` é bug esperando acontecer — Brasil pensa em mensal, EUA em anual.
5. **Formato de currículo é config de `market`, não hardcode.** Foto, CPF, estado civil, ordem das seções, extensão esperada.

### 11.2 Stack sugerida

Escolhas otimizadas para velocidade de um time pequeno, sem dívida arquitetural séria:

- **Next.js (App Router) + TypeScript** — front e API no mesmo repo
- **PostgreSQL + pgvector** — relacional e busca vetorial no mesmo banco; não introduza vector DB dedicado neste volume
- **Fila:** pg-boss (Postgres) ou Inngest — ingestão e extração são assíncronas
- **LLM:** provider abstraído atrás de uma interface; extração e geração são chamadas distintas com modelos possivelmente diferentes (extração pode usar modelo mais barato)
- **Auth:** Clerk ou Supabase Auth
- **Hospedagem:** Vercel + Neon/Supabase
- **Analytics:** PostHog — funil de onboarding e coorte de progresso desde o dia 1

Deliberadamente ausentes: microserviços, Kubernetes, event sourcing, GraphQL. Nada disso resolve um problema que você tem.

---

## 12. Métricas

### 12.1 North Star

> **Taxa de resposta por candidatura** dos usuários da RUMVIA, comparada à baseline auto-reportada antes do produto.

É a única métrica que prova que o produto funciona. Não meça "currículos gerados" — isso mede uso, não valor, e leva o time a otimizar a coisa errada.

### 12.2 Métricas de suporte

**Ativação**
- % que completa o onboarding e vê o Diagnóstico — **meta > 70%**
- Tempo até o Diagnóstico — **meta < 5 min** (§4.4)
- % que retorna dentro de 7 dias após o Diagnóstico — **meta > 45%**

**Engajamento**
- Adesão ao check-in semanal — **meta > 35%** dos ativos
- Gaps fechados por usuário por mês
- Delta de match score em 60 dias — **meta: +8 pontos**

**Qualidade do motor** (interna, mas existencial)
- Precisão da extração de skills — amostra de 50 vagas revisada por semana — **meta > 90%**
- Taxa de duplicata que passou pela dedup — **meta < 2%**
- % de recomendações marcadas como "não faz sentido" pelo usuário — **meta < 10%**

**Negócio**
- Conversão trial → pago
- Churn mensal — o número que decide se o Construtor (§7.2) é prioridade
- CAC por canal

### 12.3 Coorte de progresso (§7.4)

Painel interno acompanhando, por coorte de entrada: evolução do match, gaps fechados, tempo até primeira entrevista, tempo até contratação. Este painel é simultaneamente o instrumento de produto, a prova social do marketing e o material de venda B2B.

---

## 13. Economia

### 13.1 Custos variáveis (estimativa)

| Item | Custo | Observação |
|---|---|---|
| Extração de skills | ~R$ 0,02/vaga, uma vez | 5.000 vagas/mês ≈ **R$ 100** |
| Geração de currículo | ~R$ 0,15/geração | 3/mês/usuário ≈ **R$ 0,45/usuário** |
| Infra (até ~1.000 usuários) | **R$ 400–800/mês** | Vercel + Neon + filas |

**Custo marginal por usuário ativo: abaixo de R$ 2/mês.** A economia unitária é confortável — o risco do negócio é aquisição e churn, não custo.

### 13.2 Precificação (hipótese a validar)

| Plano | Preço | Contém |
|---|---|---|
| **Diagnóstico** | Grátis | Análise completa, match score, top 3 gaps. Sem plano detalhado, sem gerador. |
| **Busca** | R$ 49/mês | Tudo do v1, ilimitado |
| **Carreira** (v2) | R$ 29/mês anual | Modo Construtor — radar, benchmark, dossiê |

O Diagnóstico gratuito é a estratégia de aquisição inteira: ele é forte o bastante para ser compartilhado espontaneamente, e é o que converte. Não esconda o valor atrás do paywall — esconda a **ação**.

O plano Carreira é deliberadamente barato e anual: ele existe para capturar o usuário que foi contratado, no momento exato em que ele cancelaria (§7.1).

### 13.3 O caminho B2B

O mesmo motor vale mais vendido para quem precisa **provar empregabilidade**:

- **Bootcamps e escolas de tecnologia** — a dor nº 1 deles é demonstrar resultado de colocação. A RUMVIA mede isso e ainda orienta o currículo do curso pela demanda real.
- **Comunidades de dev** — benefício de membro.
- **RHs com desenvolvimento interno** — o Construtor vendido como ferramenta de retenção.

O B2C valida e gera prova. **O B2B paga a conta.** Mas B2B só depois de 3–6 meses de dado de coorte — antes disso você não tem o que vender.

---

## 14. Riscos

| Risco | Sev. | Mitigação |
|---|---|---|
| **Fonte de vagas insuficiente ou frágil** | 🔴 Alta | Múltiplas fontes desde a semana 1; nunca depender de uma; monitor de saúde por conector; submissão pela comunidade como rede |
| **Extração de skills imprecisa** | 🔴 Alta | Híbrido dicionário+LLM; revisão semanal de amostra; feedback do usuário em cada recomendação |
| **Duplicatas corrompendo a frequência** | 🔴 Alta | Dedup por hash + similaridade de embedding; alerta se taxa > 2% |
| **Churn pós-contratação** | 🟡 Média | Modo Construtor (v2); plano anual barato; artefatos guardáveis |
| **Aquisição cara** | 🟡 Média | Diagnóstico gratuito compartilhável; conteúdo com o próprio dado ("o que o mercado DevOps BR pediu em julho") — este relatório mensal é marketing que só você consegue fazer |
| **Autoavaliação inflada** | 🟡 Média | Fator de confiança por evidência (§9.2) |
| **LGPD** | 🟡 Média | §14.2 |
| **Concorrente global entra no Brasil** | 🟢 Baixa | Vantagem local: fontes, vocabulário, formato de currículo, faixa salarial em BRL |

### 14.1 Nota sobre termos de uso

Scraping de LinkedIn e de plataformas fechadas está **fora**, por decisão de arquitetura (§8.1). Toda fonte carrega `legal_basis` explícito no banco — se um dia alguém perguntar de onde vem o dado, a resposta está em uma query.

### 14.2 LGPD

Dados de carreira são sensíveis na prática, mesmo quando não são "sensíveis" na letra da lei: salário, insatisfação com o emprego atual, candidaturas em sigilo.

- Base legal: consentimento explícito e granular, separado por finalidade
- Exportar tudo e apagar tudo em 2 cliques, visíveis (§4.9)
- Currículo e histórico criptografados em repouso
- **Nada é compartilhado com empresas.** Não vendemos candidato — este é um compromisso de posicionamento, não só de compliance, e deve estar escrito na landing page
- Benchmark de coorte só com n ≥ 20 e agregação irreversível
- Retenção: 24 meses de inatividade → anonimização automática

---

## 15. Roadmap

### Semana 0 — Validação manual (antes de qualquer código)

> Não pule. Se falhar aqui, o produto está errado e você economizou 8 semanas.

1. Colete 30 vagas de DevOps na mão. Extraia as skills manualmente em uma planilha.
2. Calcule frequência e produza o Diagnóstico de 3 devs reais, à mão.
3. Mostre para eles. **Critério de aprovação: reação de surpresa genuína** — "cara, era isso que eu precisava saber". Educado e morno = tese errada.
4. Pergunte quanto pagariam. Depois pergunte se pagariam agora.

### Semanas 1–2 — Fundação de dados
Schema (§10). 2 conectores de ATS. Pipeline de ingestão + dedup. Taxonomia seed de ~150 skills DevOps. Extração híbrida. **Marco: 300 vagas ativas com skills extraídas e precisão > 85% em amostra.**

### Semanas 3–4 — Motor
Perfil e importação de currículo. Match score (§9.2). Priorização por ROI. Calibração de realismo (§9.3). **Marco: gerar o Diagnóstico de 5 perfis reais e considerar o output defensável.**

### Semanas 5–6 — Experiência
Onboarding < 5 min. **Tela do Diagnóstico** — o maior investimento de design do projeto. Plano de Evolução com evidência clicável. Feed de vagas por match. **Marco: 10 usuários completam o onboarding sem assistência.**

### Semanas 7–8 — Candidatura e loop
Key achievements com método C-A-R. Gerador de currículo com voz e diff. Check-in semanal. Instrumentação PostHog. **Marco: 20 usuários beta ativos; primeira candidatura enviada com currículo da RUMVIA.**

### Pós-MVP
**v1.5** (mês 3–4) — cover letter, tracker de candidatura, segunda vertical (Backend), relatório mensal público de mercado
**v2** (mês 5–7) — Modo Construtor completo; requer 6 meses de série temporal
**v3** (mês 8+) — expansão de mercado, B2B, simulação de entrevista

---

## 16. Critérios de sucesso do MVP

O MVP é bem-sucedido se, em 90 dias:

- [ ] 200+ Diagnósticos gerados
- [ ] Ativação > 70%
- [ ] 30+ assinantes pagantes
- [ ] Retorno em 7 dias > 45%
- [ ] Precisão de extração > 90%
- [ ] **10+ usuários relatando entrevista ou contratação atribuída ao produto**
- [ ] Delta médio de match em 60 dias: +8 pontos

O penúltimo item é o único que importa de verdade. Os outros são instrumentação.

---

## 17. Perguntas em aberto

1. **Registro do nome.** RUMVIA definido. Pendente: verificar `rumvia.com.br` e `rumvia.com`, registrar handles sociais e fazer busca de marca no INPI antes de investir em identidade visual.
2. **Nível auto-declarado é o suficiente?** Fator de confiança mitiga, mas um teste rápido de validação por skill aumentaria muito a precisão do score. Custo: atrito no onboarding, que contradiz §4.4. Testar no beta.
3. **Escopo de senioridade no v1.** Restringir a júnior→pleno reduz o pool de vagas necessário e concentra a dor. Recomendação: começar restrito.
4. **Modalidade.** "Remoto Brasil" tem pool maior e concorrência maior; "São Paulo presencial/híbrido" tem menos ruído. Recomendação: remoto, pelo volume.
5. **Importação do LinkedIn.** Sem API pública para isso. Upload de PDF exportado é a via realista no v1 — validar se o atrito é aceitável.
6. **Gate do Diagnóstico.** Exigir cadastro antes ou depois de mostrar o resultado? Depois aumenta conversão de topo; antes captura lead. Testar A/B.

---

*Documento vivo. Revisar ao fim de cada marco do roadmap.*
