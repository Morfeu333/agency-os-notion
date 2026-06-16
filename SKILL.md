---
name: agency-os-notion
description: Preenche o Agency OS Notion (workspace Automatrix/Herberth) a partir de reunião ou walkthrough — projeto, tasks, contacts (sem duplicatas), meeting record e blocos linkados.
---

# Agency OS Notion — Skill de Preenchimento

Transforma uma transcrição/walkthrough de reunião em um projeto completo no Agency OS do Notion, seguindo o padrão estabelecido no workspace.

## Quando usar

- Após extrair walkthrough de reunião com cliente ou colaborador
- Ao criar ou atualizar um projeto no portfólio da Automatrix
- Para registrar meetings, criar tasks e linkar tudo ao projeto

---

## Estrutura Visual do Agency OS

O workspace tem um **Hub** com 5 tiles navegáveis:

```
Agency OS Hub
├── Projects    → DB de projetos (clientes e internos)
├── Contacts    → DB de pessoas (clientes, colaboradores, qualquer um)
├── Tasks       → DB de tarefas vinculadas a projetos
├── Meetings    → DB de reuniões vinculadas a projetos
└── Analytics   → Painéis de métricas
```

**Página de Projeto tem 4 abas:**
- `Company` — página principal com blocos de conteúdo
- `Tasks` — tasks vinculadas (via relação "Client")
- `Contacts` — contatos vinculados
- `Meetings` — meetings vinculados (via relação "Client") ← aparece aqui automaticamente quando linkado

Cada projeto tem uma **sub-página "Client Portal"** com:
- `Credentials` — DB de acessos/credenciais (Software Name · Email · Pass)
- `Project Launch and Timeline` — kanban de fases (Blocked/Not Started/In Progress/Complete)

---

## Databases Principais

| Database | ID |
|---|---|
| Projects/Client DB | `30384064-5b17-81a6-8abf-c1703f015dc4` |
| Tasks DB | `30384064-5b17-817a-beb0-dc595b4f4ed0` |
| Meetings DB | `30384064-5b17-8179-ba19-ceb9e82f88bf` |
| Contacts DB | `30384064-5b17-811d-ae7b-f97a8f437af3` |

**Profile Notion:** `picinguaba` | Token: `~/.config/notion/api_key`
**Workspace ID:** `86084064-5b17-8194-a129-0003c8992096`

> ⚠️ NÃO criar databases novos dentro de projetos — isso não é papel desta skill.
> O banco de vídeos e outros DBs globais são gerenciados por skills específicas (ex: video-walkthrough).

---

## Pipeline Completo (ordem de execução)

### 1. Ler a transcrição/walkthrough

```bash
# De transcript.json local
python3 -c "import json,sys; print(json.load(open('/tmp/REPO/transcript.json'))['text'])"

# Do GitHub
gh api repos/Morfeu333/<repo>/contents/WALKTHROUGH.md | \
  python3 -c "import json,sys,base64; print(base64.b64decode(json.load(sys.stdin)['content']).decode())"
```

### 2. Extrair informações da reunião

**Para o projeto:**
- Nome do cliente/empresa e projeto
- Tipo de serviço (WhatsApp Automation, AI Agent, etc.)
- Stack técnica (Backend, Frontend, Plataformas, LLMs)
- País e indústria
- Credenciais mencionadas
- Processo/fluxo mapeado

**Pessoas presentes (→ viram Contacts):**
- Identificar todos os participantes pelo nome
- Para cada pessoa: nome, papel na reunião (cliente? colaborador? stakeholder?)
- Se não identificados pelo transcript, **perguntar ao usuário**

**Action items (→ viram Tasks):**
- "eu vou fazer/configurar X" → Automation (Lucas executa)
- "você precisa passar/mandar X" → Client Action (cliente executa)
- "a gente precisa de X" → Internal (equipe Automatrix)
- Cada task identificada precisa de: nome, tipo, notas detalhadas, **prazo estimado**

### 3. Criar ou atualizar o projeto

**Primeiro: verificar se já existe**
```bash
notion db query 30384064-5b17-81a6-8abf-c1703f015dc4 -f json | \
  python3 -c "import json,sys; [print(p['id'], p['properties']['Name']['title'][0]['text']['content']) for p in json.load(sys.stdin) if p.get('properties')]" 2>/dev/null
```

