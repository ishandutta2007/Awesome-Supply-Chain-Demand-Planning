# Awesome-Supply-Chain-Demand-Planning

# Top Supply Chain & Demand Planning Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Demand Forecasting, Sales & Operations Planning (S&OP), Inventory & Safety Stock Optimization, Replenishment & Supply Chain Modeling*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Supply Chain & Demand Planning**. These systems forecast SKU-level customer demand, optimize multi-echelon inventory and safety stock levels, align Sales & Operations Planning (S&OP), run what-if supply scenarios, and automate Material Requirements Planning (MRP) and replenishment.

**Examples** include Oracle Value Chain Planning, Kinaxis RapidResponse, o9 Solutions, Blue Yonder, SAP IBP, Logility, Anaplan, E2open, Coupa Supply Chain, and ToolsGroup (the category leaders).

**Open-source emphasis**: Dedicated all-in-one enterprise S&OP suites are rare in open source, so this section is heavily expanded with every major active project for statistical & deep-learning SKU forecasting, intermittent demand models, inventory optimization & operations research solvers, ERP MRP/replenishment modules, and collaborative planning workspaces — ideal for demand planners, supply chain data scientists, and operations architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Supply Chain Planning (Value Chain Planning)](https://oracle.com)**  
  Enterprise planning suite unifying demand management, supply planning, Sales & Operations Planning (S&OP), and backlog management on a single data model.

- **[Kinaxis Maestro (formerly RapidResponse)](https://kinaxis.com)**  
  Concurrent supply chain planning platform enabling real-time demand sensing, multi-tier supply balancing, and instant what-if scenario simulation.

- **[o9 Solutions (Digital Brain)](https://o9solutions.com)**  
  AI-powered Integrated Business Planning (IBP) platform built on an Enterprise Knowledge Graph for demand forecasting, commercial planning, and supply alignment.

- **[Blue Yonder Demand & Supply Planning](https://blueyonder.com)**  
  Machine-learning-driven supply chain planning suite optimizing SKU-level demand forecasts, multi-echelon inventory, and replenishment execution.

- **[SAP Integrated Business Planning (SAP IBP)](https://sap.com)**  
  Cloud-native S&OP and supply chain planning solution featuring statistical/ML demand forecasting, response management, and inventory optimization.

- **[Logility](https://logility.com)**  
  AI-first supply chain planning platform specializing in demand optimization, inventory planning, manufacturing scheduling, and retail allocation.

- **[Anaplan](https://anaplan.com)**  
  Connected enterprise planning platform widely deployed for collaborative S&OP, demand modeling, financial-to-operational alignment, and scenario planning.

- **[E2open (Demand Sensing & Supply Planning)](https://e2open.com)**  
  Multi-enterprise supply chain platform combining downstream POS demand sensing, channel forecasting, and collaborative supplier planning.

- **[Coupa Supply Chain Design & Planning](https://coupa.com)**  
  Cloud supply chain modeling and optimization solution (formerly LLamasoft) for network design, inventory policy optimization, and disruption simulation.

- **[ToolsGroup (SO99+)](https://toolsgroup.com)**  
  Probabilistic demand forecasting and multi-echelon inventory optimization (MEIO) platform engineered for complex, intermittent, and long-tail demand patterns.

## Open-Source GitHub Projects

- **[Nixtla StatsForecast](https://github.com)**  
  Lightning-fast open-source statistical forecasting library (AutoARIMA, AutoETS, Croston, TSB, ADIDA, IMAPA) purpose-built for high-scale SKU and intermittent demand forecasting.

- **[Nixtla NeuralForecast](https://github.com)**  
  Scalable deep-learning forecasting suite featuring N-BEATS, N-HiTS, PatchTST, TFT, and MQ-RNN models optimized for multi-horizon retail and supply chain demand.

- **[Nixtla HierarchicalForecast](https://github.com)**  
  Open-source probabilistic hierarchical forecasting and reconciliation library (BottomUp, TopDown, MinTrace) essential for aligning SKU, store, regional, and national S&OP totals.

- **[Darts](https://github.com)**  
  Unified Python library for time-series forecasting and anomaly detection combining ARIMA, Prophet, LightGBM, and deep neural networks with covariate/promotion support.

- **[Prophet](https://github.com)**  
  Established open-source forecasting tool from Meta designed for business and retail demand series with strong seasonality, promotions, and holiday calendars.

- **[Chronos (Amazon Science)](https://github.com)**  
  Open-source pretrained time-series foundation models delivering zero-shot probabilistic demand forecasts and prediction intervals for safety stock sizing.

- **[TimesFM (Google Research)](https://github.com)**  
  Pretrained open-source Time-Series Foundation Model by Google Research enabling accurate zero-shot forecasting across diverse retail and industrial demand histories.

- **[LightGBM](https://github.com)**  
  Industry-standard open-source gradient boosting framework powering top Kaggle/M5 retail demand forecasting solutions with external features like pricing, weather, and promos.

- **[Google OR-Tools](https://github.com)**  
  Premier open-source operations research suite used to solve linear/mixed-integer programming (MILP) problems for supply allocation, production capacity, and network flow.

- **[Pyomo](https://github.com)**  
  Python-based open-source optimization modeling language widely used in supply chain engineering to formulate multi-echelon inventory, S&OP, and capacity models.

- **[PuLP](https://github.com)**  
  Lightweight open-source linear and mixed-integer programming modeler in Python ideal for solving supply chain sourcing, production mix, and transportation allocation problems.

- **[HiGHS](https://github.com)**  
  High-performance open-source linear and mixed-integer optimization solver providing commercial-grade speed for large-scale supply chain planning models.

- **[Timefold Solver](https://github.com)**  
  Open-source AI constraint solver in Java and Python for optimizing production scheduling, order fulfillment sequencing, and resource capacity planning.

- **[Stockpyl](https://github.com)**  
  Dedicated open-source Python library for supply chain inventory optimization implementing newsvendor, (s, S), base-stock, EOQ, and multi-echelon inventory (MEIO) models.

- **[SimPy](https://gitlab.com)**  
  Process-based discrete-event simulation framework in Python widely used to build supply chain digital twins, simulate lead-time variability, and stress-test safety stocks.

- **[Odoo (MRP, Inventory & Replenishment Suite)](https://github.com)**  
  Modular open-source ERP featuring Master Production Schedules (MPS), automated reordering rules, make-to-order/stock workflows, and multi-warehouse replenishment.

- **[ERPNext (Frappe Manufacturing & Stock)](https://github.com)**  
  Comprehensive open-source ERP supporting Sales Forecasting, Material Requirements Planning (MRP), Production Plans, reorder levels, and multi-warehouse stock ledgers.

- **[OpenBoxes](https://github.com)**  
  Open-source supply chain and inventory management system featuring consumption-based demand forecasting, min/max stock alerts, and replenishment workflows.

- **[Grist](https://github.com)**  
  Modern open-source relational spreadsheet with native Python formula support—ideal for building collaborative Anaplan-style S&OP consensus worksheets and scenario tables.

- **[Apache Superset](https://github.com)**  
  Enterprise open-source BI platform used to visualize forecast accuracy (MAPE/WMAPE/Bias), inventory days of supply, and S&OP executive review dashboards.

### Additional Strong Open-Source Options

- **[sktime](https://github.com)** for a unified scikit-learn-compatible Python framework for panel/hierarchical time-series forecasting and pipeline tuning.
- **[PyPSA / CVXPY](https://github.com)** for convex optimization modeling in Python applied to continuous supply-demand balancing and inventory cost minimization.
- **[Dolibarr ERP & CRM](https://github.com)** for lightweight SMB stock replenishment alerts, supplier purchase orders, and Bill of Materials (BOM) planning.
- **[dbt Core](https://github.com)** for transforming raw ERP sales orders, POS data, and inventory snapshots into clean demand-planning feature tables.
- **[Metabase](https://github.com)** for self-service S&OP scorecards tracking forecast vs. actuals, stockout risks, and excess/obsolete inventory.
