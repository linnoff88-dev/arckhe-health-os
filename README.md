# Health OS

> ðŸŒ [English](./README.en.md) Â· **PortuguÃªs**

Um blueprint completo e pronto para uso de um **coach de saÃºde pessoal com IA**: um agente no Telegram que lembra de tudo no seu prÃ³prio banco de dados Supabase, lÃª seu wearable (WHOOP) pela API oficial, faz uma revisÃ£o matinal guiada pela recuperaÃ§Ã£o e fundamenta cada resposta nos seus exames de sangue, genÃ©tica, composiÃ§Ã£o corporal e metas reais.

Clone, aponte para o seu prÃ³prio projeto Supabase e token de bot, percorra o checklist abaixo e vocÃª terÃ¡ um coach que revisa o dia anterior, lÃª a recuperaÃ§Ã£o da Ãºltima noite e te diz se hoje Ã© dia de avanÃ§ar ou recuar.

> âš ï¸ **NÃ£o Ã© aconselhamento mÃ©dico.** Isto Ã© um blueprint de software, nÃ£o orientaÃ§Ã£o de saÃºde. Tudo aqui Ã© simplesmente o que funcionou para uma pessoa que consultou seus mÃ©dicos a cada passo. NÃ£o Ã© uma prescriÃ§Ã£o, diagnÃ³stico ou recomendaÃ§Ã£o para vocÃª. Converse com profissionais de saÃºde qualificados antes de mudar qualquer coisa nos seus exames, suplementos, treino ou dieta. O coach de IA pode errar ou alucinar, entÃ£o trate qualquer coisa que ele sugerir como uma pergunta para levar ao seu mÃ©dico, nunca como uma instruÃ§Ã£o a seguir.

![Mapa do sistema Health OS](./docs/health-os-schematic.png)

> Tudo neste repositÃ³rio Ã© genÃ©rico ou um exemplo. NÃ£o contÃ©m **nenhuma informaÃ§Ã£o pessoal de saÃºde**. Traga seus prÃ³prios dados, bot e projeto Supabase. Mantenha o seu `CLAUDE.md` preenchido, seus valores de seed e seu `~/.env` fora do controle de versÃ£o.

---

## O que vocÃª recebe

- **Um coach de saÃºde no Telegram** fundamentado nos seus dados, nÃ£o em conselhos genÃ©ricos.
- **Seu prÃ³prio banco de dados Supabase** (schema completo em `agent/supabase/migrations/`): alimentaÃ§Ã£o, treinos, pesagens, composiÃ§Ã£o corporal, cafeÃ­na, suplementos, sinais vitais, exames, check-ins diÃ¡rios, metas, contexto, alÃ©m de memÃ³ria semÃ¢ntica das mensagens.
- **Um blueprint de conexÃ£o com o WHOOP** de ponta a ponta: app OAuth, o redirect/callback, o sync diÃ¡rio, o mapeamento JSON-para-banco e os dois detalhes de produÃ§Ã£o que pegam todo mundo (user-agent do Cloudflare, rotaÃ§Ã£o do refresh token).
- **Uma revisÃ£o matinal guiada pela recuperaÃ§Ã£o** que liga a comida/cafeÃ­na/treino de ontem a como vocÃª recuperou, e condiciona o plano de hoje a esse nÃºmero.
- **Fluxos com foto** (comida -> macros, exame escaneado -> marcadores, foto do corpo -> treino).
- **O dashboard ao vivo** (`agent/dashboard/`): exatamente o visual dark, lendo direto do Supabase.
- **Todos os diagramas** gerados para explicar o sistema, embutidos ao longo do texto.

## Um dia na vida

Um dia tÃ­pico, todo no Telegram. Exemplo ilustrativo, nÃ£o sÃ£o nÃºmeros reais, e nÃ£o Ã© aconselhamento.

