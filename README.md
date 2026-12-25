<!-- BONDU CHANDU | Engineering portfolio | Evidence-first profile -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=180&color=0:111827,50:1d4ed8,100:06b6d4&text=BONDU%20CHANDU&fontColor=ffffff&fontSize=42&fontAlignY=48&desc=AI%20ENGINEERING%20%7C%20ML%20SYSTEMS%20%7C%20FORWARD%20DEPLOYED%20ENGINEERING&descAlignY=72&descSize=13" width="100%" alt="BONDU CHANDU — AI Engineering, ML Systems and Forward Deployed Engineering"/>

<a href="https://www.linkedin.com/in/chandu-chowdary-bondu/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:chanduchowdary8978@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://chanduchowdary8978.github.io/Chandu_Portfolio/"><img src="https://img.shields.io/badge/Portfolio-Explore-111827?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>

# BONDU CHANDU

**AI ENGINEERING · APPLIED ML · LLM SYSTEMS · PERFORMANCE ENGINEERING**

*I build AI systems end to end — from data pipelines and model workflows to APIs, evaluation, and deployment.*

**M.Tech Mathematics & Computing · NIT Jalandhar · ISRO SDSC SHAR — ML Internship**

<table>
<tr>
<td align="center"><strong>AI APPLICATIONS</strong><br/>RAG · Agents · Multimodal workflows</td>
<td align="center"><strong>ML ENGINEERING</strong><br/>Training · Evaluation · Calibration</td>
<td align="center"><strong>SYSTEMS</strong><br/>FastAPI · C++20 · CUDA · Cloud</td>
</tr>
</table>

<a href="#selected-engineering-work">EXPLORE ENGINEERING WORK ↓</a>

</div>

---

## 01 / Engineering profile

**BONDU CHANDU** is an M.Tech student in Mathematics and Computing at **NIT Jalandhar** with an ML internship background at **ISRO — SDSC SHAR**. My work spans applied machine learning, LLM application engineering, backend systems, and performance-aware computing.

I am most interested in the complete engineering path:

**Understand the problem → design the system → integrate models and data → evaluate behavior → deploy → observe → improve.**

That is the overlap I am targeting across **AI Engineer** and **Forward Deployed Engineer (FDE)** roles.

| AI engineering | Forward deployed engineering |
|---|---|
| RAG, LLM workflows, agents and multimodal applications | Translate ambiguous requirements into technical workflows |
| Model selection, prompting, retrieval and evaluation | Integrate APIs, databases, cloud services and existing systems |
| FastAPI services and model-provider routing | Debug across data, application, model and infrastructure layers |
| Calibration, uncertainty and robustness analysis | Validate the solution with measurable behavior and clear trade-offs |

## 02 / Evidence, not adjectives

These are measured results documented in the linked repositories. They are project-specific benchmarks, not universal performance claims.

| Project | Evidence from the repository |
|---|---|
| **CppML — CUDA backend** | Up to **3.25×** CUDA speedup over CPU for the documented 8,192 × 32 workload; GPU is slower on small workloads because launch/transfer overhead dominates. |
| **CppML — QR least squares** | **13.63×** faster than the documented Scikit-learn comparison at 256 × 8; Scikit-learn is faster on larger tested matrices. |
| **AdaLocalSGD** | On CIFAR-10 / ResNet-18 / 4 simulated IID workers / 5 seeds: AdaLocalSGD used **435.4** mean communication rounds versus **1,960** for Local SGD K=5, with **84.374%** versus **84.594%** mean accuracy. |
| **Thermal prediction** | CPU temperature regression reports **0.73 °C MAE**, **1.53 °C RMSE**, and **R² ≈ 0.355** on the documented test setup. |
| **Cardiovascular risk modeling** | Reports approximately **0.80 ROC-AUC**, with calibration, bootstrap uncertainty and cost-sensitive decision analysis. |
| **Diabetes risk modeling** | Reports approximately **0.81 ROC-AUC** and **0.44 PR-AUC**, with imbalance-aware evaluation and threshold selection. |

