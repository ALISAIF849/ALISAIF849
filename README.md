# Ali Saif Qadri

**Data engineering** — I build warehouses and pipelines that hold up in production:
dimensional models, idempotent ETL, tested and containerized.

B.Tech CSE @ SRM University AP (2023–2027) · ML Research Intern @ SRM AP · Event Lead @ Google Developer Group SRM AP

`Python` · `SQL` · `PostgreSQL` · `pandas` · `Docker` · `pytest` · `GitHub Actions` · `AWS`

---

## Featured Work

### [Retail-IQ](https://github.com/ALISAIF849/Retail-IQ) — Retail Data Warehouse & ETL Platform
Built to production standards, not tutorial standards.

- **Kimball star schema** — 5 conformed dimensions, a transaction fact (`fact_sales`) and a periodic snapshot fact (`fact_inventory`), constraint coverage across all 7 tables
- **Modular ETL** — `extract → validate → clean → transform → load`, chunked CSV extraction for datasets larger than memory
- **Safe to re-run** — idempotent loads via `ON CONFLICT`, exponential-backoff retry on transient database failures
- **Verified** — 15 unit + integration tests in GitHub Actions CI; `black`/`flake8`/`isort` clean
- **Reproducible** — `docker compose up` gives you the full stack

`Python 3.11` `PostgreSQL 16` `Docker Compose` `pandas` `pytest`

### [FinCore](https://github.com/ALISAIF849/FinCore-High-Performance-Banking-Engine) — High-Performance Banking Engine
Concurrent transaction backend in C++ with mutex synchronization and ACID-inspired
transaction handling. REST APIs for account management, transaction processing, and
authentication over SQL-backed persistence.

`C++` `STL` `Multithreading` `REST` `SQL`

### [AI Data Analyst Agent](https://github.com/ALISAIF849/ai_data_analyst_agent)
Agentic data analysis — upload a dataset, ask questions in plain English, get charts and
insights back. End-to-end from natural language to executed analysis.

`Python` `LangChain` `LLM`

### [Foresight](https://github.com/ALISAIF849/foresight)
Forecasting project — predictive analytics over time-series data.

`Python` `ML`

---

## Open Source Contributions

- **[aibir-engine](https://github.com/decode2211/aibir-engine)** — Implemented a LinkedIn internship finder feature and fixed a Render deployment build failure (dependency pinning + `BACKEND_URL` env variable); PR merged Feb 2026
- **[ai-insurance-damage-assessment](https://github.com/nishantkr0904/ai-insurance-damage-assessment)** — Contributor
- **[oceanographic-ai](https://github.com/Yashika2211/oceanographic-ai)** — Contributor

---

## Currently

Extending Retail-IQ with an analytics layer — window functions, cohort and market-basket
analysis over the populated warehouse — then SQLAlchemy + FastAPI to serve it, and an
LLM query interface over the semantic layer.

## Toolbox

**Languages** Python · SQL · C++ · C · Java  
**Data** Dimensional modeling (Kimball) · ETL design · data validation · pandas · NumPy · Power BI  
**Databases** PostgreSQL · MySQL · MongoDB · FAISS  
**Infra** Docker · Git · GitHub Actions · pytest · AWS (EC2, S3)  
**ML/AI** scikit-learn · TensorFlow · LangChain · RAG · LLM integration  

## Reach me

[LinkedIn](https://linkedin.com/in/alisaifqadri) · qadrialisaif@gmail.com

