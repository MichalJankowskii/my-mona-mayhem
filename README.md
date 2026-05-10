🌐 [Português (Brasil)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎮 Mona Mayhem

### Build a GitHub Contribution Battle Arena with GitHub Copilot

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Astro](https://img.shields.io/badge/Astro-v5-FF5D01?logo=astro&logoColor=white)](https://astro.build/)
[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

A hands-on workshop where you use **GitHub Copilot** to build a retro arcade-themed battle arena that compares GitHub contribution graphs. Learn Copilot's most powerful features by actually shipping something cool.

[🚀 Get Started](#-quick-start) · [📚 View Workshop](#-workshop) · [🌐 Live Docs](https://michaljankowskii.github.io/my-mona-mayhem/)

![Mona Mayhem Screenshot](https://github.com/user-attachments/assets/5eca79e2-cb9f-4e93-aa0d-23666ebde3b7)
*What you'll build by the end of the workshop*

</div>

---

## ✨ What You'll Build

> Two developers enter. One contribution graph dominates. 🏆

A retro-styled web app powered by Astro where two GitHub users battle it out based on their contribution history. You'll build the entire thing **step by step with GitHub Copilot** — from API calls to visual design to production polish.

- 🔥 Head-to-head GitHub contribution graph comparison
- 🕹️ Retro arcade aesthetic with Press Start 2P font
- ⚡ Real-time data from GitHub's contribution API
- 📱 Responsive design for any screen size

---

## 🎓 What You'll Learn

This workshop teaches **7 powerful Copilot workflows** across two tracks:

| Skill | What You Practice |
|-------|------------------|
| 🧠 Context Engineering | Writing effective instructions Copilot actually follows |
| 🗺️ Planning Mode | Designing architecture before writing a single line |
| 🤖 Agent Mode | Autonomous multi-file edits that actually ship |
| 🎨 Design-First | Generating and iterating on visual themes |
| ⚡ Parallel Work | Running background agents simultaneously |
| 🔍 AI Code Review | Catching bugs and edge cases before they ship |
| 🚀 Open Extensions | Pushing beyond the workshop with your own ideas |

---

## 📚 Workshop

The workshop supports two tracks — follow the one that matches your preferred workflow:

- **VS Code track** — Chat, Plan Mode, Agent Mode, background agents, and editor-native review loops
- **CLI track** — `copilot`, `@file` context, `/plan`, autonomous edits, `/fleet`, `/delegate`, and `/review`

| Part | Title | Copilot Focus |
|------|-------|---------------|
| [00](workshop/00-overview.md) | Overview | Track selection and learning goals |
| [01](workshop/01-setup.md) | Setup & Context Engineering | Instructions, permissions, and environment setup |
| [02](workshop/02-plan-and-scaffold.md) | Plan & Scaffold | Planning the API and page architecture |
| [03](workshop/03-agent-mode.md) | Build the Game | Agentic implementation and iteration |
| [04](workshop/04-design-vibes.md) | Design-First Theming | Visual design planning and implementation |
| [05](workshop/05-polish.md) | Polish & Parallel Work | Parallelism, reviews, and quality passes |
| [06](workshop/06-bonus.md) | Bonus & Extensions | Open-ended feature ideas and extra Copilot experiments |

**Total time: ~60 minutes** · 7 parts

---

## 🚀 Quick Start

1. **Create your own repo first** by either:
   - clicking **Use this template** to create a new repo, or
   - forking this repository.
2. Choose your workshop path:
   - **VS Code:** clone your repo and open it in VS Code.
   - **GitHub Copilot CLI:** clone your repo locally, install `copilot`, and work from your terminal.
3. Follow the [workshop guide](workshop/00-overview.md)

## Prerequisites

### Shared

- GitHub Copilot (Pro, Business, or Enterprise)
- Git
- Node.js

### VS Code track

- VS Code v1.107+
- GitHub Copilot extension signed in

### CLI track

- GitHub Copilot CLI (`copilot`)
- Node.js 22+ if you plan to install the CLI via `npm install -g @github/copilot`
- Or Homebrew / WinGet if you prefer a native package manager install

## Technology Stack

- **Framework**: [Astro](https://astro.build/) v5
- **Runtime**: Node.js with [@astrojs/node](https://docs.astro.build/en/guides/integrations-guide/node/) adapter
- **Font**: Press Start 2P (retro gaming font)
- **API**: GitHub's contribution graph API

## License

MIT
