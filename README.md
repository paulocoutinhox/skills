<p align="center">
  <a href="https://github.com/paulocoutinhox/skills">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="extras/images/logo-dark.svg">
      <img width="560" src="extras/images/logo.svg" alt="Paulo Skills">
    </picture>
  </a>
</p>

<p align="center">
Practical, reusable skills for AI coding agents. Plan work, build software, test apps, create content and ship products.
</p>

<p align="center">
  <a href="https://github.com/paulocoutinhox/skills/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/paulocoutinhox/skills/validate.yml?branch=main&amp;style=flat&amp;label=validate" alt="Validate"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat" alt="License: MIT"></a>
  <a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/Agent%20Skills-compatible-14b8a6?style=flat" alt="Agent Skills compatible"></a>
</p>

<br>

## 🚀 Project

**Paulo Skills** is a collection of independent, researched skills for Codex, Claude Code, Google Antigravity and other clients that support the [Agent Skills format](https://agentskills.io/specification).

Each skill is written in English and contains a focused `SKILL.md`, with references and templates where useful. Install the entire collection or choose just the skills you need.

The skills separate official requirements from practical defaults. Related skills can be combined without making them mandatory dependencies. Recheck changing platform requirements and obtain authorization before external publication.

Created by [Paulo Coutinho](https://paulox.dev/), a software developer with more than 20 years of experience. The focus is clear structure, readable code and practical checks.

## 📦 Install

Install the whole collection for Codex, Claude Code and Google Antigravity with the [Vercel Skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20 or later).

```bash
npx skills add paulocoutinhox/skills -g -a codex claude-code antigravity -s '*'
```

| Client | Agent ID | User skills directory |
| --- | --- | --- |
| Codex | `codex` | `~/.agents/skills/` |
| Claude Code | `claude-code` | `~/.claude/skills/` |
| Google Antigravity | `antigravity` | `~/.gemini/config/skills/` |

Keep only the agent IDs you need to install for selected clients. Run the same command again to update the collection.

### Multiple accounts

Use separate configuration directories to keep personal and work accounts signed in independently, where the client supports it.

| Client | Account configuration | Default directory |
| --- | --- | --- |
| Codex | `CODEX_HOME` | `~/.codex/` |
| Claude Code | `CLAUDE_CONFIG_DIR` | `~/.claude/` |
| Google Antigravity | No documented equivalent for separate account sessions | Shared local sign-in |

For Codex, create a separate state directory, use file-based credential storage, and sign in to the second ChatGPT account:

```bash
mkdir -p "$HOME/.codex-account-2"
CODEX_HOME="$HOME/.codex-account-2" codex -c 'cli_auth_credentials_store="file"' login
CODEX_HOME="$HOME/.codex-account-2" codex -c 'cli_auth_credentials_store="file"'
```

For Claude Code, launch with a separate configuration directory and sign in to the second Claude account:

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" claude
```

Install the skills once for each custom Claude Code directory:

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" npx skills add paulocoutinhox/skills -g -a claude-code -s '*' -y
```

Codex and Antigravity use fixed global skills directories in the Skills CLI. Account configuration and skill installation are separate concerns.

Antigravity shares authentication across its app, CLI and IDE integrations. To switch Google accounts in the CLI, use `/logout` and sign in again. There is no documented environment variable for maintaining separate Google account sessions.

See the official authentication guides for [Codex](https://learn.chatgpt.com/docs/auth), [Claude Code](https://code.claude.com/docs/en/authentication) and [Google Antigravity](https://antigravity.google/docs/install/).

See the [installation guide](docs/installation.md) for project installs, individual skills, updates and removal.

## 🗑️ Uninstall

Remove every skill of this collection from your user account across all clients, including Codex, Claude Code and Google Antigravity. Skills from other sources are kept.

```bash
npx skills remove paulocoutinhox/skills -g -y
```

Run it once more for each extra Claude Code config folder.

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" npx skills remove paulocoutinhox/skills -g -y
```

For a project install, run the command without `-g` from the project root. Check with
`npx skills list -g` (or `npx skills list` in the project) that no skill from this collection is
left.

## 💡 How to use

Name a skill, such as `$code-developer` in Codex or `/code-developer` in Claude Code, and describe the task. In Google Antigravity, ask the agent to use a named skill, for example: "Use the code-developer skill to implement this feature."

The [usage guide](docs/usage.md) has examples for each client. The
[task prompts](docs/task-prompts.md) have complete prompts to copy, with inputs, expected results and
checks.

## ✨ Skills

Explore all 38 skills. Each one is independent and links directly to its instructions.

| Image | Skill | What it does | Instructions |
| :---: | --- | --- | --- |
| <img src="extras/images/skills/3d-scene-craft.svg" width="100" height="100" alt="3d-scene-craft"> | `3d-scene-craft` | Build and review 3D scenes for demos, samples, tests and small games that are well made and explain their idea at a glance. | [SKILL.md](skills/3d-scene-craft/SKILL.md) |
| <img src="extras/images/skills/android-app-testing.svg" width="100" height="100" alt="android-app-testing"> | `android-app-testing` | Test Android apps on emulators, physical devices and cloud labs from Windows, macOS or Linux. | [SKILL.md](skills/android-app-testing/SKILL.md) |
| <img src="extras/images/skills/animated-shorts.svg" width="100" height="100" alt="animated-shorts"> | `animated-shorts` | Make dynamic vertical story shorts with 2D cartoon characters in a painted 3D world, word-timed cameras and original sound. | [SKILL.md](skills/animated-shorts/SKILL.md) |
| <img src="extras/images/skills/app-store-connect.svg" width="100" height="100" alt="app-store-connect"> | `app-store-connect` | Build Apple apps and manage store listings, ASO, products, pricing, CarPlay entitlements and releases. | [SKILL.md](skills/app-store-connect/SKILL.md) |
| <img src="extras/images/skills/apple-app-testing.svg" width="100" height="100" alt="apple-app-testing"> | `apple-app-testing` | Test iOS, iPadOS, tvOS, macOS, visionOS and watchOS apps on supported destinations. | [SKILL.md](skills/apple-app-testing/SKILL.md) |
| <img src="extras/images/skills/book-creator.svg" width="100" height="100" alt="book-creator"> | `book-creator` | Lay out books and A4 workbooks with print-ready interiors and covers. | [SKILL.md](skills/book-creator/SKILL.md) |
| <img src="extras/images/skills/cachefy.svg" width="100" height="100" alt="cachefy"> | `cachefy` | Add Python caching with scoped storage, freshness and invalidation. | [SKILL.md](skills/cachefy/SKILL.md) |
| <img src="extras/images/skills/cloud-batch.svg" width="100" height="100" alt="cloud-batch"> | `cloud-batch` | Run build and test batches across local machines, CI and cloud services, with cost and cleanup checks. | [SKILL.md](skills/cloud-batch/SKILL.md) |
| <img src="extras/images/skills/code-developer.svg" width="100" height="100" alt="code-developer"> | `code-developer` | Write production-ready code and documentation across languages. | [SKILL.md](skills/code-developer/SKILL.md) |
| <img src="extras/images/skills/code-review.svg" width="100" height="100" alt="code-review"> | `code-review` | Review code changes and trace their impact across the system. | [SKILL.md](skills/code-review/SKILL.md) |
| <img src="extras/images/skills/editor-config.svg" width="100" height="100" alt="editor-config"> | `editor-config` | Set consistent editor rules for the repository's actual file types. | [SKILL.md](skills/editor-config/SKILL.md) |
| <img src="extras/images/skills/fastkit-app.svg" width="100" height="100" alt="fastkit-app"> | `fastkit-app` | Build and extend Fastkit sites, admin panels and APIs. | [SKILL.md](skills/fastkit-app/SKILL.md) |
| <img src="extras/images/skills/git.svg" width="100" height="100" alt="git"> | `git` | Manage Git delivery, CI conventions, issue templates, tags and releases. | [SKILL.md](skills/git/SKILL.md) |
| <img src="extras/images/skills/git-ignore.svg" width="100" height="100" alt="git-ignore"> | `git-ignore` | Exclude private and generated files while keeping source and lockfiles. | [SKILL.md](skills/git-ignore/SKILL.md) |
| <img src="extras/images/skills/google-play.svg" width="100" height="100" alt="google-play"> | `google-play` | Build Android bundles and manage Google Play listings, billing and releases. | [SKILL.md](skills/google-play/SKILL.md) |
| <img src="extras/images/skills/haylen-app.svg" width="100" height="100" alt="haylen-app"> | `haylen-app` | Build Haylen apps, games, native plugins and template-based project upgrades. | [SKILL.md](skills/haylen-app/SKILL.md) |
| <img src="extras/images/skills/kaktos-site.svg" width="100" height="100" alt="kaktos-site"> | `kaktos-site` | Create static Kaktos sites with Jinja, integrated assets and frozen routes. | [SKILL.md](skills/kaktos-site/SKILL.md) |
| <img src="extras/images/skills/kanban-board.svg" width="100" height="100" alt="kanban-board"> | `kanban-board` | Keep a local Kanban board in one Markdown file, with linked cards, exact counts and an archive, at any size. | [SKILL.md](skills/kanban-board/SKILL.md) |
| <img src="extras/images/skills/live-carousel.svg" width="100" height="100" alt="live-carousel"> | `live-carousel` | Make Instagram carousels where every slide is a looping video on one beat-synced, code-made song. | [SKILL.md](skills/live-carousel/SKILL.md) |
| <img src="extras/images/skills/markdown-docs.svg" width="100" height="100" alt="markdown-docs"> | `markdown-docs` | Write READMEs, docs trees and every Markdown page in one clear pattern, with verified examples, badges and links. | [SKILL.md](skills/markdown-docs/SKILL.md) |
| <img src="extras/images/skills/motion-graphics.svg" width="100" height="100" alt="motion-graphics"> | `motion-graphics` | Tell true stories as narrated editorial motion graphics with cut-out people, real pages and word-timed type. | [SKILL.md](skills/motion-graphics/SKILL.md) |
| <img src="extras/images/skills/npm-library.svg" width="100" height="100" alt="npm-library"> | `npm-library` | Build npm libraries with explicit exports and trusted publishing. | [SKILL.md](skills/npm-library/SKILL.md) |
| <img src="extras/images/skills/playgama.svg" width="100" height="100" alt="playgama"> | `playgama` | Build HTML5 games with Bridge and manage review, monetization and publication. | [SKILL.md](skills/playgama/SKILL.md) |
| <img src="extras/images/skills/pushover.svg" width="100" height="100" alt="pushover"> | `pushover` | Send push notifications to your devices now, at a set time or on a schedule. | [SKILL.md](skills/pushover/SKILL.md) |
| <img src="extras/images/skills/pypi-library.svg" width="100" height="100" alt="pypi-library"> | `pypi-library` | Build and test Python packages with trusted publishing. | [SKILL.md](skills/pypi-library/SKILL.md) |
| <img src="extras/images/skills/queuefy.svg" width="100" height="100" alt="queuefy"> | `queuefy` | Integrate durable Python queues, schedules, retries and idempotency. | [SKILL.md](skills/queuefy/SKILL.md) |
| <img src="extras/images/skills/react-app.svg" width="100" height="100" alt="react-app"> | `react-app` | Build modular React apps with hooks, components and async lifecycle checks. | [SKILL.md](skills/react-app/SKILL.md) |
| <img src="extras/images/skills/reliable-information.svg" width="100" height="100" alt="reliable-information"> | `reliable-information` | Answer factual questions with verified evidence, citations and clear uncertainty. | [SKILL.md](skills/reliable-information/SKILL.md) |
| <img src="extras/images/skills/remotion.svg" width="100" height="100" alt="remotion"> | `remotion` | Create animated React videos with motion, narration, captions and verified renders. | [SKILL.md](skills/remotion/SKILL.md) |
| <img src="extras/images/skills/revenuecat.svg" width="100" height="100" alt="revenuecat"> | `revenuecat` | Configure subscription projects, entitlements, offerings, paywalls and purchase lifecycles. | [SKILL.md](skills/revenuecat/SKILL.md) |
| <img src="extras/images/skills/roblox-shorts.svg" width="100" height="100" alt="roblox-shorts"> | `roblox-shorts` | Make "What if" fan shorts in a blocky game world with code-drawn characters, game interface gags and a rewind loop. | [SKILL.md](skills/roblox-shorts/SKILL.md) |
| <img src="extras/images/skills/security-audit.svg" width="100" height="100" alt="security-audit"> | `security-audit` | Audit security and authorization across web, API, mobile and desktop. | [SKILL.md](skills/security-audit/SKILL.md) |
| <img src="extras/images/skills/skill-creator.svg" width="100" height="100" alt="skill-creator"> | `skill-creator` | Create, improve and validate portable agent skills. | [SKILL.md](skills/skill-creator/SKILL.md) |
| <img src="extras/images/skills/social-post.svg" width="100" height="100" alt="social-post"> | `social-post` | Prepare publishing fields for YouTube, Shorts, TikTok, Instagram, X and LinkedIn. | [SKILL.md](skills/social-post/SKILL.md) |
| <img src="extras/images/skills/social-thumbnail.svg" width="100" height="100" alt="social-thumbnail"> | `social-thumbnail` | Create readable thumbnails and verify exported artwork. | [SKILL.md](skills/social-thumbnail/SKILL.md) |
| <img src="extras/images/skills/tailwind-css.svg" width="100" height="100" alt="tailwind-css"> | `tailwind-css` | Design accessible Tailwind CSS interfaces with tokens and variants. | [SKILL.md](skills/tailwind-css/SKILL.md) |
| <img src="extras/images/skills/vue-app.svg" width="100" height="100" alt="vue-app"> | `vue-app` | Build modular Vue apps with components, composables and clear state. | [SKILL.md](skills/vue-app/SKILL.md) |
| <img src="extras/images/skills/web-app-testing.svg" width="100" height="100" alt="web-app-testing"> | `web-app-testing` | Test web apps with Playwright and supported cloud services. | [SKILL.md](skills/web-app-testing/SKILL.md) |

## 📚 Documentation

| Guide | Contents |
| --- | --- |
| [Installation](docs/installation.md) | Install, update and remove skills at user or project scope. |
| [Usage](docs/usage.md) | How to call skills in each client, examples and where the skills keep their knowledge. |
| [Task prompts](docs/task-prompts.md) | Ready-to-copy prompts for every skill, grouped by task. |
| [Development](docs/development.md) | Local and CI checks and how the repository is organized. |

## 🤝 Contributing

Read [AGENTS.md](AGENTS.md) for repository-wide rules and the [development guide](docs/development.md) for validation. Use the [issue chooser](https://github.com/paulocoutinhox/skills/issues/new/choose) to report a problem, request a skill or ask a question. Include a reproducible, sanitized example when possible.

## ☕ Buy me a coffee

Support the ongoing work on this project.

<a href="https://ko-fi.com/A0A412XEV"><img height="36" src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Buy Me a Coffee at ko-fi.com"></a>

## 📄 License

[MIT](LICENSE.md)

Copyright (c) 2026, Paulo Coutinho

---

Made with ❤️ by [Paulo Coutinho](https://github.com/paulocoutinhox)
