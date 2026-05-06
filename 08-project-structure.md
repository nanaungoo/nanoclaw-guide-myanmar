# 🔴 အဆင့် ၈ — Project Structure

## Overview

NanoClaw ၏ project structure ကို ဤတွင် ဖော်ပြထားပါသည်။ Directory layout နှင့် file organization ကို နားလည်ခြင်းဖြင့် development ပိုမိုထိရောက်စွာ ပြုလုပ်နိုင်ပါသည်။

---

## 8.1 Root Directory Structure

```
nanoclaw/
├── src/                    # Orchestrator source (TypeScript)
├── container/              # Container-side code
├── groups/                 # Group data & knowledge
├── data/                   # Runtime data
├── scripts/                # Utility scripts
├── docs/                   # Documentation
├── package.json
└── tsconfig.json
```

---

## 8.2 src/ — Orchestrator Source

NanoClaw ၏ core TypeScript source code ဖြစ်ပါသည်။

```
src/
├── channels/               # Channel adapters
│   ├── whatsapp.ts         # WhatsApp (Baileys)
│   ├── telegram.ts         # Telegram
│   ├── slack.ts            # Slack
│   ├── discord.ts          # Discord
│   └── gmail.ts            # Gmail
├── container-runner.ts     # Docker container lifecycle
├── task-scheduler.ts       # Cron/interval/once scheduler
├── ipc.ts                  # Inter-process messaging
└── index.ts                # Main entrypoint
```

### Key Files

| File | တာဝန် |
|------|-------|
| `container-runner.ts` | Docker container create/start/stop |
| `task-scheduler.ts` | Scheduled tasks စီမံခြင်း |
| `ipc.ts` | JSON file drops ဖြင့် inter-process messaging |

---

## 8.3 container/ — Container-Side Code

Docker container ထဲတွင် run ပြုလုပ်သော code ဖြစ်ပါသည်။

```
container/
├── agent-runner/           # Agent entrypoint
│   ├── index.ts            # Agent main logic
│   └── ...
├── skills/                 # Container-side skill markdown files
│   ├── skill-1.md
│   └── skill-2.md
└── mnemon                  # Compiled mnemon binary
```

### Components

| Component | ရှင်းလင်းချက် |
|-----------|-------------|
| `agent-runner/` | Container ထဲတွင် run ပြုလုပ်သော agent entrypoint |
| `skills/` | Container-side skill files (SKILL.md format) |
| `mnemon` | Compiled binary — knowledge graph CLI tool |

---

## 8.4 groups/ — Group Data & Knowledge

```
groups/
├── global/                 # Shared knowledge
│   ├── CLAUDE.md           # Global agent instructions
│   ├── wiki/               # Synthesised wiki pages
│   │   ├── entities/
│   │   ├── concepts/
│   │   └── timelines/
│   ├── transcripts/        # Speech transcripts
│   └── articles/           # Saved articles
├── whatsapp_group-a/       # Per-group data
│   ├── CLAUDE.md           # Group-specific instructions
│   ├── attachments/        # Received files
│   └── conversations/      # Chat history
└── whatsapp_group-b/
    └── ...
```

### Global vs Per-Group

| Store | တည်နေရာ | Content | Access |
|-------|---------|---------|--------|
| Global | `groups/global/` | Shared knowledge | All read; Main write |
| Per-Group | `groups/{channel}_{group}/` | Group-specific | That group only |

---

## 8.5 data/ — Runtime Data

```
data/
├── sessions/
│   ├── group-a/
│   │   ├── claude-session/ # Claude conversation state
│   │   ├── mnemon/         # Local knowledge graph
│   │   └── ipc/            # IPC streams
│   └── group-b/
│       └── ...
└── ipc/
    ├── group-a/            # Message drop directory
    │   ├── incoming/
    │   └── outgoing/
    └── group-b/
        └── ...
```

### Per-Group Runtime Data

| Directory | ရှင်းလင်းချက် |
|-----------|-------------|
| `sessions/{group}/claude-session/` | Claude conversation state |
| `sessions/{group}/mnemon/` | Local knowledge graph DB |
| `ipc/{group}/` | Message drop directories |

---

## 8.6 scripts/ — Utility Scripts

```
scripts/
├── watch-articles.sh       # inotifywait watcher
├── pre-check.sh            # Task pre-check script
└── sync-obsidian.sh        # Obsidian sync script
```

### watch-articles.sh

`inotifywait` ကို အသုံးပြုပြီး new article တွေ့ရှိပါက IPC ingest task ကို trigger ပြုလုပ်ပါသည်။

```bash
#!/bin/bash
inotifywait -m /path/to/articles/ -e create |
while read dir event file; do
  # IPC ingest task trigger
  echo '{"type":"ingest","file":"'$file'"}' > /path/to/ipc/incoming/$file.json
done
```

---

## 8.7 docs/ — Documentation

```
docs/
├── obsidian-setup/         # Mac Mini rsync scripts
│   ├── rsync.sh
│   └── com.nanoclaw.obsidian-sync.plist
└── architecture.md         # Architecture documentation
```

### Obsidian Setup

Mac Mini ပေါ်တွင် rsync scripts နှင့် launchd plist ပါဝင်ပါသည်။

---

## 8.8 Naming Conventions

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `{channel}_{group}` | Per-group directory naming |
| `CLAUDE.md` | Agent instructions file |
| `*.plist` | macOS launchd config |

---

## 8.9 Group Folder Validation Rules

| Rule | ဥပမာ |
|------|-------|
| Alphanumeric | `group123` ✅ |
| Hyphens | `my-group` ✅ |
| Underscores | `my_group` ✅ |
| Path traversal | `../etc` ❌ |
| Special chars | `group@#$` ❌ |

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Project structure ကို နားလည်ပါသည်
- Directory layout ကို သိရှိပါသည်
- File organization ကို လိုက်နာနိုင်ပါသည်

**နောက်အဆင့်:** [09-deployment.md](./09-deployment.md) — Raspberry Pi Deployment