<sub>Reproducibility matters: read each repository's README for dataset, split, hardware, simulation assumptions and limitations before comparing these numbers.</sub>

---

## 03 / Selected engineering work — architecture and implementation

The projects below are presented as engineering case studies: each connects a real implementation to its architecture, technical decisions, and available evidence. Start with the system diagram, inspect the repository, then review the reported results and limitations.

<a id="selected-engineering-work"></a>

### A. ChanduRAGSearcher — document intelligence system

**FastAPI · LangGraph · Qdrant · PostgreSQL · Amazon S3 · NVIDIA Nemotron**

A document-grounded RAG application with ingestion, retrieval, tenant-aware access filters, conversation persistence, provider fallback, guardrails and audit records.

```mermaid
flowchart LR
    U["User / Browser"] --> API["FastAPI"]
    API --> S3[("Amazon S3<br/>Original files")]
    API --> PG[("PostgreSQL<br/>Metadata / state")]
    S3 --> ING["Ingestion<br/>Extract → Chunk"]
    ING --> EMB["Embedding model"]
    EMB --> Q[("Qdrant<br/>Vector index")]
    U --> CHAT["Chat request"]
    CHAT --> G["LangGraph workflow"]
    G --> ACL["Tenant / owner / group filters"]
    ACL --> Q
    Q --> CTX["Retrieved context"]
    CTX --> LLM["NVIDIA Nemotron"]
    LLM -. "Provider failure" .-> FB["OpenAI fallback"]
    LLM --> OUT["Grounded answer"]
    FB --> OUT
    OUT --> U
    G <--> PG
```

**Engineering details**
- PDF, DOCX, TXT and Markdown ingestion.
- Presigned S3 uploads, extraction, chunking and embedding.
- Qdrant retrieval with tenant, owner and group filters.
- LangGraph orchestration, PostgreSQL conversation state and audit events.
- Primary/fallback model routing and deterministic guardrails.

**Implementation boundary:** ingestion currently runs through FastAPI background tasks, not a separate durable worker service.

