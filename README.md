<div align="center">

<img src="./assets/clawser-logo.svg" alt="Clawser logo: three orange claw marks on a black circular background." width="220">

# Clawser

**The AI-ready Android browser.** Let Claude, ChatGPT, Gemini or any MCP-compatible AI open websites, read pages and get tasks done on your phone, with your logins protected by your fingerprint.

[![Release](https://img.shields.io/github/v/release/sukantadas194/clawser?color=ff6a1a&label=download)](../../releases/latest)
![Android 8+](https://img.shields.io/badge/Android-8.0%2B-111?logo=android)
![MCP](https://img.shields.io/badge/MCP-server-ff6a1a)
![Kotlin](https://img.shields.io/badge/Kotlin-GeckoView-7F52FF?logo=kotlin&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-111)

[Download APK](../../releases/latest) · [Quick start](#quick-start) · [Features](#features) · [Security](#security-model) · [FAQ](#faq)

</div>

---

### Product preview

The original wide-format Clawser product banner is preserved below as a feature overview.

<img src="https://github.com/user-attachments/assets/a687b617-5581-4e9a-afac-9a25a3674c30" alt="Clawser Android browser product banner and app preview." width="100%">

### What is Clawser?

🚀 **Clawser is an AI-powered Android browser that AI assistants can actually control.**

What if Claude, ChatGPT or Gemini could use your phone's browser, access your existing sessions and complete real web tasks?

That's what I'm building with Clawser.

Clawser connects AI assistants to a real Android browser through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io), allowing them to browse, research and interact with websites using your phone. You chat with your AI as usual; Clawser handles the browsing in real tabs that use your existing sessions.

It brings AI browser automation to the phone you already carry, with a Cloudflare-powered relay and no laptop or continuously running personal server required.

### ⚡ AI-powered browser capabilities

- **49 MCP tools** for browser control and automation.
- Parallel browsing across multiple tabs.
- Read pages, find content, click, type and interact with forms.
- Screenshots, JavaScript execution, downloads and uploads.
- Reusable browser routines and batch actions.
- Fast reader for extracting public page content without opening a tab.
- Background browsing with live activity monitoring and controls.

### 📱 Built for everyday browsing

- AMOLED-style home screen with quick-access shortcuts.
- Tab groups and separate browsing profiles.
- Bookmarks and browsing history.
- Desktop/mobile site switching.
- Tracker blocking and dark web pages.
- Pause AI activity and review actions as they happen.

### 🔐 Privacy and security

- OAuth 2.1 authentication with PKCE.
- Individual permissions for each connected AI.
- Fingerprint-protected account vault.
- Sensitive websites blocked by default, with fingerprint-gated access.
- Approval required for risky actions.
- Passwords, card details and OTPs are never entered by AI.
- Page content is treated as untrusted to help resist prompt injection.

### 🌐 Cloud-connected architecture

- Cloudflare Workers and Durable Objects.
- Deployable on Cloudflare's free plan.
- No laptop or continuously running personal server required.
- One MCP endpoint for compatible AI assistants.
- The relay passes messages between the AI and phone; browsing sessions and cookies stay on the device.

### Who is it for?

| You are… | Clawser helps you… |
|---|---|
| **Job seekers & sales pros** | research companies, leads and job posts across many sites at once |
| **Developers & AI builders** | give agents a real mobile browser over MCP for testing and automation |
| **Researchers & students** | read, compare and summarise many sources in parallel |
| **Busy people** | hand off routine browsing (bookings, checks, look-ups) to your AI |


### How it works

```mermaid
flowchart LR
  A["AI app<br/>Claude · ChatGPT · Gemini"] -- "MCP + OAuth" --> R["Clawser relay<br/>(Cloudflare Workers, free plan)"]
  R -- "secure WebSocket" --> P["Clawser app<br/>on your Android phone"]
  P -- "real browser tabs<br/>(Mozilla GeckoView)" --> W["Websites"]
```

The relay only passes messages between your AI and your phone. Pages, logins and cookies stay on the phone.

### Quick start

1. **Install the app**: download `Clawser-x.y.z.apk` from [Releases](../../releases/latest) and open it on your Android phone (allow "install unknown apps" once). Accept the safety notice.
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

| AI app | Where to add it |
|---|---|
| **Claude** (claude.ai, apps) | Settings → Connectors → Add custom connector |
| **ChatGPT** (web) | Plugins → Add → Add custom MCP server (paid plans; developer mode) |
| **Gemini** (web) | Settings → Connected apps → Custom apps |
| **Cursor / Gemini CLI / other MCP clients** | add the `/mcp` URL as a remote (HTTP) MCP server |

Then just ask: *"Use Clawser to find SDR jobs in Mohali posted this week and bookmark the best five."*

### Security model

- **OAuth 2.1 sign-in** with PKCE and dynamic client registration; every new AI must be approved on the phone with your fingerprint.
- **Per-AI permissions**: read-only or full access, plus an optional list of allowed sites per AI. Enforced on the relay and on the phone.
- **Sensitive sites blocked by default**: banks, UPI/payments, government ID portals, password managers, trading and crypto. You can unlock one with your fingerprint.
- **New-site prompt**: "Allow ChatGPT on example.com? Once / Always / Never".
- **Risky actions** (pay, send, post, delete, submit…) wait for your approval on the phone.
- **Never types passwords, card numbers or OTPs.** Page content is labelled as untrusted to resist prompt injection.
- Tokens are stored only as SHA-256 hashes; turning off a protection requires your fingerprint.

Found a vulnerability? See [SECURITY.md](SECURITY.md).

### FAQ

**Is Clawser free?** Yes. Clawser is free, MIT-licensed, and the relay runs on Cloudflare's free plan.

**Does it work with ChatGPT and Gemini, or only Claude?** Any AI app that supports remote MCP servers with OAuth: Claude, ChatGPT (custom MCP servers), Gemini (custom apps), Cursor, Gemini CLI and others.

**Does my laptop need to stay on?** No. The relay runs in the cloud, and the app keeps a light connection in the background.

**Can the AI see my passwords?** No. Logins live only in the browser on your phone; protected accounts need your fingerprint, and Clawser refuses to type passwords, cards or OTPs.

**Is it on iOS?** Not yet. Clawser is Android-only (Android 8.0+, arm64).

**How is it different from Claude in Chrome or other browser agents?** Those run on a desktop browser. Clawser is a full browser on your phone, works with many AI apps, and keeps running when your computer is off.

### Tech stack

Kotlin · Mozilla GeckoView · OkHttp · Jsoup · Cloudflare Workers · Durable Objects · OAuth 2.1 · Model Context Protocol (Streamable HTTP)

```
cloud/     Cloudflare relay: MCP server + OAuth + phone link
android/   Android app (Kotlin, GeckoView): source being published; install from Releases
```

### Roadmap

- Hosted relay with one-tap sign-up
- Play Store release
- Visual task timeline and replay
- iOS research

### Author

Built independently by **[Sukanta Das](https://www.linkedin.com/in/sukanta-das-sales)**. Feedback and ideas are welcome in [Issues](../../issues).

<sub>Keywords: AI browser for Android, MCP browser, Model Context Protocol server, mobile browser automation, Claude connector, ChatGPT custom MCP, Gemini custom app, AI agent browser, phone automation, GeckoView browser.</sub>

<sub>Clawser uses Mozilla GeckoView (MPL-2.0). Claude, ChatGPT and Gemini are trademarks of their respective owners; Clawser is an independent project, not affiliated with them.</sub>
