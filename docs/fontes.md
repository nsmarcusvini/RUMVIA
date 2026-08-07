# D-01 · Levantamento de fontes

**Status:** candidatas mapeadas e endpoints verificados. Decisão final de quais entram no produto é do Marcus (H-04 do backlog) — este documento só recomenda.

**Regra aplicada:** só ATS com API pública sem login/scraping de HTML (Greenhouse, Lever, Ashby, Workable). Nada de LinkedIn ou plataforma fechada, conforme PRD §8.1.

**Metodologia:** busca web por empresas brasileiras com board público nessas 4 ATS + verificação direta de cada endpoint via `curl` (não WebFetch, para pegar o JSON cru e contar vagas de verdade). "Volume DevOps-relevante" = título contém devops/sre/platform/infra/kubernetes/cloud/plataforma — é um proxy grosseiro por título, a extração real (D-06/D-07) vai ser mais precisa. Contagens são um snapshot de 07/08/2026 e vão mudar; o que importa aqui é o endpoint responder de forma estável, não o número exato.

## Fontes verificadas (22)

| Empresa | ATS | Endpoint | Formato | Vagas totais | Vagas DevOps/SRE/Platform (proxy) | robots.txt / termos | Status |
|---|---|---|---|---|---|---|---|
| BEES Brasil (ABInBev) | Greenhouse | `boards-api.greenhouse.io/v1/boards/beesbrasil/jobs` | JSON | 0 | 0 | `Disallow: /embed/` só; API livre | ✅ |
| BEES (global, board alternativo) | Greenhouse | `boards-api.greenhouse.io/v1/boards/bees/jobs` | JSON | 47 | 1 | idem | ✅ |
| Encora (nearshore/consultoria) | Greenhouse | `boards-api.greenhouse.io/v1/boards/encora10/jobs` | JSON | 197 | 18 | idem | ✅ |
| KnowBe4 | Greenhouse | `boards-api.greenhouse.io/v1/boards/knowbe4/jobs` | JSON | 80 | 0 | idem | ✅ |
| iFood | Greenhouse | `boards-api.greenhouse.io/v1/boards/ifoodcarreiras/jobs` | JSON | 95 | 2 | idem | ✅ |
| Zup Innovation | Greenhouse | `boards-api.greenhouse.io/v1/boards/zupinnovation/jobs` | JSON | 17 | 2 | idem | ✅ |
| Zup Innovation (board alt., via LinkedIn) | Greenhouse | `boards-api.greenhouse.io/v1/boards/linkedinzup/jobs` | JSON | 1 | 0 | idem | ✅ |
| ília | Greenhouse | `boards-api.greenhouse.io/v1/boards/ilia/jobs` | JSON | 21 | 0 | idem | ✅ |
| Vagas Internas (agregador) | Greenhouse | `boards-api.greenhouse.io/v1/boards/vagasinternas/jobs` | JSON | 8 | 0 | idem | ✅ |
| VTEX | Greenhouse | `boards-api.greenhouse.io/v1/boards/vtex/jobs` | JSON | 30 | 2 | idem | ✅ |
| Nubank | Greenhouse | `boards-api.greenhouse.io/v1/boards/nubank/jobs` | JSON | 0 | 0 | idem — mas board avisa que estão migrando pra Workable, ver abaixo | ✅ (baixo valor agora) |
| Thoughtworks Brasil | Greenhouse | `boards-api.greenhouse.io/v1/boards/thoughtworks/jobs` | JSON | 55 | 6 | idem | ✅ |
| Take Blip | Greenhouse | `boards-api.greenhouse.io/v1/boards/blip/jobs` | JSON | 2 | 0 | idem | ✅ |
| Ebanx | Greenhouse | `boards-api.greenhouse.io/v1/boards/ebanx/jobs` | JSON | 36 | 1 | idem | ✅ |
| Stone (pagamentos) | Greenhouse | `boards-api.greenhouse.io/v1/boards/stone/jobs` | JSON | 402 | 1 | idem | ✅ |
| CI&T | Lever | `api.lever.co/v0/postings/ciandt?mode=json` | JSON | 154 | 9 | `Allow: /`, `Crawl-delay: 1` — respeitar o delay | ✅ |
| Cloudwalk | Lever | `api.lever.co/v0/postings/cloudwalk?mode=json` | JSON | 0 | 0 | idem | ✅ (0 vagas agora) |
| Tako | Ashby | `api.ashbyhq.com/posting-api/job-board/tako` | JSON | 20 | 0 | `robots.txt` retorna "Unauthorized" (não é bloqueio de crawler, é como o host responde nesse path — API pública funciona normal) | ✅ |
| Enter (enter.ai) | Ashby | `api.ashbyhq.com/posting-api/job-board/enter-ai` | JSON | 17 | 0 | idem | ✅ |
| Truelogic (nearshore staffing) | Ashby | `api.ashbyhq.com/posting-api/job-board/truelogic` | JSON | 146 | 27 | idem | ✅ |
| Trybe | Workable | `apply.workable.com/api/v1/widget/accounts/trybe-2` | JSON | 2 | 0 | `Disallow:` vazio, `Content-Signal: ai-train=no` — ok pra uso funcional, não pra treinar modelo | ✅ |
| Workana Premium (marketplace) | Workable | `apply.workable.com/api/v1/widget/accounts/workana-premium` | JSON | 291 | 16 | idem | ✅ |

