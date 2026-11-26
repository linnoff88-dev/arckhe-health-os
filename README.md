# Health OS

> ê°Å¸ÅÂ [English](./README.en.md) êÂ· **PortuguêÂªs**

Um blueprint completo e pronto para uso de um **coach de saêÂºde pessoal com IA**: um agente no Telegram que lembra de tudo no seu prêÂ³prio banco de dados Supabase, lêÂª seu wearable (WHOOP) pela API oficial, faz uma revisêÂ£o matinal guiada pela recuperaêÂ§êÂ£o e fundamenta cada resposta nos seus exames de sangue, genêÂ©tica, composiêÂ§êÂ£o corporal e metas reais.

Clone, aponte para o seu prêÂ³prio projeto Supabase e token de bot, percorra o checklist abaixo e vocêÂª terêÂ¡ um coach que revisa o dia anterior, lêÂª a recuperaêÂ§êÂ£o da êÂºltima noite e te diz se hoje êÂ© dia de avanêÂ§ar ou recuar.

> ê¢Å¡Â ê¯Â¸Â **NêÂ£o êÂ© aconselhamento mêÂ©dico.** Isto êÂ© um blueprint de software, nêÂ£o orientaêÂ§êÂ£o de saêÂºde. Tudo aqui êÂ© simplesmente o que funcionou para uma pessoa que consultou seus mêÂ©dicos a cada passo. NêÂ£o êÂ© uma prescriêÂ§êÂ£o, diagnêÂ³stico ou recomendaêÂ§êÂ£o para vocêÂª. Converse com profissionais de saêÂºde qualificados antes de mudar qualquer coisa nos seus exames, suplementos, treino ou dieta. O coach de IA pode errar ou alucinar, entêÂ£o trate qualquer coisa que ele sugerir como uma pergunta para levar ao seu mêÂ©dico, nunca como uma instruêÂ§êÂ£o a seguir.

![Mapa do sistema Health OS](./docs/health-os-schematic.png)

> Tudo neste repositêÂ³rio êÂ© genêÂ©rico ou um exemplo. NêÂ£o contêÂ©m **nenhuma informaêÂ§êÂ£o pessoal de saêÂºde**. Traga seus prêÂ³prios dados, bot e projeto Supabase. Mantenha o seu `CLAUDE.md` preenchido, seus valores de seed e seu `~/.env` fora do controle de versêÂ£o.

---

## O que vocêÂª recebe

- **Um coach de saêÂºde no Telegram** fundamentado nos seus dados, nêÂ£o em conselhos genêÂ©ricos.
- **Seu prêÂ³prio banco de dados Supabase** (schema completo em `agent/supabase/migrations/`): alimentaêÂ§êÂ£o, treinos, pesagens, composiêÂ§êÂ£o corporal, cafeêÂ­na, suplementos, sinais vitais, exames, check-ins diêÂ¡rios, metas, contexto, alêÂ©m de memêÂ³ria semêÂ¢ntica das mensagens.
- **Um blueprint de conexêÂ£o com o WHOOP** de ponta a ponta: app OAuth, o redirect/callback, o sync diêÂ¡rio, o mapeamento JSON-para-banco e os dois detalhes de produêÂ§êÂ£o que pegam todo mundo (user-agent do Cloudflare, rotaêÂ§êÂ£o do refresh token).
- **Uma revisêÂ£o matinal guiada pela recuperaêÂ§êÂ£o** que liga a comida/cafeêÂ­na/treino de ontem a como vocêÂª recuperou, e condiciona o plano de hoje a esse nêÂºmero.
- **Fluxos com foto** (comida -> macros, exame escaneado -> marcadores, foto do corpo -> treino).
- **O dashboard ao vivo** (`agent/dashboard/`): exatamente o visual dark, lendo direto do Supabase.
- **Todos os diagramas** gerados para explicar o sistema, embutidos ao longo do texto.

## Um dia na vida

Um dia têÂ­pico, todo no Telegram. Exemplo ilustrativo, nêÂ£o sêÂ£o nêÂºmeros reais, e nêÂ£o êÂ© aconselhamento.

