# 🔴 အဆင့် ၉ — Raspberry Pi Deployment

## Overview

NanoClaw ကို Raspberry Pi 5 (aarch64) ပေါ်တွင် daily personal assistant အဖြစ် actively run ပြုလုပ်နေပါသည်။ Deployment process ကို ဤတွင် ဖော်ပြထားပါသည်။

---

## 9.1 Hardware Requirements

| Component | လိုအပ်ချက် | မှတ်ချက် |
|-----------|-----------|---------|
| Device | Raspberry Pi 5 | aarch64 architecture |
| RAM | 4GB+ | 8GB recommended |
| Storage | 32GB+ | Knowledge graph + articles |
| Network | Ethernet/WiFi | Always-on connection |
| Power | USB-C | Stable power supply |

---

## 9.2 Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| Node.js | 18+ | Runtime |
| Docker | Latest | Container isolation |
| systemd | Latest | Process management |
| Ollama | Latest | Local embeddings |
| rsync | Latest | Obsidian sync |

---

## 9.3 Installation Steps

### အဆင့် ၁: Repository Clone

```bash
git clone https://github.com/qwibitai/nanoclaw.git
cd nanoclaw
```

### အဆင့် ၂: Dependencies Install

```bash
npm install
```

### အဆင့် ၃: Ollama Install

```bash
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull nomic-embed-text
```

### အဆင့် ၄: whisper.cpp Build

```bash
git clone https://github.com/ggerganov/whisper.cpp.git
cd whisper.cpp
make
# base model download
bash ./models/download-ggml-model.sh base
```

### အဆင့် ၅: Configuration

```bash
# API keys configure
cp .env.example .env
nano .env

# Group configuration
nano groups/global/CLAUDE.md
```

### အဆင့် ၆: systemd Service Setup

```bash
# nanoclaw service
sudo cp docs/systemd/nanoclaw.service /etc/systemd/system/
sudo systemctl enable nanoclaw
sudo systemctl start nanoclaw

# Article watcher service
sudo cp docs/systemd/watch-articles.service /etc/systemd/system/
sudo systemctl enable watch-articles
sudo systemctl start watch-articles
```

### အဆင့် ၇: Obsidian Sync Setup (Optional)

Mac Mini ပေါ်တွင်—

```bash
# rsync script install
cp docs/obsidian-setup/rsync.sh ~/scripts/
chmod +x ~/scripts/rsync.sh

# launchd plist install
cp docs/obsidian-setup/com.nanoclaw.obsidian-sync.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.nanoclaw.obsidian-sync.plist
```

---

## 9.4 Service Management

```bash
# Status check
sudo systemctl status nanoclaw

# Start
sudo systemctl start nanoclaw

# Stop
sudo systemctl stop nanoclaw

# Restart
sudo systemctl restart nanoclaw

# Logs
journalctl -u nanoclaw -f
```

---

## 9.5 Monitoring

### Health Check

```bash
# Container status
docker ps

# mnemon status
mnemon status

# Disk usage
df -h

# Memory usage
free -h
```

### Logs

```bash
# NanoClaw logs
journalctl -u nanoclaw -f

# Article watcher logs
journalctl -u watch-articles -f

# Docker container logs
docker logs <container-id>
```

---

## 9.6 Backup Strategy

### Critical Data

| Data | တည်နေရာ | Backup |
|------|---------|--------|
| Knowledge graph | `data/sessions/*/mnemon/` | Daily |
| Global knowledge | `groups/global/` | Daily |
| Group data | `groups/*/` | Daily |
| Wiki pages | `groups/global/wiki/` | Daily |
| Config | `.env`, `CLAUDE.md` | Weekly |

### Backup Script

```bash
#!/bin/bash
BACKUP_DIR="/backup/nanoclaw/$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Knowledge graph
cp -r data/sessions/ "$BACKUP_DIR/sessions/"

# Groups
cp -r groups/ "$BACKUP_DIR/groups/"

# Config
cp .env "$BACKUP_DIR/"
cp groups/global/CLAUDE.md "$BACKUP_DIR/"
```

---

## 9.7 Performance Tuning

### Raspberry Pi 5 Optimizations

| Setting | Value | ရှင်းလင်းချက် |
|---------|-------|-------------|
| GPU memory | 128MB | Ollama embedding အတွက် |
| Swap | 2GB | Memory pressure အတွက် |
| CPU governor | performance | Consistent performance |
| Docker log limit | 10MB | Disk usage control |

---

## 9.8 Troubleshooting

| ပြဿနာ | ဖြေရှင်းနည်း |
|---------|-------------|
| Container won't start | `docker logs <id>` ကြည့်ပါ |
| Ollama slow | GPU memory စစ်ဆေးပါ |
| whisper.cpp fail | Model file စစ်ဆေးပါ |
| Sync issues | rsync logs ကြည့်ပါ |
| API errors | OneCLI proxy logs ကြည့်ပါ |

---

## 9.9 Current Status

NanoClaw သည် Raspberry Pi 5 ပေါ်တွင် actively running ဖြစ်ပြီး—

- Messages များကို daily process ပြုလုပ်ပါသည်
- Scheduled briefings များ run ပြုလုပ်ပါသည်
- Articles များကို ingest ပြုလုပ်ပါသည်
- Knowledge graph ကို continuously build ပြုလုပ်ပါသည်

---

## ✅ ဤအဆင့်ပြီးဆုံးပါက

- Raspberry Pi deployment process ကို သိရှိပါသည်
- Service management လုပ်နိုင်ပါသည်
- Monitoring နှင့် backup ကို configure လုပ်နိုင်ပါသည်
- Performance tuning ကို နားလည်ပါသည်

**နောက်အဆင့်:** [10-extensions.md](./10-extensions.md) — Extensions & Customization