**Se não existe, criar:**
```bash
notion db add 30384064-5b17-81a6-8abf-c1703f015dc4 \
  "Name=<Nome do Projeto>" \
  "Client Status=Start Implementation" 2>&1
PROJECT_ID=$(... | grep "^ID:" | awk '{print $2}')
```

**Atualizar propriedades:**
```bash
notion page set $PROJECT_ID \
  "Client Status=<Pre-Onboarding|Start Implementation|Active|Paused|Churned>" \
  "Company=<nome da empresa>" \
  "Country=<Brazil|USA|etc>" \
  "Industry=<setor>" \
  "Service Type=<tipo de serviço>" \
  "Backend=<sistemas>" \
  "Platforms=<plataformas>" \
  "Description=<resumo 2-3 frases>" \
  "Integrations Needed=<integrações>" \
  "LLMs=<modelos usados>" \
  "Timeline=<fases>" \
  "Meeting Date=<YYYY-MM-DD>" \
  "Comms Channel=<WhatsApp|Email|Notion>" \
  "Tech Database=<CRM/sistema principal>"
```

**Status válidos para `Client Status`:**
- `Pre-Onboarding` — contato inicial, sem compromisso
- `Start Implementation` — em implementação ativa ← padrão
- `Active` — sistema em produção
- `Paused` — pausado
- `Churned` — encerrado

**Projetos internos** (sem cliente externo): usar `Company=Automatrix`, `Industry=Internal Operations`.

### 4. Gerenciar Contacts — SEM DUPLICATAS

> ⚠️ CRÍTICO: sempre verificar se o contato já existe antes de criar. Contatos duplicados são proibidos.

**Contact = qualquer pessoa ligada ao projeto** — cliente, colaborador, parceiro. O *projeto* representa o cliente, não a pessoa.

**Verificar existência:**
```bash
# Buscar por nome no DB de Contacts
notion db query 30384064-5b17-811d-ae7b-f97a8f437af3 -f json | \
  python3 -c "
import json, sys
data = json.load(sys.stdin)
for p in data:
    name = p.get('properties',{}).get('Name',{}).get('title',[{}])[0].get('text',{}).get('content','')
    if '<nome>' in name.lower():
        print(p['id'], name)
"
```

**Se existe → atualizar com novas informações:**
```bash
# Adicionar nova informação ao campo Perfil
notion block append $CONTACT_ID -t paragraph "<nova informação extraída da reunião>"
# Atualizar propriedades se estiverem vazias
notion page set $CONTACT_ID "Email=<email>" "Phone=<telefone>"
```

**Se não existe → criar e preencher:**
```bash
RESULT=$(notion db add 30384064-5b17-811d-ae7b-f97a8f437af3 \
  "Name=<Nome Completo>" \
  "Email=<email se disponível>" \
  "Phone=<telefone se disponível>" \
  "Role/Title=<cargo ou papel no projeto>" 2>&1)
CONTACT_ID=$(echo "$RESULT" | grep "^ID:" | awk '{print $2}')

# Adicionar seção Perfil com contexto
notion block append $CONTACT_ID -t h2 "Perfil"
notion block append $CONTACT_ID -t paragraph "<resumo: quem é, histórico, especialidade, contexto relevante>"
notion block append $CONTACT_ID -t h2 "Links"
notion block append $CONTACT_ID -t bullet "LinkedIn: <se conhecido>"
notion block append $CONTACT_ID -t bullet "GitHub: <se conhecido>"
```

> Se email/telefone não disponíveis na transcrição: **sempre perguntar ao usuário** antes de salvar o contato incompleto.

**Linkar contact ao projeto:**
```bash
notion page link "$CONTACT_ID" --prop "Projects" --to "$PROJECT_ID" 2>/dev/null || true
notion page link "$PROJECT_ID" --prop "Contacts" --to "$CONTACT_ID" 2>/dev/null || true
```

### 5. Adicionar blocos de conteúdo na página do projeto

```bash
PAGE_ID=$PROJECT_ID

notion block append $PAGE_ID -t h2 "🔐 Credenciais Necessárias"
notion block append $PAGE_ID -t bullet "<sistema>: <responsável> — <status: já tem / pendente>"

notion block append $PAGE_ID -t h2 "🗺️ Pipeline / Fluxo Mapeado"
notion block append $PAGE_ID -t numbered "<passo 1>"
notion block append $PAGE_ID -t numbered "<passo 2>"

notion block append $PAGE_ID -t h2 "⚠️ Observações Técnicas"
notion block append $PAGE_ID -t bullet "<observação ou restrição técnica>"
```

