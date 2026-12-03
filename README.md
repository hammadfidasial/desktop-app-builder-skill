<a href="https://hammadfidasial.github.io/">
  <img src="https://raw.githubusercontent.com/hammadfidasial/hammadfidasial/main/assets/editorial/profile-official-site.svg" width="100%" alt="Hammad Hussain’s portfolio">
</a>

# Desktop App Builder

Turn a small desktop workflow into an Electron app with installable builds.

**Maintained by [Hammad Hussain](https://hammadfidasial.github.io/)** · [Open the skill](SKILL.md) · [Download SKILL.md](https://raw.githubusercontent.com/hammadfidasial/desktop-app-builder-skill/main/SKILL.md) · [MIT License](LICENSE)

```mermaid
flowchart TD
    A["Choose one workflow"] --> B["Run the starter locally"]
    B --> C["Build and test a feature"]
    C --> D{"Target platform"}
    D --> W["Windows installer"]
    D --> M["macOS disk image"]
    D --> L["Linux package"]
```

## Quick start

1. Add this skill to your project using the installation steps below.
2. Pick one workflow and write down its input, expected result, and what the app should do when an input fails.
3. Follow the starter repository setup in [SKILL.md](SKILL.md). After cloning the starter, run `npm install`, `npm run setup`, and `npm run dev` in the app directory.
4. Ask Claude Code to implement one feature. Run `npm run typecheck`, `npm run lint`, and `npm run test` before packaging.
5. Build for your target and test the installer there before sharing it.

| Target | Build command |
| --- | --- |
| Windows | `npm run build:win` |
| macOS | `npm run build:mac` |
| Linux | `npm run build:linux` |

> Use the desktop-app-builder skill to build a local CSV previewer. Add file selection, a table preview, and an error for unreadable files. Start with one working screen and run the checks before packaging.

The skill file is free. Agent access, paid APIs, and installer signing may have separate costs.

## Install this skill

Download the [raw SKILL.md](https://raw.githubusercontent.com/hammadfidasial/desktop-app-builder-skill/main/SKILL.md) and save it inside your project at `.claude/skills/desktop-app-builder/SKILL.md`. Open the project in Claude Code and ask it to use `desktop-app-builder`. For manual use with another assistant, attach the file and ask the assistant to follow it for the current task.

The MIT license covers the files published here. External tools and starter projects retain their own licenses and terms.

## Explore more skills

[Browse Hammad Hussain’s skill collection](https://hammadfidasial.github.io/#open-source-skills) · [GitHub profile](https://github.com/hammadfidasial)

- [SEO Content Writing Playbook](https://github.com/hammadfidasial/seo-content-writing-playbook#readme) — Turn a search query into a content brief, draft, or on-page audit.
- [Claude Web Design Stack](https://github.com/hammadfidasial/claude-web-design-stack-skill#readme) — Build a site with Claude Code and check desktop and mobile layouts with Playwright.
- [Zero-Cost Job Automation Skill](https://github.com/hammadfidasial/zero-cost-job-automation-skill#readme) — Set up a Google Sheets job tracker and prepare Gmail drafts and portal application kits for review.
