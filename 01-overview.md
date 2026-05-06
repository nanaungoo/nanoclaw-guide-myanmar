# 🟢 အဆင့် ၁ — NanoClaw ဆိုတာ ဘာလဲ?

## Overview

**NanoClaw** သည် Raspberry Pi ပေါ်တွင် run နိုင်သော personal AI assistant ဖြစ်ပါသည်။ [Anthropic's Claude](https://anthropic.com) ကို အသုံးပြုပြီး build လုပ်ထားခြင်း ဖြစ်ပါသည်။

---

## 1.1 NanoClaw ၏ အဓိက အချက်များ

NanoClaw သည်—

1. **Messaging channels** များမှ စကားပြောနိုင်ပါသည် — WhatsApp, Telegram, Slack, Discord, Gmail, Web
2. **Voice notes** များကို locally transcribe ပြုလုပ်ပါသည် — whisper.cpp ဖြင့်
3. **Images** များကို process ပြုလုပ်ပါသည် — Claude multimodal ဖြင့်
4. **Scheduled tasks** များ run ပြုလုပ်ပါသည် — cron, interval, one-time
5. **Knowledge** ကို အချိန်ကြာလာသည်နှင့်အမျှ စုဆောင်းပါသည် — memory system ဖြင့်

---

## 1.2 ပုံမှန် Chatbot နှင့် ဘာကွာလဲ?

| ပုံမှန် Chatbot | NanoClaw |
|---------------|----------|
| Session ကြားတွင် အရာအားလုံး မေ့သွားပါသည် | Knowledge ကို စုဆောင်းပြီး မှတ်ထားပါသည် |
| Stateless — context မရှိပါ | Compounding memory — context ရှိပါသည် |
| RAG ဖြင့် text chunks ပြန်ရှာပါသည် | Knowledge graph ဖြင့် synthesised facts ပြန်ရှာပါသည် |
| မေးမှသာ ရှာပါသည် | Automatic recall — သက်ဆိုင်သော facts များကို အလိုအလျောက် ဖော်ပြပါသည် |

---

## 1.3 NanoClaw ကို ဘယ်သူတွေ အသုံးပြုနိုင်လဲ?

- **Personal assistant** — ကိုယ်ပိုင် AI assistant အဖြစ်
- **Diplomat / Executive** — policy-sensitive content ကိုင်တွယ်သူများ
- **Developer** — code review, PR checking, automation
- **Researcher** — articles ingesting, knowledge synthesis
- **Team** — multi-group isolation ဖြင့် အဖွဲ့လိုက် အသုံးပြုခြင်း

---

## 1.4 ဘာကြောင့် Raspberry Pi?

- **Low cost** — ကုန်ကျစရိတ် သက်သာပါသည်
- **Always-on** — 24/7 run နိုင်ပါသည်
- **Local-first** — data အားလုံးကို local တွင် ထိန်းသိမ်းပါသည်
- **Low power** — လျှပ်စစ်သုံးစွဲမှု နည်းပါသည်
- **Sufficient performance** — Pi 5 သည် embedding နှင့် voice transcription အတွက် လုံလောက်ပါသည်

---

## 1.5 NanoClaw ၏ အဓိက Philosophy

### "Compounding Memory"

ပုံမှန် AI assistant များသည် session တစ်ခုချင်းစီတွင် အရာအားလုံးကို မေ့ပျောက်သွားပါသည်။ NanoClaw သည်—

1. **Extract** — raw documents မှ facts များကို ထုတ်ယူပါသည်
2. **Synthesise** — facts များကို human-readable wiki pages အဖြစ် ပြုလုပ်ပါသည်
3. **Recall** — user message နှင့် သက်ဆိုင်သော facts များကို automatic ဖော်ပြပါသည်

ရလဒ်အနေဖြင့် agent သည် **အချိန်ကြာလာသည်နှင့်အမျှ ပိုမိုဉာဏ်ကောင်းလာပါသည်**။

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- NanoClaw ဆိုတာ ဘာလဲ နားလည်ပါသည်
- ပုံမှန် chatbot နှင့် ဘာကွာလဲ သိရှိပါသည်
- Compounding memory concept ကို နားလည်ပါသည်

**နောက်အဆင့်:** [02-problem-solved.md](./02-problem-solved.md) — ဖြေရှင်းပေးသော ပြဿနာ
