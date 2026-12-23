<div align="center">

<h1>Mikhil Mistry</h1>

Software &amp; data engineer · Mumbai, India

<p>
  <a href="https://mkhlz.net"><img src="https://img.shields.io/badge/Portfolio-mkhlz.net-F7AB00?style=flat&logo=firefox&logoColor=white" alt="Portfolio" /></a>
  <a href="https://mkhlz.net/Mikhil_Mistry_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-View-2ea44f?style=flat&logo=readthedocs&logoColor=white" alt="Resume" /></a>
  <a href="https://www.linkedin.com/in/mkhlz"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/mkhlz/"><img src="https://img.shields.io/badge/LeetCode-mkhlz-FFA116?style=flat&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:mikhil.mistry@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20Hi-D14836?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

## About

Software &amp; data engineer with 8+ years shipping web apps, APIs, and data tools. Currently building LLM tooling (Anthropic, OpenAI, Gemini, Groq) and teaching at CM Techno Solution.

- Previously built **CORE** (CRM for 600+ US/UK centers) and **TimeClock** at The Learning Experience
- Focus: clean code, pragmatic design, and readable systems

---

## Projects

| Project | What it does | Stack |
|---|---|---|
| **[CORE](https://core.mytle.com)** | Child care CRM and operations platform (600+ centers). | `Node.js` `React` `jQuery` `pdf-lib` |
| **[TimeClock](https://timeclock.mytle.com)** | Child check-in / check-out system. | `Node.js` `Keycloak` |
| **[Lymphatics &amp; Beyond](https://www.lymphaticsandbeyond.com)** | Website for a lymphedema therapy practice in Mumbai. | `Next.js` `TypeScript` `Tailwind` |
| **[doc-dl](https://github.com/mkhlz/doc-dl)** | CLI document downloader with Playwright PDF reconstruction (`v0.5.0`). | `Python` `Playwright` |
| **[AI Chats Aggregator](https://github.com/mkhlz/ai-chats-aggregator)** | Archives shared AI chat links from developer communities. | `Python` `SQLite` |
| **[Codex Profile Manager](https://github.com/mkhlz/codex-multi-profile-windows)** | Runs isolated Codex Desktop accounts side by side on Windows. | `PowerShell` |
| **[YT Auto Chapters](https://github.com/mkhlz/yt-auto-chapters)** | Extension generating YouTube chapters via Gemini. | `TypeScript` `React` `Plasmo` |
| **yt2md** *(private)* | YouTube video → Markdown article across four LLM providers. | `Python` `LLM APIs` |
| **Vault Assistant** *(private)* | Local-model password PWA (sees item names only, never secrets). | `Node.js` `Ollama` `Vaultwarden` |
| **Chess Den** *(private)* | Self-hosted Stockfish 19 chess server with puzzles &amp; WiFi play. | `Node.js` `WebSockets` `SQLite` |

---

## Tech Stack

- **Languages:** JavaScript, TypeScript, Python, SQL, Java, C#, C, C++, HTML, CSS, Bash
- **AI / LLMs:** Anthropic, OpenAI, Gemini, Groq, Ollama, Claude Code
- **Frameworks:** Node.js, Express, React, Next.js, jQuery, Spring Boot, Django, FastAPI, Pandas
- **Data &amp; Cloud:** PostgreSQL, MySQL, Redis, Databricks, Power BI, Excel/VBA, AWS, Azure, GCP, Vercel
- **DevOps &amp; Tools:** Git, Docker, Keycloak, Linux, GitHub Actions, Jenkins, Jira
- **Marketing &amp; Design:** Google Ads, Google Business Profile, Google Analytics, Canva

---

## Teaching

Senior Instructor &amp; Technology Consultant at **CM Techno Solution** (Mumbai, since July 2025), teaching C, C++, Java, Python, DSA, full-stack web dev (HTML/CSS/JS, React, Node.js, Spring Boot), and data (SQL, Pandas, Power BI, Excel). Previously mentored junior developers at The Learning Experience.

---

## Open Source

Upstream fixes, tests, and docs. Merged PRs in **uv**, **NumPy**, **fonttools**, **Home Assistant**, **Radar**, **ChurchCRM**, **KuraZetu**, and **go-magnetar**.

<details>
<summary>Details</summary>

**Merged**
- **uv** [#23734](https://github.com/astral-sh/uv/pull/23734): wait for child on Ctrl+Break in `uv run` on Windows
- **fonttools** [#4536](https://github.com/fonttools/fonttools/pull/4536): avoid crashing on truncated format 0 `kern` subtable
- **Home Assistant** [frontend #56833](https://github.com/home-assistant/frontend/pull/56833), [docs #51898](https://github.com/home-assistant/home-assistant.io/pull/51898): label &amp; document the local media playback target ("This device")
- **NumPy** [#33622](https://github.com/numpy/numpy/pull/33622): document float truncation in `multinomial` `n`
- **Radar** [#3238](https://github.com/skyhook-io/radar/pull/3238): preserve namespace picker in GitOps links
- **ChurchCRM** [#13155](https://github.com/ChurchCRM/CRM/pull/13155), [#13109](https://github.com/ChurchCRM/CRM/pull/13109), [#13168](https://github.com/ChurchCRM/CRM/pull/13168): faster upgrade test, statement test, Windows WSL2/Docker guide
- **KuraZetu** [#568](https://github.com/shamash92/KuraZetu/pull/568): show candidate votes once in results
- **go-magnetar** [#701](https://github.com/wmentor/go-magnetar/pull/701): deep-copy `Temperature` in `Agent.Copy`

**Investigations &amp; Reviews**
- [pandas #72466](https://github.com/pandas-dev/pandas/issues/72466#issuecomment-7434547224): traced parallel `read_csv` slowdown on Windows to NumPy's `array_from_text`
- [NumPy PR #30305](https://github.com/numpy/numpy/pull/30305#issuecomment-7434963909): checked CPU feature docs against `main`
- [DuckDB #29797](https://github.com/duckdb/duckdb/issues/29797#issuecomment-7458058117): narrowed dropped `LIMIT` over `LEFT JOIN` to `statistics_propagation`
- [Matplotlib PR #32587](https://github.com/matplotlib/matplotlib/pull/32587#pullrequestreview-6209445938): tested slider redraw fix across `Agg`, `TkAgg`, `QtAgg` on Windows
- [CPython #151149](https://github.com/python/cpython/issues/151149#issuecomment-7453783310): reproduced two-thread `warnings`/`logging` capture interaction on Windows
- [WinGet #6372](https://github.com/microsoft/winget-cli/issues/6372#issuecomment-7454300892): simulated Python Install Manager version-matching bug

</details>

---

## Stats

<div align="center">

<a href="https://github.com/mkhlz">
  <img src="./assets/github-stats-card.svg" alt="GitHub contributions, top languages, and 52-week activity heatmap" />
</a>

<a href="https://leetcode.com/u/mkhlz/">
  <img src="./assets/leetcode-card.svg" alt="LeetCode progress, streaks, and 52-week submission heatmap" />
</a>

</div>

---

<p align="center">Open to collaboration, mentoring, and interesting problems. <a href="mailto:mikhil.mistry@gmail.com">mikhil.mistry@gmail.com</a> · <a href="https://mkhlz.net">mkhlz.net</a></p>
