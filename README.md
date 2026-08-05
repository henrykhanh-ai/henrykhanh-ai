# Henry Khanh (Nguyễn Duy Khanh)

**AI-Powered Developer** — Python · TypeScript · Claude Code · Automation
10+ years in banking & sales → building internal tools, dashboards, and AI agent systems with engineering discipline.

🌐 **Live product:** [henrymarket1004.com](https://henrymarket1004.com) · 📫 duykhanh19.hr@gmail.com

---

## 🚀 Featured Projects

> Production systems are **private repositories** (they contain commercial logic and operational credentials).
> Live demos and detailed technical walkthroughs are available on request — see the review document note below.

### ★ Henry Market — AI Market Intelligence OS
**Live in production:** [henrymarket1004.com](https://henrymarket1004.com)
Cross-platform market research platform (Shopee · TikTok · Google Trends) with daily automated crawling, versioned opportunity scoring, and evidence-backed BUY / WATCH / IGNORE recommendations.

- **15 AI agents + typed-DAG orchestrator**, multi-provider LLM gateway (Claude, DeepSeek)
- **Evidence-gated learning loop** — every improvement must beat a benchmark before promotion
- **Cost dashboard + control plane** — retry / fallback / rollback policies, visible AI spend from day 1
- Engineering discipline: spec-driven workflow, **20 ADRs**, quality gates **G1–G6** (typecheck → build → tests → architecture conformance → smoke → benchmarks)
- Stack: Next.js 15 · TypeScript strict · Supabase (PostgreSQL) · Vercel Cron · Apify

### Book Affiliate OS — Automated Video Production Pipeline
Turns book content into TikTok-ready videos: script generation → async TTS → scene compilation → ffmpeg render worker (VPS) with karaoke captions and transitions. 150+ audio segments and finished videos produced end-to-end.

- CAS-based job claiming (no worker races) · append-only metrics · OFAT experiments
- Stack: TypeScript monorepo · PostgreSQL (51 tables) · Remotion · ffmpeg

### Morning Brief AI — Daily Automated Reporting
Python pipeline reading Gmail labels + RSS, summarizing via Claude API, delivering a structured morning report email on schedule — saves ~1 hour every day, runs unattended.

### GitHub Radar H — Automated AI Scoring System
Scores repositories daily on 5 criteria with Fact-vs-AI citation labeling. Two-tier hybrid architecture (Gemini Flash filter → Claude Haiku analysis) keeps operating cost at **~$2.3/month**. Runs autonomously at 5:30 AM via GitHub Actions.

---

## 🛠 How I work

- **Spec first, code second** — requirements and architecture decisions are written down before implementation
- **AI accelerates, evidence decides** — LLM outputs are labeled, tested, and benchmarked before being trusted
- **Cost transparency from day 1** — cheap models for repetitive work, strong models for hard problems

## 📂 Public repositories

- [`stroke-prediction-project`](https://github.com/henrykhanh-ai/stroke-prediction-project) — data analysis with Pandas/NumPy and math-from-scratch (course project)

---

*Recruiters & reviewers: a detailed engineering review document (architecture, ADRs, test reports) for Henry Market is available on request.*
