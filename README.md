# Frontier AI Atlas (Dec 2026)

Interactive 5-view comparison deck comparing frontier models across **Anthropic** (Claude Opus 5.5, Fable 5.2, Sonnet 5.5, Haiku 5.5), **OpenAI** (GPT-6.2 Astra, Sol), and **Google DeepMind** (Gemini 4 Neon, Carbon).

- **Live Site (GitHub Pages):** https://austinhs2002.github.io/frontier-ai-atlas/
- **Repository:** https://github.com/austinhs2002/frontier-ai-atlas

## Structure

- `index.html` — Self-contained interactive 5-view presentation: Picks, Evidence (coding tie, cost and effort, 3D handoff), Full chart, My take (plan advice labelled as opinion), and AI Bench (`ai-bench/`). Old `#coding`, `#economics`, `#handoff` and `#playbook` links still resolve (light/dark toggle, `←`/`→` keyboard navigation, seven assignments, coding evidence reveal, illustrated 3D handoff, cost threshold explorer, Gemini effort comparison, routing playbook, and full chart with dated benchmark tables).
- `original-chart.html` — Redirect to `index.html#full-chart`. The dense chart is now part of `index.html`: a matrix and radar on wide screens, one card per job below 760px. Every chart view reads the `MODELS`, `JOBS` and `GENERAL` blocks at the top of the script, so edit data there only. Lab colours follow Artificial Analysis: Anthropic clay, OpenAI violet, Google green.
- `ai-bench/` — Self-contained AI Bench module (`data.js` and `tab.js`).

## Agent / Developer Workflow

1. **Edit `index.html`** (or `ai-bench/data.js` for AI Bench updates).
2. **Commit & deploy:**
   ```bash
   git add -A
   git commit -m "Describe change"
   git push
   ```
   GitHub Pages automatically rebuilds and publishes `main` (`/`) to https://austinhs2002.github.io/frontier-ai-atlas/ within ~30 seconds.