- **07:00** dispara o check-in matinal: "RecuperaêÂ§êÂ£o 71% (verde), dormiu 7h20m, HRV 64, FC de repouso 52. A proteêÂ­na de ontem bateu a meta e a cafeêÂ­na foi cedo e moderada, essa rodada limpa êÂ© o motivo de vocêÂª estar verde. Hoje êÂ© dia de avanêÂ§ar, coloque os carboidratos em torno do treino. Peso desta manhêÂ£? Alguma PA?"
- **08:30** vocêÂª fotografa o cafêÂ© da manhêÂ£: "~38g de proteêÂ­na, baixa gordura saturada, registrado." (grava uma linha em `food_log`)
- **13:00** vocêÂª pergunta "cafêÂ© agora?": "VocêÂª estêÂ¡ verde e ainda êÂ© cedo, tudo bem, mantenha abaixo do seu teto e corte no meio da tarde."
- **19:00** "bife e uma taêÂ§a de vinho": registrado; o coach observa que o êÂ¡lcool pode prejudicar a recuperaêÂ§êÂ£o desta noite.
- **Na manhêÂ£ seguinte** o ciclo se fecha: "RecuperaêÂ§êÂ£o caiu para 48% êÂ¢mbar, o vinho e a refeiêÂ§êÂ£o tardia sêÂ£o a causa provêÂ¡vel. Pegue leve hoje, aposte em proteêÂ­na, fibra e hidrataêÂ§êÂ£o."

Cada nêÂºmero acima êÂ© ilustrativo. As respostas do seu coach sêÂ£o têÂ£o boas quanto o perfil que vocêÂª dêÂ¡ a ele, e devem sempre ser verificadas com o seu mêÂ©dico.

---

---

## Arquitetura

O agente lêÂª um **snapshot da sessêÂ£o** compacto no inêÂ­cio de cada turno (tendêÂªncia de peso, ingestêÂ£o de hoje, PA, recuperaêÂ§êÂ£o da êÂºltima noite, o padrêÂ£o de sono dos 7 dias, metas), entêÂ£o sempre responde a partir do contexto atual. Os dados entram a partir do wearable, das fotos de comida e dos registros manuais para o Supabase; o coach raciocina sobre eles, fundamentado nos seus exames e genêÂ©tica; e entrega a revisêÂ£o matinal, o dashboard, conselhos com fonte citada e cronogramas de suplementos.

![Modelo de dados do Health OS](./docs/health-os-data-model.png)

A revisêÂ£o matinal guiada pela recuperaêÂ§êÂ£o que o coach executa todo dia:

![A revisêÂ£o matinal guiada pela recuperaêÂ§êÂ£o](./docs/health-os-morning-review.png)

Veja o mapa completo acima. A estrutura do repositêÂ³rio:

```
health-os-private/
ê¢âÅê¢ââ¬ê¢ââ¬ README.md                  ê¢â Â vocêÂª estêÂ¡ aqui (visêÂ£o geral + o checklist de testes)
ê¢âÅê¢ââ¬ê¢ââ¬ docs/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ BUILD_GUIDE.md         ê¢â Â build passo a passo, de ponta a ponta
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ health-os-schematic.png
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ whoop-1-setup.png
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ whoop-2-data.png
ê¢ââê¢ââ¬ê¢ââ¬ agent/                     ê¢â Â o agente autocontido e higienizado
    ê¢âÅê¢ââ¬ê¢ââ¬ CLAUDE.md              ê¢â Â o cêÂ©rebro do coach (template, preencha seu perfil)
    ê¢âÅê¢ââ¬ê¢ââ¬ agent.yaml.example     ê¢â Â config do bot + slash commands
    ê¢âÅê¢ââ¬ê¢ââ¬ AGENTS.md
    ê¢âÅê¢ââ¬ê¢ââ¬ scripts/               ê¢â Â estado, memêÂ³ria, db, WHOOP, suplementos, conselhos, ...
    ê¢âÅê¢ââ¬ê¢ââ¬ supabase/migrations/   ê¢â Â o schema completo + seed de exemplo
    ê¢ââê¢ââ¬ê¢ââ¬ dashboard/             ê¢â Â o dashboard web ao vivo (pêÂ¡gina + camada de dados + rotas)
```

---

## A conexêÂ£o com o WHOOP (o blueprint principal)

### ConfiguraêÂ§êÂ£o êÂºnica
![Fluxo de configuraêÂ§êÂ£o do WHOOP](./docs/whoop-1-setup.png)

### Caminho dos dados: JSON da API atêÂ© o coach
![Caminho dos dados do WHOOP](./docs/whoop-2-data.png)

