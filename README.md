# Awesome-Real-Time-Operational-BI 🚀

![Awesome-Real-Time-Operational-BI Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Operational-BI?style=flat-square&logo=github&color=gold" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Real-Time-Operational-BI?style=flat-square&logo=github&color=blue" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Real-Time-Operational-BI?style=flat-square&logo=github&color=red" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Real-Time-Operational-BI?style=flat-square&color=green" alt="License" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Real-Time-Operational-BI?style=flat-square&logo=github&color=orange" alt="Last Commit" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

---

## 📋 Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)

---

## 📊 Sector Overview & Market Dynamics

The **Real-Time Operational BI** market is estimated at **$8.5–12B** (2024) within the broader $30B+ BI platform market, growing at ~15–20% CAGR driven by streaming data adoption and operational intelligence demands. The sector is **moderately concentrated**: the top 4 vendors (Microsoft, Salesforce/Tableau, Oracle, Google/Looker) control ~55–60% of enterprise spend, but a long tail of specialized players (Incorta, ThoughtSpot, Sigma, Sisense, Domo) and a strong open-source ecosystem (Superset, Metabase, Redash, Grafana, Evidence) prevent winner-take-all dynamics. Open-source options are particularly disruptive for self-hosted operational dashboards where governance and cost predictability matter.

---

## 🏢 SaaS/Hosted Platforms

| Product | Company Size (Revenue/Valuation) | Starting Price (USD/mo) | Free Tier / Trial Limits | Description |
|---------|----------------------------------|-------------------------|---------------------------|-------------|
| **Power BI** 🥇 | Microsoft: $2.5T market cap, $211B revenue (FY24) | **$10/user/mo** (Pro) • $20/user/mo (Premium Per User) • $4,995/mo (Premium Capacity) | **Free forever**: Power BI Desktop (unlimited), Service free tier with 1 GB capacity, no sharing/collaboration. 60-day Premium trial. | Microsoft's BI platform with real-time dashboards, DirectQuery for live database connections, and deep integration with Azure and Microsoft 365. Strong for enterprises already in the Microsoft ecosystem. |
| **Tableau** 🥈 | Salesforce: $250B market cap, $34.9B revenue (FY24) | **$75/user/mo** (Creator) • $42/user/mo (Explorer) • $15/user/mo (Viewer) • All billed annually | **14-day free trial** only (full Creator features). No permanent free tier. Tableau Public is free but **public-only** (no private workbooks). | Visual analytics platform with live connections to operational databases and streaming data sources. The benchmark for visual exploration, though real-time refresh depends on underlying source latency. |
| **Oracle Transactional Business Intelligence (OTBI)** 🥉 | Oracle: $400B market cap, $53B revenue (FY24) | **Included in Oracle Fusion Cloud SaaS subscriptions** (typically $100–300+/user/mo depending on modules). No standalone pricing. | **No standalone free tier**. 30-day Oracle Cloud Free Tier trial includes $300 credits for any services including OTBI-enabled modules. | Real-time, self-service reporting embedded directly in Oracle Fusion Cloud applications (Supply Chain, Maintenance, HCM, etc.). Provides subject areas with live transactional data—meter readings, work order performance, exception metrics—without a separate data warehouse. Best for organizations already on Oracle Cloud; not a standalone BI tool. |
| **Looker** | Google/Alphabet: $2T market cap, $307B revenue (FY24) | **~$3,000–5,000/mo** (entry enterprise) • Typical deals $50,000–200,000+/year. Custom only. | **30-day free trial** (full platform). No permanent free tier. Looker Blocks and some embed SDK features free for development. | Google Cloud's BI platform built on LookML semantic modeling. Emphasizes governed metrics over ad-hoc exploration; real-time capabilities depend on database connection configuration. |
| **Qlik Sense** | Qlik (Thoma Bravo): ~$3–4B valuation, ~$700M+ ARR | **$30/user/mo** (Qlik Sense Business, min 5 users) • Enterprise: custom, typically $50,000–150,000+/year | **Qlik Sense Business**: Free for up to **5 users** (forever, limited features). **30-day Enterprise trial** (full features). | Associative analytics engine with real-time data integration and self-service visualization; strong for exploratory analysis across disparate sources. |
| **ThoughtSpot** | ThoughtSpot: ~$4.2B valuation (2024), ~$150M+ ARR | **Custom only**. Typical enterprise deals **$50,000–200,000+/year**. Per-user add-ons ~$50–100/user/mo. | **14-day free trial** (full platform). No permanent free tier. | Search-driven analytics with natural-language querying and AI-assisted insights. Positioned for business users who prefer asking questions over building charts. |
| **Sigma Computing** | Sigma: ~$1.5B valuation (2024), ~$50M+ ARR | **Custom only**. Starts ~**$50–100/user/mo** (annual). Typical deals $25,000–100,000+/year. | **14-day free trial** (full platform). No permanent free tier. | Spreadsheet-style interface over live warehouse data; allows analysts to work with formulas directly on operational data without a separate BI extract. |
| **Incorta** | Incorta: ~$1B+ valuation (2023), ~$50M+ ARR | **Custom only**. Typical enterprise deals **$50,000–200,000+/year**. | **Demo/trial only** (30-day guided trial). No self-serve free tier. | Direct data mapping platform that queries operational systems without a traditional data warehouse, enabling real-time operational reporting on ERP and CRM data. |
| **Sisense** | Sisense: ~$1B+ valuation (2022), ~$100M+ ARR | **Custom only**. Typical deals **$50,000–200,000+/year**. Per-user ~$50–100/user/mo. | **14-day free trial** (full platform). No permanent free tier. | BI platform with in-chip analytics for large datasets and embedded analytics capabilities; positioned for product teams embedding dashboards into applications. |
| **Domo** | Domo (NASDAQ: DOMO): ~$500M market cap, ~$300M revenue | **Credit-based**. Minimum **~$2,000–3,000/mo** (entry). Typical deals $50,000–500,000+/year. | **30-day free trial** (full platform, limited credits). No permanent free tier. | End-to-end BI platform bundling ingestion, transformation, and dashboards. Credit-based pricing; suited for teams wanting a single vendor rather than assembling a stack. |

> **Sorting**: Table is sorted by **Company Size (Revenue/Valuation) descending** — largest parent company / highest valuation first.

---

## 🔓 Open-Source GitHub Projects

| Project | GitHub_Stars | License | Description |
|---------|-------|---------|-------------|
| [Apache Superset](https://github.com/apache/superset) [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social)](https://github.com/apache/superset/stargazers) | ![Stars](https://img.shields.io/github/stars/apache/superset?style=flat-square&color=gold) | Apache-2.0 | The most feature-complete open-source BI platform. **40+ visualization types**, SQL Lab, semantic layer (datasets + metrics), 40+ database connectors via SQLAlchemy, and **native row-level security in the free edition**. Embedded SDK included under Apache-2.0. Pairs with **RisingWave** or other streaming databases for genuinely live dashboards: Superset queries materialized views that update incrementally, so charts reflect current data without scheduled ETL. **Best for**: SQL-capable teams needing enterprise-grade dashboards with governance built in. |
| [Metabase](https://github.com/metabase/metabase) [![GitHub Repo stars](https://img.shields.io/github/stars/metabase/metabase?style=social)](https://github.com/metabase/metabase/stargazers) | ![Stars](https://img.shields.io/github/stars/metabase/metabase?style=flat-square&color=gold) | AGPL-3.0 | The friendliest open-source BI tool with a **no-code question builder** for non-technical users. Free self-hosted edition includes unlimited users, runs as a single Docker container, and connects directly to production databases with a read-only user—no data warehouse required. **Governance caveat**: SAML SSO, audit logs, and row-level security via data sandboxing require **Pro or Enterprise** tiers. **Best for**: operational teams where non-SQL users need to ask questions weekly and governance requirements are light. |
| [Grafana](https://github.com/grafana/grafana) [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social)](https://github.com/grafana/grafana/stargazers) | ![Stars](https://img.shields.io/github/stars/grafana/grafana?style=flat-square&color=gold) | AGPL-3.0 | While primarily for observability, Grafana's real-time dashboards and alerting are widely used for operational metrics (SLOs, error budgets, queue depths). Complements BI tools rather than replacing them for business KPIs. **100+ data sources**, plugin ecosystem, native alerting. |
| [Redash](https://github.com/getredash/redash) [![GitHub Repo stars](https://img.shields.io/github/stars/getredash/redash?style=social)](https://github.com/getredash/redash/stargazers) | ![Stars](https://img.shields.io/github/stars/getredash/redash?style=flat-square&color=gold) | BSD-2-Clause | SQL-first query and visualization tool with **35+ data source connectors** including ClickHouse, Druid, Presto, and Cassandra. Supports scheduled refreshes, alerts, and a REST API. **No drag-and-drop builder**—write SQL, pick a chart type, pin to dashboard. **Best for**: SQL-fluent teams that want fast, no-frills query sharing and scheduled operational reports. |
| [Evidence](https://github.com/evidence-dev/evidence) [![GitHub Repo stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social)](https://github.com/evidence-dev/evidence/stargazers) | ![Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=flat-square&color=gold) | MIT | Code-first BI: build dashboards by writing Markdown with embedded SQL, version-controlled and static-deployable. Strong for teams that want GitOps workflows for analytics. **Best for**: engineering-centric teams treating analytics as code. |
| [Lightdash](https://github.com/lightdash/lightdash) [![GitHub Repo stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social)](https://github.com/lightdash/lightdash/stargazers) | ![Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=flat-square&color=gold) | MIT | dbt-native BI: your dbt models become the semantic layer, eliminating metric redefinition. Embedded support exists but is less mature than Superset; visualization types are narrower (~15). **Best for**: dbt shops wanting governed metrics without redefining them. |
| [Apache ECharts](https://github.com/apache/echarts) [![GitHub Repo stars](https://img.shields.io/github/stars/apache/echarts?style=social)](https://github.com/apache/echarts/stargazers) | ![Stars](https://img.shields.io/github/stars/apache/echarts?style=flat-square&color=gold) | Apache-2.0 | Powerful charting library (not a full BI tool) but widely embedded in custom operational dashboards. 20+ chart types, streaming data support, SSR-friendly. Used by Superset, Grafana, and countless custom apps. |
| [Cube](https://github.com/cube-js/cube) [![GitHub Repo stars](https://img.shields.io/github/stars/cube-js/cube?style=social)](https://github.com/cube-js/cube/stargazers) | ![Stars](https://img.shields.io/github/stars/cube-js/cube?style=flat-square&color=gold) | Apache-2.0 | Headless BI / semantic layer: define metrics once, query via SQL/REST/GraphQL from any frontend. Pre-aggregation engine for sub-second queries on billions of rows. Pairs with any viz layer (Superset, Evidence, custom React). |
| [Novel](https://github.com/novel/novel) [![GitHub Repo stars](https://img.shields.io/github/stars/novel/novel?style=social)](https://github.com/novel/novel/stargazers) | ![Stars](https://img.shields.io/github/stars/novel/novel?style=flat-square&color=gold) | MIT | Notion-style WYSIWYG editor with embedded charts—useful for building narrative operational reports. Not a BI platform but a compelling presentation layer. |

> **Sorting**: Table is sorted by **GitHub_Stars (descending)** — most popular first. Stars_Badges link to each repo's stargazers page.

### Additional Strong Open-Source Options

- **Apache Druid** — Real-time analytical database (not BI) but often paired with Superset/Grafana for sub-second operational dashboards on streaming data.
- **RisingWave** — Streaming database with PostgreSQL-compatible SQL, materialized views that update incrementally. Ideal backend for Superset/Metabase live dashboards.
- **Materialize** — Streaming SQL database (source-available) for real-time materialized views; strong consistency guarantees.
- **Apache Pinot** — Real-time distributed OLAP datastore, used at scale by LinkedIn, Uber, Stripe for user-facing analytics.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Real-time depends on the data layer, not just the BI tool**: Superset queries your database on demand—if your warehouse updates hourly, your dashboard is hourly stale. Genuinely live dashboards require a streaming database (RisingWave, Materialize) or direct operational database connection with minimal replication lag.
- **Governance gating matters**: Superset includes native RLS and SSO integration (LDAP, OAuth, SAML, OIDC) in the free edition. Metabase gates SAML, audit logs, and row-level security behind Pro/Enterprise. Redash has limited RLS support. Evaluate against your compliance requirements before committing.
- **Licensing varies**: Superset is Apache-2.0 (permissive), Metabase is AGPL-3.0 (network copyleft—modifications served over network must be released), Redash is BSD-2-Clause. AGPL may have implications for embedding Metabase in commercial SaaS without a commercial license.
- **SaaS platforms** listed have their own pricing, data residency, and ecosystem lock-in characteristics—Oracle OTBI requires Oracle Cloud, Power BI favors Azure, and Tableau/Looker carry enterprise licensing costs.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Operational-BI&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Operational-BI&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Operational-BI&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Operational-BI&type=date&legend=top-left)

--- 

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with colleagues and peers
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you! 🙏

---

<div align="center">

**Made for operations analysts, BI developers, and platform teams evaluating real-time operational dashboard infrastructure.** 🎯

Let's make operational BI more open, governance-aware, and honestly scoped.

</div>
