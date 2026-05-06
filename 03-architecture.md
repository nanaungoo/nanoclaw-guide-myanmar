# 🟡 အဆင့် ၃ — Architecture အဆင့်ဆင့်

## Overview

NanoClaw ၏ architecture သည် အဆင့် ၃ ဆင့်ဖြင့် ဖွဲ့စည်းထားပါသည်။ တစ်ဆင့်ချင်းစီသည် ကွဲပြားသော တာဝန်ရှိပြီး အတူတကွ အလုပ်လုပ်ပါသည်။

---

## 3.1 Architecture Overview

```
Raw sources          →    mnemon graph         →    wiki pages
(transcripts/            (structured facts,         (narrative syntheses,
 articles,                graph nodes,               human-readable,
 web clips)               semantic retrieval)        cross-referenced)
         ↑                      ↑                          ↑
   ingest pipeline        auto-recall hook          synthesise operation
```

---

## 3.2 Layer 1 — Raw Sources (အကြမ်းအရင်းအမြစ်များ)

Raw sources များသည် archival files များဖြစ်ပြီး storage ပြီးနောက် **ဘယ်တော့မှ ပြင်ဆင်မပြုလုပ်ပါ**။

### Source Types

| Source | ရှင်းလင်းချက် |
|--------|-------------|
| Speech transcripts | Speeches များကို markdown format ဖြင့် သိမ်းဆည်းခြင်း |
| Articles | URL ingest သို့မဟုတ် Obsidian Web Clipper မှ ကယ်တင်ခြင်း |
| Web clips | Mobile web clipping မှတစ်ဆင့် |
| Conversations | Messaging channel conversations |

### Ingest Pipeline

Raw sources များကို ingest pipeline မှတစ်ဆင့် mnemon graph ထဲသို့ ထည့်သွင်းပါသည်။

```
Obsidian Web Clipper → iCloud → Pi → ingest pipeline → mnemon graph
```

---

## 3.3 Layer 2 — mnemon Knowledge Graph (ဗဟုသုတ ဂရပ်)

**mnemon** သည် custom CLI knowledge graph tool ဖြစ်ပြီး SQLite ကို backend အဖြစ် အသုံးပြုပါသည်။

### Entry Structure

Graph entry တစ်ခုတွင်—

| Field | ရှင်းလင်းချက် |
|-------|-------------|
| `content` | Fact/insight ၏ အကြောင်းအရာ |
| `category` | အမျိုးအစား (e.g., "language-learning", "policy") |
| `importance` | အရေးကြီးမှု အဆင့် (0.0 - 1.0) |
| `tags` | စာရင်းဝင် tags များ |
| `timestamp` | ဖန်တီးချိန် |
| `edges` | သက်ဆိုင်သော entries များသို့ graph connections |

### Semantic Retrieval

Ollama + nomic-embed-text ကို အသုံးပြုပြီး local vector embeddings ဖြင့် semantic query ပြုလုပ်ပါသည်။

```
User message → nomic-embed-text → vector → semantic search → relevant entries
```

### Global နှင့် Local Stores

| Store | ရှင်းလင်းချက် | Access |
|-------|-------------|--------|
| Global | အဖွဲ့အားလုံး မျှဝေသုံးသော knowledge | Non-main agents: read-only |
| Local | Group တစ်ခုချင်းစီ၏ memory | ထို group ၏ agent သာ write ပြုလုပ်နိုင် |

---

## 3.4 Layer 3 — Wiki Pages (စာမျက်နှာများ)

Wiki pages များသည် mnemon facts များမှ compile ပြုလုပ်ထားသော synthesised markdown files များ ဖြစ်ပါသည်။

### Directory Structure

```
wiki/
├── entities/         # လူများ, အဖွဲ့အစည်းများ, နိုင်ငံများ
│   ├── user.md
│   └── organization-x.md
├── concepts/         # အယူအဆများ, နည်းပညာများ
│   ├── ai-safety.md
│   └── diplomacy.md
└── timelines/        # အချိန်အလိုက် ဖြစ်ရပ်များ
    ├── 2026-q1.md
    └── 2026-q2.md
```

### Wiki vs Raw Extracts

| Feature | Raw Extract | Wiki Page |
|---------|-----------|-----------|
| Format | Individual facts | Full narrative |
| Cross-reference | မရှိပါ | Cross-references ပါဝင်ပါသည် |
| Human-readable | ကန့်သတ်ချက်ရှိပါသည် | ဖတ်ရလွယ်ကူပါသည် |
| Correctable | ခက်ခဲပါသည် | ပြင်ဆင်နိုင်ပါသည် |

### Obsidian Integration

Wiki pages များကို macOS/iOS ရှိ Obsidian vault တွင် browse ပြုလုပ်နိုင်ပါသည်။

```
Pi (wiki pages) → rsync → Mac Mini → iCloud → Obsidian (macOS/iOS)
```

---

## 3.5 Data Flow Diagram

```
┌─────────────────────────────────────────────────────┐
│                    NanoClaw Pi                       │
│                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐  │
│  │  Layer 1  │    │  Layer 2  │    │   Layer 3    │  │
│  │   Raw     │───→│  mnemon   │───→│    Wiki      │  │
│  │  Sources  │    │  Graph    │    │   Pages      │  │
│  └──────────┘    └──────────┘    └──────────────┘  │
│       ↑               ↑                ↑            │
│  ingest pipeline  auto-recall    synthesise         │
│                                      │              │
│                                      ▼              │
│                               ┌──────────────┐     │
│                               │   Obsidian    │     │
│                               │  (macOS/iOS)  │     │
│                               └──────────────┘     │
└─────────────────────────────────────────────────────┘
```

---

## 3.6 Agent Invocation Flow

Agent ကို invoke ပြုလုပ်တိုင်း—

```
1. User message ရောက်ရှိ
2. Semantic recall ပြုလုပ် (mnemon graph ထဲမှ relevant facts ရှာဖွေ)
3. Relevant facts ကို system reminder အဖြစ် inject
4. Claude Agent ကို invoke (facts + user message ဖြင့်)
5. Agent response ပြန်ပို့
```

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- ၃ ဆင့် architecture ကို နားလည်ပါသည်
- mnemon knowledge graph ကို သိရှိပါသည်
- Wiki pages system ကို နားလည်ပါသည်
- Data flow ကို လိုက်နာနိုင်ပါသည်

**နောက်အဆင့်:** [04-tech-stack.md](./04-tech-stack.md) — Technology Stack
