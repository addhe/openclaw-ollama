# OpenClaw + Ollama Configuration

Configuration files for running OpenClaw with Ollama (glm-5:cloud model).

## Prerequisites

1. Install OpenClaw:
   ```bash
   npm install -g openclaw
   ```

2. Install Ollama and pull the model:
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ollama pull glm-5:cloud
   ```

## Setup

1. Copy configuration files to `~/.openclaw/`:
   ```bash
   mkdir -p ~/.openclaw/agents/main/agent

   # Copy main config (edit first!)
   cp openclaw.json.example ~/.openclaw/openclaw.json

   # Copy agent configs
   cp agents/main/agent/models.json ~/.openclaw/agents/main/agent/
   cp agents/main/agent/auth-profiles.json ~/.openclaw/agents/main/agent/
   ```

2. Edit `~/.openclaw/openclaw.json` and replace placeholders:
   - `YOUR_TELEGRAM_BOT_TOKEN` - Get from [@BotFather](https://t.me/botfather)
   - `YOUR_TELEGRAM_USERNAME` - Your Telegram username (without @)
   - `YOUR_GROUP_ID` - Your Telegram group ID (use @userinfobot to get it)
   - `YOUR_GATEWAY_TOKEN` - Generate a random token for API access

3. Generate a gateway token:
   ```bash
   openssl rand -hex 24
   ```

## Files

| File | Description |
|------|-------------|
| `openclaw.json.example` | Main config template (copy to `~/.openclaw/openclaw.json`) |
| `agents/main/agent/models.json` | Model configuration for Ollama |
| `agents/main/agent/auth-profiles.json` | Auth profiles for API access |

## Running

```bash
# Start Ollama service
ollama serve

# Start OpenClaw
openclaw
```

## Model Info

- **Model**: glm-5:cloud
- **Context Window**: 128,000 tokens
- **Max Output**: 8,192 tokens
- **Provider**: Ollama (local)

## Troubleshooting

### "No API key found for provider ollama"

Make sure `auth-profiles.json` exists in `~/.openclaw/agents/main/agent/` with the correct format.

### Symlink loop error

Check for recursive symlinks in `~/.openclaw/workspace/skills/` directory.