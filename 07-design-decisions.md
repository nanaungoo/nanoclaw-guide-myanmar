# 🔴 အဆင့် ၇ — Design Decisions & Reasoning

## Overview

NanoClaw တွင် စိတ်ဝင်စားဖွယ် design decisions အမျိုးမျိုးရှိပါသည်။ တစ်ခုချင်းစီ၏ reasoning ကို ဤတွင် ဖော်ပြထားပါသည်။

---

## 7.1 ဘာကြောင့် Docker Container per Group (တစ်ခုတည်း Process မဟုတ်)?

### ပြဿနာ

Process တစ်ခုတည်းဖြင့် run ပါက—

- Group A ၏ agent သည် Group B ၏ files များကို ဖတ်နိုင်ပါသည်
- Group A ၏ agent ပျက်စီးပါက အားလုံးထိခိုက်ပါသည်
- Claude session များ ရောနှောနိုင်ပါသည်

### ဖြေရှင်းနည်း

Docker container per group—

| Feature | အကျိုးကျေးဇူး |
|---------|-------------|
| Clean environment | Group တစ်ခုချင်းစီ သီးခြား |
| Own filesystem | အခြား group ၏ files များ မမြင်ရပါ |
| Own Claude session | Conversation ရောနှောမှု မရှိပါ |
| Crash isolation | Agent ပျက်စီးပါက ထို group သာထိခိုက်ပါသည် |
| Idle shutdown | Conversation activity မရှိပါက container ပိတ်ပါသည် |

---

## 7.2 ဘာကြောင့် iCloud + rsync (git မဟုတ်)?

### ပြဿနာ

iOS တွင် git clients များသည်—

- `obsidian-git` — unreliable auth ရှိပါသည်
- `isomorphic-git` — clone failures ဖြစ်ပါသည်
- iOS git ecosystem သည် မတည်ငြိမ်ပါ

### ဖြေရှင်းနည်း

iCloud + rsync bridge—

| Component | တာဝန် |
|-----------|-------|
| Pi | Wiki pages ဖန်တီးခြင်း |
| rsync | Directional sync (Pi → Mac Mini) |
| Mac Mini | Bridge (always on, same LAN) |
| iCloud | iOS native sync |
| Obsidian | Browse + Web Clip |

### Data Flow

```
Pi → rsync → Mac Mini → iCloud → Obsidian (macOS/iOS)
Obsidian → Web Clip → iCloud → Mac Mini → Pi → ingest
```

---

## 7.3 ဘာကြောင့် mnemon + Wiki Pages (RAG မဟုတ်)?

### RAG ၏ ကန့်သတ်ချက်များ

- Raw text chunks များကို retrieve ပြုလုပ်ပါသည်
- Synthesised knowledge မဟုတ်ပါ
- Cross-reference မရှိပါ
- Human review ခက်ခဲပါသည်

### NanoClaw ၏ ဖြေရှင်းနည်း

**Two-tier design:**

| Tier | Purpose | Output |
|------|---------|--------|
| mnemon | Recall | Structured facts, graph nodes, semantic retrieval |
| Wiki | Synthesis | Narrative syntheses, human-readable, cross-referenced |

### အကျိုးကျေးဇူးများ

1. **Retrieval vs Presentation separation** — mnemon သည် recall, wiki သည် synthesis
2. **Human review** — Wiki pages များကို ဖတ်/ပြင် နိုင်ပါသည်
3. **Cross-references** — Entries များကြား connection ရှိပါသည်
4. **Importance ranking** — Facts များကို အရေးကြီးမှုအလိုက် အဆင့်သတ်မှတ်ပါသည်

### Karpathy's LLM Wiki Concept

Andrej Karpathy ၏ concept မှ လှုံ့ဆေားထားခြင်း ဖြစ်ပါသည်။

> "Raw sources များကို index လုပ်ခြင်းထက် structured knowledge အဖြစ် extract ပြုလုပ်ခြင်း ပိုမိုထိရောက်ပါသည်"

---

## 7.4 ဘာကြောင့် Local Embeddings?

### ပြဿနာ

Knowledge base တွင်—

- Personal content — ကိုယ်ရေးကိုယ်တာ အချက်အလက်များ
- Policy-sensitive content — မူဝါဒဆိုင်ရာ အချက်အလက်များ

Cloud embedding service သုံးပါက content ကို network ပေါ်သို့ ပို့ရပါသည်။

### ဖြေရှင်းနည်း

Ollama + nomic-embed-text ကို Pi ပေါ်တွင် locally run ပြုလုပ်ပါသည်။

| Feature | အကျိုးကျေးဇူး |
|---------|-------------|
| Local | Document content ကို network ပေါ်သို့ မပို့ပါ |
| 274MB model | Pi 5 တွင် လုံလောက်ပါသည် |
| Fast enough | Practical use အတွက် မြန်ပါသည် |

---

## 7.5 ဘာကြောင့် whisper.cpp Local?

### အကြောင်းရင်း

Voice notes တွင် private conversations ပါဝင်ပါသည်။

| Feature | အကျိုးကျေးဇူး |
|---------|-------------|
| On-device | Audio ကို device ပေါ်တွင်သာ ထားရှိပါသည် |
| base model | Pi 5 တွင် practical speed |
| Privacy | Private conversations ကို cloud သို့ မပို့ပါ |

---

## 7.6 ဘာကြောင့် Task Pre-Check Script?

### ပြဿနာ

Agent invocation တစ်ခုချင်းစီသည် API credits သုံးစွဲပါသည်။

"New PRs ရှိလား?" သို့မဟုတ် "ဘာတွေ ပြောင်းလဲသွားလဲ?" ကဲ့သို့သော tasks များအတွက်—

### ဖြေရှင်းနည်း

Bash pre-check script—

```bash
#!/bin/bash
# Simple check — LLM မလိုပါ
changes=$(git diff --stat)
if [ -n "$changes" ]; then
  echo '{"wakeAgent": true}'
else
  echo '{"wakeAgent": false}'
fi
```

| Result | လုပ်ဆောင်ချက် |
|--------|-------------|
| `wakeAgent: true` | Agent ကို wake ပြုလုပ်ပါသည် |
| `wakeAgent: false` | Agent ကို wake မပြုလုပ်ပါ — credits ချွေတာပါသည် |

---

## 7.7 Decision Matrix

| Decision | Alternative | Reason |
|----------|------------|--------|
| Docker per group | Single process | Isolation |
| iCloud + rsync | Git | iOS reliability |
| mnemon + wiki | RAG | Synthesis + review |
| Local embeddings | Cloud | Privacy |
| Local whisper | Cloud | Privacy |
| Pre-check script | Always run | Cost savings |

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Design decisions အားလုံး၏ reasoning ကို နားလည်ပါသည်
- Alternative approaches များကို သိရှိပါသည်
- Trade-offs များကို နားလည်ပါသည်

**နောက်အဆင့်:** [08-project-structure.md](./08-project-structure.md) — Project Structure
