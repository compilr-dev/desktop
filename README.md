# compilr.dev Desktop

```
      \|/
    ╭══════════╮     ___  ___  _ __ ___  _ __ (_) |_ __
    ║'  ▐▌  ▐▌ │    / __|/ _ \| '_ ` _ \| '_ \| | | '__|
    ║          │   | (__| (_) | | | | | | |_) | | | |
    ╰─═──────═─╯    \___|\___/|_| |_| |_| .__/|_|_|_|
      \________\                        | | .dev
                                        |_| Desktop
```

> AI-powered development assistant — multi-agent teams, structured projects, visual tools

[![Latest Release](https://img.shields.io/github/v/release/compilr-dev/desktop)](https://github.com/compilr-dev/desktop/releases/latest)
[![License: FSL-1.1-MIT](https://img.shields.io/badge/License-FSL--1.1--MIT-blue.svg)](https://fsl.software/)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)

> [!WARNING]
> This app is in beta. All features are free during the beta period. Pricing will be introduced after beta ends.

## Download

Download the latest release for your platform:

| Platform | Download | Notes |
|----------|----------|-------|
| **macOS** (Apple Silicon) | [`.dmg`](https://github.com/compilr-dev/desktop/releases/latest) | Right-click → Open (not code-signed during beta) |
| **Windows** | [`.exe`](https://github.com/compilr-dev/desktop/releases/latest) | Click "More info" → "Run anyway" |
| **Linux** | [`.AppImage`](https://github.com/compilr-dev/desktop/releases/latest) | `chmod +x` then run |

Auto-updates are built in — the app checks for new versions automatically.

## Features

### Multi-Agent Teams
Spawn specialist agents (Developer, Architect, Researcher, Editor, Analyst) that collaborate on your project. Delegate tasks, run agents in the background, and coordinate via group conversations.

### 8 Project Types
- **Software Development** — PRD → Architecture → Scaffold → Build → Review
- **Research Paper** — Literature Review → Outline → Draft → Peer Review
- **Business Plan** — Vision → Market Analysis → Financial Model → Pitch
- **Content & Marketing** — Brand Setup → Strategy → Calendar → Create
- **Technical Documentation** — Scope → Outline → Draft → Review
- **Course / Training** — Curriculum → Lessons → Assessments
- **Book** — Outline → Characters → Scenes → Draft
- **General Purpose** — Your own workflow

### Structured Models & Visual Editors
Interactive model visualizers for Application Models, Research Models, Business Models, Brand Models, Curriculum Models, and Book Models. Not just text — structured, editable, visual.

### Canvases
Diagrams, charts, interactive HTML and 3D scenes, built with you or by an agent and edited live. A canvas opens in its own tab, picks up your theme, and an agent's changes appear as they happen.

- **3D scenes** — describe a space and walk through it. Six standard viewpoints, `F` to frame what you have selected, layers you can show and hide, and saved views that remember both the camera and the layers.
- **Exports that keep working** — a scene exports as `.glb` for anything that reads 3D, or as a self-contained HTML page that carries your saved views as a tour.
- **Screenshots** — agents can see a canvas they have drawn, not just the code behind it.

### Code Editor & Terminal
CodeMirror 6 with 10 language modes, code folding, syntax highlighting. Integrated terminal with xterm.js + node-pty. Full development environment inside the app.

### Smart Tools
- **propose_alternatives** — Agent presents options side-by-side for you to choose
- **Plan mode** — Agent plans before acting, you approve before execution
- **Context compaction** — Smart memory management for long sessions
- **Project scaffolding** — Generate full-stack projects from Application Models
- **Open to the Side** — right-click anything in the left panel to open it beside what you are reading
- **Switch provider mid-session** — change model or provider without losing the conversation

### Export & Integration
- Export to PDF, HTML, DOCX
- MCP server integration
- Knowledge base (upload docs, URLs, text)
- 418 terminal themes

### Multi-LLM Support (BYOK)
Bring your own API keys. Supports Claude, OpenAI, Gemini, Ollama, Together AI, Groq, Fireworks AI, Perplexity, OpenRouter.

## Getting Started

1. **Download** the app from [Releases](https://github.com/compilr-dev/desktop/releases/latest)
2. **Set up a provider** — add your API key (e.g., Claude, OpenAI) in Settings
3. **Create a project** — choose a project type and start building
4. **Chat with agents** — ask questions, build features, analyze code

## Also Available: CLI

The compilr.dev CLI brings the same AI assistant to your terminal:

```bash
npm install -g @compilr-dev/cli
```

See the [CLI repo](https://github.com/compilr-dev/cli) for details.

## Feedback & Support

- **Bug reports:** [Open an issue](https://github.com/compilr-dev/desktop/issues/new?template=bug_report.yml)
- **Feature requests:** [Open an issue](https://github.com/compilr-dev/desktop/issues/new?template=feature_request.yml)
- **Email:** hello@compilr.dev
- **Website:** [compilr.dev](https://compilr.dev)

## License

[FSL-1.1-MIT](https://fsl.software/) — Functional Source License. Converts to MIT after 2 years per version.

---

Built by Carmelo Scozzola — [compilr.dev](https://compilr.dev)
