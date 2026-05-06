# 🟢 အဆင့် ၂ — ဖြေရှင်းပေးသော ပြဿနာ (The Core Problem)

## Overview

Standard LLM assistants များသည် **stateless** ဖြစ်ပါသည်။ Session ကြားတွင် အရာအားလုံးကို မေ့ပျောက်သွားပါသည်။ ပုံမှန်ဖြေရှင်းနည်းဖြစ်သော RAG (Retrieval-Augmented Generation) သည် raw text chunks များကိုသာ ပြန်လည်ရှာဖွေပေးနိုင်ပါသည်။

---

## 2.1 ပြဿနာ — Stateless LLM

```
User: "ငါ့နာမည် ဘာလဲ?"
LLM: "ကျွန်တော် မသိပါ။"

User: "ငါ ပြောဖူးတယ်လေ"
LLM: "ကျွန်တော် မမှတ်မိပါ။"
```

**Root cause:** LLM များသည် training data ပေါ်တွင် အခြေခံပြီး conversation context ကိုသာ ကိုင်တွယ်ပါသည်။ Session ပြီးပါက context ပျောက်သွားပါသည်။

---

## 2.2 RAG ၏ ကန့်သတ်ချက်များ

RAG (Retrieval-Augmented Generation) သည်—

1. Documents များကို vector database ထဲတွင် သိမ်းဆည်းပါသည်
2. User query နှင့် သက်ဆိုင်သော text chunks များကို ပြန်လည်ရှာဖွေပါသည်
3. Retrieved chunks များကို context အဖြစ် LLM ကို ပေးပါသည်

**ကန့်သတ်ချက်များ—**

| ပြဿနာ | ရှင်းလင်းချက် |
|---------|-------------|
| Raw text chunks | Synthesised knowledge မဟုတ်ပါ — raw text fragments များသာ |
| No cross-reference | Documents ကြားတွင် connection မရှိပါ |
| No synthesis | Facts များကို ပေါင်းစည်းမပေးပါ |
| No importance ranking | အရေးကြီးမှု အဆင့်သတ်မှတ်ချက် မရှိပါ |

---

## 2.3 NanoClaw ၏ ဖြေရှင်းနည်း — ၃ ဆင့်

NanoClaw သည် RAG ထက် ပိုမိုတိကျသော နည်းလမ်းကို အသုံးပြုပါသည်။

### အဆင့် ၁: Extract (ထုတ်ယူခြင်း)

Raw documents (speeches, articles, conversations) မှ discrete facts, insights, နှင့် style preferences များကို ထုတ်ယူပြီး graph database ထဲတွင် သိမ်းဆည်းပါသည်။

```
Raw Document → Extract → Graph Node
"အင်္ဂလိပ်စာ လေ့လာသည်" → fact: "User သည် အင်္ဂလိပ်စာ လေ့လာနေသည်"
                                category: "language-learning"
                                importance: 0.8
                                tags: ["english", "learning"]
```

### အဆင့် ၂: Synthesise (ပေါင်းစည်းခြင်း)

Facts များကို human-readable wiki pages အဖြစ် compile ပြုလုပ်ပါသည်။ Entity, concept, နှင့် timeline အလိုက် organize ပြုလုပ်ပါသည်။

```
Graph Nodes → Synthesise → Wiki Pages
fact1: "User သည် အင်္ဂလိပ်စာ လေ့လာသည်"
fact2: "IELTS စာမေးပွဲ ဖြေဆိုမည်"
→ wiki/user.md: "User သည် အင်္ဂလိပ်စာ လေ့လာနေပြီး IELTS စာမေးပွဲ ဖြေဆိုရန် ပြင်ဆင်နေသည်"
```

### အဆင့် ၃: Recall (ပြန်လည်ရှာဖွေခြင်း)

Agent invocation တိုင်းတွင် user message ကို semantic query အဖြစ် အသုံးပြုပြီး graph ထဲမှ relevant entries များကို automatic ဖော်ပြပါသည်။

```
User: "ငါ့ IELTS အတွက် ဘာလုပ်ရမလဲ?"
→ Semantic recall → "User သည် IELTS စာမေးပွဲ ဖြေဆိုရန် ပြင်ဆင်နေသည်"
→ Agent သည် context ကို ရရှိပြီး ထိရောက်သော အကြံပြုချက် ပေးနိုင်ပါသည်
```

---

## 2.4 RAG နှင့် NanoClaw နှိုင်းယှဉ်ချက်

| Feature | RAG | NanoClaw |
|---------|-----|----------|
| Storage | Vector DB (text chunks) | Graph DB (synthesised facts) |
| Retrieval | Semantic similarity | Semantic + graph traversal |
| Output | Raw text fragments | Human-readable wiki pages |
| Cross-reference | မရှိပါ | Graph edges ဖြင့် ချိတ်ဆက်ထားပါသည် |
| Importance | မသတ်မှတ်ပါ | Importance score ပါဝင်ပါသည် |
| Synthesis | မပြုလုပ်ပါ | Wiki pages အဖြစ် ပေါင်းစည်းပါသည် |

---

## 2.5 Andrej Karpathy ၏ LLM Wiki Concept

NanoClaw ၏ wiki pattern သည် [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) concept မှ လှုံ့ဆေားထားခြင်း ဖြစ်ပါသည်။

**အဓိက အချက်:** Raw sources များကို index လုပ်ခြင်းထက် structured knowledge အဖြစ် extract ပြုလုပ်ခြင်း ပိုမိုထိရောက်ပါသည်။

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Stateless LLM ၏ ပြဿနာကို နားလည်ပါသည်
- RAG ၏ ကန့်သတ်ချက်များကို သိရှိပါသည်
- NanoClaw ၏ ၃ ဆင့်ဖြေရှင်းနည်းကို နားလည်ပါသည်

**နောက်အဆင့်:** [03-architecture.md](./03-architecture.md) — Architecture အဆင့်ဆင့်