- **07:00** dispara o check-in matinal: "RecuperaÃ§Ã£o 71% (verde), dormiu 7h20m, HRV 64, FC de repouso 52. A proteÃ­na de ontem bateu a meta e a cafeÃ­na foi cedo e moderada, essa rodada limpa Ã© o motivo de vocÃª estar verde. Hoje Ã© dia de avanÃ§ar, coloque os carboidratos em torno do treino. Peso desta manhÃ£? Alguma PA?"
- **08:30** vocÃª fotografa o cafÃ© da manhÃ£: "~38g de proteÃ­na, baixa gordura saturada, registrado." (grava uma linha em `food_log`)
- **13:00** vocÃª pergunta "cafÃ© agora?": "VocÃª estÃ¡ verde e ainda Ã© cedo, tudo bem, mantenha abaixo do seu teto e corte no meio da tarde."
- **19:00** "bife e uma taÃ§a de vinho": registrado; o coach observa que o Ã¡lcool pode prejudicar a recuperaÃ§Ã£o desta noite.
- **Na manhÃ£ seguinte** o ciclo se fecha: "RecuperaÃ§Ã£o caiu para 48% Ã¢mbar, o vinho e a refeiÃ§Ã£o tardia sÃ£o a causa provÃ¡vel. Pegue leve hoje, aposte em proteÃ­na, fibra e hidrataÃ§Ã£o."

Cada nÃºmero acima Ã© ilustrativo. As respostas do seu coach sÃ£o tÃ£o boas quanto o perfil que vocÃª dÃ¡ a ele, e devem sempre ser verificadas com o seu mÃ©dico.

---

---

## Arquitetura

O agente lÃª um **snapshot da sessÃ£o** compacto no inÃ­cio de cada turno (tendÃªncia de peso, ingestÃ£o de hoje, PA, recuperaÃ§Ã£o da Ãºltima noite, o padrÃ£o de sono dos 7 dias, metas), entÃ£o sempre responde a partir do contexto atual. Os dados entram a partir do wearable, das fotos de comida e dos registros manuais para o Supabase; o coach raciocina sobre eles, fundamentado nos seus exames e genÃ©tica; e entrega a revisÃ£o matinal, o dashboard, conselhos com fonte citada e cronogramas de suplementos.

![Modelo de dados do Health OS](./docs/health-os-data-model.png)

A revisÃ£o matinal guiada pela recuperaÃ§Ã£o que o coach executa todo dia:

![A revisÃ£o matinal guiada pela recuperaÃ§Ã£o](./docs/health-os-morning-review.png)

Veja o mapa completo acima. A estrutura do repositÃ³rio:

```
health-os-private/
â”œâ”€â”€ README.md                  â† vocÃª estÃ¡ aqui (visÃ£o geral + o checklist de testes)
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ BUILD_GUIDE.md         â† build passo a passo, de ponta a ponta
â”‚   â”œâ”€â”€ health-os-schematic.png
â”‚   â”œâ”€â”€ whoop-1-setup.png
â”‚   â””â”€â”€ whoop-2-data.png
â””â”€â”€ agent/                     â† o agente autocontido e higienizado
    â”œâ”€â”€ CLAUDE.md              â† o cÃ©rebro do coach (template, preencha seu perfil)
    â”œâ”€â”€ agent.yaml.example     â† config do bot + slash commands
    â”œâ”€â”€ AGENTS.md
    â”œâ”€â”€ scripts/               â† estado, memÃ³ria, db, WHOOP, suplementos, conselhos, ...
    â”œâ”€â”€ supabase/migrations/   â† o schema completo + seed de exemplo
    â””â”€â”€ dashboard/             â† o dashboard web ao vivo (pÃ¡gina + camada de dados + rotas)
```

---

## A conexÃ£o com o WHOOP (o blueprint principal)

### ConfiguraÃ§Ã£o Ãºnica
![Fluxo de configuraÃ§Ã£o do WHOOP](./docs/whoop-1-setup.png)

### Caminho dos dados: JSON da API atÃ© o coach
![Caminho dos dados do WHOOP](./docs/whoop-2-data.png)

Walkthrough completo em [`docs/BUILD_GUIDE.md`](./docs/BUILD_GUIDE.md). A versÃ£o curta: crie um app WHOOP, registre `https://<seu-host>/whoop/callback`, habilite `read:recovery read:sleep read:cycles offline`, autorize uma vez, e um cron diÃ¡rio (`agent/scripts/whoop-sync.py`) puxa recuperaÃ§Ã£o + sono para a tabela `vitals`. Ele rotaciona o refresh token a cada execuÃ§Ã£o e envia um user-agent de navegador (o Cloudflare bane o padrÃ£o do Python).

