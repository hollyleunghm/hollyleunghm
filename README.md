# Hi, I'm Holly 👋

I build **LLM applications** and **data pipelines** — with a focus on the hard parts of
**Chinese-language** data that generic tooling gets wrong.

A common thread in my work is **correctness**: pipelines that reconcile back to the source,
conversions that don't silently corrupt names, and services that verify every request.

**What I do**
- **LLM apps** — chatbots & tooling on the Claude / Anthropic API (webhooks, memory, guardrails)
- **Data extraction & ETL** — turning PDFs and web sources into clean, *verified* datasets
- **Chinese NLP** — Traditional-Chinese & Cantonese-aware text processing
- **AI products** — prototyping AI-assisted tools end to end

**Tech**
`Python` · `pandas` · `FastAPI` · `Claude API` · `jieba` · `OpenCC` · `pdfminer.six` · web scraping (`Playwright` / `requests`)

**Featured projects** (code on GitHub)

| Project | Highlights |
|---|---|
| **[line-claude-bot](https://github.com/hollyleunghm/line-claude-bot)** | LINE chatbot on the Claude API — FastAPI webhook with HMAC **signature verification**, per-user & per-group memory, allowlist / trigger guardrails, two deploy paths |
| **[chinese-text-toolkit](https://github.com/hollyleunghm/chinese-text-toolkit)** | Traditional-Chinese & Cantonese NLP — segmentation, TF-IDF / TextRank keywords, name-density, and a **safe** Simplified↔Traditional converter that previews risky one-to-many changes and protects Cantonese characters |

**More work**
- **AD Document Pro** — AI-assisted film-production planning tool (concept → shoot-ready package in 10 steps)
- **TAKE ONE** — AI film platform concept
- **HKADC grants analysis** — a PDF → verified-dataset **ETL pipeline**: extracted **1,700+** government grant records from 12 official PDFs and reconciled every period's totals to a **100% match** against the published figures *(code on request)*
- **Interview-archive pipeline** — multi-source web scraping + **fuzzy-match deduplication** ETL that consolidated **90+** interview articles into a structured, searchable metadata catalogue *(private)*

**Find me**
- LinkedIn: https://www.linkedin.com/in/holly-l-395218152/