**Tipos de bloco:** `h1`, `h2`, `h3`, `paragraph`, `bullet`, `numbered`, `quote`, `code`, `callout`, `divider`

### 6. Registrar no Meetings DB e linkar ao projeto

> Meetings vão no DB global e aparecem automaticamente na aba Meetings do projeto quando linkados via relação "Client".
> Uma meeting pode ser linkada a **mais de um projeto** se a reunião cobriu múltiplos.

```bash
RESULT=$(notion db add 30384064-5b17-8179-ba19-ceb9e82f88bf \
  "Name=<Tipo> — <Tema Principal>" \
  "Date=<YYYY-MM-DD>" \
  "Type=<Onboarding|Sales|Kickoff|Progress|Team Sync|Client Meeting>" \
  "Language=<PT-BR|EN|Misto>" \
  "Duration (min)=<número>" \
  "Speakers=<número>" \
  "Words=<número>" \
  "Status=Walkthrough Published" \
  "Recording=https://github.com/Morfeu333/<repo-walkthrough>" \
  "Action Items=<número>" \
  "Notes=<resumo 2-3 frases>" 2>&1)

MEETING_ID=$(echo "$RESULT" | grep "^ID:" | awk '{print $2}')

# Linkar ao(s) projeto(s)
notion page link "$MEETING_ID" --prop "Client" --to "$PROJECT_ID"
notion page link "$PROJECT_ID" --prop "Meetings" --to "$MEETING_ID"
```

**Campo "Recording"** = URL do GitHub do walkthrough (ex: `https://github.com/Morfeu333/2026-06-03-reuniao-walkthrough`)

**Padrão de nome de meeting:** `<Tipo> — <Tema Principal>`
- Exemplos: `Demo Completo — Processo Chatwoot + Salesforce + Gov.br`
- `Kickoff — Automação WhatsApp + AI Agent Repasse Jave`
- `Team Sync — Agency OS Estrutura e Melhorias`

### 7. Criar Tasks com prazo

> Tasks precisam de **Due Date com hora** sempre que possível.
> Tags especiais: `"ALTA PRIORIDADE — <motivo>"` e `"Frame da Reunião — M:SS"` quando referencia um momento do vídeo.

```bash
create_task() {
  local tname="$1"
  local ttype="$2"    # Automation | Internal | Client Action
  local tnotes="$3"
  local tdue="$4"     # YYYY-MM-DDTHH:MM:00 (ex: 2026-06-08T09:00:00)
  local tpriority="$5" # alta | media | baixa (opcional)

  RESULT=$(notion db add 30384064-5b17-817a-beb0-dc595b4f4ed0 \
    "Name=$tname" \
    "Status=Not Started" \
    "Type=$ttype" \
    "Notes=$tnotes" \
    "Due Date=$tdue" 2>&1)

  TASK_ID=$(echo "$RESULT" | grep "^ID:" | awk '{print $2}')
  if [ -n "$TASK_ID" ]; then
    notion page link "$TASK_ID" --prop "Client" --to "$PROJECT_ID"
    notion page link "$PROJECT_ID" --prop "Tasks" --to "$TASK_ID"
    # Linkar contatos relevantes à task se identificados
    # notion page link "$TASK_ID" --prop "Contacts" --to "$CONTACT_ID"
    echo "✓ $TASK_ID | $tname"
  fi
}

create_task \
  "Configurar API Oficial WhatsApp Meta" \
  "Automation" \
  "Contexto detalhado de como fazer + estado atual + referências técnicas" \
  "2026-06-08T09:00:00" \
  "alta"
```

**Status válidos:** `Not Started` · `In Progress` · `Complete` · `BLOCKED`

**Tipos:** `Automation` (Lucas implementa) · `Internal` (equipe Automatrix) · `Client Action` (cliente faz)

**Sempre pedir prazo estimado** se não mencionado na reunião.

### 8. Verificar resultado final

