# 🟡 အဆင့် ၄ — Technology Stack

## Overview

NanoClaw သည် components အမျိုးမျိုးကို ပေါင်းစည်း၍ အလုပ်လုပ်ပါသည်။ တစ်ခုချင်းစီသော component သည် ကွဲပြားသော တာဝန်ရှိပါသည်။

---

## 4.1 Component Summary

| Component | Purpose | ရှင်းလင်းချက် |
|-----------|---------|-------------|
| **NanoClaw** (Node.js + TypeScript) | Orchestrator | Message loop, container management, channel routing |
| **Claude Agent SDK** | Agent logic | Isolated Docker containers ထဲတွင် agent run ခြင်း |
| **Baileys** | WhatsApp | WhatsApp Web protocol (business API မလိုပါ) |
| **mnemon** | Knowledge graph | SQLite + graph traversal CLI tool |
| **Ollama + nomic-embed-text** | Embeddings | Local vector embeddings — cloud calls မလိုပါ |
| **whisper.cpp** | Voice | Local voice transcription — on-device |
| **sharp** | Image | Image resize + processing |
| **OneCLI** | Security | Credential proxy — containers API keys မမြင်ရပါ |
| **SQLite** | Database | Message store, group registry, task scheduler |
| **systemd** | Process | Process management |

---

## 4.2 NanoClaw (Node.js + TypeScript)

NanoClaw ၏ core orchestrator ဖြစ်ပါသည်။

### တာဝန်များ

- **Message loop** — Channel အသီးသီးမှ incoming messages များကို လက်ခံခြင်း
- **Container management** — Docker container lifecycle ကို စီမံခြင်း
- **Channel routing** — Messages များကို သက်ဆိုင်ရာ agent သို့ route ပြုလုပ်ခြင်း
- **Task scheduling** — Cron/interval/once tasks များကို စီမံခြင်း
- **IPC** — Inter-process messaging (JSON file drops)

---

## 4.3 Claude Agent SDK

Agent logic ကို isolated Docker containers ထဲတွင် run ပြုလုပ်ပါသည်။

### Container Isolation

```
┌─────────────────────────────────────┐
│           NanoClaw Host             │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Container │  │Container │        │
│  │ Group A  │  │ Group B  │        │
│  │          │  │          │        │
│  │ Claude   │  │ Claude   │        │
│  │ Session  │  │ Session  │        │
│  │ mnemon   │  │ mnemon   │        │
│  │ FS       │  │ FS       │        │
│  └──────────┘  └──────────┘        │
└─────────────────────────────────────┘
```

---

## 4.4 Baileys (WhatsApp)

Baileys သည် WhatsApp Web protocol ကို implement ပြုလုပ်ထားသော library ဖြစ်ပါသည်။

- **Business API မလိုပါ** — WhatsApp Web protocol ကို directly အသုံးပြုပါသည်
- **Free** — Business API fees မရှိပါ
- **Full featured** — Messages, media, groups support

---

## 4.5 mnemon (Knowledge Graph)

Custom CLI knowledge graph tool ဖြစ်ပြီး—

- **SQLite backend** — Lightweight, reliable
- **Graph traversal** — Entry များကြား connection ရှာဖွေခြင်း
- **Semantic search** — Vector embeddings ဖြင့် query ပြုလုပ်ခြင်း
- **CLI interface** — Command line မှ အသုံးပြုနိုင်ခြင်း

### Global vs Local

| Store | တည်နေရာ | Access |
|-------|---------|--------|
| Global | `groups/global/` | All agents: read; Main: write |
| Local | `data/sessions/{group}/` | Per-group agent: write |

---

## 4.6 Ollama + nomic-embed-text

### Local Vector Embeddings

- **Model size:** 274MB
- **Runs on:** Raspberry Pi 5
- **Cloud calls:** မလိုပါ — အားလုံး local
- **Use case:** Semantic recall အတွက် vector embeddings ဖန်တီးခြင်း

### ဘာကြောင့် Local?

Knowledge base တွင် personal နှင့် policy-sensitive content ပါဝင်ပါသည်။ Local embedding သုံးခြင်းဖြင့် document content ကို network ပေါ်သို့ မပို့ပါ။

---

## 4.7 whisper.cpp (Voice Transcription)

### Local Voice Processing

- **Model:** base model
- **Runs on:** Raspberry Pi 5
- **Privacy:** Audio ကို device ပေါ်တွင်သာ process ပြုလုပ်ပါသည်
- **Speed:** Pi 5 တွင် practical use အတွက် လုံလောက်ပါသည်

### ဘာကြောင့် Local?

Voice notes တွင် private conversations ပါဝင်ပါသည်။ whisper.cpp local run ခြင်းဖြင့် audio ကို device ပေါ်တွင်သာ ထားရှိပါသည်။

---

## 4.8 sharp (Image Processing)

Claude multimodal calls မပြုလုပ်မီ images များကို resize နှင့် process ပြုလုပ်ပါသည်။

- **Resize** — Image size ကို လျှော့ချခြင်း
- **Format** — Image format ပြောင်းလဲခြင်း
- **Optimization** — API token usage လျှော့ချခြင်း

---

## 4.9 OneCLI (Credential Proxy)

Container များသည် raw API keys ကို ဘယ်တော့မှ မမြင်ရပါ။

### How It Works

```
Container → HTTPS request → OneCLI proxy → inject credentials → External API
```

- Container ထဲတွင် API key မရှိပါ
- OneCLI သည် HTTPS traffic ကို intercept ပြုလုပ်ပြီး credentials inject ပြုလုပ်ပါသည်
- Container ပျက်စီးပါက API key မပေါက်ကြားပါ

---

## 4.10 SQLite

| Use Case | ရှင်းလင်းချက် |
|----------|-------------|
| Message store | Messages များကို သိမ်းဆည်းခြင်း |
| Group registry | Group များကို စာရင်းပြုခြင်း |
| Task scheduler | Scheduled tasks များကို သိမ်းဆည်းခြင်း |

---

## 4.11 systemd

| Service | ရှင်းလင်းချက် |
|---------|-------------|
| `nanoclaw` | Main NanoClaw service |
| Article watcher | `inotifywait` ဖြင့် new articles detect ပြုလုပ်ခြင်း |

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Technology stack အားလုံးကို သိရှိပါသည်
- တစ်ခုချင်းစီသော component ၏ တာဝန်ကို နားလည်ပါသည်
- Local-first approach ၏ အကြောင်းရင်းကို သိရှိပါသည်

**နောက်အဆင့်:** [05-capabilities.md](./05-capabilities.md) — Key Capabilities