**Não verificado:** Hotmart (`job-boards.eu.greenhouse.io/hotmartcareersbr`) — usa a instância europeia do Greenhouse (`boards-api.eu.greenhouse.io`), que não respondeu (timeout/conexão) nas tentativas desta sessão. Vale retestar depois; a maioria das outras vagas Hotmart parece estar em `job-boards.eu.greenhouse.io`, não no host padrão `.io` global.

**Descartadas na busca** (usam ATS fechado/não-API, fora da regra): Loft (Teamtailor), QuintoAndar (portal próprio), Beep Saúde e Warren (Gupy/InHire — ATS brasileiro, sem API pública documentada), Nubank em Workable é o mesmo caso do Greenhouse acima (baixo volume, migração em andamento).

## Recomendação — top 5 para começar (D-02/D-03/D-04)

1. **Truelogic — Ashby** (27 vagas DevOps/SRE/Platform de 146 totais). Maior volume relevante encontrado e endpoint estável. Ressalva: é agência de staffing nearshore (EUA, aloca devs remotos incl. BR/LatAm) — os requisitos de skill ainda são um sinal real de mercado, mas as vagas não são de uma "empresa BR" no sentido literal. Bom primeiro alvo para validar o conector Ashby (D-02).
2. **CI&T — Lever** (9 de 154). Empresa brasileira real, capital aberto na B3, grande volume total e histórico de contratar DevOps/SRE/Platform continuamente — fonte estável a médio prazo, não só um pico pontual.
3. **Encora — Greenhouse** (18 de 197). Segunda maior densidade de vagas relevantes, board grande e ativo. Mesma ressalva de ser nearshore/consultoria, não produto próprio.
4. **VTEX — Greenhouse** (2 de 30, mas empresa-produto brasileira genuína, unicórnio de e-commerce com engenharia própria robusta). Prioridade por ser sinal de "empresa que constrói produto", não intermediária — complementa o viés de agências acima.
5. **Workana Premium — Workable** (16 de 291). Maior volume absoluto entre os candidatos e útil para testar o conector Workable com escala, mas é marketplace de freelance — checar se as vagas são CLT/PJ direto ou repasse de terceiros antes de confiar na frequência de skill.

**Nota de composição:** dos 5 primeiros, 3 são staffing/consultoria (Truelogic, Encora, Workana) e só 2 são produto próprio (CI&T, VTEX). Se o objetivo é medir demanda de "empresas que contratam DevOps para o próprio time", vale considerar substituir 1-2 agências por iFood, Zup Innovation, Ebanx ou Stone (produto próprio, volume menor agora mas board estável) — decisão do Marcus em H-04.
