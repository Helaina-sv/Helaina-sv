# Shashwat Vajpeyi

**Head of Late Stage R&D @ [Helaina](https://www.myhelaina.com) | PhD, Columbia University**

Life sciences R&D leader who builds production AI systems for scientific decision-making. Architecting agentic tool-use applications with Claude and MCP servers that automate manufacturing planning and fermentation analytics for a commercial biotech operation. Deep domain expertise spanning bioprocess engineering (5L to 50,000L scale), regulatory (FDA GRAS), data infrastructure (Snowflake, Benchling, AWS), and team building (hired, coached, and led teams up to 12 across 4 companies).

New York, NY | [LinkedIn](https://www.linkedin.com/in/shashwat-vajpeyi/)

---

## What I Build

My repositories are private (proprietary biotech work), so here's what's behind the curtain.

### AI-Powered Manufacturing Intelligence Platform

Two production applications at Helaina that use Claude as an embedded reasoning engine for scientific workflows:

**Techno-Economic Model (TEM 2.0)** — AI-Assisted Manufacturing Planning

A full-stack application (React + R Plumber + Python MCP server + Claude) that enables manufacturing planners to model multi-year, multi-CMO production scenarios through natural language conversation.

| Component | Details |
|---|---|
| MCP Server | Python, 8 domain-specific tools, stdio + HTTP dual transport |
| Computation Engine | 2,300-line stateless R engine, full numeric precision |
| System Prompt | 14KB — encodes 5 CMO contracts across 4 countries, 93-item BOM, pricing logic (per-run, tiered, duration-surcharge) |
| Agentic Loop | Multi-turn (up to 4 iterations) — Claude calls tools, processes results, refines answers |
| Frontend | React 18, TypeScript, Vite, Mantine UI, Zustand, TanStack React Query |
| Features | Live FX rate integration (CZK/USD, EUR/USD), 2D sensitivity heatmaps, Gantt charts, cost projections to 2035, 7-sheet Excel export |

Architecture: dual dispatch routes tools through the MCP HTTP server or executes in-process via the R engine for zero-latency production use.

---

**USP Fermentation Dashboard** — AI-Assisted Run Analytics

A production React + FastAPI application (Auth0-gated) that serves as the primary tool for fermentation scientists to analyze bioreactor data.

| Component | Details |
|---|---|
| Tool-Use Agent | 10 domain-specific tools querying Benchling Postgres + Snowflake in real time |
| Prompt Caching | `cache_control: ephemeral` on 8.8K-token system prompt — follow-up queries within 5 min hit cache |
| Agentic Loop | 6-turn tool-use loop with error-recovering pattern (tools return `{"error": "..."}` instead of raising, allowing Claude to retry gracefully) |
| Data Layer | Parameterized SQL (`ANY(%s)`) for injection safety, Polars for data handling, short-lived DB connections |
| Migration | Evaluated MCP vs direct tool-use — chose simpler single-service deployment while preserving full agentic capability |

Tools include run comparison, metric interpolation (PIT space, not EFT), strain resolution, titer lookup, and manufacturing-equivalent productivity leaderboards.

---

### Data Infrastructure & Bioinformatics

- **Snowflake Data Lake** — Migrated all R&D data from static Excel workbooks to SQL databases and Snowflake. Reduced 5 FTE hours/week per employee.
- **RNA-seq Pipeline** — Automated NGS bioinformatics on AWS EC2/S3 with GPT-4 API integration and custom model training. Saves $300K+/year vs outsourced providers.
- **Benchling Integration** — Connected Benchling LIMS warehouse (Postgres) to custom analytics tools for real-time KPI tracking across all production strains.

### Scientific Applications

A suite of internal tools built for R&D and manufacturing teams:

- **Campaign Derby** — CMO comparison and campaign optimization
- **COA Parameter Viewer** — Certificate of Analysis parsing and visualization
- **HCP Analysis App** — Host cell protein analysis
- **Chromatography Automation** — HPLC chromatogram parsing and LF quantification
- **Fermentation Simulator** — Predictive modeling for bioprocess optimization
- **High-Throughput Screening Tools** — Screening data management and analysis

---

## Tech Stack

```
AI/Agents       Claude API (tool-use, MCP, prompt caching), GPT-4 API, custom model training
Frontend        React 18, TypeScript, Vite, Mantine UI, Zustand, TanStack React Query, ECharts
Backend         FastAPI, R Plumber, MCP Server (Python), REST API design
Data            Polars, Snowflake, PostgreSQL, psycopg3, snowflake-connector-python
Cloud           AWS EC2, S3, Auth0, systemd services
Languages       Python, R, TypeScript, SQL, bash
Life Sciences   Bioprocess engineering (5L–50,000L), FDA GRAS, precision fermentation, NGS/RNA-seq
```

## By the Numbers

- **18** tools built for Claude (8 MCP + 10 direct tool-use) across 2 production apps
- **14KB** system prompt encoding 5 CMO contracts, 93-item BOM, multi-currency pricing logic
- **50,000L** — largest fermentation scale managed (from 5L bench)
- **12** people — largest team built from scratch
- **$300K/yr** saved via automated RNA-seq pipeline
- **200%** productivity improvement in fermentation optimization
- **3** patents filed
- **5** CMOs managed across 4 countries

## Background

- **PhD** — Columbia University, Earth & Environmental Engineering (2017)
- **Adjunct Professor** — Columbia University, Environmental Biochemistry & Microbiology (2019–2020)
- **Founder** — CarboCycle (precision fermentation startup, acquired by Insempra 2021)
- Worked across 4 biotech companies spanning fermentation, biomanufacturing, and precision fermentation
- 6 months on-site in Ghana for a Bill & Melinda Gates Foundation sanitation project