---

## VariÃ¡veis de ambiente

Todo segredo vive em `~/.env` (seu diretÃ³rio home, nunca um `.env` de projeto, nunca commitado):

| VariÃ¡vel | Finalidade |
|---|---|
| `HEALTH_BOT_TOKEN` | Token do bot do Telegram (do @BotFather) |
| `SUPABASE_URL` | `https://<project-ref>.supabase.co` |
| `SUPABASE_SERVICE_ROLE_KEY` | Acesso ao DB no lado do servidor (ignora o RLS) |
| `SUPABASE_ANON_KEY` | Chave pÃºblica (com RLS, nÃ£o lÃª nada) |
| `SUPABASE_DB_PASSWORD` | Para as migrations do CLI `supabase` |
| `OPENAI_API_KEY` | Embeddings para a memÃ³ria semÃ¢ntica |
| `GOOGLE_API_KEY` | VisÃ£o para fotos de comida/exames + clipes de treino (Gemini) |
| `DASHBOARD_TOKEN` | Protege o dashboard web |
| `WHOOP_CLIENT_ID`, `WHOOP_CLIENT_SECRET` | Credenciais do seu app WHOOP |
| `WHOOP_REFRESH_TOKEN` | Escrito pelo callback OAuth, rotacionado a cada sync |

---

## InÃ­cio rÃ¡pido

1. Provisione um projeto Supabase privado; faÃ§a o push de `agent/supabase/migrations/`.
2. Crie um bucket de storage privado `health-assets`.
3. Preencha `~/.env` (chaves do Supabase, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, seu `HEALTH_BOT_TOKEN` e `WHOOP_CLIENT_ID/SECRET`).
4. Crie um bot do Telegram via @BotFather; defina `telegram_bot_token_env` em `agent.yaml`.
5. Copie `CLAUDE.md` e preencha com o seu prÃ³prio perfil.
6. Conecte o WHOOP (OAuth Ãºnico). Agende o sync + o check-in matinal.

Detalhes completos: [`docs/BUILD_GUIDE.md`](./docs/BUILD_GUIDE.md).

---

## Checklist de validaÃ§Ã£o

Trabalhe de cima para baixo. Marque cada caixa assim que verificar pessoalmente no seu prÃ³prio setup.

### Supabase + schema
- [ ] Projeto Supabase privado provisionado em uma regiÃ£o apropriada
- [ ] ExtensÃ£o `pgvector` habilitada (a migration `0001_init.sql` faz isso)
- [ ] Todas as migrations aplicadas; todas as 14 tabelas existem
- [ ] RLS habilitado em todas as tabelas, sem policies (a chave anon nÃ£o lÃª nada)
- [ ] Bucket de storage privado `health-assets` criado
- [ ] Seed de exemplo substituÃ­do pelas suas prÃ³prias metas + contexto (`0002_seed_example.sql`)
- [ ] `scripts/db.py select goals` retorna as suas linhas

### Agente + Telegram
- [ ] Bot criado via @BotFather, token em `~/.env`
- [ ] O agente sobe e responde a uma mensagem comum no Telegram
- [ ] Slash commands aparecem no menu "/" (`/checkin`, `/today`, `/sofar`, `/newday`, `/supplements`, `/advice`)
- [ ] `CLAUDE.md` preenchido com o seu perfil real (meta, exames de sangue, genÃ©tica, restriÃ§Ãµes)
- [ ] O snapshot do `state.py` imprime seu peso, ingestÃ£o e metas

### Registro (logging)
- [ ] Uma foto de comida Ã© lida e gravada em `food_log` com macros + flags
- [ ] Uma mensagem de peso grava uma linha em `weigh_ins`
- [ ] Uma mensagem de treino / cafeÃ­na / suplemento grava a sua linha
- [ ] Uma leitura de PA grava uma linha em `vitals`
- [ ] Um escaneamento de exame extrai marcadores para `lab_results`
- [ ] A recuperaÃ§Ã£o semÃ¢ntica (`mem.py recall`) retorna mensagens passadas relevantes