Walkthrough completo em [`docs/BUILD_GUIDE.md`](./docs/BUILD_GUIDE.md). A versêÂ£o curta: crie um app WHOOP, registre `https://<seu-host>/whoop/callback`, habilite `read:recovery read:sleep read:cycles offline`, autorize uma vez, e um cron diêÂ¡rio (`agent/scripts/whoop-sync.py`) puxa recuperaêÂ§êÂ£o + sono para a tabela `vitals`. Ele rotaciona o refresh token a cada execuêÂ§êÂ£o e envia um user-agent de navegador (o Cloudflare bane o padrêÂ£o do Python).

---

## VariêÂ¡veis de ambiente

Todo segredo vive em `~/.env` (seu diretêÂ³rio home, nunca um `.env` de projeto, nunca commitado):

| VariêÂ¡vel | Finalidade |
|---|---|
| `HEALTH_BOT_TOKEN` | Token do bot do Telegram (do @BotFather) |
| `SUPABASE_URL` | `https://<project-ref>.supabase.co` |
| `SUPABASE_SERVICE_ROLE_KEY` | Acesso ao DB no lado do servidor (ignora o RLS) |
| `SUPABASE_ANON_KEY` | Chave pêÂºblica (com RLS, nêÂ£o lêÂª nada) |
| `SUPABASE_DB_PASSWORD` | Para as migrations do CLI `supabase` |
| `OPENAI_API_KEY` | Embeddings para a memêÂ³ria semêÂ¢ntica |
| `GOOGLE_API_KEY` | VisêÂ£o para fotos de comida/exames + clipes de treino (Gemini) |
| `DASHBOARD_TOKEN` | Protege o dashboard web |
| `WHOOP_CLIENT_ID`, `WHOOP_CLIENT_SECRET` | Credenciais do seu app WHOOP |
| `WHOOP_REFRESH_TOKEN` | Escrito pelo callback OAuth, rotacionado a cada sync |

---

## InêÂ­cio rêÂ¡pido

1. Provisione um projeto Supabase privado; faêÂ§a o push de `agent/supabase/migrations/`.
2. Crie um bucket de storage privado `health-assets`.
3. Preencha `~/.env` (chaves do Supabase, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, seu `HEALTH_BOT_TOKEN` e `WHOOP_CLIENT_ID/SECRET`).
4. Crie um bot do Telegram via @BotFather; defina `telegram_bot_token_env` em `agent.yaml`.
5. Copie `CLAUDE.md` e preencha com o seu prêÂ³prio perfil.
6. Conecte o WHOOP (OAuth êÂºnico). Agende o sync + o check-in matinal.

Detalhes completos: [`docs/BUILD_GUIDE.md`](./docs/BUILD_GUIDE.md).

---

## Checklist de validaêÂ§êÂ£o

Trabalhe de cima para baixo. Marque cada caixa assim que verificar pessoalmente no seu prêÂ³prio setup.

### Supabase + schema
- [ ] Projeto Supabase privado provisionado em uma regiêÂ£o apropriada
- [ ] ExtensêÂ£o `pgvector` habilitada (a migration `0001_init.sql` faz isso)
- [ ] Todas as migrations aplicadas; todas as 14 tabelas existem
- [ ] RLS habilitado em todas as tabelas, sem policies (a chave anon nêÂ£o lêÂª nada)
- [ ] Bucket de storage privado `health-assets` criado
- [ ] Seed de exemplo substituêÂ­do pelas suas prêÂ³prias metas + contexto (`0002_seed_example.sql`)
- [ ] `scripts/db.py select goals` retorna as suas linhas

### Agente + Telegram
- [ ] Bot criado via @BotFather, token em `~/.env`
- [ ] O agente sobe e responde a uma mensagem comum no Telegram
- [ ] Slash commands aparecem no menu "/" (`/checkin`, `/today`, `/sofar`, `/newday`, `/supplements`, `/advice`)
- [ ] `CLAUDE.md` preenchido com o seu perfil real (meta, exames de sangue, genêÂ©tica, restriêÂ§êÂµes)
- [ ] O snapshot do `state.py` imprime seu peso, ingestêÂ£o e metas

### Registro (logging)
- [ ] Uma foto de comida êÂ© lida e gravada em `food_log` com macros + flags
- [ ] Uma mensagem de peso grava uma linha em `weigh_ins`
- [ ] Uma mensagem de treino / cafeêÂ­na / suplemento grava a sua linha
- [ ] Uma leitura de PA grava uma linha em `vitals`
- [ ] Um escaneamento de exame extrai marcadores para `lab_results`
- [ ] A recuperaêÂ§êÂ£o semêÂ¢ntica (`mem.py recall`) retorna mensagens passadas relevantes

