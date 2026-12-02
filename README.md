# Awesome-Workforce-Data-Analytics

# Top Workforce Data Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on People Analytics, HR Data Warehousing & Predictive Workforce Intelligence*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Data Analytics**. These tools help organizations consolidate HRIS, payroll, ATS, and engagement data into a unified view, enabling retention modeling, compensation equity analysis, headcount forecasting, and evidence-based people decisions.

**Examples** include Paylocity Data Insights, Visier, ChartHop, One Model, Crunchr, Orgnostic, Culture Amp, Lattice Analytics, Peakon, SplashBI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting HRMS data foundations, transparent attrition prediction pipelines, and privacy-respecting people analytics dashboards—ideal for HR analysts, data engineers, and developers building vendor-neutral workforce intelligence without per-employee SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paylocity Data Insights](https://www.paylocity.com/)**  
  Built-in analytics and reporting layer within Paylocity's HRIS, providing workforce dashboards, turnover analysis, and compensation metrics without requiring external BI tooling.

- **[Visier](https://www.visier.com/)**  
  Purpose-built people analytics platform with pre-built metrics across the employee lifecycle; positioned as the enterprise standard for HR data warehousing and predictive insights, though pricing reaches five or six figures annually .

- **[ChartHop](https://www.charthop.com/)**  
  People analytics and headcount planning platform serving as a single source of truth for org data; commonly priced at $5–8 per employee per month at entry level, with data residing in the vendor cloud .

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud with configurable data mesh, pre-built insight packs, and AI predictive modeling; includes natural-language querying and an MCP Server for external AI tool access.

- **[Crunchr](https://www.crunchr.com/)**  
  European data-protection-focused people analytics with 400+ pre-built metric definitions, field-level access control, and unlimited users; entry-level pricing typically $5–8 per employee per month .

- **[Orgnostic (Culture Amp)](https://www.cultureamp.com/)**  
  People analytics platform acquired by Culture Amp in 2024; specializes in consolidating scattered HR data and generating predictive insights for HR leaders.

- **[Culture Amp](https://www.cultureamp.com/)**  
  Engagement and performance platform with analytics capabilities spanning sentiment trends, eNPS, and retention indicators; backed by People Science methodology.

- **[Lattice Analytics](https://lattice.com/)**  
  People management platform with Charts analytics covering departures, new hires, sentiment, review ratings, compa-ratio, and engagement survey results with filtering and export options.

- **[Peakon (Workday)](https://www.workday.com/)**  
  Employee voice platform with 18 engagement drivers; provides API access to driver-level scores for integration into broader workforce analytics pipelines.

- **[SplashBI](https://www.splashbi.com/)**  
  Enterprise reporting and analytics platform with pre-built connectors for Oracle EBS, Fusion, Workday, and other HR systems; commonly used for operational HR reporting and compliance dashboards.

## Open-Source GitHub Projects

- **[employee-performance-analytics-ml](https://github.com/galafis/employee-performance-analytics-ml)**  
  End-to-end Python analytics platform with 9-Box talent grid (McKinsey performance × potential matrix), KMeans clustering for employee archetypes, XGBoost/Random Forest ensemble for performance prediction, SHAP explainability, and DoWhy causal inference; FastAPI + Streamlit stack .

- **[HR Analytics – Predicting Employee Turnover (R)](https://github.com/paulbeduosei/HR-Analytics-Predicting-Employee-Turnover-In-R)**  
  Logistic regression model achieving 93.35% accuracy on turnover prediction using employee records, performance ratings, and manager surveys; includes feature engineering (tenure, compa-ratio, job hop index), risk segmentation, and ROI analysis of retention interventions .

- **[hr-analytics-attrition-chatbot](https://github.com/tonumayworkspace-creator/hr-analytics-attrition-chatbot)**  
  Streamlit-based HR dashboard with Power BI–style visual analytics, ML attrition prediction (logistic regression), employee engagement/risk profiles, and a ChatGPT-powered HR assistant for natural-language insights; SQLite backend with Altair visualizations .

- **[Talent Insights Platform](https://github.com/dipeshrayg/2026-06-17-talent-insights-platform)**  
  Single-page workforce analytics and forecasting dashboard built with HTML/CSS/JS and Chart.js; includes department filtering, a staffing-level slider (50%–200%) that dynamically updates forecast charts, and client-side routing .

- **[Frappe HR](https://github.com/frappe/hrms)**  
  Comprehensive open-source HRMS covering employee lifecycle, attendance, leave, payroll, and performance management; serves as the employee data foundation for building custom workforce analytics on top of its schema .

- **[Horilla HR](https://github.com/horilla/horilla-hr)**  
  Modern open-source HR software with employee directory, attendance, leave tracking, performance appraisals, and Docker deployment; provides a clean data layer for downstream analytics .

- **[KANTOR](https://github.com/kana-consultant/kantor)**  
  All-in-one internal company platform with HRIS module covering employee management, encrypted compensation tracking (AES-256-GCM), subscription cost aggregation, and audit logging; multi-tenant with PostgreSQL Row-Level Security .

### Additional Strong Open-Source Options

- **Apache Superset** — Enterprise-grade open-source BI platform with SQL Lab for complex queries, ideal for building custom HR data warehouses and dashboards on top of PostgreSQL or ClickHouse .
- **Metabase** — Self-service BI tool better suited for non-technical HR users who need simple questions and dashboards without writing SQL .
- **PyWorkforce** — Python library for capacity planning and shift scheduling using Erlang C queuing simulation and MILP; useful for operational workforce analytics .
- **dabeng/OrgChart** — JavaScript organization chart plugin for visualizing reporting structures and headcount distribution .

**Frameworks for building custom systems**: Combine **Frappe HR** or **Horilla** as the employee data foundation, **Apache Superset** or **Metabase** as the BI consumption layer, and **employee-performance-analytics-ml** or the R turnover model as reference architectures for predictive analytics. For self-hosted deployments with PII residency requirements, run the entire stack in your own environment with row-level security enforced at the database layer.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workforce analytics tools handle highly sensitive employee data; self-hosted solutions require proper anonymization controls, response suppression thresholds for small groups, and compliance with local privacy regulations (GDPR, CCPA, etc.).
- Open-source workforce analytics projects vary significantly in maturity: many GitHub repositories are educational notebooks or single-purpose dashboards rather than production platforms. **Frappe HR** and **Horilla** are mature HRMS foundations but do not ship with advanced analytics out of the box.
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment. Entry-level pricing figures ($5–8/employee/month) are indicative and may vary by contract .
- This list does not constitute HR, legal, or financial advice; evaluate tools against your organization's specific regulatory and operational requirements.

---

**Made for HR analysts, people-ops teams, data engineers, and developers building transparent, self-hostable workforce analytics systems.**  
Let's make workforce data analytics more open, auditable, and employee-centric.
