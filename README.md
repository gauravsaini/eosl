# 🤏 EOSL — Emoji-Oriented Sign Language

> Replace high-token words and phrases with single emoji glyphs.  
> Cut **~40–60% of prose tokens**. Meaning preserved. Ambiguity eliminated.

EOSL is a prompt skill that teaches AI assistants to compress their responses using a standardized emoji lexicon. One emoji = one concept. One glyph = fewer tokens. Every time.

---

## ✨ Features

- **150+ emoji mappings** across actions, status, infrastructure, and code concepts
- **3 intensity levels** — `lite`, `full`, `ultra` — to match your comfort
- **Domain packs** — specialized emoji for Frontend, DevOps, and Data workflows
- **Composability grammar** — chain emoji with `→`, `+`, `←` for sentence-level compression
- **Auto-safety rules** — automatically drops to normal prose for destructive or security-sensitive actions
- **Session-persistent** — stays active until you say "stop eosl"

---

## 📦 Installation

### Antigravity / Gemini CLI (Skill)

1. Copy `SKILL.md` into your skills directory:

```bash
# Clone the repo
git clone https://github.com/gauravsaini/eosl.git

# Copy to your Antigravity skills folder
cp -r eosl ~/.gemini/config/skills/eosl
```

2. Verify the skill is loaded — it should appear in your available skills list.

3. Activate in chat:

```
/eosl
```

---

### Claude (System Prompt / Project)

1. Open your Claude project or conversation.
2. Copy the entire contents of [`SKILL.md`](SKILL.md) into the **System Prompt** or **Project Instructions**.
3. Start a message with `/eosl` to activate.

---

### ChatGPT (Custom Instructions / GPT)

1. Go to **Settings → Personalization → Custom Instructions** (or create a custom GPT).
2. Paste the contents of [`SKILL.md`](SKILL.md) into the system instructions.
3. Type `/eosl` in any conversation to activate.

---

### Any LLM / API

Include the contents of `SKILL.md` in your system prompt:

```python
import openai

with open("SKILL.md", "r") as f:
    eosl_prompt = f.read()

response = openai.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": eosl_prompt},
        {"role": "user", "content": "/eosl\nHow do I debug a memory leak?"}
    ]
)
```

---

## 🚀 Quick Start

Once installed, activate EOSL and start chatting:

```
/eosl
```

**Before EOSL:**
> "Your production deployment is failing. Check the build logs and verify environment variables."

**After EOSL:**
> `🚀❌ prod → 🪵🔨 + 🔑 env`

---

## 🎚️ Intensity Levels

| Command | Reduction | Description |
|---------|-----------|-------------|
| `/eosl lite` | 20–35% | Emoji nouns only — easy to read |
| `/eosl full` | 40–60% | Emoji verbs + nouns *(default)* |
| `/eosl ultra` | 55–75% | Max compression — experienced users |

---

## 🧩 Domain Packs

Activate specialized emoji for your domain:

```
/eosl pack:frontend    # React, Vue, CSS emoji
/eosl pack:devops      # CI/CD, infra, cloud emoji
/eosl pack:data        # SQL, ETL, pipeline emoji
```

---

## 📖 Commands Reference

| Command | Action |
|---------|--------|
| `/eosl` | Enable (full mode) |
| `/eosl lite` | Emoji nouns only |
| `/eosl full` | Emoji verbs + nouns |
| `/eosl ultra` | Max compression |
| `/eosl pack:NAME` | Activate domain pack |
| `/eosl lexicon` | Print emoji → meaning table |
| `/eosl grammar` | Print composability rules |
| `stop eosl` | Return to normal mode |
| `normal mode` | Return to normal mode |

---

## 🛡️ Safety

EOSL automatically drops to full normal prose for:

- **Destructive commands** — `DROP TABLE`, `rm -rf`, `terraform destroy`, `git push --force`
- **Security-sensitive content** — credentials, permissions, encryption
- **Multi-step procedures** where misordering could cause data loss
- **User confusion** — if you say "what?" or ask for clarification

---

## 🆕 Extending the Lexicon

Add custom emoji mappings on the fly:

```
🆕 eosl: deploy→🚀, rollback→⏪
```

The assistant will use your custom mappings for the rest of the session.

---

## 📄 License

MIT

---

*🤏 why use many token when one glyph do trick*