### WHOOP
- [ ] App de desenvolvedor WHOOP criado; escopos habilitados
- [ ] URI de redirect registrada exatamente e salva
- [ ] OAuth êÂºnico concluêÂ­do; `WHOOP_REFRESH_TOKEN` escrito em `~/.env`
- [ ] `whoop-sync.py` roda e grava `recovery_pct`, `hrv_ms`, `resting_hr`, `sleep_hours`
- [ ] Rodar o sync de novo êÂ© idempotente (sem linhas duplicadas para um dia)
- [ ] O cron estêÂ¡ agendado e dispara de manhêÂ£
- [ ] RotaêÂ§êÂ£o do token verificada (uma segunda execuêÂ§êÂ£o ainda funciona, sem `invalid_grant`)
- [ ] User-agent de navegador confirmado (sem erro 1010 do Cloudflare)

### Comportamento de coaching
- [ ] O check-in matinal dispara e abre com a recuperaêÂ§êÂ£o da êÂºltima noite
- [ ] O check-in liga as escolhas de ontem ao nêÂºmero da recuperaêÂ§êÂ£o
- [ ] O plano de hoje êÂ© visivelmente condicionado êÂ  recuperaêÂ§êÂ£o (verde = avanêÂ§ar, vermelho = pegar leve)
- [ ] Um "devo comer isso dado como dormi" sob demanda puxa a recuperaêÂ§êÂ£o e lidera com ela
- [ ] `coach_summary` registra a recuperaêÂ§êÂ£o + a sua causa (o histêÂ³rico se acumula)
- [ ] A tendêÂªncia de sono/recuperaêÂ§êÂ£o dos 7 dias aparece no snapshot

### Opcional
- [ ] Dashboard de tendêÂªncias ao vivo acessêÂ­vel e mostrando o card de Sono & RecuperaêÂ§êÂ£o
- [ ] GeraêÂ§êÂ£o do clipe de demonstraêÂ§êÂ£o de treino funciona (`exercise_clip.py`)
- [ ] O RAG de conselhos de influenciadores retorna dicas com fonte citada, reconciliadas com os seus dados

---

## O painel em torno do qual este sistema êÂ© construêÂ­do

O coach êÂ© mais êÂºtil quando fundamentado em uma linha de base abrangente. Este êÂ© o conjunto completo de **marcadores de sangue** e **SNPs de DNA** que o design acompanha, o mesmo painel sobre o qual o schema, as risk flags e as metas sêÂ£o modelados. Uma caixa por exame, para vocêÂª ir marcando conforme os solicita. Apenas os nomes, sem valores ou genêÂ³tipos; os seus prêÂ³prios resultados vivem nas suas linhas privadas de `lab_results` e no seu `CLAUDE.md` preenchido.

### Marcadores de sangue

**CardiometabêÂ³licos**
- [ ] LDL-C
- [ ] ApoB
- [ ] ApoA-1
- [ ] Lp(a)
- [ ] hs-CRP
- [ ] HOMA-IR (glicose de jejum + insulina)

**HormêÂ´nios**
- [ ] Testosterona, total
- [ ] Testosterona, livre
- [ ] SHBG
- [ ] Estradiol
- [ ] DHEA-S
- [ ] Pregnenolona
- [ ] Cortisol (manhêÂ£)

**Tireoide**
- [ ] T3 reverso
- [ ] Painel tireoidiano (TSH, T3 livre, T4 livre)

**FêÂ­gado**
- [ ] ALT
- [ ] AST

**MetilaêÂ§êÂ£o**
- [ ] HomocisteêÂ­na

**Vitaminas + minerais**
- [ ] Vitamina D (25-OH)
- [ ] MagnêÂ©sio
- [ ] Zinco
- [ ] Cobre
- [ ] SelêÂªnio

**Base (foundation)**
- [ ] Painel lipêÂ­dico completo
- [ ] Hemograma completo (CBC)
- [ ] Painel metabêÂ³lico abrangente

### SNPs de DNA

**LipêÂ­dios + cardiovascular**
- [ ] APOE
- [ ] LPA
- [ ] PCSK9
- [ ] CETP
- [ ] ACE
- [ ] AGT
- [ ] NOS3 (eNOS)

