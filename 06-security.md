# 🟡 အဆင့် ၆ — Security Design

## Overview

NanoClaw သည် sensitive content ကိုင်တွယ်သောကြောင့် security သည် အလွန်အရေးကြီးပါသည်။ အဆင့်မြင့် security mechanisms အမျိုးမျိုးကို အသုံးပြုထားပါသည်။

---

## 6.1 Credential Proxy (OneCLI)

### ပြဿနာ

Container ထဲတွင် API key ထားပါက container ပျက်စီးပါက key ပေါက်ကြားနိုင်ပါသည်။

### ဖြေရှင်းနည်း

```
Container → HTTPS → OneCLI proxy → inject credentials → External API
```

- Container ထဲတွင် API key မရှိပါ
- OneCLI သည် HTTPS traffic ကို intercept ပြုလုပ်ပါသည်
- Credentials ကို request time တွင် inject ပြုလုပ်ပါသည်
- Container ပျက်စီးပါက API key မပေါက်ကြားပါ

---

## 6.2 Sender Allowlist

Chat တစ်ခုချင်းစီအတွက် ဘယ်သူတွေ agent ကို trigger ပြုလုပ်နိုင်မလဲ ထိန်းချုပ်နိုင်ပါသည်။

### Modes

| Mode | ရှင်းလင်းချက် |
|------|-------------|
| `trigger` | Non-allowed senders ၏ messages များကို context အတွက်သာ သိမ်းဆည်းပြီး trigger မပြုလုပ်ပါ |
| `drop` | Non-allowed senders ၏ messages များကို လုံးဝ မသိမ်းဆည်းပါ |

### ဥပမာ

```
Chat A:
  allowed_senders: ["user1", "user2"]
  mode: "trigger"

→ user1 message: agent trigger ပြုလုပ်ပါသည်
→ user3 message: context အတွက်သာ သိမ်းဆည်းပြီး agent trigger မပြုလုပ်ပါ
```

---

## 6.3 Mount Allowlist

Container ထဲတွင် host directory ဘယ်ဟာတွေ mount ပြုလုပ်နိုင်မလဲ ထိန်းချုပ်ပါသည်။

### Security Features

- **Project root ပြင်ပတွင် သိမ်းဆည်းပါသည်** — Container များမှ ဖတ်မရပါ
- **Sensitive path patterns ကို block ပြုလုပ်ပါသည်** — `.ssh`, `.aws`, `*.pem` စသည်
- **Path traversal prevention** — Folder names ကို strictly validate ပြုလုပ်ပါသည်

### Blocked Patterns

```
.ssh/
.aws/
*.pem
*.key
.env
```

---

## 6.4 Per-Group IPC Namespacing

Group တစ်ခုချင်းစီသည် ၎င်း၏ own JID (Jabber ID) သို့သာ messages ပို့နိုင်ပါသည်။

### Identity Verification

- Source identity ကို **directory path** ဖြင့် verify ပြုလုပ်ပါသည်
- Message content ဖြင့် verify မပြုလုပ်ပါ
- Main group သည် elevated privileges ရှိပါသည်

---

## 6.5 Group Folder Validation

Folder names များကို strictly validate ပြုလုပ်ပါသည်။

| Rule | ရှင်းလင်းချက် |
|------|-------------|
| Characters | Alphanumeric, hyphens, underscores သာ |
| Path traversal | `../` patterns ကို block ပြုလုပ်ပါသည် |
| Length | Maximum length သတ်မှတ်ထားပါသည် |

---

## 6.6 Container Isolation

### ဘာကြောင့် Docker Container အသုံးပြုခြင်း?

| Feature | Single Process | Docker Container |
|---------|---------------|-----------------|
| Isolation | မရှိပါ | Full isolation |
| Filesystem | Shared | သီးခြား |
| Claude session | Shared | သီးခြား |
| Crash impact | အားလုံးထိခိုက် | ထို group သာထိခိုက် |
| Idle shutdown | မပြုလုပ်ပါ | Automatic shutdown |

### Container Lifecycle

```
Message ရောက် → Container start → Agent run → Response
                                        ↓
                            Idle timeout → Container stop
```

---

## 6.7 Security Layers Summary

```
┌──────────────────────────────────────────┐
│           NanoClaw Security              │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 1: Credential Proxy (OneCLI) │  │
│  │ → API keys ကို container ထဲ မထားပါ│  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 2: Sender Allowlist          │  │
│  │ → ဘယ်သူတွေ trigger ပြုလုပ်နိုင်မလဲ│  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 3: Mount Allowlist           │  │
│  │ → Host dirs ဘယ်ဟာ mount ရမလဲ     │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 4: IPC Namespacing           │  │
│  │ → Group တစ်ခုချင်းစီ message path │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 5: Folder Validation         │  │
│  │ → Path traversal prevention        │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ Layer 6: Container Isolation       │  │
│  │ → Docker ဖြင့် full isolation       │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Security design အားလုံးကို နားလည်ပါသည်
- Credential proxy mechanism ကို သိရှိပါသည်
- Container isolation ကို နားလည်ပါသည်
- Access control layers များကို သိရှိပါသည်

**နောက်အဆင့်:** [07-design-decisions.md](./07-design-decisions.md) — Design Decisions & Reasoning
