# PromptGit — The Architectural Synthesis Engine

<p align="center">
  <img src="https://grainy-gradients.vercel.app/noise.svg" width="100%" height="4" alt="divider" />
</p>

**PromptGit** is an elite architectural synthesis engine designed to bridge the gap between high-scale source code and expert-level AI reasoning. This tool is a mission-critical utility for modern "vibe coding" workflows, providing **Deep Content Extraction** and **Expert Prompt Synthesis** to brief AI agents (Cursor, Claude Code, V0) in seconds.

---

## 🧬 Core Logic: Recursive Synthesis

Raw repository data is full of noise. **PromptGit** filters that noise into pure signal.

1. **Deep Extraction**: Our system recursively crawls your repository's entire file tree using Git Trees API, identifying the exact architectural heartbeat of your project.
2. **Contextual Fallback**: We handle repository branching with surgical logic—automatically falling back between `main` and `master` to fetch metadata and recursive context without failure.
3. **Synthesis Engine**: We don't just list files. We synthesize repository metadata, README documentation, and file structure into an outcome-focused technical masterpiece—the kind of prompt an expert engineer would write to brief a teammate.

---

## ⚡ Outcome-Focused Features

- **Architectural Clarity**: Get an instant, hierarchical ASCII file tree that maps your project's logic at a glance.
- **Expert Briefing**: Generate high-fidelity, synthetic prompts designed to allow LLMs to build, refactor, or understand complex repositories in one pass.
- **Zero-Noise Context**: Our engine strictly truncates and formats repository context to ensure the AI focuses only on what matters for the technical goal.
- **Resilient Foundation**: Built with in-flight deduplication and in-memory caching to ensure lightning-fast hydration for repeat repository lookups.
- **Open Intelligence**: Cascading fallback mechanics via **OpenRouter** to ensure your synthesis never stalls.

---

## 📐 Technical Blueprint

### Requirements
- **Runtime**: Node.js 20+
- **Identity**: OpenRouter API Key
- **High-Limits**: Optional GitHub Personal Access Token (PAT)

### Rapid Deployment
1. **Clone**: `git clone https://github.com/Himanshu-Vishwakarma-GH/PromptGit.git`
2. **Ignite**: `npm install`
3. **Configure**: Add `OPENROUTER_API_KEY` to `.env.local`
4. **Deploy**: `npm run dev`

---

## 🗺️ System Flow Documentation

Want to understand exactly how the engine transforms a raw GitHub URL into an AI prompt, step-by-step? See the full pipeline breakdown:

📄 **[`docs/SENTINEL_FLOW.md`](docs/SENTINEL_FLOW.md)** — End-to-end Sentinel System flow: input → normalization → GitHub fetch → tree transform → LLM synthesis → output.

---

## 🔗 Going Live (Vercel)

**PromptGit** is ready for professional deployment. To launch your own instance of the synthesis engine:

1. Connect your repository to **Vercel**.
2. Configure **Environment Variables** (`OPENROUTER_API_KEY`).
3. Deploy and begin synthesizing repository contexts.

---

<p align="center">
  Built for the age of agentic coding. Designed for architectural reasoning.
</p>