### WHOOP
- [ ] App de desenvolvedor WHOOP criado; escopos habilitados
- [ ] URI de redirect registrada exatamente e salva
- [ ] OAuth Ãºnico concluÃ­do; `WHOOP_REFRESH_TOKEN` escrito em `~/.env`
- [ ] `whoop-sync.py` roda e grava `recovery_pct`, `hrv_ms`, `resting_hr`, `sleep_hours`
- [ ] Rodar o sync de novo Ã© idempotente (sem linhas duplicadas para um dia)
- [ ] O cron estÃ¡ agendado e dispara de manhÃ£
- [ ] RotaÃ§Ã£o do token verificada (uma segunda execuÃ§Ã£o ainda funciona, sem `invalid_grant`)
- [ ] User-agent de navegador confirmado (sem erro 1010 do Cloudflare)

### Comportamento de coaching
- [ ] O check-in matinal dispara e abre com a recuperaÃ§Ã£o da Ãºltima noite
- [ ] O check-in liga as escolhas de ontem ao nÃºmero da recuperaÃ§Ã£o
- [ ] O plano de hoje Ã© visivelmente condicionado Ã  recuperaÃ§Ã£o (verde = avanÃ§ar, vermelho = pegar leve)
- [ ] Um "devo comer isso dado como dormi" sob demanda puxa a recuperaÃ§Ã£o e lidera com ela
- [ ] `coach_summary` registra a recuperaÃ§Ã£o + a sua causa (o histÃ³rico se acumula)
- [ ] A tendÃªncia de sono/recuperaÃ§Ã£o dos 7 dias aparece no snapshot

### Opcional
- [ ] Dashboard de tendÃªncias ao vivo acessÃ­vel e mostrando o card de Sono & RecuperaÃ§Ã£o
- [ ] GeraÃ§Ã£o do clipe de demonstraÃ§Ã£o de treino funciona (`exercise_clip.py`)
- [ ] O RAG de conselhos de influenciadores retorna dicas com fonte citada, reconciliadas com os seus dados

---

## O painel em torno do qual este sistema Ã© construÃ­do

O coach Ã© mais Ãºtil quando fundamentado em uma linha de base abrangente. Este Ã© o conjunto completo de **marcadores de sangue** e **SNPs de DNA** que o design acompanha, o mesmo painel sobre o qual o schema, as risk flags e as metas sÃ£o modelados. Uma caixa por exame, para vocÃª ir marcando conforme os solicita. Apenas os nomes, sem valores ou genÃ³tipos; os seus prÃ³prios resultados vivem nas suas linhas privadas de `lab_results` e no seu `CLAUDE.md` preenchido.

### Marcadores de sangue

**CardiometabÃ³licos**
- [ ] LDL-C
- [ ] ApoB
- [ ] ApoA-1
- [ ] Lp(a)
- [ ] hs-CRP
- [ ] HOMA-IR (glicose de jejum + insulina)

**HormÃ´nios**
- [ ] Testosterona, total
- [ ] Testosterona, livre
- [ ] SHBG
- [ ] Estradiol
- [ ] DHEA-S
- [ ] Pregnenolona
- [ ] Cortisol (manhÃ£)

**Tireoide**
- [ ] T3 reverso
- [ ] Painel tireoidiano (TSH, T3 livre, T4 livre)

**FÃ­gado**
- [ ] ALT
- [ ] AST

**MetilaÃ§Ã£o**
- [ ] HomocisteÃ­na

**Vitaminas + minerais**
- [ ] Vitamina D (25-OH)
- [ ] MagnÃ©sio
- [ ] Zinco
- [ ] Cobre
- [ ] SelÃªnio

**Base (foundation)**
- [ ] Painel lipÃ­dico completo
- [ ] Hemograma completo (CBC)
- [ ] Painel metabÃ³lico abrangente

### SNPs de DNA

**LipÃ­dios + cardiovascular**
- [ ] APOE
- [ ] LPA
- [ ] PCSK9
- [ ] CETP
- [ ] ACE
- [ ] AGT
- [ ] NOS3 (eNOS)

**MetilaÃ§Ã£o / vitaminas do complexo B**
- [ ] MTHFR
- [ ] MTHFD1
- [ ] MTR
- [ ] MTRR
- [ ] CBS

