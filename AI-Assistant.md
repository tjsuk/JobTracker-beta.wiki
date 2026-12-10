# AI assistant (optional)

Everything in JobTracker works without AI. If you turn it on, AI can read your CV, analyse how well
it matches a job, tailor it, and draft cover letters and emails. An administrator sets it up in
**Settings → AI assistant**.

## Which AI?

| | Claude (recommended) | ChatGPT | Copilot | Local AI (Ollama) |
|---|---|---|---|---|
| Made by | Anthropic | OpenAI | GitHub Models (Microsoft) | Open models, run on your computer |
| You need | Anthropic API credit | OpenAI API key with credit | GitHub token with the *Models* permission | 8 GB+ free memory |
| Cost | Pay per use | Pay per use | Free allowance, with limits | Free |
| Your text goes to | Anthropic | OpenAI | GitHub / Microsoft | Nowhere: it stays on your computer |
| Quality | Best: JobTracker was designed and tested with it | Good; check the results | Good, but long requests may be refused | Much weaker; slow without a graphics card |

Settings shows each choice's limitations when you pick it. The main ones:

- **A chat subscription isn't API access.** Claude.ai Pro/Max and ChatGPT Plus/Pro/Team plans don't
  let other apps use the AI. You need *API* credit, bought separately (console.anthropic.com or
  platform.openai.com → Billing).
- **"Copilot" means GitHub Models.** Microsoft Copilot (the chat app and Microsoft 365 Copilot)
  can't be used by other apps.
- **Always read what the AI writes before you send it.**

To turn it on: tick **Use AI features**, choose the AI, fill in what it needs (below), click
**Save**, then **Test connection**.

## Claude

Create an API key at **console.anthropic.com** and paste it into **Anthropic API key**.

## ChatGPT

Create a key at **platform.openai.com → API keys**, add credit under **Billing**, and paste it into
**OpenAI API key**.

## Copilot (GitHub Models)

On github.com: **Settings → Developer settings → Personal access tokens → Fine-grained tokens →
Generate new token**, and under **Permissions** add **Models: Read-only**. Paste the token into
**GitHub personal access token**. The free allowance limits requests per day.

## Local AI (Ollama): free and private

Runs an open AI model on your own computer; nothing is sent over the internet.

1. Choose **Local AI (Ollama)**, read the limitations, tick **I understand these limitations**,
   and click **Save**.
2. In the **On this computer** card, click **Install Ollama (no Docker)**. JobTracker downloads the
   official Ollama from ollama.com into its own folder. No administrator rights are needed.
3. Choose a model and click **Download model**. The default `llama3.1:8b` needs about 5 GB of disk
   and 8 GB of free memory. `llama3.2:3b` is smaller and faster but weaker.
4. Click **Save**, then **Test connection**.

If you already use Docker, the **In Docker** card sets Ollama up in a container instead. To free the
space later, use **Remove…** in the same card.

## What is sent, and when

Only when you click an AI button:

| Feature | Sent to the AI |
|---|---|
| Use AI to read a CV | The text of the CV |
| AI analysis | The job details and description, and the resume |
| Tailor with AI | The job details and description, the resume and your instructions |
| Draft with AI | The job details, your primary resume, your notes, and for a reply the latest message |

With Local AI, all of this stays on your computer. Saved keys are encrypted and never shown again.
