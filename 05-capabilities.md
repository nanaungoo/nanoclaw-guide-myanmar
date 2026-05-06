# 🟡 အဆင့် ၅ — Key Capabilities

## Overview

NanoClaw ၏ key capabilities များကို ဤတွင် ဖော်ပြထားပါသည်။

---

## 5.1 Messaging Channels

| Channel | Status | ရှင်းလင်းချက် |
|---------|--------|-------------|
| WhatsApp | ✅ Active | Baileys protocol |
| Gmail | ✅ Active | Read + Send |
| Web | ✅ Active | Port 3080 (configurable) |
| Telegram | 🔧 Installable | Skill branch |
| Slack | 🔧 Installable | Skill branch |
| Discord | 🔧 Installable | Skill branch |

---

## 5.2 Multimodal Processing

### Voice Notes

```
Voice note → whisper.cpp (local) → Text → Agent
```

- Voice notes ကို locally transcribe ပြုလုပ်ပါသည်
- Agent သည် transcribed text ကို မြင်ရပါသည်
- Audio ကို device ပေါ်တွင်သာ ထားရှိပါသည်

### Images

```
Image → sharp (resize) → Claude multimodal → Response
```

- Images များကို resize ပြုလုပ်ပြီး Claude ကို ပို့ပါသည်
- Token usage ကို လျှော့ချပေးပါသည်

---

## 5.3 Memory System

### Semantic Recall

Agent invocation တိုင်းတွင်—

```
1. User message ကို vector embedding အဖြစ် ပြောင်းလဲပါသည်
2. mnemon graph ထဲတွင် semantic search ပြုလုပ်ပါသည်
3. Relevant facts များကို system reminder အဖြစ် inject ပြုလုပ်ပါသည်
4. Agent သည် context ဖြင့် response ပြန်ပါသည်
```

### Automatic Surface

Agent သည် "ရှာပါ" ဟု မပြောလျှင်ပင် relevant facts များကို automatic ဖော်ပြပါသည်။

---

## 5.4 Task Scheduler

### Task Types

| Type | ရှင်းလင်းချက် |
|------|-------------|
| Cron | Standard cron expression |
| Interval | Regular interval (e.g., every 30 minutes) |
| One-time | Single execution |

### Pre-Check Script

Agent invocation တစ်ခုချင်းစီသည် API credits သုံးစွဲပါသည်။ Pre-check script သည် agent ကို wake မလုပ်မီ simple check ပြုလုပ်ပေးပါသည်။

```bash
#!/bin/bash
# Pre-check: အပြောင်းအလဲရှိလား?
if [ "$(check_changes)" = "true" ]; then
  echo '{"wakeAgent": true}'
else
  echo '{"wakeAgent": false}'
fi
```

- `wakeAgent: true` — Agent ကို wake ပြုလုပ်ပါသည်
- `wakeAgent: false` — Agent ကို wake မပြုလုပ်ပါ — API credits ချွေတာပါသည်

---

## 5.5 Multi-Group Isolation

Group တစ်ခုချင်းစီသည်—

| Resource | Isolation |
|----------|-----------|
| Docker container | သီးခြား container |
| Filesystem | သီးခြား filesystem |
| mnemon store | သီးခြား local knowledge graph |
| Claude session | သီးခြား conversation |

Group တစ်ခု၏ agent သည် အခြား group ၏ memory သို့မဟုတ် messages ကို ဖတ်မရပါ။

---

## 5.6 Subagent Teams

Agent များသည် specialised child agents များကို spawn ပြုလုပ်နိုင်ပါသည်။

| Subagent | တာဝန် |
|----------|-------|
| Research agent | Web research |
| Browser agent | Web browsing |
| Data agent | Data extraction |

Claude's experimental agent teams feature ကို အသုံးပြုပြီး parallel work ပြုလုပ်နိုင်ပါသည်။

---

## 5.7 Web Interface

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| Port | 3080 (configurable) |
| Conversations | Multiple simultaneous |
| Rendering | Full Markdown |
| History | Conversation history |

WhatsApp ပြင်ပမှ conversations ပြုလုပ်လိုပါက web interface ကို အသုံးပြုနိုင်ပါသည်။

---

## 5.8 Obsidian Integration

### Sync Direction

```
Pi → rsync → Mac Mini → iCloud → Obsidian (macOS/iOS)
```

### Web Clip Direction

```
Obsidian mobile → Web Clip → iCloud → Pi → ingest pipeline → mnemon
```

### ဘာကြောင့် iCloud + rsync (git မဟုတ်)?

- iOS git clients များသည် unreliable auth နှင့် clone failures ရှိပါသည်
- iCloud သည် iOS native, zero-config, free ဖြစ်ပါသည်
- rsync သည် directional နှင့် battle-tested ဖြစ်ပါသည်
- Mac Mini သည် bridge အဖြစ် အလုပ်လုပ်ပါသည် (always on, same LAN)

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Messaging channels များကို သိရှိပါသည်
- Multimodal processing ကို နားလည်ပါသည်
- Memory system ကို သိရှိပါသည်
- Task scheduler ကို အသုံးပြုတတ်ပါသည်
- Multi-group isolation ကို နားလည်ပါသည်

**နောက်အဆင့်:** [06-security.md](./06-security.md) — Security Design
