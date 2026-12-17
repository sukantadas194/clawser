<div align="center">

<a id="top"></a>
<img src="./assets/clawser-logo.svg" alt="Clawser logo: three glowing orange claw marks" width="150">

# Clawser

**The AI-ready Android browser.** Let Claude, ChatGPT, Gemini, Grok or any MCP-compatible AI open websites, read pages and get tasks done on your phone, with your logins protected by your fingerprint.

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-170d08?style=for-the-badge&logo=android&logoColor=ff8a2e)
![MCP server](https://img.shields.io/badge/MCP-50_tools-ff6a1a?style=for-the-badge)
![Kotlin](https://img.shields.io/badge/Kotlin-GeckoView-170d08?style=for-the-badge&logo=kotlin&logoColor=ff8a2e)
![License: MIT](https://img.shields.io/badge/License-MIT-ff6a1a?style=for-the-badge)

<a href="https://linktr.ee/callme.sukanta"><img src="./assets/btn-linktree.svg" alt="Linktree" width="31%"></a>
<a href="https://www.linkedin.com/in/sukanta-das-sales"><img src="./assets/btn-linkedin.svg" alt="LinkedIn" width="31%"></a>
<a href="https://www.instagram.com/callme.sukanta/"><img src="./assets/btn-instagram.svg" alt="Instagram" width="31%"></a>

[Features](#features) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Security](#security-model) · [FAQ](#faq) · [Roadmap](#roadmap)

<img src="./assets/hero.svg" alt="Clawser: the browser your AI can drive. Real Android tabs for Claude, ChatGPT and Gemini." width="100%">

</div>

<a id="about"></a>
## <img src="./assets/icon-about.svg" alt="" width="36" align="absmiddle"> What is Clawser?

<img src="./assets/about.svg" alt="You ask your AI to find SDR jobs posted this week, and Clawser opens real tabs to do it." width="100%">

**Clawser is an AI-powered Android browser that AI assistants can actually control.**

It connects AI assistants to a real Android browser through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). You chat with your AI as usual, and Clawser handles the browsing in real tabs that use your existing sessions.

It brings AI browser automation to the phone you already carry, with a Cloudflare-powered relay and no laptop or always-on personal server.

<a id="new"></a>
## What's new in 2.9

- **AI Chat with no API keys.** Talk to ChatGPT, Gemini, Claude, Grok, Perplexity, DeepSeek and Copilot in one chat, using the AI websites you're already signed in to on your phone.
- **Four modes:** Chat (one AI), Discuss (everyone answers, then they discuss), Debate (two argue, a third judges) and Team (a lead splits the work and merges the answer).
- **Answers keep their original formatting:** headings, tables, code blocks with Copy, lists, links and images.
- **Attach photos and documents** (up to 20 MB each).
- **20× faster AI actions:** a batch of steps now runs on the phone in one round trip (433 ms → about 20 ms per step), and 8 heavy sites load in parallel without a crash on a 4 GB phone.

Full notes: [v2.9.1 release](../../releases/tag/v2.9.1).

<a id="features"></a>
## <img src="./assets/icon-features.svg" alt="" width="36" align="absmiddle"> Features

<img src="./assets/features.svg" alt="49 MCP tools, parallel tabs, real interaction, screenshots and text, routines, fast reader, background work, no laptop needed." width="100%">

<details>
<summary><b>AI browser capabilities</b></summary>

- **49 MCP tools** for browser control and automation.
- Parallel browsing across multiple tabs.
- Read pages, find content, click, type and interact with forms.
- Screenshots, JavaScript execution, downloads and uploads.
- Reusable browser routines and batch actions.
- Fast reader for extracting public page content without opening a tab.
- Background browsing with live activity monitoring and controls.

</details>

<details>
<summary><b>Built for everyday browsing</b></summary>

- AMOLED-style home screen with quick-access shortcuts.
- Tab groups and separate browsing profiles.
- Bookmarks and browsing history.
- Desktop/mobile site switching.
- Tracker blocking and dark web pages.
- Pause AI activity and review actions as they happen.

</details>

<details>
<summary><b>Cloud-connected architecture</b></summary>

- Cloudflare Workers and Durable Objects, deployable on Cloudflare's free plan.
- One MCP endpoint for compatible AI assistants.
- The relay passes messages between the AI and phone; browsing sessions and cookies stay on the device.

</details>

<a id="who-is-it-for"></a>
## <img src="./assets/icon-audience.svg" alt="" width="36" align="absmiddle"> Who is it for?

<img src="./assets/audience.svg" alt="Sales and job hunters, developers, researchers and busy people." width="100%">

| You are… | Clawser helps you… |
|---|---|
| **Job seekers & sales pros** | research companies, leads and job posts across many sites at once |
| **Developers & AI builders** | give agents a real mobile browser over MCP for testing and automation |
| **Researchers & students** | read, compare and summarise many sources in parallel |
| **Busy people** | hand off routine browsing (bookings, checks, look-ups) to your AI |

<a id="how-it-works"></a>
## <img src="./assets/icon-flow.svg" alt="" width="36" align="absmiddle"> How it works

<img src="./assets/flow.svg" alt="Your AI talks to the relay over MCP and OAuth, the relay talks to Clawser on your phone over a secure WebSocket, and Clawser opens websites in real tabs." width="100%">

Your AI reaches the relay over **MCP + OAuth**. The relay reaches your phone over a **secure WebSocket**. Clawser opens **real browser tabs** (Mozilla GeckoView).

> The relay only passes messages between your AI and your phone. Pages, logins and cookies stay on the phone.

<a id="quick-start"></a>
## <img src="./assets/icon-start.svg" alt="" width="36" align="absmiddle"> Quick start

<img src="./assets/steps.svg" alt="Install the app, deploy your relay, pair your phone, connect your AI." width="100%">

> [!NOTE]
> **Clawser 2.9.1 is out.** See the [release notes](../../releases/tag/v2.9.1). The APK and the relay source are being added to this repository; use **Watch → Custom → Releases** to be told when they land.

1. **Install the app**: download `Clawser-x.y.z.apk` from [Releases](../../releases) and open it on your Android phone (allow "install unknown apps" once). Accept the safety notice.
2. **Deploy your relay (free, 2 minutes)**: needs Node.js 22 and a free Cloudflare account.
   ```bash
   cd cloud
   npm install
   npx wrangler login
   npx wrangler deploy
   npx wrangler secret put TOKEN    # choose a long random token
   ```
3. **Pair your phone**: open `https://<your-relay>.workers.dev/setup?token=<TOKEN>` on the phone and tap **Open in Clawser**.
4. **Connect your AI**: add a custom connector / MCP server with the URL `https://<your-relay>.workers.dev/mcp` and choose **Sign in (OAuth)**. Approve it on your phone with your fingerprint and pick **Read only** or **Full access**.

<a id="connect-your-ai"></a>
## <img src="./assets/icon-connect.svg" alt="" width="36" align="absmiddle"> Connect your AI

<img src="./assets/clients.svg" alt="Works with Claude, ChatGPT, Gemini, Cursor and command-line MCP clients." width="100%">

| AI app | Where to add it |
|---|---|
| **Claude** (claude.ai, apps) | Settings → Connectors → Add custom connector |
| **ChatGPT** (web) | Plugins → Add → Add custom MCP server (paid plans; developer mode) |
| **Gemini** (web) | Settings → Connected apps → Custom apps |
| **Cursor / Gemini CLI / other MCP clients** | add the `/mcp` URL as a remote (HTTP) MCP server |

Then just ask: *"Use Clawser to find SDR jobs in Mohali posted this week and bookmark the best five."*

<a id="security-model"></a>
## <img src="./assets/icon-security.svg" alt="" width="36" align="absmiddle"> Security model

<img src="./assets/security.svg" alt="OAuth 2.1 with PKCE, fingerprint vault, per-AI access, no passwords typed by AI, sensitive sites blocked, approval for risky actions." width="100%">

<details>
<summary><b>Read the full security model</b></summary>

- **OAuth 2.1 sign-in** with PKCE and dynamic client registration; every new AI must be approved on the phone with your fingerprint.
- **Per-AI permissions**: read-only or full access, plus an optional list of allowed sites per AI. Enforced on the relay and on the phone.
- **Sensitive sites blocked by default**: banks, UPI/payments, government ID portals, password managers, trading and crypto. You can unlock one with your fingerprint.
- **New-site prompt**: "Allow ChatGPT on example.com? Once / Always / Never".
- **Risky actions** (pay, send, post, delete, submit…) wait for your approval on the phone.
- **Never types passwords, card numbers or OTPs.** Page content is labelled as untrusted to resist prompt injection.
- Tokens are stored only as SHA-256 hashes; turning off a protection requires your fingerprint.

</details>

Found a vulnerability? See [SECURITY.md](SECURITY.md).

<a id="faq"></a>
## <img src="./assets/icon-faq.svg" alt="" width="36" align="absmiddle"> FAQ

<img src="./assets/faq.svg" alt="Free under the MIT licence, Android 8 and up, works with your laptop off, logins stay on your phone." width="100%">

<details>
<summary><b>Is Clawser free?</b></summary>

Yes. Clawser is free, MIT-licensed, and the relay runs on Cloudflare's free plan.
</details>

<details>
<summary><b>Does it work with ChatGPT and Gemini, or only Claude?</b></summary>

Any AI app that supports remote MCP servers with OAuth: Claude, ChatGPT (custom MCP servers), Gemini (custom apps), Cursor, Gemini CLI and others.
</details>

<details>
<summary><b>Does my laptop need to stay on?</b></summary>

No. The relay runs in the cloud, and the app keeps a light connection in the background.
</details>

<details>
<summary><b>Can the AI see my passwords?</b></summary>

No. Logins live only in the browser on your phone; protected accounts need your fingerprint, and Clawser refuses to type passwords, cards or OTPs.
</details>

<details>
<summary><b>Is it on iOS?</b></summary>

Not yet. Clawser is Android-only (Android 8.0+, arm64).
</details>

<details>
<summary><b>Can I chat with several AIs at once?</b></summary>

Yes. Clawser's AI Chat sends your message to ChatGPT, Gemini, Claude, Grok and others through their websites, using your own signed-in accounts, so no API keys are needed. Choose Chat, Discuss, Debate or Team mode.
</details>

<details>
<summary><b>Is Clawser the same as BrowserClaw, OpenClaw or ClawDroid?</b></summary>

No. Clawser is an independent Android browser by Sukanta Das. It is not related to those projects.
</details>

<details>
<summary><b>How is it different from Claude in Chrome or other browser agents?</b></summary>

Those run on a desktop browser. Clawser is a full browser on your phone, works with many AI apps, and keeps running when your computer is off.
</details>

<a id="tech-stack"></a>
## <img src="./assets/icon-stack.svg" alt="" width="36" align="absmiddle"> Tech stack

<img src="./assets/stack.svg" alt="Kotlin, Mozilla GeckoView, Cloudflare Workers, Durable Objects, OAuth 2.1 and MCP." width="100%">

Kotlin · Mozilla GeckoView · OkHttp · Jsoup · Cloudflare Workers · Durable Objects · OAuth 2.1 · Model Context Protocol (Streamable HTTP)

<a id="roadmap"></a>
## <img src="./assets/icon-roadmap.svg" alt="" width="36" align="absmiddle"> Roadmap

<img src="./assets/roadmap.svg" alt="Hosted relay with one-tap sign-up, Play Store release, visual task timeline and replay, iOS research." width="100%">

<a id="author"></a>
## <img src="./assets/icon-author.svg" alt="" width="36" align="absmiddle"> Author

<a href="https://linktr.ee/callme.sukanta"><img src="./assets/author.svg" alt="Sukanta Das: artist, IT sales professional and independent creator." width="100%"></a>

<div align="center">

<a href="https://linktr.ee/callme.sukanta"><img src="./assets/btn-linktree.svg" alt="Linktree" width="31%"></a>
<a href="https://www.linkedin.com/in/sukanta-das-sales"><img src="./assets/btn-linkedin.svg" alt="LinkedIn" width="31%"></a>
<a href="https://www.instagram.com/callme.sukanta/"><img src="./assets/btn-instagram.svg" alt="Instagram" width="31%"></a>

I'm an artist, an IT sales professional and a passionately curious, research-driven creator who loves building new things and solving problems creatively. I build Clawser independently, and it's free to use.

Feedback and ideas are welcome in [Issues](../../issues).

If Clawser looks useful, a star helps others find it.

[Back to top](#top)

</div>

<sub>Keywords: AI browser for Android, MCP browser for Android, AI agent browser for Android, multi-AI chat, ChatGPT Gemini Claude Grok in one chat, no API key AI chat, MCP browser, Model Context Protocol server, mobile browser automation, Claude connector, ChatGPT custom MCP, Gemini custom app, AI agent browser, phone automation, GeckoView browser.</sub>

<sub>Clawser uses Mozilla GeckoView (MPL-2.0). Claude, ChatGPT and Gemini are trademarks of their respective owners; Clawser is an independent project, not affiliated with them.</sub>
