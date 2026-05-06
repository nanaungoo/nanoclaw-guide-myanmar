# 🔴 အဆင့် ၁၀ — Extensions & Customization

## Overview

NanoClaw ကို customize နှင့် extend ပြုလုပ်နိုင်ပါသည်။ Channel adapters, skills, နှင့် task scheduler များကို ချဲ့ထွင်နိုင်ပါသည်။

---

## 10.1 Channel Adapters

### Installable Skill Branches

| Channel | Status | Install |
|---------|--------|---------|
| Telegram | 🔧 Branch | `git checkout telegram` |
| Slack | 🔧 Branch | `git checkout slack` |
| Discord | 🔧 Branch | `git checkout discord` |

### Custom Channel Adapter

```typescript
// src/channels/custom.ts
export class CustomChannel {
  async connect(): Promise<void> {
    // Channel connection logic
  }

  async sendMessage(to: string, message: string): Promise<void> {
    // Send message logic
  }

  async onMessage(handler: (msg: Message) => void): Promise<void> {
    // Message handler registration
  }
}
```

---

## 10.2 Skills

### Container-Side Skills

Skills ကို `container/skills/` directory ထဲတွင် ထားရှိပါ။

```markdown
---
name: custom-skill
description: My custom skill description
---

# Custom Skill

Instructions for the agent...
```

### Skill Loading

Container start ပြုလုပ်ပါက skills များကို automatically load ပြုလုပ်ပါသည်။

---

## 10.3 Task Scheduler

### Custom Tasks

```typescript
// src/task-scheduler.ts
interface Task {
  name: string;
  type: 'cron' | 'interval' | 'once';
  schedule: string | number;
  preCheck?: string;  // bash script path
  agentPrompt: string;
}
```

### Pre-Check Script Pattern

```bash
#!/bin/bash
# Check if wake is needed
result=$(some_check_command)
if [ "$result" = "changed" ]; then
  echo '{"wakeAgent": true}'
else
  echo '{"wakeAgent": false}'
fi
```

---

## 10.4 Knowledge Graph Extensions

### Custom Categories

mnemon graph ထဲတွင် custom categories ထည့်သွင်းနိုင်ပါသည်။

```bash
# Custom category entry ထည့်ခြင်း
mnemon add \
  --content "User သည် Python programming လေ့လာသည်" \
  --category "programming" \
  --importance 0.7 \
  --tags "python,learning"
```

### Custom Wiki Templates

Wiki page synthesis အတွက် custom templates ဖန်တီးနိုင်ပါသည်။

```markdown
# {{entity_name}}

## Summary
{{summary}}

## Key Facts
{{#facts}}
- {{content}} (importance: {{importance}})
{{/facts}}

## Related
{{#related}}
- [[{{name}}]]
{{/related}}
```

---

## 10.5 Obsidian Integration Extensions

### Custom Vault Structure

```
Obsidian Vault/
├── NanoClaw/
│   ├── Entities/
│   ├── Concepts/
│   ├── Timelines/
│   └── Inbox/          # Web clips ရောက်ရှိရာ
├── Daily Notes/
└── Templates/
```

### Web Clip Flow

```
Obsidian Mobile → Web Clip → iCloud → Mac Mini → Pi → ingest pipeline
```

---

## 10.6 Security Extensions

### Custom Mount Allowlist

```json
{
  "allowed": [
    "/home/user/documents",
    "/home/user/media"
  ],
  "blocked": [
    ".ssh",
    ".aws",
    "*.pem",
    "*.key",
    ".env"
  ]
}
```

### Custom Sender Policies

```json
{
  "chats": {
    "group-a": {
      "allowed_senders": ["user1", "user2"],
      "mode": "trigger"
    },
    "group-b": {
      "allowed_senders": ["*"],
      "mode": "drop"
    }
  }
}
```

---

## 10.7 Monitoring Extensions

### Custom Health Checks

```bash
#!/bin/bash
# Custom health check script

# Container status
containers=$(docker ps --format "{{.Names}}: {{.Status}}")

# Knowledge graph size
graph_size=$(du -sh data/sessions/*/mnemon/)

# Memory usage
memory=$(free -h | grep Mem)

echo "=== NanoClaw Health ==="
echo "Containers: $containers"
echo "Graph size: $graph_size"
echo "Memory: $memory"
```

### Prometheus Metrics (Optional)

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'nanoclaw'
    static_configs:
      - targets: ['localhost:9090']
```

---

## 10.8 Development Workflow

### Local Development

```bash
# Development mode
npm run dev

# Build
npm run build

# Test
npm test
```

### Container Development

```bash
# Container build
docker build -t nanoclaw-agent container/

# Container test
docker run --rm nanoclaw-agent
```

---

## 10.9 Contributing

NanoClaw သည် open-source project ဖြစ်ပါသည်။

1. Fork ပြုလုပ်ပါ
2. Branch အသစ်ဖန်တီးပါ
3. Changes ပြုလုပ်ပါ
4. Tests run ပြုလုပ်ပါ
5. Pull Request တင်ပါ

GitHub: https://github.com/qwibitai/nanoclaw

---

## 🎉 ဂုဏ်ယူပါသည်!

NanoClaw Learning Path အားလုံးကို ပြီးဆုံးပြီးဖြစ်ပါသည်။

ယခု သင်သည်—

- NanoClaw ၏ architecture ကို နားလည်ပါသည်
- Technology stack ကို သိရှိပါသည်
- Security design ကို နားလည်ပါသည်
- Raspberry Pi deployment ကို ပြုလုပ်နိုင်ပါသည်
- Extensions နှင့် customization ကို အသုံးပြုနိုင်ပါသည်

**ဆက်လက်လေ့လာရန်—**

- 🐙 [GitHub](https://github.com/qwibitai/nanoclaw)
- 📖 [Gist Source](https://gist.github.com/VivianBalakrishnan/a7d4eec3833baee4971a0ee54b08f322)
- 🤖 [Anthropic Claude](https://anthropic.com)
