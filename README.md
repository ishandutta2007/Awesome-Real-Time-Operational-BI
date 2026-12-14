# Awesome-Real-Time-Operational-BI

# Top Real-Time Operational BI Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Operational Dashboards, Real-Time KPIs & Self-Service Analytics*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Operational BI**. These tools connect directly to operational databases and streaming sources—without requiring a separate data warehouse—to deliver live dashboards for incident response, capacity tracking, support queues, and business KPIs that need to be current *now*, not after an overnight ETL run.

**Examples** include Oracle OTBI, Power BI, Tableau, Looker, ThoughtSpot, Sigma Computing, Incorta, Domo, Sisense, Qlik Sense, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation** for self-hosted operational BI. **Apache Superset** is the most feature-complete option with 40+ visualization types, native row-level security in the free edition, and an embedded SDK under Apache-2.0 . **Metabase** offers the simplest path for non-SQL users with a free self-hosted edition (unlimited users, one Docker container), though governance features like SAML and audit logs are gated behind paid tiers . **Redash** serves SQL-first teams with 35+ data source connectors and scheduled refreshes . The gap versus SaaS is managed scale, AI-assisted querying out of the box, and enterprise governance in free tiers—but for operational dashboards specifically, Superset + a streaming database like RisingWave delivers genuinely live views without ETL latency .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Transactional Business Intelligence (OTBI)](https://docs.oracle.com/)**  
  Real-time, self-service reporting embedded directly in Oracle Fusion Cloud applications (Supply Chain, Maintenance, HCM, etc.). Provides subject areas with live transactional data—meter readings, work order performance, exception metrics, pegging details—without a separate data warehouse . Best for organizations already on Oracle Cloud; not a standalone BI tool.

- **[Power BI](https://powerbi.microsoft.com/)**  
  Microsoft's BI platform with real-time dashboards, DirectQuery for live database connections, and deep integration with Azure and Microsoft 365. Strong for enterprises already in the Microsoft ecosystem.

- **[Tableau](https://www.tableau.com/)**  
  Visual analytics platform with live connections to operational databases and streaming data sources. The benchmark for visual exploration, though real-time refresh depends on underlying source latency.

- **[Looker](https://looker.com/)**  
  Google Cloud's BI platform built on LookML semantic modeling. Emphasizes governed metrics over ad-hoc exploration; real-time capabilities depend on database connection configuration.

- **[ThoughtSpot](https://www.thoughtspot.com/)**  
  Search-driven analytics with natural-language querying and AI-assisted insights. Positioned for business users who prefer asking questions over building charts.

- **[Sigma Computing](https://www.sigmacomputing.com/)**  
  Spreadsheet-style interface over live warehouse data; allows analysts to work with formulas directly on operational data without a separate BI extract.

- **[Incorta](https://www.incorta.com/)**  
  Direct data mapping platform that queries operational systems without a traditional data warehouse, enabling real-time operational reporting on ERP and CRM data.

- **[Domo](https://www.domo.com/)**  
  End-to-end BI platform bundling ingestion, transformation, and dashboards. Credit-based pricing; suited for teams wanting a single vendor rather than assembling a stack.

- **[Sisense](https://www.sisense.com/)**  
  BI platform with in-chip analytics for large datasets and embedded analytics capabilities; positioned for product teams embedding dashboards into applications.

- **[Qlik Sense](https://www.qlik.com/)**  
  Associative analytics engine with real-time data integration and self-service visualization; strong for exploratory analysis across disparate sources.

## Open-Source GitHub Projects

- **[Apache Superset](https://github.com/apache/superset)**  
  The most feature-complete open-source BI platform (Apache-2.0) . **40+ visualization types**, SQL Lab, semantic layer (datasets + metrics), 40+ database connectors via SQLAlchemy, and **native row-level security in the free edition** . Embedded SDK included under Apache-2.0 . Pairs with **RisingWave** or other streaming databases for genuinely live dashboards: Superset queries materialized views that update incrementally, so charts reflect current data without scheduled ETL . **Best for**: SQL-capable teams needing enterprise-grade dashboards with governance built in.

- **[Metabase](https://github.com/metabase/metabase)**  
  The friendliest open-source BI tool (AGPL-3.0) with a **no-code question builder** for non-technical users . Free self-hosted edition includes unlimited users, runs as a single Docker container, and connects directly to production databases with a read-only user—no data warehouse required . **Governance caveat**: SAML SSO, audit logs, and row-level security via data sandboxing require **Pro or Enterprise** tiers . **Best for**: operational teams where non-SQL users need to ask questions weekly and governance requirements are light.

- **[Redash](https://github.com/getredash/redash)**  
  SQL-first query and visualization tool (BSD-2-Clause) with **35+ data source connectors** including ClickHouse, Druid, Presto, and Cassandra . Supports scheduled refreshes, alerts, and a REST API. **No drag-and-drop builder**—write SQL, pick a chart type, pin to dashboard. **Best for**: SQL-fluent teams that want fast, no-frills query sharing and scheduled operational reports.

### Additional Strong Open-Source Options

- **Lightdash** — dbt-native BI (MIT); your dbt models become the semantic layer, eliminating metric redefinition. Embedded support exists but is less mature than Superset; visualization types are narrower (~15) .
- **Grafana** — While primarily for observability, Grafana's real-time dashboards and alerting are widely used for operational metrics (SLOs, error budgets, queue depths). Complements BI tools rather than replacing them for business KPIs.
- **Evidence.dev** — Code-first BI (MIT): build dashboards by writing Markdown with embedded SQL, version-controlled and static-deployable. Strong for teams that want GitOps workflows for analytics .

**Frameworks for building custom systems**: For **enterprise-grade operational BI with governance**, **Apache Superset** is the strongest open-source choice—native RLS in the free edition, 40+ charts, and a path to embedded analytics via guest tokens . For **non-technical operational teams** with light governance needs, **Metabase's** free self-hosted edition is the fastest path to live dashboards . For **SQL-first teams** wanting scheduled refreshes and broad connector coverage, **Redash** delivers . For **genuinely live dashboards**, pair Superset or Metabase with a streaming database (RisingWave, Materialize) that maintains materialized views incrementally—charts then read precomputed results with sub-100ms latency, not stale snapshots . None of these match Oracle OTBI's embedded-in-ERP real-time reporting or Power BI's Microsoft ecosystem integration out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Real-time" depends on the data layer, not just the BI tool**: Superset queries your database on demand—if your warehouse updates hourly, your dashboard is hourly stale . Genuinely live dashboards require a streaming database (RisingWave, Materialize) or direct operational database connection with minimal replication lag.
- **Governance gating matters**: Superset includes native RLS and SSO integration (LDAP, OAuth, SAML, OIDC) in the free edition . Metabase gates SAML, audit logs, and row-level security behind Pro/Enterprise . Redash has limited RLS support . Evaluate against your compliance requirements before committing.
- **Licensing varies**: Superset is Apache-2.0 (permissive), Metabase is AGPL-3.0 (network copyleft—modifications served over network must be released), Redash is BSD-2-Clause . AGPL may have implications for embedding Metabase in commercial SaaS without a commercial license.
- **SaaS platforms** listed have their own pricing, data residency, and ecosystem lock-in characteristics—Oracle OTBI requires Oracle Cloud , Power BI favors Azure, and Tableau/Looker carry enterprise licensing costs.

---

**Made for operations analysts, BI developers, and platform teams evaluating real-time operational dashboard infrastructure.**  
Let's make operational BI more open, governance-aware, and honestly scoped.
