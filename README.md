# Hi there, I'm Abhinandan Samal 👋

### AI Engineer | ML & MLOps Engineering | Data Engineering for AI
📍 Berlin, Germany · Open to AI / GenAI Engineer, ML / MLOps Engineer and Data Engineer (AI/ML) roles in Germany · Available immediately

I am an **AI Engineer with 6 years of data and ML engineering experience at IBM and Tata Consultancy Services (TCS)**: streaming pipelines, production ML on AWS and Kubernetes, and banking and financial-services clients.

I hold an **M.Sc. in Data Science from IU International University of Applied Sciences, Berlin (grade 1.9)**. My thesis on low-resource machine translation became **two accepted peer-reviewed papers** (Springer, IEEE).

I build AI systems that are reliable enough for real users: multi-agent workflows with LangGraph and MCP, RAG with evaluation, parameter-efficient fine-tuning, and the data platforms, tests and observability around them.

## 🧭 What I Bring to Your Team

| Role | Where the evidence is |
|---|---|
| **AI / GenAI Engineer** | Supplier Risk Investigator, Multi-Agent Supply Chain, Montgomery City Planner; LLM fine-tuning research with 2 accepted papers |
| **ML / MLOps Engineer** | 2 years of production ML at TCS: churn and recommender models on AWS EMR and Kubernetes, drift monitoring, automated retraining (maintenance from ~3 days/month to under 4 hours); Terraform and CI/CD at IBM |
| **Data Engineer (AI/ML)** | ~2M events/day on Kafka and ksqlDB at IBM; PySpark pipelines at ~1.5 TB/day at TCS; Recall Radar's Azure Databricks medallion platform |

---

## 🔨 Currently Building

### 🛡️ Recall Radar – AI Safety Screening for EU Online Marketplaces *(in progress)*