[Repository and implementation](https://github.com/chanduchowdary8978/ChanduRAGSearcher)

### B. Chandu MediGuide Agent — multimodal agent workflow

**LangGraph · FastAPI · Pinecone · NVIDIA Nemotron · OpenAI · Tavily**

A prototype combining PDF retrieval, web search, image observation and voice interaction in one assistant workflow.

```mermaid
flowchart TD
    U["User"] --> UI["Web interface"]
    UI --> API["FastAPI"]
    API --> ROUTER["LangGraph router"]
    ROUTER --> PDF["PDF retrieval"]
    PDF --> VDB[("Pinecone")]
    ROUTER --> WEB["Tavily web search"]
    ROUTER --> IMG["Image observation"]
    ROUTER --> VOICE["Whisper transcription"]
    VDB --> CTX["Evidence/context"]
    WEB --> CTX
    IMG --> CTX
    VOICE --> ROUTER
    CTX --> GEN["Nemotron answer generation"]
    GEN -. "Fallback" .-> OA["OpenAI"]
    GEN --> RESP["Answer + sources"]
    OA --> RESP
    RESP --> UI
    UI --> TTS["Text-to-speech"]
```

[Repository and implementation](https://github.com/chanduchowdary8978/Chandu-MediGuide-Agent)

<sub>Educational assistant prototype only; not a medical diagnostic system.</sub>

### C. Distributed Fraud Detection — LocalSGD training system

**PyTorch · FastAPI · Docker · experiment automation · network simulation**

```mermaid
flowchart TD
    DATA["Payment dataset"] --> SPLIT["Partition into 5 simulated workers"]
    SPLIT --> W1["Worker 1"]
    SPLIT --> W2["Worker 2"]
    SPLIT --> W3["Worker 3"]
    SPLIT --> W4["Worker 4"]
    SPLIT --> W5["Worker 5"]
    W1 --> LOCAL["Local model updates"]
    W2 --> LOCAL
    W3 --> LOCAL
    W4 --> LOCAL
    W5 --> LOCAL
    LOCAL --> NET["Configurable synchronization<br/>and network simulation"]
    NET --> AGG["Coordinator / aggregation"]
    AGG --> MODEL["Updated global model"]
    MODEL --> SERVE["FastAPI prediction service"]
    SERVE --> CLIENT["Prediction client"]
    NET --> METRICS["Communication + system metrics"]
```

The project compares centralized training and LocalSGD with configurable synchronization intervals, network topologies, communication-cost analysis, experiment reports and Dockerized serving.

[Repository, experiments and API](https://github.com/chanduchowdary8978/Distributed-Fraud-Detection-using-LocalSGD-PyTorch)

<sub>Workers and network conditions are simulated in the project; this is not a physical multi-machine deployment.</sub>

### D. AdaLocalSGD — communication vs accuracy experiments

**PyTorch · Local SGD · FedAvg · FedProx · SCAFFOLD · FedNova**

The framework studies how synchronization policy changes the trade-off between model quality and communication rounds across IID and Non-IID partitions.

```mermaid
flowchart LR
    CFG["Experiment config"] --> DATA["Dataset + partition"]
    DATA --> WORKERS["Simulated workers"]
    WORKERS --> METHODS["SGD / LocalSGD / AdaLocalSGD<br/>FedAvg / FedProx / SCAFFOLD / FedNova"]
    METHODS --> TRAIN["Training runs<br/>multiple seeds"]
    TRAIN --> LOG["Accuracy / rounds / timing"]
    LOG --> STATS["Statistical analysis"]
    STATS --> PLOTS["Plots + CSV + reports"]
```

**Actual experiment artifacts from the repository:**

<div align="center">

**Method comparison — accuracy**

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_method_comparison_accuracy.png" width="88%" alt="AdaLocalSGD method comparison accuracy chart"/>

**Method comparison — communication rounds**

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_method_comparison_comm_rounds.png" width="88%" alt="AdaLocalSGD communication rounds chart"/>

**Scalability — IID and Non-IID**

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_scalability_speedup_iid.png" width="43%" alt="IID scalability speedup"/>
<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_scalability_efficiency_noniid.png" width="43%" alt="Non-IID scalability efficiency"/>

</div>

[Browse all plots](https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/tree/main/plots) · [Inspect result tables](https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/tree/main/results) · [Source code](https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training)

<sub>Important: workers are simulated inside one process. Communication rounds are algorithmic synchronization counts, not measured physical network traffic.</sub>

### E. CppML — C++20 numerical computing with CUDA

**C++20 · CUDA · CMake · Google Benchmark · pybind11**

```mermaid
flowchart TD
    API["C++20 public API"] --> OPS["Numerical operations"]
    OPS --> CPU["CPU backend"]
    OPS --> CUDA["CUDA backend"]
    OPS --> MODELS["ML models + solvers"]
    MODELS --> PY["Python bindings<br/>pybind11"]
    CPU --> BENCH["Benchmarks + tests"]
    CUDA --> BENCH
```

Implemented components include contiguous matrix/vector structures, matrix-vector operations, batch-gradient-descent linear regression, Householder QR least squares, a one-sided Jacobi pseudoinverse, metrics and CPU/CUDA/AUTO execution.

**Selected benchmark evidence**

| Workload | CPU | CUDA | CUDA speedup |
|---|---:|---:|---:|
| 2,048 × 16, 50 epochs | 5.188 ms | 2.831 ms | 1.83× |
| 4,096 × 32, 20 epochs | 7.054 ms | 2.328 ms | 3.03× |
| 8,192 × 32, 20 epochs | 14.284 ms | 4.394 ms | 3.25× |

The benchmark also shows why GPU acceleration is not automatic: for the smallest tested workloads, launch and transfer overhead can outweigh parallel execution benefits.

[Repository, source, tests and benchmark methodology](https://github.com/chanduchowdary8978/CppML)

### F. Applied ML — reliability and decision-making

**Uncertainty-aware cardiovascular risk**
- Probability calibration and Brier-score analysis.
- Bootstrap prediction uncertainty.
- Cost-sensitive threshold optimization.
- Robustness checks under noise and distribution shift.
- Decision policy includes a defer option for uncertain predictions.

[Code and reported results](https://github.com/chanduchowdary8978/Uncertainty-Aware-Cardiovascular-Risk-Decision-System)

**Diabetes risk prediction**
- Imbalance-aware modeling and PR-AUC evaluation.
- Optuna hyperparameter tuning.
- Platt/isotonic calibration and threshold selection.
- SHAP interpretation, subgroup checks and robustness analysis.

[Code and reported results](https://github.com/chanduchowdary8978/Diabetes-Risk-Prediction)

**Thermal throttling prediction**
- HWiNFO telemetry ingestion and schema alignment.
- Time lags, rolling windows and trend features.
- XGBoost classification for throttling and regression for CPU temperature.

[Code, notebook and reported metrics](https://github.com/chanduchowdary8978/Performance-Aware-Thermal-Throttling-Prediction-using-System-Telemetry)

---

## 04 / AI toolchain — tools used in real projects

These are not a generic list of tools I have heard of. Each group below is mapped to a project where it has a defined role in the implementation.

<div align="center">

<img src="https://img.shields.io/badge/NVIDIA_Nemotron-LLM%20%26%20Vision-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Nemotron"/>
<img src="https://img.shields.io/badge/OpenAI-Embeddings%20%26%20Audio-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
<img src="https://img.shields.io/badge/LangGraph-Agent%20Workflows-1C3C3C?style=for-the-badge" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Qdrant-Vector%20Search-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant"/>
<img src="https://img.shields.io/badge/Pinecone-Vector%20Database-000000?style=for-the-badge" alt="Pinecone"/>
<img src="https://img.shields.io/badge/Tavily-Web%20Search-4B6BFB?style=for-the-badge" alt="Tavily"/>
<img src="https://img.shields.io/badge/Amazon_S3-Object%20Storage-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3"/>
<img src="https://img.shields.io/badge/FastAPI-Serving-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/PyTorch-Model%20Training-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>

</div>

| Tool / platform | How it is used | Project |
|---|---|---|
| **NVIDIA Nemotron** | Primary LLM for grounded response generation; NVIDIA vision model for image observation | ChanduRAGSearcher; Chandu MediGuide Agent |
| **OpenAI API** | `text-embedding-3-small` embeddings, fallback chat generation, Whisper transcription and text-to-speech | ChanduRAGSearcher; Chandu MediGuide Agent |
| **LangGraph** | Stateful workflow orchestration, retrieval routing, generation and checkpointing | ChanduRAGSearcher; Chandu MediGuide Agent |
| **Qdrant Cloud** | Dense-vector indexing and similarity retrieval with tenant/owner/group filters | ChanduRAGSearcher |
| **Pinecone** | Medical-PDF vector index and semantic retrieval | Chandu MediGuide Agent |
| **Tavily** | Live web search when the medical-PDF retrieval path needs current or additional evidence | Chandu MediGuide Agent |
| **Amazon S3** | Original document storage with presigned upload flow | ChanduRAGSearcher |
| **PostgreSQL** | Document metadata, processing state, audit records, feedback and conversation history | ChanduRAGSearcher |
| **SQLite / LangGraph SqliteSaver** | Conversation-thread checkpoint persistence | Chandu MediGuide Agent |
| **FastAPI** | Application APIs, upload/chat endpoints, model serving and speech endpoints | RAGSearcher; MediGuide; Distributed Fraud Detection |
| **GlassFlow RIUS** | Optional workflow tracing integration; content capture disabled | ChanduRAGSearcher |
| **PyTorch** | Model training and LocalSGD experiment workflows | Distributed Fraud Detection; AdaLocalSGD |

### How the tools connect

```mermaid
flowchart LR
    USER["User / Documents"] --> API["FastAPI"]
    API --> ORCH["LangGraph"]
    ORCH --> RET["Retrieval"]
    RET --> Q["Qdrant / Pinecone"]
    RET --> EMB["OpenAI Embeddings"]
    ORCH --> SEARCH["Tavily Search"]
    ORCH --> LLM["NVIDIA Nemotron"]
    LLM -. "Fallback" .-> OA["OpenAI"]
    ORCH --> STATE["PostgreSQL / SQLite"]
    LLM --> ANSWER["Grounded response"]
    SEARCH --> ANSWER
    Q --> ANSWER
    EMB --> Q
    ANSWER --> USER
```

<sub>Tool names are shown only where they are documented in the corresponding project README. NVIDIA and OpenAI model identifiers are configurable; service availability depends on the configured API account and model access.</sub>

---

## 05 / Technical toolkit

<div align="center">

<img src="https://skillicons.dev/icons?i=python,cpp,c,pytorch,tensorflow,sklearn,fastapi,docker,linux,git,postgres,aws&perline=6" alt="Technology icons"/>

</div>

| Engineering area | Tools and concepts |
|---|---|
| AI / LLM applications | LangChain, LangGraph, RAG, embeddings, vector retrieval, tool orchestration, multimodal workflows |
| Machine learning | PyTorch, scikit-learn, XGBoost, LightGBM, TensorFlow/Keras |
| Evaluation | Cross-validation, ROC-AUC, PR-AUC, calibration, uncertainty, SHAP, robustness |
| Backend / integration | Python, FastAPI, REST APIs, PostgreSQL, SQLite |
| Data / cloud | Qdrant, Pinecone, Amazon S3 |
| Systems | C++20, CUDA, Docker, Linux, CMake, pybind11 |
| Optimization | Gradient methods, Newton and quasi-Newton methods, LocalSGD, federated optimization |

## 06 / More work

- [Working on Gradients of ML](https://github.com/chanduchowdary8978/Working-On-Gradients-of-ML) — notebook series on gradient, constrained, proximal, Newton, quasi-Newton and adaptive optimization methods.
- [Convex Optimization — Math Essentials for Linear Models](https://github.com/chanduchowdary8978/Convex-Optimization-Math-Essentials-for-Linear-Models) — optimization experiments for linear/logistic models, regularization and feature engineering.
- [Hyperparameter Optimization Playground](https://github.com/chanduchowdary8978/HyperParameter-Optimisation) — Streamlit interface for model selection, tuning and visualization.
- [LSTM Weather Prediction](https://github.com/chanduchowdary8978/LSTM-Weather-Prediction) — time-series forecasting with LSTM networks.

## 07 / Education

**M.Tech — Mathematics and Computing**  
National Institute of Technology, Jalandhar · 2025–2027 (expected)

**Machine Learning Internship**  
ISRO — SDSC SHAR

**GATE 2026**  
All India Rank: 8074

---

## 08 / Engineering approach

I optimize for systems that can be inspected, tested, and improved — not screenshots that only look convincing.

```mermaid
flowchart LR
    P["Problem framing"] --> D["Data + system design"]
    D --> B["Build + integrate"]
    B --> E["Evaluate + stress-test"]
    E --> S["Ship + observe"]
    S --> I["Iterate from evidence"]
    I --> D
```

| What I value | How it appears in my work |
|---|---|
| **Evidence over claims** | Benchmarks, experiment plots, metrics, source code and reproducible result files |
| **Engineering trade-offs** | CPU vs CUDA overhead, retrieval filters, provider fallback and deployment boundaries |
| **Reliable ML** | Calibration, uncertainty, class imbalance, robustness and threshold analysis |
| **End-to-end ownership** | Data ingestion, model workflows, APIs, storage, serving and observability |

---

<div align="center">

### BONDU CHANDU

**Building AI systems that work beyond the demo.**

**AI Engineer · Applied AI Engineer · LLM Engineer · ML Engineer · Forward Deployed Engineer**

[LinkedIn](https://www.linkedin.com/in/chandu-chowdary-bondu/) · [Portfolio](https://chanduchowdary8978.github.io/Chandu_Portfolio/) · [Email](mailto:chanduchowdary8978@gmail.com)

</div>