**MetilaêÂ§êÂ£o / vitaminas do complexo B**
- [ ] MTHFR
- [ ] MTHFD1
- [ ] MTR
- [ ] MTRR
- [ ] CBS

**Detox (Fase II)**
- [ ] GSTM1
- [ ] GSTT1
- [ ] GSTP1

**CafeêÂ­na + neurotransmissores**
- [ ] COMT
- [ ] CYP1A2

**Vitamina D**
- [ ] VDR
- [ ] CYP2R1
- [ ] GC

**MetabêÂ³lico / peso corporal**
- [ ] FTO
- [ ] PPARG
- [ ] TCF7L2

**InflamaêÂ§êÂ£o / antioxidante**
- [ ] TNF
- [ ] SOD2
- [ ] GPX1

**Outros**
- [ ] HFE (manejo do ferro)
- [ ] TAS2R38 (paladar / sensibilidade ao amargo)

Cada marcador ou SNP mapeia para uma risk flag, um suplemento ou uma meta no schema. êâ° assim que o coach dêÂ¡ conselhos cientes do mecanismo em vez de dicas genêÂ©ricas.

---

## Por que êÂ© construêÂ­do assim

- **EspecêÂ­fico ganha do genêÂ©rico.** Um coach fundamentado nos seus exames, genêÂ©tica e metas reais dêÂ¡ conselhos cientes do mecanismo; um bot genêÂ©rico dêÂ¡ platitudes. Todo o design forêÂ§a a especificidade.
- **A memêÂ³ria êÂ© o produto.** Tudo êÂ© gravado em linhas estruturadas, entêÂ£o o coach conhece todo o seu histêÂ³rico e consegue enxergar padrêÂµes ao longo de semanas, nêÂ£o sêÂ³ reagir êÂ  êÂºltima mensagem.
- **A recuperaêÂ§êÂ£o êÂ© a espinha do dia.** Abrir cada dia com como vocêÂª de fato recuperou, e entêÂ£o ligar isso ao que vocêÂª fez, te ensina as suas prêÂ³prias alavancas.
- **Os dados do dono sempre vencem.** Qualquer dica externa êÂ© reconciliada com os seus prêÂ³prios nêÂºmeros.
- **Trancado por padrêÂ£o.** Projeto privado, service-role no lado do servidor, segredos em `~/.env`, fora do git.
- **NêÂ£o êÂ© um mêÂ©dico.** êâ° uma ferramenta de acompanhamento e raciocêÂ­nio que te encaminha a profissionais de verdade para qualquer coisa clêÂ­nica.

---

## FAQ

**Isto êÂ© aconselhamento mêÂ©dico?** NêÂ£o, veja "Importante: nêÂ£o êÂ© aconselhamento mêÂ©dico" acima. êâ° um blueprint de software; verifique tudo com os seus prêÂ³prios mêÂ©dicos.

**Eu preciso de um WHOOP?** NêÂ£o. O WHOOP êÂ© o exemplo trabalhado, mas o mesmo padrêÂ£o de OAuth + sync diêÂ¡rio serve para Oura, Garmin, Fitbit ou registro manual. O coach e o dashboard funcionam com o que quer que chegue na tabela `vitals`.

**Quanto custa rodar?** O tier gratuito do Supabase dêÂ¡ conta de uma pessoa. VocêÂª paga pelas chamadas ao LLM, embeddings (centavos) e a visêÂ£o do Gemini para fotos. A API do WHOOP êÂ© gratuita com uma assinatura.

**Onde meus dados ficam?** No seu prêÂ³prio projeto Supabase privado, trancado (service-role no lado do servidor, RLS ligado sem policies). Nada sai exceto as chamadas ao LLM que vocêÂª escolher fazer.

**Pode diagnosticar ou mudar minha medicaêÂ§êÂ£o?** NêÂ£o, e ele êÂ© explicitamente instruêÂ­do a nêÂ£o fazer isso. Ele sinaliza preocupaêÂ§êÂµes clêÂ­nicas em direêÂ§êÂ£o a um mêÂ©dico e nunca toca em medicaêÂ§êÂµes.

**QuêÂ£o precisos sêÂ£o os macros das fotos de comida?** SêÂ£o estimativas de visêÂ£o, boas para acompanhar tendêÂªncias, nêÂ£o um substituto para pesar a comida. O coach avisa quando estêÂ¡ chutando, e vocêÂª ainda deve passar qualquer coisa que importe por um profissional.