**Detox (Fase II)**
- [ ] GSTM1
- [ ] GSTT1
- [ ] GSTP1

**CafeÃ­na + neurotransmissores**
- [ ] COMT
- [ ] CYP1A2

**Vitamina D**
- [ ] VDR
- [ ] CYP2R1
- [ ] GC

**MetabÃ³lico / peso corporal**
- [ ] FTO
- [ ] PPARG
- [ ] TCF7L2

**InflamaÃ§Ã£o / antioxidante**
- [ ] TNF
- [ ] SOD2
- [ ] GPX1

**Outros**
- [ ] HFE (manejo do ferro)
- [ ] TAS2R38 (paladar / sensibilidade ao amargo)

Cada marcador ou SNP mapeia para uma risk flag, um suplemento ou uma meta no schema. Ã‰ assim que o coach dÃ¡ conselhos cientes do mecanismo em vez de dicas genÃ©ricas.

---

## Por que Ã© construÃ­do assim

- **EspecÃ­fico ganha do genÃ©rico.** Um coach fundamentado nos seus exames, genÃ©tica e metas reais dÃ¡ conselhos cientes do mecanismo; um bot genÃ©rico dÃ¡ platitudes. Todo o design forÃ§a a especificidade.
- **A memÃ³ria Ã© o produto.** Tudo Ã© gravado em linhas estruturadas, entÃ£o o coach conhece todo o seu histÃ³rico e consegue enxergar padrÃµes ao longo de semanas, nÃ£o sÃ³ reagir Ã  Ãºltima mensagem.
- **A recuperaÃ§Ã£o Ã© a espinha do dia.** Abrir cada dia com como vocÃª de fato recuperou, e entÃ£o ligar isso ao que vocÃª fez, te ensina as suas prÃ³prias alavancas.
- **Os dados do dono sempre vencem.** Qualquer dica externa Ã© reconciliada com os seus prÃ³prios nÃºmeros.
- **Trancado por padrÃ£o.** Projeto privado, service-role no lado do servidor, segredos em `~/.env`, fora do git.
- **NÃ£o Ã© um mÃ©dico.** Ã‰ uma ferramenta de acompanhamento e raciocÃ­nio que te encaminha a profissionais de verdade para qualquer coisa clÃ­nica.

---

## FAQ

**Isto Ã© aconselhamento mÃ©dico?** NÃ£o, veja "Importante: nÃ£o Ã© aconselhamento mÃ©dico" acima. Ã‰ um blueprint de software; verifique tudo com os seus prÃ³prios mÃ©dicos.

**Eu preciso de um WHOOP?** NÃ£o. O WHOOP Ã© o exemplo trabalhado, mas o mesmo padrÃ£o de OAuth + sync diÃ¡rio serve para Oura, Garmin, Fitbit ou registro manual. O coach e o dashboard funcionam com o que quer que chegue na tabela `vitals`.

**Quanto custa rodar?** O tier gratuito do Supabase dÃ¡ conta de uma pessoa. VocÃª paga pelas chamadas ao LLM, embeddings (centavos) e a visÃ£o do Gemini para fotos. A API do WHOOP Ã© gratuita com uma assinatura.

**Onde meus dados ficam?** No seu prÃ³prio projeto Supabase privado, trancado (service-role no lado do servidor, RLS ligado sem policies). Nada sai exceto as chamadas ao LLM que vocÃª escolher fazer.

**Pode diagnosticar ou mudar minha medicaÃ§Ã£o?** NÃ£o, e ele Ã© explicitamente instruÃ­do a nÃ£o fazer isso. Ele sinaliza preocupaÃ§Ãµes clÃ­nicas em direÃ§Ã£o a um mÃ©dico e nunca toca em medicaÃ§Ãµes.

**QuÃ£o precisos sÃ£o os macros das fotos de comida?** SÃ£o estimativas de visÃ£o, boas para acompanhar tendÃªncias, nÃ£o um substituto para pesar a comida. O coach avisa quando estÃ¡ chutando, e vocÃª ainda deve passar qualquer coisa que importe por um profissional.

---

