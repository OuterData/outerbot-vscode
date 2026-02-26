# OuterBot for VS Code

**The AI coding assistant that never loses context.**

OuterBot remembers everything across sessions — what you built, what you decided, what went wrong, and how you fixed it. Even after VS Code restarts, even across different projects.

## What makes OuterBot different

Most AI assistants start fresh every session. OuterBot doesn't.

After each conversation, OuterBot extracts structured knowledge from your session and persists it: the tech stack you're using, the key decisions you've made, the problems you've solved, and what's still open. The next time you open your project, all of that context is already loaded — the AI picks up right where you left off.

As you build more projects, OuterBot also learns cross-project patterns. If you solved a tricky deployment issue in one project, that insight automatically surfaces when you're working on a similar stack somewhere else.

## Features

- **Chat directly in VS Code** — sidebar panel or editor split, with keyboard shortcut `Ctrl+Alt+O` / `Cmd+Alt+O`
- **Guardian briefing** — always-on watcher tracks every file save, decision, and AI action into a live `briefing.md` that gets injected into every chat automatically
- **Briefing sync** *(Pro)* — briefing is pushed to the cloud so your context is available everywhere
- **Mobile chat** *(Pro)* — full AI chat from any phone or tablet at outer.bot/account, with Guardian context already loaded
- **Session persistence** — conversation history saved to your project, survives restarts
- **Knowledge index** — AI-extracted insights from each session, injected at session start
- **Cross-project memory** — patterns from one project help in others with overlapping tech stacks
- **Model flexibility** — use your own OpenAI or Anthropic API key, or upgrade to a managed plan
- **Chat history** — browse and restore past conversations per project

## Getting started

1. **[Sign up at outer.bot](https://outer.bot)** — free account, bring your own API key
2. Install this extension
3. Open your project folder in VS Code
4. Click the OuterBot icon in the Activity Bar and start chatting

That's it. OuterBot scaffolds everything else automatically the first time.

## Requirements

- A free OuterBot account at [outer.bot](https://outer.bot)
- An Anthropic or OpenAI API key (free Community plan), or upgrade to Pro for managed AI
- A workspace folder open in VS Code

## Keyboard shortcuts

| Action | Windows/Linux | Mac |
|--------|--------------|-----|
| Open OuterBot chat | `Ctrl+Alt+O` | `Cmd+Alt+O` |

## Plans

| Plan | Price | What you get |
|------|-------|--------------|
| **Community** | Free | Full extension, bring your own API key, $0 markup |
| **Pro** | $15/mo | Managed AI — no key needed, credits at cost, roll over forever |

AI credits for Pro are sold at cost (no markup) and never expire.

[View pricing →](https://outer.bot/pricing.html)

## Why Pro?

> *"Wake up with a brilliant idea at 3am. Grab your phone. Tell OuterBot."*

With Pro, your Guardian briefing syncs to the cloud. That means when inspiration strikes at 3am, you can open **outer.bot/account** on your phone, select your project, and chat with OuterBot — full AI context already loaded. Your idea is captured and waiting in VS Code when you sit down in the morning.

Pro also includes:

- **No API key needed** — managed AI, credits at cost, zero markup
- **Briefing sync** — your live project context pushed to the cloud
- **Mobile chat** — full AI chat at outer.bot from any phone or tablet
- **Credits that never expire** — pay for what you use, keep what you buy

## Privacy

**Community (BYOK):** Your conversations are sent directly to your chosen AI provider (Anthropic or OpenAI) using your own API key. OuterBot proxies the request but does not store your code or conversations.

**Pro (Managed AI):** Conversations are processed through OuterBot's servers using a managed API key. Your Guardian briefing — a structured summary of project context, decisions, and file activity — is synced to the cloud so it's accessible on mobile. Your actual source code is never uploaded.

Session context and chat history are stored locally in your project at `.outerbot/`.

## Support

- **Website**: [outer.bot](https://outer.bot)
- **Issues**: [GitHub Issues](https://github.com/OuterData/OuterBot/issues)

---

*OuterBot — because your AI assistant should remember what you told it.*