---

## Importante: nêÂ£o êÂ© aconselhamento mêÂ©dico

Este repositêÂ³rio êÂ© um **blueprint de software** para construir um assistente pessoal de acompanhamento de saêÂºde. **NêÂ£o** êÂ© aconselhamento mêÂ©dico, nutricional ou de fitness, e nada nele êÂ© uma recomendaêÂ§êÂ£o para vocêÂª.

- **êâ° a experiêÂªncia de uma pessoa.** Cada meta, marcador, suplemento e hêÂ¡bito referenciado aqui êÂ© um exemplo do que funcionou para o autor, que trabalhou com mêÂ©dicos qualificados a cada passo. A sua fisiologia, exames e riscos sêÂ£o diferentes.
- **Consulte profissionais, sempre.** Antes de agir sobre qualquer valor, painel, suplemento ou plano, converse com o seu mêÂ©dico e os especialistas pertinentes, e tenha os seus prêÂ³prios exames interpretados pelos seus prêÂ³prios profissionais, a cada passo do caminho.
- **A IA pode alucinar.** O coach êÂ© um modelo de linguagem grande. Ele pode estar confiantemente errado, perder contexto ou inventar detalhes. Trate cada recomendaêÂ§êÂ£o que ele produzir como um gatilho para verificar com um mêÂ©dico, nêÂ£o como direêÂ§êÂ£o a seguir. Passe as sugestêÂµes da IA por profissionais de verdade, exatamente como o autor fez.
- **As decisêÂµes sobre a sua saêÂºde sêÂ£o suas.** Os autores e contribuidores nêÂ£o aceitam nenhuma responsabilidade por como vocêÂª usa isto.

---

## PrêÂ©-requisitos

- **Python 3.9+** ê¢â¬â os scripts usam sêÂ³ a stdlib, exceto `advice.py` (`pip install requests`).
- **ffmpeg** ê¢â¬â sêÂ³ para `exercise_clip.py` (clipes de demonstraêÂ§êÂ£o de treino).
- **Supabase CLI** ê¢â¬â para aplicar as migrations.
- **Node** ê¢â¬â para rodar o agente + o servidor do dashboard.
- **Chaves de API** (veja [`agent/.env.example`](agent/.env.example)): bot do Telegram, Supabase, OpenAI (embeddings), Google/Gemini (visêÂ£o). Opcionais: WHOOP, Apify (`find-restaurants.sh`), uma API de vêÂ­deo (`exercise_clip.py`).

Copie `agent/.env.example` para `~/.env` e preencha. Nunca commite o seu `~/.env` real.

---

## OperaêÂ§êÂ£o

**Bucket de storage** ê¢â¬â um comando cria o bucket de fotos privado:
```bash
python3 agent/scripts/db.py mkbucket health-assets
```

**Agendamento**
- O sync do WHOOP êÂ© determinêÂ­stico; agende `agent/scripts/whoop-sync.py` algumas vezes pela manhêÂ£. Use [`agent/setup/whoop-sync.plist.example`](agent/setup/whoop-sync.plist.example) (launchd do macOS) ou [`agent/setup/crontab.example`](agent/setup/crontab.example) (Linux). O agendamento 7/10/13 pega a recuperaêÂ§êÂ£o sempre que o WHOOP pontua a noite; repetiêÂ§êÂµes sêÂ£o idempotentes.
- O check-in matinal aciona o agente (um turno do LLM), entêÂ£o dispare o prompt `/checkin` toda manhêÂ£ pelo scheduler da sua plataforma (o ClaudeClaw tem um embutido).

**O link `/healthdb`** ê¢â¬â o comando envia um botêÂ£o de deep-link para o dashboard, `https://<seu-host>/healthdb?token=<DASHBOARD_TOKEN>`. O token êÂ© guardado em um cookie HttpOnly no primeiro carregamento, e entêÂ£o removido da URL (veja [`agent/dashboard/routes.example.ts`](agent/dashboard/routes.example.ts)).

---

## Privacidade

Estes sêÂ£o dados sensêÂ­veis. O projeto Supabase êÂ© privado e trancado (service-role no lado do servidor, sem policies anon). Mantenha o seu `CLAUDE.md` real, valores de seed, fotos e `~/.env` fora do git. Este repositêÂ³rio êÂ© o blueprint higienizado, nêÂ£o os registros de ninguêÂ©m.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe