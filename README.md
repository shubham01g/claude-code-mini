# MINI: run AI on your own Mac mini

You commented "MINI," so here's the guide.

## Why people are buying Mac minis for AI

When you chat with Claude or ChatGPT, your message goes to their servers. Their model runs in their data centre and sends the answer back.

Open-source models are different. They're free to download, and you can run them on your own machine. A Mac mini is a cheap, quiet, low-power box that can run the smaller ones right on your desk.

- **Your data never leaves the machine.**
- **After you buy it, you only pay for electricity.**
- **It can run 24/7** as your always-on assistant.

## What you need: two things

| Piece | What it is | Free options |
|---|---|---|
| **The model** | The AI brain itself | Open-source models, run with [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai) |
| **The harness** | The agent around the model: it takes actions, uses tools, remembers things | [OpenClaw](https://github.com/openclaw/openclaw) or [Hermes Agent](https://github.com/NousResearch/hermes-agent) |

## How much memory to get

Memory (RAM) decides how big a model you can run. These are rough numbers for the common compressed (4-bit) versions:

| Mac mini memory | What runs comfortably |
|---|---|
| **16 GB** | Small models (around 7 to 8 billion parameters). Good for chat, summaries, simple tasks. |
| **24 to 32 GB** | Mid-size models (around 14 billion). Noticeably smarter. |
| **48 GB and up** | Larger models (30 billion and up). The best local experience. |

If you can, buy more memory than you think you need. You can't upgrade it later, and models keep getting better at every size.

## Setup, step by step

**1. Install a model runner.** Download [Ollama](https://ollama.com) (or [LM Studio](https://lmstudio.ai) if you prefer an app with buttons). Then pick a model from its library that fits your memory and run it. Start small, test it, then go bigger.

**2. Install a harness.** Pick one:

- **OpenClaw:**
  ```
  curl -fsSL https://openclaw.ai/install.sh | bash
  openclaw onboard --install-daemon
  ```
- **Hermes Agent:**
  ```
  curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
  ```

**3. Point the harness at your local model.** During setup, choose a local model provider instead of a cloud API. Each harness's docs cover this: [OpenClaw docs](https://docs.openclaw.ai/install) · [Hermes Agent repo](https://github.com/NousResearch/hermes-agent).

**4. Give it a real job.** Summarize your inbox, organize files, research while you sleep. Start with one task and grow from there.

## Let's be honest

- Local models are **not as smart as Claude** yet. For hard coding or big reasoning tasks, the cloud models still win.
- The sweet spot: local for private, repetitive, always-on work. Cloud for the hard stuff.
- As chips get better, the models you can run at home get bigger. That's why people are buying now.

---

Made by [@shubham_gunjal_ai](https://instagram.com/shubham_gunjal_ai). I'm not affiliated with Apple or any of these projects. I build AI operating systems for businesses at AriseTransform. Want one for yours? DM me on Instagram.