🔗 [GitHub Repository](https://github.com/abhinandansamal/recall-radar)

Under the EU General Product Safety Regulation (GPSR), online marketplaces must find and remove products the EU has declared dangerous. Keyword search fails here: about 72% of EU Safety Gate alerts have no barcode, alerts and listings use different languages, and removed products come back under new names. Recall Radar matches photos, multilingual text and identifiers, explains each finding with legal citations, and a human approves every action.

**Built so far:**
- Measured a manual baseline before writing code: 10.2 minutes per listing, 80% of dangerous products found.
- Azure Databricks medallion pipeline (Unity Catalog, Delta, Spark) over every Safety Gate alert since 2005 in English and German (~47,600 per language), with quality checks, quarantine and SCD2 history.
- Tested exporter loading the gold tables into PostgreSQL + pgvector with an atomic swap.
- Terraform infrastructure, GitHub OIDC (no stored cloud secrets) and CI with 195 tests at 98% coverage.

**In progress:** text and image embeddings, hybrid search evaluated with RAGAS on gold test sets, a LangGraph multi-agent workflow with MCP tools and human-in-the-loop approval, and a bilingual review UI. Targets: ≥90% catch rate and ≤2 minutes of analyst time per check, for under €30/month.

**Tech:** Python, Azure Databricks, Unity Catalog, Delta Lake, PySpark, PostgreSQL, pgvector, Terraform, GitHub Actions, pytest.

---

## 🌟 Featured Projects

### 🧠 1. Supplier Risk Investigator – Explainable Multi-Agent AI System

🔗 [GitHub Repository](https://github.com/abhinandansamal/supplier-risk) | 🎬 [Project Demo](https://youtu.be/zaI_SsUVR88)

Built for **Open Agent Hackathon 2026** (GenAI.Works), track "The Agent That Can Explain Why". Procurement teams ask in plain language, for example *"Why is supplier S0003 risky?"*, and get an evidence-backed answer they can verify.

**Key Highlights:**
- Orchestrated 9 LangGraph steps (guard, planner, research agents, evaluator, recommender, writer, verifier, escalation) on NVIDIA Nemotron models via Meterless Nightshift.
- Kept the LLM away from the numbers: Python computes the 5-component risk score, and a Python verifier rejects any figure in the report that the evidence does not support.
- Connected a synthetic ERP (PostgreSQL), SEC EDGAR and Eurostat through the Zetaris Data Harness, with role-specific read-only views.
- Secured it for enterprise use: JWT login, three roles, constant SQL, prompt-injection detection and a strict Content Security Policy; every feature was red-teamed.
- Load-tested with Locust up to 3,000 simulated users (~800 requests/s on one worker).
- Human-in-the-loop: agents only propose mitigation actions; users approve or reject, and every decision is recorded.

**Tech:** Python, LangGraph, NVIDIA Nemotron, Zetaris Data Harness, FastAPI, Server-Sent Events, SQLite, SQLAlchemy, pytest, Locust, Docker, Claude Code.

🏅 Earned the **Zetaris × SpaceXSI AI Data Harness Solution Developer** verified credential.

---

### 🌍 2. Odia–German Bidirectional Neural Machine Translation (M.Sc. research)

🔗 [GitHub Repository](https://github.com/abhinandansamal/odia-german-bidirectional-neural-machine-translation)

My Master's research on making the low-resource Odia language digitally accessible through efficient Odia ↔ German translation, extended into **two peer-reviewed conference papers** with Prof. Tianxiang Lu.

**Key Highlights:**
- Built a parallel corpus from 298 authentic Odia newspaper articles (Dharitri, Sambad): 3,676 unique Odia–German sentence pairs.
- Fine-tuned NLLB-200 Distilled 600M with QLoRA, training only **10.11%** of parameters and cutting checkpoint storage by **87.43%** compared with full fine-tuning.
- Ran a QLoRA ablation (learning rate, LoRA rank, dropout) with Bayesian optimisation (Optuna/TPE), reaching a reproducible configuration at **2.8%** training variance.
- Built a four-metric evaluation framework (BLEU, chrF++, TER, COMET) with paired bootstrap significance testing (10,000 resamples).
- Benchmarked against GPT-5, Gemini 2.5 Pro and Claude Sonnet 4.5 (zero-shot): the fine-tuned model scored higher on BLEU and chrF++ for **German → Odia**.

**Translation results (BLEU):**

| Direction | Zero-shot baseline | QLoRA fine-tuned | Gain |
|---|---:|---:|---:|
| Odia → German | 22.04 | 29.69 | +35% |
| German → Odia | 9.35 | 17.30 | +85% |

**Publications:**
- 📄 *Enabling Digital Documentation of Odia, a Low-Resource Indo-Aryan Language, through Efficient Bidirectional Odia–German Machine Translation*: accepted at **AI4CHIEF 2026** (Springer), forthcoming.
- 📄 *Parameter-Efficient Adaptation for Low-Resource Machine Translation: An Ablation Study and Benchmark Against Large Language Models*: accepted at **ICICoS 2026** (IEEE), forthcoming.

**Tech:** Python, PyTorch, Hugging Face Transformers, NLLB-200, PEFT, QLoRA, Optuna, COMET, BLEU, chrF++, TER.

---

### 🌐 3. Multi-Agent Supply Chain Resilience System – Sentinell.ai

🔗 [GitHub Repository](https://github.com/abhinandansamal/Multi-Agent-Supply-Chain-Resilience-System)

Autonomous multi-agent system that detects global disruptions, checks their impact on inventory and reorders from backup suppliers, automating the supply-chain OODA loop (Observe, Orient, Decide, Act).

**Key Highlights:**
- Architected three cooperating agents with Google ADK on Vertex AI (Gemini 2.5 Flash-Lite): a ReAct Watchtower, a Supervisor running political and weather risk analysis in parallel, and a Procurement agent.
- Integrated MCP for controlled inventory access, an OpenAPI currency tool, and Agent-to-Agent (A2A) negotiation with an external supplier agent.
- Added context compaction to keep token spend low, long-term supplier-reliability memory, and a human approval gate for orders above $5,000.
- Validated behaviour with a pytest suite of risk scenarios; traced agents with OpenTelemetry; deployed to Google Cloud Run with Docker, Terraform and GitHub Actions.

**Tech:** Python, Google ADK, Vertex AI, Gemini 2.5 Flash-Lite, MCP, A2A, FastAPI, Next.js, CopilotKit, SQLite, OpenTelemetry, Docker, Terraform, Cloud Run.

---

### 🏙️ 4. Montgomery City Planner – AI Urban Analyst for City Planning

🔗 [GitHub Repository](https://github.com/abhinandansamal/montgomery-city-planner)

Geospatial AI assistant that answers city planners' questions in natural language and shows the results on an interactive map.

**Key Highlights:**
- Orchestrated a LangGraph agent across 8 async tools, with model failover from Llama-3.3-70B (Groq) to GPT-4o and Claude 3 Haiku.
- Queried Montgomery's ArcGIS Open Data REST API for parcels, valuations, vacancy and zoning.
- Grounded zoning-policy answers in the city's ordinance and comprehensive plan via ChromaDB and Sentence Transformers, with source and page citations.
- Flagged "ghost businesses" (registered on city records but with no web presence) using Bright Data search, cached in SQLite.
- Exposed all tools through an MCP server (FastMCP); walkability, 311 and school-buffer analyses use simulated datasets.

**Tech:** Python, LangGraph, LangChain, Groq, OpenAI, Anthropic, ChromaDB, Sentence Transformers, FastMCP, ArcGIS REST API, Bright Data, SQLite, Streamlit, Folium.

---

### 📁 More Projects

| Project | What it shows |
|---|---|
| [Enterprise RAG Knowledge System](https://github.com/abhinandansamal/Enterprise_RAG_Knowledge_System) | Document Q&A: AWS S3 ingestion, LangChain chunking, ChromaDB, conversational retrieval behind a Flask API |
| [Credit Card Payment Routing](https://github.com/abhinandansamal/Credit_Card_Routing_For_Online_Purchase) | Cost-aware routing over 50,000+ transactions (LightGBM, SMOTE): average fee per attempt cut from €1.41 to €0.61 |
| [Manufacturing Defect-Rate Prediction](https://github.com/abhinandansamal/Data_Driven_Optimization_of_Smartphone_Plastic_Surface_Manufacturing) | Random Forest (R² = 0.71) served as a Dockerised Flask API with a Streamlit what-if dashboard |
| [Focused Digital Marketing in Banking](https://github.com/abhinandansamal/Focused_Digital_Marketing_in_Banking_Sector) | Loan-propensity classifier on imbalanced data: recall 0.88, precision 0.98, AUC 0.94 on held-out customers |

---

## 💼 Professional Experience

### IBM – Cloud Data Engineer · Jul 2022 – Jun 2023 · Hyderabad, India
- Developed 50+ ksqlDB objects on Confluent Cloud, streaming ~2M events/day into analytics-ready topics.
- Built a custom Kafka record deserialiser for nested JSON/Avro events, cutting error-processing time by 30%.
- Automated infrastructure with Terraform and Azure DevOps CI/CD, cutting provisioning from ~2 days to under 30 minutes.

### Tata Consultancy Services (TCS) · Feb 2017 – Jun 2022 · India
**Machine Learning Engineer** (Jun 2020 – Jun 2022)
- Owned churn models (Logistic Regression, Random Forest, LightGBM) for a retail bank at >90% recall; automated retraining cut maintenance from ~3 days/month to under 4 hours.
- Operationalised models on AWS EMR and Kubernetes with drift monitoring.
- Engineered a hybrid recommender over 13M+ customer records: +15% cross-selling, +9% up-selling in production.

**Big Data Engineer** (Apr 2018 – May 2020)
- Built batch and real-time ETL pipelines (PySpark, Kafka, Hadoop) processing ~1.5 TB/day for financial-services clients.
- Led a PySpark proof of concept that cut the nightly batch from ~6 hours to under 2 (3x throughput), adopted platform-wide.

**Data Analyst** (Feb 2017 – Mar 2018)
- Automated operational reporting with UNIX shell and PL/SQL, cutting manual effort from ~12 to under 3 hours/week.

---

## 🛠️ Technical Skills

| Domain | Technologies |
|---|---|
| **LLMs & Fine-Tuning** | PyTorch, Hugging Face Transformers, PEFT (LoRA, QLoRA), NLLB-200, Optuna, OpenAI / Gemini / Claude APIs, NVIDIA Nemotron |
| **Agentic AI & RAG** | LangGraph, LangChain, Google ADK, CrewAI, MCP, A2A, tool calling, RAG, ChromaDB, Pinecone, pgvector, embeddings |
| **LLMOps & Evaluation** | RAGAS, OpenTelemetry, BLEU / chrF++ / COMET, statistical significance testing, guardrails, human-in-the-loop |
| **Machine Learning** | scikit-learn, Random Forest, LightGBM, XGBoost, recommender systems, imbalanced learning (SMOTE), drift monitoring |
| **Data Engineering** | Azure Databricks (Unity Catalog, Delta), PySpark, Apache Kafka, Confluent Cloud (ksqlDB), Hadoop (HDFS, Hive, HBase) |
| **Databases** | PostgreSQL, MySQL, SQLite, Amazon Redshift |
| **Cloud & MLOps** | Azure, AWS (EMR), GCP (Vertex AI, Cloud Run), Docker, Kubernetes, Terraform, GitHub Actions, Azure DevOps, MLflow |
| **Backend & Tooling** | Python, SQL, FastAPI, Flask, SQLAlchemy, pytest, Ruff, mypy, Git, Claude Code |

---

## 🎓 Education

**M.Sc. Data Science**, grade 1.9 (German scale, 1.0 = best)
IU International University of Applied Sciences, Berlin · Jul 2023 – Nov 2025
Thesis: *Enhancing Contextual Understanding in Low-Resource Languages Using Multilingual Transformers*

**B.Tech. Mechanical Engineering**
Biju Patnaik University of Technology, India · 2012 – 2016

---

## 🏆 Hackathons & Credentials

- **Open Agent Hackathon 2026 (GenAI.Works):** built Supplier Risk Investigator. [Verify certificate](https://hackathon.genai.works/verify/CERT-2026-ZFNQM)
- **Zetaris × SpaceXSI AI Data Harness Solution Developer:** verified credential. [Verify credential](https://www.zetaris.com/credentials/ztr-dhsd-3wy9b9)

---

## 📊 GitHub Statistics

![GitHub Stats](https://github-stats-extended.vercel.app/api?username=abhinandansamal&show_icons=true&theme=tokyonight&hide_border=true)

![Top Languages](https://github-stats-extended.vercel.app/api/top-langs/?username=abhinandansamal&layout=compact&theme=tokyonight&hide_border=true)

---

## 📫 Let's Connect

- 💼 **LinkedIn:** [abhinandan-samal](https://www.linkedin.com/in/abhinandan-samal/)
- 📊 **Portfolio:** [abhinandansamal](https://abhinandansamal.github.io/)
- 🤗 **Hugging Face:** [abhinandansamal](https://huggingface.co/abhinandansamal)
- 📧 **Email:** [abhinandan198@gmail.com](mailto:abhinandan198@gmail.com)

---

⭐ *Building reliable AI systems at the intersection of data engineering, machine learning and agentic AI.*