```bash
# Propriedades do projeto
notion page props $PROJECT_ID

# Tasks linkadas
notion db query 30384064-5b17-817a-beb0-dc595b4f4ed0 \
  --filter '{"property":"Client","relation":{"contains":"'$PROJECT_ID'"}}' \
  -f table

# Contacts linkados
notion db query 30384064-5b17-811d-ae7b-f97a8f437af3 \
  --filter '{"property":"Projects","relation":{"contains":"'$PROJECT_ID'"}}' \
  -f table

# Abrir projeto no browser
notion page open $PROJECT_ID
```

---

## Extração de Action Items da Transcrição

**Frases → Tasks:**
| Frase | Tipo |
|---|---|
| "eu vou fazer/resolver/configurar X" | Automation |
| "você precisa passar/mandar X" | Client Action |
| "a gente precisa de X" | Internal |
| "beleza, aí a gente faz X" | Automation |
| "você me chama quando tiver X" | Client Action |
| "depois me manda X" | Client Action |
| "vou verificar / vou checar" | Internal |

**Frases → Credenciais:**
| Frase | Ação |
|---|---|
| "tem o login?" / "me passa o acesso" | Registrar como credencial necessária no Client Portal |
| "preciso entrar no computador" | Acesso via AnyDesk — solicitar ao cliente |
| "vocês têm todos os acessos?" | Mapear quais sistemas precisam de acesso |

**Frases → Contatos a criar/atualizar:**
| Indicador | Ação |
|---|---|
| Nome mencionado pela 1ª vez | Verificar no DB de Contacts → criar se não existe |
| Nova informação sobre alguém | Atualizar perfil do contato existente |
| Speaker não identificado | Perguntar ao usuário quem é |

---

## Padrão de Nomenclatura

| Tipo | Padrão | Exemplo |
|---|---|---|
| Projeto | Cliente + tecnologia principal | `Junior Whatsapp`, `Agentes Facebook Openclaw` |
| Projeto interno | Área + tema | `Organização de Arquivos — Mac → Xeon` |
| Meeting | Tipo — Tema | `Demo Completo — Chatwoot + Salesforce` |
| Task | Verbo + contexto | `Configurar API Oficial WhatsApp Meta` |
| Contact | Nome completo | `Junior Maurício`, `Leo` |

---

## Projetos Ativos (referência rápida)

| Projeto | ID | Cliente | Status |
|---|---|---|---|
| Junior Whatsapp | `36d840645b178015b1bdfdd42a1b0f5f` | Repasse Jave | Start Implementation |
| Agentes Facebook Openclaw | `37284064-5b17-8167-...` | Automatrix | In Progress |
| Organização de Arquivos Mac→Xeon | `377840645b1780a9a925d4065c550420` | Automatrix (interno) | Start Implementation |
| Telemedicina | (buscar no DB) | UBS Digital / Junior | Pre-Onboarding |

---

## Contatos Conhecidos (verificar antes de criar)

| Nome | Papel | Projetos |
|---|---|---|
| Leo | Dev Full-Stack / Tech Lead Automatrix | Agentes Facebook Openclaw + outros |
| Junior / Maurício | Cliente UBS Digital | Telemedicina + Junior Whatsapp |
| Yara | Colaboradora Automatrix | Todos (acesso Xeon) |
| Lucas Felipe (Automatrix) | Dono / executor | Todos |

---

## O que esta skill NÃO faz

- ❌ Criar databases novos dentro de projetos
- ❌ Gerenciar o banco de vídeos (71c840...) — isso é da skill `video-walkthrough`
- ❌ Upload de vídeos ou arquivos — isso é da skill `video-walkthrough`
- ❌ Criar Client Portal ou sub-páginas estruturais — usar o template do Notion

---

## Exemplo Completo Preenchido

**Projeto:** Junior Whatsapp (`36d840645b178015b1bdfdd42a1b0f5f`)
- Company: Repasse Jave · Service: WhatsApp Automation + AI Agent
- Backend: Chatwoot, Salesforce, WhatsApp API Meta · Status: Start Implementation
- 8 tasks criadas, 1 meeting linkado, 2 contacts (Junior, Lucas)

**Meeting:** Demo Completo — Processo Chatwoot + Salesforce + Gov.br
- ID: `37484064-5b17-81f6-8e01-f1980a4e15f0`
- 52 min · 4 speakers · 6944 palavras · PT-BR
- Recording: https://github.com/Morfeu333/2026-06-03-reuniao-1333-walkthrough
