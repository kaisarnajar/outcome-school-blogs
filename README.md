# Outcome School AI Engineering Roadmap — Blog Length & Structural Analysis

> Modern React.js web application and quantitative analysis of word counts, reading commitment, and architectural depth for all **365 blog articles** across the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by [Amit Shekhar](https://github.com/amitshekhariitbhu) ([Outcome School](https://outcomeschool.com)).

🌐 **Live Application:**  
**[https://kaisarnajar.github.io/outcome-school-blogs/](https://kaisarnajar.github.io/outcome-school-blogs/)**

📈 **My Reading Progress:** **[kaisarnajar.github.io/outcome-school-blogs/#/progress](https://kaisarnajar.github.io/outcome-school-blogs/#/progress)** (data in `src/data/progressData.json`)

📅 **Roadmap Activity:** **[kaisarnajar.github.io/outcome-school-blogs/#/activity](https://kaisarnajar.github.io/outcome-school-blogs/#/activity)** — a daily heatmap of when each blog was added to the roadmap (data in `src/data/addedDates.json`)

📝 **Study Notes:** Click any blog on the site to open its notes (with diagrams), e.g. **[#/notes/machine-learning](https://kaisarnajar.github.io/outcome-school-blogs/#/notes/machine-learning)** · source Markdown in **[notes/](notes/README.md)**

---

## 📊 Executive Summary Metrics

| Metric | Value | Details |
| :--- | :--- | :--- |
| **Total Blog Articles** | **365** | Synced with latest upstream roadmap commits |
| **Total Word Count** | **1,212,642 words** | Extracted and normalized article prose body |
| **Total Reading Time** | **~101.0 hours (6,063 mins)** | Calculated at standard reading pace of 200 WPM |
| **Average Words / Blog** | **3,322 words** | In-depth technical articles (~17 min average read) |
| **Longest Article** | **13,588 words (~68 mins)** | *Design a Real-Time Voice AI Agent* |
| **Shortest Article** | **205 words (~1 min)** | *Positional Embeddings in LLMs* |

---

## ⏱️ Distribution by Reading Length

| Reading Category | Reading Time Range | Blog Count | Percentage |
| :--- | :--- | :---: | :---: |
| 🟢 **Quick Read** | ≤ 4 minutes (under 900 words) | **7** | 3.0% |
| 🔵 **Standard Read** | 5 – 8 minutes (900 – 1,700 words) | **7** | 3.0% |
| 🟣 **Deep Dive** | 9 – 15 minutes (1,700 – 3,100 words) | **61** | 26.2% |
| 🟠 **Comprehensive Guide** | 16+ minutes (3,100+ words) | **158** | 67.8% |

---

## 🗺️ Step-by-Step Curriculum Breakdown

| Step | Topic | Articles | Total Words | Est. Time (200 WPM) |
| :---: | :--- | :---: | :---: | :---: |
| **Step 1** | Machine Learning Foundations | 44 | 119,304 | ~597 mins (9.9 hrs) |
| **Step 2** | Deep Learning and Neural Networks | 35 | 101,120 | ~506 mins (8.4 hrs) |
| **Step 3** | Generative AI and the Transformer Architecture | 21 | 60,520 | ~303 mins (5.0 hrs) |
| **Step 4** | How LLMs Generate Text | 10 | 36,793 | ~184 mins (3.1 hrs) |
| **Step 5** | Modern LLM Architecture | 10 | 36,567 | ~183 mins (3.0 hrs) |
| **Step 6** | Types of Language Models | 6 | 21,548 | ~108 mins (1.8 hrs) |
| **Step 7** | Training, Fine-Tuning, and Alignment | 24 | 79,228 | ~396 mins (6.6 hrs) |
| **Step 8** | Prompt Engineering and Context Engineering | 10 | 31,362 | ~157 mins (2.6 hrs) |
| **Step 9** | Vector Search and Retrieval-Augmented Generation (RAG) | 24 | 89,363 | ~447 mins (7.5 hrs) |
| **Step 10** | AI Agents and Agentic Systems | 21 | 74,728 | ~374 mins (6.2 hrs) |
| **Step 11** | Agentic Engineering and Agent Frameworks | 8 | 30,212 | ~151 mins (2.5 hrs) |
| **Step 12** | LLM Inference Engineering | 21 | 82,024 | ~410 mins (6.8 hrs) |
| **Step 13** | Evaluation and Observability | 6 | 21,599 | ~108 mins (1.8 hrs) |
| **Step 14** | AI Safety and Security | 5 | 21,404 | ~107 mins (1.8 hrs) |
| **Step 15** | Multimodal AI and Generative Models | 12 | 39,222 | ~196 mins (3.3 hrs) |
| **Step 16** | AI Infrastructure, Deployment, and System Design | 102 | 348,926 | ~1745 mins (29.1 hrs) |
| **Step 16+**| Supporting reads for AI System Design | 3 | 4,097 | ~20 mins (0.3 hrs) |
| **Step 17** | Frontier Ideas in AI | 3 | 14,625 | ~73 mins (1.2 hrs) |
| **Total** | **All Analyzed Roadmap Blogs** | **365** | **1,212,642** | **~101.0 Hours** |

---

## ⚡ Web App Features

- **Editorial design**: paper-and-ink light theme and a warm dark theme, serif type for reading (Source Serif 4), Inter for UI, one accent colour.
- **Roadmap index**: every article grouped by step, with a sticky curriculum sidebar that tracks the step in view; filter by text, study status and length, sort, list/table views, CSV export.
- **Notes pages** (`#/notes/<slug>`): study notes with a TL;DR card, key-concept glossary, KaTeX math, theme-aware Mermaid diagrams, sticky "On this page" table of contents with scroll-spy, reading progress bar and previous/next navigation.
- **Roadmap activity** (`#/activity`, `#/activity/<YYYY-MM-DD>`): a calendar heatmap of blogs added to the upstream roadmap per day, with launch-day marker, streak and per-day stats. Click a day (or use the arrow keys) to list that day's blogs grouped by step, each linking to its notes.
- **Reading progress** (`#/progress`): every blog is simply read or unread. Shows overall and per-step progress, the next unread articles and the full list with read/unread filters. To mark a blog as read, add its title and URL to `src/data/progressData.json`.
- **Quick open**: press `⌘K` / `Ctrl K` (or `/`) to jump to any note.
- **Continuous deployment**: pushing to `main` deploys to GitHub Pages via GitHub Actions.

---

## 🚀 Development & Local Setup

```bash
# Install dependencies
npm install

# Start local development server
npm run dev

# Build production bundle
npm run build

# Preview production build locally
npm run preview
```

---

## 🔄 Upstream Roadmap Sync

To synchronize with new articles added to Amit Shekhar's roadmap repository:

```bash
# 1. Save the latest upstream README as raw_readme.md, then scrape new blogs
python scrape_and_analyze.py

# 2. Date each blog by the day it first appeared in the upstream README's git history
python track_added_dates.py

# 3. Renumber note files to the new IDs (adds paths for new blogs)
python scripts/renumber_notes.py

# 4. Extract new blogs' text, then write notes per scripts/NOTES_GUIDE.md
python scripts/extract_blog_text.py /tmp/notes-work <slug> [<slug> ...]

# 5. Regenerate notes/README.md and the stats in this README
python scripts/update_indexes.py
```

`track_added_dates.py` uses the upstream commit date (when the change landed), not the author date, which upstream often leaves stale after rebases.

---

## 📜 Credits & License

- Original content & AI Engineer Roadmap by [Amit Shekhar](https://github.com/amitshekhariitbhu) ([Outcome School](https://outcomeschool.com)).
- Web application & analysis engine created by Kaisar Najar.
- Licensed under the [MIT License](LICENSE).
