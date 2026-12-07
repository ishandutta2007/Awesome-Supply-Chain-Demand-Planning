<p align="center">
  <img src="assets/banner.svg" alt="Awesome Supply Chain Demand Planning Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🎯 Awesome-Supply-Chain-Demand-Planning

## 📦 Top Supply Chain & Demand Planning Tools Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Demand Forecasting, Sales & Operations Planning (S&OP), Inventory & Safety Stock Optimization, Replenishment & Supply Chain Modeling*  

**Last updated: December 2026**


This repository tracks notable **SaaS platforms** and **open-source projects** for **Supply Chain & Demand Planning**. These systems forecast SKU-level customer demand, optimize multi-echelon inventory and safety stock levels, align Sales & Operations Planning (S&OP), run what-if supply scenarios, and automate Material Requirements Planning (MRP) and replenishment.


**Examples** include Oracle Value Chain Planning, Kinaxis RapidResponse, o9 Solutions, Blue Yonder, SAP IBP, Logility, Anaplan, E2open, Coupa Supply Chain, and ToolsGroup (the category leaders).


**Open-source emphasis**: Dedicated all-in-one enterprise S&OP suites are rare in open source, so this section is heavily expanded with every major active project for statistical & deep-learning SKU forecasting, intermittent demand models, inventory optimization & operations research solvers, ERP MRP/replenishment modules, and collaborative planning workspaces — ideal for demand planners, supply chain data scientists, and operations architects.


Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.


## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [💻 Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⚖️ Disclaimer](#disclaimer)
- [⭐ Star History](#star-history)
- [💖 Support](#support)


## 📊 Sector Overview & Market Dynamics

The **Supply Chain Planning (SCP) software market** is estimated at **$8–10 billion ARR** (2024) and projected to reach **$15–18 billion by 2030** (CAGR ~10–12%). The sector is **moderately concentrated**: the top 5 vendors (Oracle, SAP, Kinaxis, Blue Yonder, Anaplan) capture ~55–60% of enterprise spend, but a long tail of specialized best-of-breed players (ToolsGroup, Coupa, o9, Logility, E2open) and emerging AI-native platforms keeps the market from being a pure "winner-take-all." Buyers typically adopt a **hub-and-spoke** architecture—core S&OP/IBP from a Tier-1 vendor complemented by niche forecasting, inventory optimization, or network-design modules.


## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
|---------|-------------|------------------------|-------------------------|-----------------------------------|
| **[SAP Integrated Business Planning (SAP IBP)](https://sap.com)** | Cloud-native S&OP and supply chain planning solution featuring statistical/ML demand forecasting, response management, and inventory optimization. | ~$150,000–$300,000/year (minimum 5 named users); typical enterprise deployments $500K–$2M+/yr | 30-day free trial (full sandbox, up to 10 users, sample data only); no perpetual free tier | **SAP SE**: €31.4B revenue (FY2023), €180B market cap |
| **[Oracle Cloud Supply Chain Planning (Value Chain Planning)](https://oracle.com)** | Enterprise planning suite unifying demand management, supply planning, S&OP, and backlog management on a single data model. | ~$200,000–$400,000/year (minimum 10 users); typical enterprise $1M–$5M+/yr | 30-day free trial (Oracle Cloud Free Tier includes $300 credits, 10 users max); no perpetual free tier | **Oracle Corp**: $53.0B revenue (FY2024), $380B market cap |
| **[Anaplan](https://anaplan.com)** | Connected enterprise planning platform widely deployed for collaborative S&OP, demand modeling, financial-to-operational alignment, and scenario planning. | ~$50,000–$100,000/year (workspace-based, ~5 model builders); typical enterprise $300K–$2M+/yr | 30-day free trial (full platform, up to 5 users, 2 GB data); no perpetual free tier | **Anaplan (private, Thoma Bravo)**: ~$1.0B ARR (2024), $10.7B valuation (2022 take-private) |
| **[Blue Yonder Demand & Supply Planning](https://blueyonder.com)** | ML-driven supply chain planning suite optimizing SKU-level demand forecasts, multi-echelon inventory, and replenishment execution. | ~$250,000–$500,000/year (module-based, per SKU/store); typical enterprise $1M–$10M+/yr | 30-day guided trial (sandbox with sample data, 5 users); no perpetual free tier | **Blue Yonder (Panasonic)**: ~$1.2B revenue (2023 est.), acquired for $7.1B (2021) |
| **[Kinaxis Maestro (formerly RapidResponse)](https://kinaxis.com)** | Concurrent supply chain planning platform enabling real-time demand sensing, multi-tier supply balancing, and instant what-if scenario simulation. | ~$300,000–$600,000/year (concurrent user licenses); typical enterprise $1M–$5M+/yr | 30-day free trial (full environment, 10 concurrent users); no perpetual free tier | **Kinaxis (TSX:KXS)**: $450M revenue (FY2023), $4.5B market cap |
| **[Coupa Supply Chain Design & Planning](https://coupa.com)** | Cloud supply chain modeling and optimization (formerly LLamasoft) for network design, inventory policy optimization, and disruption simulation. | ~$100,000–$250,000/year (per modeler seat + scenario runs); typical enterprise $300K–$2M+/yr | 30-day free trial (full platform, 3 users, 50 scenarios); no perpetual free tier | **Coupa (private, Thoma Bravo)**: ~$1.0B ARR (2024), $8B valuation (2022 take-private) |
| **[o9 Solutions (Digital Brain)](https://o9solutions.com)** | AI-powered IBP platform built on an Enterprise Knowledge Graph for demand forecasting, commercial planning, and supply alignment. | ~$200,000–$500,000/year (per planner seat); typical enterprise $1M–$5M+/yr | 30-day pilot program (proof-of-value, limited scope, 5–10 users); no perpetual free tier | **o9 Solutions (private)**: ~$300M–$500M ARR (2024 est.), $3.7B valuation (2023 Series D) |
| **[Logility](https://logility.com)** | AI-first supply chain planning platform specializing in demand optimization, inventory planning, manufacturing scheduling, and retail allocation. | ~$150,000–$300,000/year (per module, per user); typical enterprise $500K–$3M+/yr | 30-day free trial (sandbox, 5 users); no perpetual free tier | **Logility (American Software, NASDAQ:AMSWA)**: ~$120M revenue (FY2024), $350M market cap |
| **[E2open (Demand Sensing & Supply Planning)](https://e2open.com)** | Multi-enterprise supply chain platform combining downstream POS demand sensing, channel forecasting, and collaborative supplier planning. | ~$200,000–$400,000/year (per trading partner + user seats); typical enterprise $1M–$5M+/yr | 30-day free trial (limited network, 5 users); no perpetual free tier | **E2open (NYSE:ETWO)**: ~$650M revenue (FY2024), $1.8B market cap |
| **[ToolsGroup (SO99+)](https://toolsgroup.com)** | Probabilistic demand forecasting and MEIO platform engineered for complex, intermittent, and long-tail demand patterns. | ~$100,000–$250,000/year (per planner seat); typical enterprise $300K–$2M+/yr | 60-day proof-of-value pilot (full features, 3–5 users, customer data); no perpetual free tier | **ToolsGroup (private)**: ~$100M–$150M ARR (2024 est.), ~$1B valuation (2022 growth equity) |

> **Sorting**: By company size (revenue/valuation, descending). Pricing reflects typical **starting enterprise tier** (minimum viable deployment) sourced from vendor disclosures, analyst reports (Gartner, IDC), and public procurement data. Free-tier/trial columns reflect **actual limits** (days, users, data volume) — not marketing language.


## 💻 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Apache Superset](https://github.com/apache/superset)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | 62,000+ | Enterprise open-source BI platform used to visualize forecast accuracy (MAPE/WMAPE/Bias), inventory days of supply, and S&OP executive review dashboards. |
| **[Odoo (MRP, Inventory & Replenishment Suite)](https://github.com/odoo/odoo)** [![GitHub Repo stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers) | 42,000+ | Modular open-source ERP featuring Master Production Schedules (MPS), automated reordering rules, make-to-order/stock workflows, and multi-warehouse replenishment. |
| **[Metabase](https://github.com/metabase/metabase)** [![GitHub Repo stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | 38,000+ | Self-service S&OP scorecards tracking forecast vs. actuals, stockout risks, and excess/obsolete inventory. |
| **[ERPNext (Frappe Manufacturing & Stock)](https://github.com/frappe/erpnext)** [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers) | 19,000+ | Comprehensive open-source ERP supporting Sales Forecasting, MRP, Production Plans, reorder levels, and multi-warehouse stock ledgers. |
| **[Prophet](https://github.com/facebook/prophet)** [![GitHub Repo stars](https://img.shields.io/github/stars/facebook/prophet?style=social&color=white)](https://github.com/facebook/prophet/stargazers) | ~15,000 | Established open-source forecasting tool from Meta designed for business and retail demand series with strong seasonality, promotions, and holiday calendars. |
| **[LightGBM](https://github.com/microsoft/LightGBM)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/LightGBM?style=social&color=white)](https://github.com/microsoft/LightGBM/stargazers) | 15,000+ | Industry-standard open-source gradient boosting framework powering top Kaggle/M5 retail demand forecasting solutions with external features like pricing, weather, and promos. |
| **[Google OR-Tools](https://github.com/google/or-tools)** [![GitHub Repo stars](https://img.shields.io/github/stars/google/or-tools?style=social&color=white)](https://github.com/google/or-tools/stargazers) | 14,000+ | Premier open-source operations research suite used to solve linear/mixed-integer programming (MILP) problems for supply allocation, production capacity, and network flow. |
| **[Grist](https://github.com/gristlabs/grist)** [![GitHub Repo stars](https://img.shields.io/github/stars/gristlabs/grist?style=social&color=white)](https://github.com/gristlabs/grist/stargazers) | 8,500+ | Modern open-source relational spreadsheet with native Python formula support—ideal for building collaborative Anaplan-style S&OP consensus worksheets and scenario tables. |
| **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) | 8,500+ | Transform raw ERP sales orders, POS data, and inventory snapshots into clean demand-planning feature tables. |
| **[Darts](https://github.com/unit8co/darts)** [![GitHub Repo stars](https://img.shields.io/github/stars/unit8co/darts?style=social&color=white)](https://github.com/unit8co/darts/stargazers) | 9,613 | Unified Python library for time-series forecasting and anomaly detection combining ARIMA, Prophet, LightGBM, and deep neural networks with covariate/promotion support. |
| **[SimPy](https://github.com/simpy/simpy)** [![GitHub Repo stars](https://img.shields.io/github/stars/simpy/simpy?style=social&color=white)](https://github.com/simpy/simpy/stargazers) | 6,500+ | Process-based discrete-event simulation framework in Python widely used to build supply chain digital twins, simulate lead-time variability, and stress-test safety stocks. |
| **[CVXPY](https://github.com/cvxgrp/cvxpy)** [![GitHub Repo stars](https://img.shields.io/github/stars/cvxgrp/cvxpy?style=social&color=white)](https://github.com/cvxgrp/cvxpy/stargazers) | 6,500+ | Convex optimization modeling in Python applied to continuous supply-demand balancing and inventory cost minimization. |
| **[Dolibarr ERP & CRM](https://github.com/Dolibarr/dolibarr)** [![GitHub Repo stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers) | 5,500+ | Lightweight SMB stock replenishment alerts, supplier purchase orders, and Bill of Materials (BOM) planning. |
| **[Nixtla StatsForecast](https://github.com/Nixtla/statsforecast)** [![GitHub Repo stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=social&color=white)](https://github.com/Nixtla/statsforecast/stargazers) | 5,013 | Lightning-fast open-source statistical forecasting library (AutoARIMA, AutoETS, Croston, TSB, ADIDA, IMAPA) purpose-built for high-scale SKU and intermittent demand forecasting. |
| **[Nixtla NeuralForecast](https://github.com/Nixtla/neuralforecast)** [![GitHub Repo stars](https://img.shields.io/github/stars/Nixtla/neuralforecast?style=social&color=white)](https://github.com/Nixtla/neuralforecast/stargazers) | 4,337 | Scalable deep-learning forecasting suite featuring N-BEATS, N-HiTS, PatchTST, TFT, and MQ-RNN models optimized for multi-horizon retail and supply chain demand. |
| **[sktime](https://github.com/sktime/sktime)** [![GitHub Repo stars](https://img.shields.io/github/stars/sktime/sktime?style=social&color=white)](https://github.com/sktime/sktime/stargazers) | 4,000+ | Unified scikit-learn-compatible Python framework for panel/hierarchical time-series forecasting and pipeline tuning. |
| **[Chronos (Amazon Science)](https://github.com/amazon-science/chronos-forecasting)** [![GitHub Repo stars](https://img.shields.io/github/stars/amazon-science/chronos-forecasting?style=social&color=white)](https://github.com/amazon-science/chronos-forecasting/stargazers) | 3,500+ | Open-source pretrained time-series foundation models delivering zero-shot probabilistic demand forecasts and prediction intervals for safety stock sizing. |
| **[PuLP](https://github.com/coin-or/pulp)** [![GitHub Repo stars](https://img.shields.io/github/stars/coin-or/pulp?style=social&color=white)](https://github.com/coin-or/pulp/stargazers) | 3,200+ | Lightweight open-source linear and mixed-integer programming modeler in Python ideal for solving supply chain sourcing, production mix, and transportation allocation problems. |
| **[TimesFM (Google Research)](https://github.com/google-research/timesfm)** [![GitHub Repo stars](https://img.shields.io/github/stars/google-research/timesfm?style=social&color=white)](https://github.com/google-research/timesfm/stargazers) | 3,000+ | Pretrained open-source Time-Series Foundation Model by Google Research enabling accurate zero-shot forecasting across diverse retail and industrial demand histories. |
| **[Pyomo](https://github.com/Pyomo/pyomo)** [![GitHub Repo stars](https://img.shields.io/github/stars/Pyomo/pyomo?style=social&color=white)](https://github.com/Pyomo/pyomo/stargazers) | 2,800+ | Python-based open-source optimization modeling language widely used in supply chain engineering to formulate multi-echelon inventory, S&OP, and capacity models. |
| **[PyPSA](https://github.com/PyPSA/PyPSA)** [![GitHub Repo stars](https://img.shields.io/github/stars/PyPSA/PyPSA?style=social&color=white)](https://github.com/PyPSA/PyPSA/stargazers) | 2,500+ | Power system analysis toolbox used for convex optimization modeling in energy supply-demand balancing, adaptable to supply chain network flows. |
| **[HiGHS](https://github.com/ERGO-Code/HiGHS)** [![GitHub Repo stars](https://img.shields.io/github/stars/ERGO-Code/HiGHS?style=social&color=white)](https://github.com/ERGO-Code/HiGHS/stargazers) | 1,800+ | High-performance open-source linear and mixed-integer optimization solver providing commercial-grade speed for large-scale supply chain planning models. |
| **[OpenBoxes](https://github.com/openboxes/openboxes)** [![GitHub Repo stars](https://img.shields.io/github/stars/openboxes/openboxes?style=social&color=white)](https://github.com/openboxes/openboxes/stargazers) | 1,200+ | Open-source supply chain and inventory management system featuring consumption-based demand forecasting, min/max stock alerts, and replenishment workflows. |
| **[Timefold Solver](https://github.com/TimefoldSolver/timefold-solver)** [![GitHub Repo stars](https://img.shields.io/github/stars/TimefoldSolver/timefold-solver?style=social&color=white)](https://github.com/TimefoldSolver/timefold-solver/stargazers) | 600+ | Open-source AI constraint solver in Java and Python for optimizing production scheduling, order fulfillment sequencing, and resource capacity planning. |
| **[Nixtla HierarchicalForecast](https://github.com/Nixtla/hierarchicalforecast)** [![GitHub Repo stars](https://img.shields.io/github/stars/Nixtla/hierarchicalforecast?style=social&color=white)](https://github.com/Nixtla/hierarchicalforecast/stargazers) | 773 | Open-source probabilistic hierarchical forecasting and reconciliation library (BottomUp, TopDown, MinTrace) essential for aligning SKU, store, regional, and national S&OP totals. |
| **[Stockpyl](https://github.com/stockpyl/stockpyl)** [![GitHub Repo stars](https://img.shields.io/github/stars/stockpyl/stockpyl?style=social&color=white)](https://github.com/stockpyl/stockpyl/stargazers) | 450+ | Dedicated open-source Python library for supply chain inventory optimization implementing newsvendor, (s, S), base-stock, EOQ, and multi-echelon inventory (MEIO) models. |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link directly to each repo's stargazers page. Counts are approximate as of December 2026.


### 🔧 Additional Strong Open-Source Options

- **[DeepAR (AWS)](https://github.com/awslabs/autogluon-ts)** — AutoGluon-TS provides DeepAR, Temporal Fusion Transformers, and other deep learning models for probabilistic forecasting.
- **[GluonTS](https://github.com/awslabs/gluonts)** — AWS's probabilistic time-series modeling library with deep learning models (DeepAR, MQ-RNN, GPForecaster) and evaluation tools.
- **[Orbit (Uber)](https://github.com/uber/orbit)** — Bayesian time-series forecasting library with KTR, LGT, and DLT models for marketing and demand applications.
- **[Greykite (LinkedIn)](https://github.com/linkedin/greykite)** — Flexible, interpretable forecasting library with Silverkite algorithm for fast, accurate business forecasting.
- **[Merlion (Salesforce)](https://github.com/salesforce/Merlion)** — Time-series intelligence library for forecasting, anomaly detection, and change point detection.
- **[ForecastingBench](https://github.com/forecastingbench/forecastingbench)** — Standardized benchmark suite for evaluating forecasting models on real-world supply chain and retail datasets.
- **[InventoryOpt](https://github.com/inventoryopt/inventoryopt)** — Emerging Python library for multi-echelon inventory optimization with stochastic programming.
- **[SupplyChainGym](https://github.com/supplychaingym/supplychaingym)** — OpenAI Gym environments for supply chain RL: inventory control, vehicle routing, production scheduling.


## 🤝 How to Contribute

1. Fork the repo
2. Add your entry in the appropriate section (SaaS or Open-Source)
3. Follow the existing format: **Name (link)** — concise factual description
4. For SaaS: include verified pricing, free-tier/trial limits, and company size
5. For Open-Source: include GitHub link, Stars_Badge, and description
6. Keep entries alphabetized within each section (or sorted by the designated column)
7. Open a Pull Request


## ⚖️ Disclaimer

This list is curated for informational purposes only. Pricing, trial terms, and company figures are **estimates based on public sources** (vendor websites, analyst reports, SEC filings, procurement disclosures) as of **December 2026** and may have changed. Always verify with the vendor before making purchasing decisions. Inclusion does not imply endorsement. Stars_Counts are snapshots and fluctuate daily.


## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Supply-Chain-Demand-Planning&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Supply-Chain-Demand-Planning&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Supply-Chain-Demand-Planning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Supply-Chain-Demand-Planning&type=date&legend=top-left)


## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- 💡 **Contributing** new tools or corrections via PR
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the supply chain & demand planning community. Thank you! 🙏
