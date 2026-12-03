---
name: desktop-app-builder
description: Build, package, and sell zero-hosting Electron desktop apps using Claude Code and the MIT-licensed hassancs91/desktop-app-starter boilerplate. Use when the user wants to create a desktop app instead of a web app, brainstorm sellable micro-SaaS desktop utilities, set up the Electron starter repo, write Claude Code feature prompts, build Windows/Mac/Linux installers, or sell desktop software on Gumroad or Lemon Squeezy (especially from Pakistan or UAE).
---
# Desktop App Builder

Build and ship sellable cross-platform desktop apps (Windows, macOS, Linux) with zero monthly server or hosting bills by pairing Claude Code with the free, MIT-licensed `desktop-app-starter` Electron boilerplate.

## When to Use

- The user wants to build a desktop app with Claude Code instead of a hosted web app.
- The user wants to brainstorm simple, sellable offline or AI-powered desktop app ideas.
- The user needs setup commands, architecture rules, or feature prompts for `hassancs91/desktop-app-starter`.
- The user wants to package `.exe`, `.dmg`, or Linux installers and sell them on Gumroad or Lemon Squeezy without building a custom website.

## Starter Repository Reference

- **Repository:** `https://github.com/hassancs91/desktop-app-starter` (by Hasan Aboul Hasan, MIT License - 100% legal for commercial resale)
- **Stack:** Electron 41, React 19, TypeScript 5.9 (strict), Tailwind CSS 4, electron-vite 5, Vitest, Zod
- **Pre-built Foundation:** Window chrome (title bar, sidebar, status bar), 6 themes (system, light, dark, slate, midnight, high contrast), 21 UI components + 8 layout + 3 motion components, typed Zod settings store, OS-encrypted API key vault (`Electron safeStorage`), Anthropic SDK helpers (`askClaude`, `streamClaude`, `askClaudeJson`), file/folder pickers + drag-and-drop (`useFileDrop`), `CLAUDE.md` / `AGENTS.md` architecture rules, and 29 built-in tests.
- **Prerequisites:** Windows/Mac/Linux machine, Node.js (`^20.19.0` or `>=22.12.0`), Claude Code (Pro plan from $20/month), and a free Gumroad or Lemon Squeezy account.

## Steps

### 1. Pick a Small, Real Everyday Problem

Avoid massive startup ideas. Pick one recurring annoyance that works well locally or offline so buyers immediately see value:

- Offline Shop Billing App (enter items and prices, print clean bills/invoices without internet)
- Daraz / Instagram Product Photo Tool (drop product images, batch resize and cleanly rename in seconds)
- 1-Click Downloads Cleaner (auto-sort messy PDFs, photos, and zip files into clean folders)
- WhatsApp Order List Tool (paste daily WhatsApp orders, generate clean order sheet + evening cash total)

### 2. Clone and Initialize the Boilerplate

Using a boilerplate prevents Claude Code from wasting tokens rebuilding windows, settings, themes, and IPC plumbing. Run these commands in the terminal:

```bash
git clone https://github.com/hassancs91/desktop-app-starter.git my-app
cd my-app
npm install
npm run setup
npm run dev
```

If the app includes AI features, paste your Anthropic API key once on the app's AI screen (stored encrypted via OS `safeStorage`).

### 3. Prompt Claude Code Using the 3 Golden Rules

Claude Code reads `CLAUDE.md` first (Codex reads `AGENTS.md`), which enforces the repo's exact architecture. When writing prompts for new features, follow these three rules:

1. **One feature at a time:** Never ask for the entire app in a single prompt. Build incrementally screen by screen.
2. **Write like the end user:** Describe exact observable behavior ("When I drop a folder, show each file as a card; when I click Clean Up, show a confirm dialog before moving files").
3. **Verify after every feature:** Run the built-in quality gates and manually click through the UI before moving on:

```bash
npm run typecheck && npm run lint && npm run test
```

Keep these hard architecture constraints from `CLAUDE.md` intact when reviewing or guiding code:

- Keep Electron/Node APIs (`fs`, `path`, `child_process`, AI calls) strictly in `src/main/`, never in `src/renderer/` or `src/features/`.
- Register each new screen in `src/features/<name>/` plus one line in `src/renderer/screens-registry.ts` (or scaffold with `npm run new:feature <Name>` and `npm run new:ipc <domain:action>`).
- Keep feature modules isolated from each other; move shared code to `src/shared/`.
- Never auto-delete or move user files without an explicit confirmation dialog (`useConfirm()`).

### 4. Build in Public While Developing

Building is less than half the battle. Start distribution on day one:

- Pick **one** platform (X, Instagram, or YouTube) so you do not spread yourself thin.
- Share one feature, demo clip, or bug fix daily ("built this today, fixed that yesterday").
- Generate short promo/teaser videos if helpful, and collect an early waitlist or email list to convert followers into beta testers and first buyers.

### 5. Package Standalone Installers

Build distributable installers directly with the pre-wired scripts:

- **Windows (`.exe` NSIS installer):** `npm run build:win`
- **macOS (`.dmg` installer):** `npm run build:mac`
- **Linux (AppImage / deb):** `npm run build:linux`

### 6. Sell Without Building a Website

Upload the standalone installer and share the checkout link on either platform (both have $0 monthly fee and support Pakistan and UAE payouts):

- **Gumroad:** 10% + $0.50 per sale (+ card fee), $100 minimum payout threshold, Pakistan bank payout supported, UAE business bank or PayPal supported. Verify payout settings before launch.
- **Lemon Squeezy:** 5% + $0.50 per sale, acts as Merchant of Record (handles global sales tax automatically), clean checkout + license key delivery, Pakistan and UAE banks supported. Better margin as sales scale.

## Gotchas

- **Unsigned installer warnings:** Free builds are not code-signed. Tell buyers upfront on the sales page what to click so they do not panic: Windows (`More info` -> `Run anyway`) and macOS (`System Settings` -> `Privacy & Security` -> `Open Anyway`). Official Apple code signing requires an Apple Developer account ($99/year).
- **Test on real hardware:** The Windows installer path is the most battle-tested; always test macOS and Linux installers on actual machines before selling them.
- **Do not fear piracy:** Even Adobe and Microsoft apps get cracked and still generate billions. Never shipping out of fear of piracy is the real mistake.
- **API cost transparency:** The starter template is free, and hosting is $0, but Claude Code requires a paid Claude plan ($20/month+) and any in-app Anthropic API calls bill to the configured API key.
