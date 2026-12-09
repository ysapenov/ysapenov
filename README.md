<h1 align="center">Hi, I'm Yera 👋</h1>
<h3 align="center">Analytics Engineer · Data & AI Engineer · Power BI Developer</h3>
<p align="center">
I build data products end to end: warehouse models, BI reports, and LLM-powered agents and evaluations.<br/>
From Kazakhstan 🇰🇿, based in the USA 🇺🇸.
</p>

<p align="center">
  <a href="https://linkedin.com/in/ysapenov"><img src="https://img.shields.io/badge/LinkedIn-ysapenov-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?user=kJmAVTUAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://arxiv.org/abs/2606.07069"><img src="https://img.shields.io/badge/arXiv-2606.07069-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv paper"/></a>
  <a href="mailto:ysapenov@gmail.com"><img src="https://img.shields.io/badge/Email-ysapenov%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/SnowPro-Core_Certified-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="SnowPro Core Certified"/>
</p>

---

## ⭐ Featured work

### 📄 [mmPISA-bench](https://github.com/ysapenov/mmPisa-bench): Do LLMs reason equally well across 43 languages?
A multilingual reasoning benchmark built from official OECD PISA translations, published on [arXiv](https://arxiv.org/abs/2606.07069) (Sapenov & Savelka, 2026).

- **2,150** questions: 25 PISA math and reading items × 43 languages, human and machine translated
- **107,000+** model evaluations of frontier LLMs across languages, translation types and difficulty levels
- Findings: reasoning is strong in all 43 languages, machine translation doesn't hurt accuracy, and token cost varies a lot by language

`Python` `LLM evaluation` `OpenAI API` `Claude API` `pandas`

### 🤖 [Aidos](https://github.com/ysapenov/Aidos): AI assistant for voice journaling and language learning
A Telegram bot that turns short voice notes into structured journal entries and helps with English vocabulary in Russian and Kazakh.

- Voice notes become a title, category, summary, action items, mood and energy level
- Weekly and monthly AI digests, an action-item tracker, Google Sheets sync and CSV export
- Async Python, SQLite, Docker, and a 70-test pytest suite

`Python` `Gemini API` `python-telegram-bot` `SQLite` `Docker` `pytest`

<p align="center">
  <img src="assets/aidos-welcome.png" width="48%" alt="Aidos welcome message listing its features"/>
  <img src="assets/aidos-daily-idiom.png" width="48%" alt="Aidos daily idiom with Russian and Kazakh translations"/>
</p>

### 🛒 [RetailBench-Agents](https://github.com/ysapenov/retailbench-agents): enterprise data agents, head to head *(in progress)*
One retail test set, three agents, one evaluation harness. It compares a **Microsoft Fabric data agent**, a **Snowflake Cortex Agent** and a **Claude Agent SDK** baseline on the same business questions over TPC-DS.

- Gold SQL test set, shared metric glossary, Braintrust experiments, and a smoke eval in CI on every PR
- **Semantic-layer ablation:** the same agent with and without the business glossary, scored question by question (McNemar test)
- **Spider 2.0-DBT:** a guarded Claude Agent SDK coding agent on the public enterprise dbt benchmark, scored with the official matcher
- MCP servers and clients, a dbt-duckdb project, and Snowflake semantic views

`Microsoft Fabric` `Snowflake Cortex` `Claude Agent SDK` `MCP` `dbt` `DuckDB` `Braintrust` `Spider 2.0`

---

## 🧰 Skills showcases

| Repo | What's inside |
|---|---|
| [PowerBI](https://github.com/ysapenov/PowerBI) | 5+ years of Power BI work: report portfolios, DAX measures and Power Query (M) scripts |
| [dbt](https://github.com/ysapenov/dbt) | dbt models and tests, a MetricFlow semantic layer (14 governed metrics) and an MCP server that serves those metrics to AI agents |
| [SQL](https://github.com/ysapenov/SQL) | Analytical SQL: CTEs, window functions and performance patterns |
| [Snowflake](https://github.com/ysapenov/Snowflake) | End-to-end retail warehouse (RBAC, Snowpipe, Streams/Tasks, Dynamic Tables, Snowpark, masking) and a credit-cost toolkit |
| [Python](https://github.com/ysapenov/Python) | LightGBM demand forecasting (27.5% vs 36.6% WAPE over naive), `dqcheck` data-quality CLI, and the mmPISA research code |

## 🛠️ Tech stack

**BI & analytics:** Power BI · DAX · Power Query (M) · Microsoft Fabric<br/>
**Data engineering:** SQL · dbt · MetricFlow · Snowflake · Azure Data Factory<br/>
**AI & ML:** Python · LightGBM forecasting · LLM evaluation · Claude & OpenAI APIs · Gemini API · MCP · agents<br/>
**Engineering:** Git · Docker · pytest · GitHub Actions

---

<p align="center">💡 Open to Analytics Engineer and AI Engineer roles. Happy to talk data, BI or LLM evaluation.</p>