## Importante: nÃ£o Ã© aconselhamento mÃ©dico

Este repositÃ³rio Ã© um **blueprint de software** para construir um assistente pessoal de acompanhamento de saÃºde. **NÃ£o** Ã© aconselhamento mÃ©dico, nutricional ou de fitness, e nada nele Ã© uma recomendaÃ§Ã£o para vocÃª.

- **Ã‰ a experiÃªncia de uma pessoa.** Cada meta, marcador, suplemento e hÃ¡bito referenciado aqui Ã© um exemplo do que funcionou para o autor, que trabalhou com mÃ©dicos qualificados a cada passo. A sua fisiologia, exames e riscos sÃ£o diferentes.
- **Consulte profissionais, sempre.** Antes de agir sobre qualquer valor, painel, suplemento ou plano, converse com o seu mÃ©dico e os especialistas pertinentes, e tenha os seus prÃ³prios exames interpretados pelos seus prÃ³prios profissionais, a cada passo do caminho.
- **A IA pode alucinar.** O coach Ã© um modelo de linguagem grande. Ele pode estar confiantemente errado, perder contexto ou inventar detalhes. Trate cada recomendaÃ§Ã£o que ele produzir como um gatilho para verificar com um mÃ©dico, nÃ£o como direÃ§Ã£o a seguir. Passe as sugestÃµes da IA por profissionais de verdade, exatamente como o autor fez.
- **As decisÃµes sobre a sua saÃºde sÃ£o suas.** Os autores e contribuidores nÃ£o aceitam nenhuma responsabilidade por como vocÃª usa isto.

---

## PrÃ©-requisitos

- **Python 3.9+** â€” os scripts usam sÃ³ a stdlib, exceto `advice.py` (`pip install requests`).
- **ffmpeg** â€” sÃ³ para `exercise_clip.py` (clipes de demonstraÃ§Ã£o de treino).
- **Supabase CLI** â€” para aplicar as migrations.
- **Node** â€” para rodar o agente + o servidor do dashboard.
- **Chaves de API** (veja [`agent/.env.example`](agent/.env.example)): bot do Telegram, Supabase, OpenAI (embeddings), Google/Gemini (visÃ£o). Opcionais: WHOOP, Apify (`find-restaurants.sh`), uma API de vÃ­deo (`exercise_clip.py`).

Copie `agent/.env.example` para `~/.env` e preencha. Nunca commite o seu `~/.env` real.

---

## OperaÃ§Ã£o

**Bucket de storage** â€” um comando cria o bucket de fotos privado:
```bash
python3 agent/scripts/db.py mkbucket health-assets
```

**Agendamento**
- O sync do WHOOP Ã© determinÃ­stico; agende `agent/scripts/whoop-sync.py` algumas vezes pela manhÃ£. Use [`agent/setup/whoop-sync.plist.example`](agent/setup/whoop-sync.plist.example) (launchd do macOS) ou [`agent/setup/crontab.example`](agent/setup/crontab.example) (Linux). O agendamento 7/10/13 pega a recuperaÃ§Ã£o sempre que o WHOOP pontua a noite; repetiÃ§Ãµes sÃ£o idempotentes.
- O check-in matinal aciona o agente (um turno do LLM), entÃ£o dispare o prompt `/checkin` toda manhÃ£ pelo scheduler da sua plataforma (o ClaudeClaw tem um embutido).

**O link `/healthdb`** â€” o comando envia um botÃ£o de deep-link para o dashboard, `https://<seu-host>/healthdb?token=<DASHBOARD_TOKEN>`. O token Ã© guardado em um cookie HttpOnly no primeiro carregamento, e entÃ£o removido da URL (veja [`agent/dashboard/routes.example.ts`](agent/dashboard/routes.example.ts)).

---

## Privacidade

Estes sÃ£o dados sensÃ­veis. O projeto Supabase Ã© privado e trancado (service-role no lado do servidor, sem policies anon). Mantenha o seu `CLAUDE.md` real, valores de seed, fotos e `~/.env` fora do git. Este repositÃ³rio Ã© o blueprint higienizado, nÃ£o os registros de ninguÃ©m.

---

Projeto adaptado da comunidade ARCKHÉ TDS - Marca Arckhe