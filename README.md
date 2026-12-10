<h1>Hi, I'm Vishavjit Singh Saini</h1>

**Data Engineer at Opala.** I build data pipelines on Azure and Databricks, test the systems that consume them, and ship the ML services that run on top. My work is validation-first, from bronze-layer ingestion to API regression suites.

- 🛠️ **Opala** (since July 2026)
  - Azure Data Lake → Databricks (PySpark, SQL) → Delta Lake pipelines with layer-by-layer data-quality gates and governed handling of sensitive data
  - Test design and automation for a healthcare rules engine (CRD workflow): full test plan, 77 cases in Jira/Xray, and a pytest regression suite run against deployed Azure environments. Found and fixed two security defects along the way
- 🤖 Before that: AI/ML Engineer at WE RNS IT Solutions. I built face-recognition attendance and agentic n8n automations there
- 🧱 Software Engineer at Bricleweb Infotech: full-stack platform with an AI counsellor, payments and Redis caching
- 🔬 AI/ML intern at PG Tech: MLOps pipelines with MLflow and DVC, plus image forgery detection
- 🎓 B.Tech, Computer Science & Engineering, Punjabi University, Patiala
- 📫 singhvishavjit03@gmail.com · Hoshiarpur, Punjab, India

[![Portfolio](https://img.shields.io/badge/Portfolio-vishavjit--singh.pages.dev-2747d6?style=for-the-badge)](https://vishavjit-singh.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishavjit-singh-7011211ab/)
[![Email](https://img.shields.io/badge/Email-singhvishavjit03-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhvishavjit03@gmail.com)

---

### Tech I work with

**Data engineering**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat-square&logo=delta&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Machine learning & AI**
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)

**Testing & QA**
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jira](https://img.shields.io/badge/Jira_%2F_Xray-0052CC?style=flat-square&logo=jira&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

**MLOps, APIs & automation**
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

### Featured projects

<!-- PROJECTS:START -->
| Project | What it does | Stack |
|---|---|---|
| [retail-sales-data-pipeline](https://github.com/vishavjit-singh/retail-sales-data-pipeline) | Incremental ETL into a star-schema warehouse with a data-quality gate, quarantine table and transactional loads | Python · pandas · SQL · Docker · GitHub Actions |
| [realtime-clickstream-streaming](https://github.com/vishavjit-singh/realtime-clickstream-streaming) | Kafka → Spark Structured Streaming pipeline with watermarks, deduplication, a dead-letter table and session windows into Parquet | Kafka · Spark · Parquet · Docker Compose |
| [databricks-medallion-lakehouse](https://github.com/vishavjit-singh/databricks-medallion-lakehouse) | Bronze/silver/gold lakehouse with schema, row and batch quality gates, SCD2 Delta MERGEs and column-level PII masking | PySpark · Delta Lake · Databricks · pytest |
| [api-test-automation-framework](https://github.com/vishavjit-singh/api-test-automation-framework) | Environment-parameterised API regression suite: JWT helper, tenant-scoped client, four test tiers and Xray result mapping | pytest · httpx · Docker Compose · GitHub Actions |
| [airflow-weather-etl](https://github.com/vishavjit-singh/airflow-weather-etl) | Daily Airflow DAG: Open-Meteo → PostgreSQL with mapped tasks, two-layer retries, SLA alerts, DQ checks and idempotent backfills | Airflow · PostgreSQL · Docker Compose |
| [dbt-ecommerce-analytics](https://github.com/vishavjit-singh/dbt-ecommerce-analytics) | Staging → intermediate → marts with an incremental fact, an SCD2 snapshot and 78 data tests | dbt · DuckDB · SQL |
| [data-quality-monitor](https://github.com/vishavjit-singh/data-quality-monitor) | YAML check suites, profiling, PSI drift and run history with single-file HTML reports and CI exit codes | Python · pandas · Jinja2 |
| [cdc-postgres-to-lakehouse](https://github.com/vishavjit-singh/cdc-postgres-to-lakehouse) | Debezium change events → bronze change log → silver current state + SCD2, with exactly-once restarts and reconciliation | Debezium · Kafka · PostgreSQL · Parquet |
| [face-recognition-attendance-api](https://github.com/vishavjit-singh/face-recognition-attendance-api) | Face-recognition attendance service: YuNet + SFace on ONNX Runtime, quality gates, open-set matching, privacy controls | OpenCV · ONNX Runtime · SQLite · Starlette |
| [pixel-proof-forgery-detection](https://github.com/vishavjit-singh/pixel-proof-forgery-detection) | Image tampering detection and localisation with ELA, noise residuals and a patch CNN on a synthetic benchmark | OpenCV · NumPy · scikit-learn · PyTorch/ONNX |
| [mlops-churn-prediction](https://github.com/vishavjit-singh/mlops-churn-prediction) | Reproducible churn model: DVC pipeline, MLflow tracking and registry, cost-based threshold, serving API, drift checks | scikit-learn · MLflow · DVC · Docker |
| [yolov8-ppe-detection](https://github.com/vishavjit-singh/yolov8-ppe-detection) | Safety-gear detection with YOLOv8 trained in CI, ONNX Runtime inference and a per-worker compliance engine | YOLOv8 · ONNX Runtime · OpenCV |
| [rag-document-qa](https://github.com/vishavjit-singh/rag-document-qa) | Q&A over PDFs with page citations, hybrid version-aware retrieval, abstention and a 96-question evaluation | Python · pdfplumber · scikit-learn · FAISS · FastAPI/Starlette · Docker |
| [invoice-ocr-extraction](https://github.com/vishavjit-singh/invoice-ocr-extraction) | Invoice scans and PDFs to validated JSON: OCR, layout rules, GSTIN and arithmetic checks, auto-approve or review routing | Tesseract · OpenCV · Pydantic · OpenAI API · Starlette · Docker |
| [n8n-agentic-workflows](https://github.com/vishavjit-singh/n8n-agentic-workflows) | Five importable n8n LLM workflow templates with a linter, graph renderer, local simulator and generated docs | n8n · OpenAI · Google Workspace APIs · Slack · Python |
| [sales-forecasting-service](https://github.com/vishavjit-singh/sales-forecasting-service) | Daily store × category forecasts with rolling backtests, model selection, calibrated intervals and a forecast API | NumPy · pandas · scikit-learn · Starlette · Docker |
| [log-anomaly-detection](https://github.com/vishavjit-singh/log-anomaly-detection) | Parses server logs, mines templates and flags incidents with Isolation Forest, explanations, a streaming watcher and an API | scikit-learn · pandas · Starlette · Jinja2 · Docker |
| [customer-segmentation-dashboard](https://github.com/vishavjit-singh/customer-segmentation-dashboard) | RFM features, K-Means segments with stability checks, actions, segment migration and a Streamlit dashboard | scikit-learn · pandas · Streamlit · matplotlib · Docker |
| [azure-data-platform-terraform](https://github.com/vishavjit-singh/azure-data-platform-terraform) | Governed Azure lakehouse as code: ADLS Gen2 zones, Databricks + Unity Catalog, Key Vault, private networking and GitHub OIDC, with one access model enforced by policy checks and mocked Terraform tests | Terraform · OpenTofu · Azure · Databricks · Python |
| [data-pipeline-observability](https://github.com/vishavjit-singh/data-pipeline-observability) | One metric contract for pipelines, SLO-driven Prometheus alerts, Alertmanager routing and a Grafana dashboard, scored on a backfilled week with injected incidents | Prometheus · Grafana · Alertmanager · Python · Docker |
| [Crop_Disease_Prediction](https://github.com/vishavjit-singh/Crop_Disease_Prediction) | Two-stage CNN API: identifies corn, wheat or rice, then diagnoses the leaf disease | TensorFlow · FastAPI · Docker |
| [vehicle-price-prediction](https://github.com/vishavjit-singh/vehicle-price-prediction) | Single scikit-learn pipeline with cross-validated model selection (holdout R² 0.77) | scikit-learn · pandas · Docker |
| [portfolio](https://github.com/vishavjit-singh/portfolio) | Interactive portfolio site with a live pipeline animation and queryable projects | HTML · CSS · JavaScript |
<!-- PROJECTS:END -->

New projects are added here as they ship. The plan covers 20 projects across data engineering, MLOps, computer vision and GenAI.

---

### GitHub stats

<p>
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=vishavjit-singh&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vishavjit-singh&layout=compact&hide_border=true" alt="Top languages">
</p>

### Certifications

- IBM: Data Science, Machine Learning & AI Development
- Unified Mentor: AI/ML Models Development and Engineering


