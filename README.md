<!-- BONDU CHANDU | Cinematic, recruiter-first engineering portfolio -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:050816,35:101B3D,70:123B65,100:00B8A9&text=BONDU%20CHANDU&fontColor=FFFFFF&fontSize=58&fontAlignY=42&desc=AI%20ENGINEER%20%20%7C%20%20ML%20SYSTEMS%20%20%7C%20%20FDE&descSize=17&descAlignY=65" width="100%" alt="BONDU CHANDU — AI Engineer, ML Systems and Forward Deployed Engineering"/>

<a href="https://chanduchowdary8978.github.io/BonduChandu/"><img src="https://img.shields.io/badge/PORTFOLIO-ENTER-00B8A9?style=for-the-badge&labelColor=050816" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/chandu-chowdary-bondu/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&labelColor=050816" alt="LinkedIn"/></a>
<a href="mailto:chanduchowdary8978@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-EA4335?style=for-the-badge&labelColor=050816" alt="Email"/></a>

**BONDU CHANDU**  
*M.Tech Mathematics & Computing · NIT Jalandhar · ML Intern — ISRO SDSC SHAR*

</div>

---

<div align="center">

### I BUILD AI THAT CONNECTS MODELS TO REAL SYSTEMS.

**LLM applications** &nbsp;·&nbsp; **Agent workflows** &nbsp;·&nbsp; **Applied ML** &nbsp;·&nbsp; **C++ / CUDA**

</div>

## THE WORK — IN 10 SECONDS

<table>
<tr>
<td width="25%" align="center">
<h2>3.25×</h2>
<strong>CUDA SPEEDUP</strong><br/>
<sub>CppML · 8,192 × 32</sub>
</td>
<td width="25%" align="center">
<h2>13.63×</h2>
<strong>QR SOLVER SPEEDUP</strong><br/>
<sub>CppML · 256 × 8</sub>
</td>
<td width="25%" align="center">
<h2>435</h2>
<strong>MEAN SYNC ROUNDS</strong><br/>
<sub>AdaLocalSGD · 5 seeds</sub>
</td>
<td width="25%" align="center">
<h2>0.73°C</h2>
<strong>TEMPERATURE MAE</strong><br/>
<sub>Thermal prediction</sub>
</td>
</tr>
</table>

<sub>Project-specific measurements, not universal claims. Benchmarks and experimental assumptions are documented in the linked repositories.</sub>

## SELECTED BUILDS

<table>
<tr>
<td width="50%" valign="top">

### 01 — ChanduRAGSearcher
**DOCUMENT INTELLIGENCE · RAG**

<img src="https://img.shields.io/badge/LLM-NVIDIA%20Nemotron-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Nemotron"/> <img src="https://img.shields.io/badge/ORCHESTRATION-LangGraph-1C3C3C?style=flat-square" alt="LangGraph"/> <img src="https://img.shields.io/badge/VECTOR-Qdrant-DC244C?style=flat-square" alt="Qdrant"/>

Documents → embeddings → filtered retrieval → grounded answers.

**S3 · PostgreSQL · OpenAI Embeddings · FastAPI**

<a href="https://github.com/chanduchowdary8978/ChanduRAGSearcher">EXPLORE REPOSITORY ↗</a>

</td>
<td width="50%" valign="top">

### 02 — Chandu MediGuide Agent
**MULTIMODAL · TOOL-USING AI**

<img src="https://img.shields.io/badge/AGENTS-LangGraph-1C3C3C?style=flat-square" alt="LangGraph"/> <img src="https://img.shields.io/badge/SEARCH-Tavily-4B6BFB?style=flat-square" alt="Tavily"/> <img src="https://img.shields.io/badge/VECTOR-Pinecone-000000?style=flat-square" alt="Pinecone"/>

PDF knowledge + web search + image observation + voice.

**Nemotron Vision · Whisper · OpenAI TTS · FastAPI**

<a href="https://github.com/chanduchowdary8978/Chandu-MediGuide-Agent">EXPLORE REPOSITORY ↗</a>

<sub>Educational prototype, not a diagnostic system.</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 — CppML
**C++20 · NUMERICAL COMPUTING · CUDA**

<img src="https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20"/> <img src="https://img.shields.io/badge/GPU-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>

CPU/CUDA backends, linear regression, Householder QR, Jacobi pseudoinverse and Python bindings.

**Measured speedup up to 3.25×; GPU overhead wins only at suitable workload sizes.**

<a href="https://github.com/chanduchowdary8978/CppML">EXPLORE REPOSITORY ↗</a>

</td>
<td width="50%" valign="top">

### 04 — AdaLocalSGD
**DISTRIBUTED OPTIMIZATION · EXPERIMENTS**

<img src="https://img.shields.io/badge/FRAMEWORK-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/ANALYSIS-Statistical-7357C8?style=flat-square" alt="Statistical analysis"/>

Compares synchronization strategies across IID / Non-IID settings, with multi-seed evaluation and generated reports.

**435.4 vs 1,960 mean rounds** for AdaLocalSGD vs Local SGD K=5; accuracy was 84.374% vs 84.594%.

<a href="https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training">EXPLORE REPOSITORY ↗</a>

<sub>Four workers are simulated in one process; rounds are not physical network traffic.</sub>

</td>
</tr>
</table>

## PROOF, NOT DECORATION

**AdaLocalSGD — actual experiment outputs**

<div align="center">

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_method_comparison_accuracy.png" width="84%" alt="AdaLocalSGD method comparison accuracy"/>

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_method_comparison_comm_rounds.png" width="84%" alt="AdaLocalSGD communication rounds"/>

<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_scalability_speedup_iid.png" width="41%" alt="IID scalability speedup"/>
<img src="https://raw.githubusercontent.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/main/plots/pub_scalability_efficiency_noniid.png" width="41%" alt="Non-IID scalability efficiency"/>

</div>

<a href="https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/tree/main/plots">VIEW ALL EXPERIMENT PLOTS ↗</a> &nbsp;·&nbsp; <a href="https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training/tree/main/results">VIEW RAW RESULTS ↗</a>

## AI TOOLCHAIN

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,docker,aws,postgres,cpp,linux&perline=8" alt="Core engineering technologies"/>

<img src="https://img.shields.io/badge/NVIDIA-Nemotron%20%2F%20Vision-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Nemotron"/>
<img src="https://img.shields.io/badge/OpenAI-Embeddings%20%2F%20Whisper%20%2F%20TTS-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
<img src="https://img.shields.io/badge/LangGraph-Agent%20Orchestration-1C3C3C?style=for-the-badge" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Qdrant%20%2F%20Pinecone-Vector%20Search-DC244C?style=for-the-badge" alt="Vector databases"/>
<img src="https://img.shields.io/badge/Tavily-Web%20Search-4B6BFB?style=for-the-badge" alt="Tavily"/>
<img src="https://img.shields.io/badge/Amazon%20S3-Object%20Storage-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3"/>

</div>

<details>
<summary><strong>How the AI stack is used</strong></summary>

| Tool | Actual project role |
|---|---|
| NVIDIA Nemotron / Vision | Primary generation and image observation — RAGSearcher and MediGuide |
| OpenAI | Embeddings, fallback generation, Whisper transcription and TTS |
| LangGraph | Agent and retrieval workflow orchestration |
| Qdrant / Pinecone | Document and knowledge-base vector retrieval |
| Tavily | Web search and freshness routing in MediGuide |
| Amazon S3 / PostgreSQL | Document storage, metadata, audit and application state in RAGSearcher |
| GlassFlow RIUS | Optional tracing integration in RAGSearcher |
| PyTorch | Distributed fraud detection and AdaLocalSGD experiments |

</details>

## OTHER APPLIED ML WORK

| Project | Focus | Reported result |
|---|---|---:|
| [Thermal Throttling Prediction](https://github.com/chanduchowdary8978/Performance-Aware-Thermal-Throttling-Prediction-using-System-Telemetry) | Hardware telemetry · XGBoost · time-series features | **0.73 °C MAE** |
| [Cardiovascular Risk Decision System](https://github.com/chanduchowdary8978/Uncertainty-Aware-Cardiovascular-Risk-Decision-System) | Calibration · uncertainty · cost-sensitive decisions | **~0.80 ROC-AUC** |
| [Diabetes Risk Prediction](https://github.com/chanduchowdary8978/Diabetes-Risk-Prediction) | Imbalanced classification · calibration · SHAP | **~0.81 ROC-AUC** |
| [Distributed Fraud Detection](https://github.com/chanduchowdary8978/Distributed-Fraud-Detection-using-LocalSGD-PyTorch) | LocalSGD · network simulation · FastAPI · Docker | **5 simulated workers** |

## FOUNDATION

**M.Tech — Mathematics & Computing** · NIT Jalandhar · 2025–2027 (expected) · **Current CGPA: 7.96/10**  
**Machine Learning Internship** · ISRO — SDSC SHAR  
**GATE 2026** · AIR 8074

<details>
<summary><strong>More projects and technical interests</strong></summary>

- [Working on Gradients of ML](https://github.com/chanduchowdary8978/Working-On-Gradients-of-ML)
- [Convex Optimization — Math Essentials for Linear Models](https://github.com/chanduchowdary8978/Convex-Optimization-Math-Essentials-for-Linear-Models)
- [Hyperparameter Optimization Playground](https://github.com/chanduchowdary8978/HyperParameter-Optimisation)
- [LSTM Weather Prediction](https://github.com/chanduchowdary8978/LSTM-Weather-Prediction)

</details>

---

<div align="center">

### BONDU CHANDU

**AI Engineer · Applied AI · LLM Engineer · ML Engineer · Forward Deployed Engineer**

*From model workflows to production-minded systems.*

<a href="https://chanduchowdary8978.github.io/BonduChandu/"><img src="https://img.shields.io/badge/OPEN_PORTFOLIO-00B8A9?style=for-the-badge&labelColor=050816" alt="Open portfolio"/></a>

<a href="https://www.linkedin.com/in/chandu-chowdary-bondu/">LINKEDIN</a> &nbsp;·&nbsp; <a href="mailto:chanduchowdary8978@gmail.com">EMAIL</a> &nbsp;·&nbsp; <a href="https://github.com/chanduchowdary8978">GITHUB</a>

</div>

---

## Measurement notes

The headline numbers above refer to specific recorded experiment configurations, not universal performance guarantees. In CppML, the 3.25× CUDA figure and 13.63× small-matrix QR figure refer to the benchmark table in that repository. A separate profiled CUDA run recorded 3.624× for an 8,192 × 32, 20-epoch workload (13.795 ms CPU vs 3.806 ms CUDA); keep the two runs distinct rather than combining their timings. CUDA can be slower for small workloads because launch and transfer overhead dominate.

AdaLocalSGD's communication-round comparison comes from four simulated workers in one process; it is not a measurement of physical multi-node network traffic. Distributed Fraud Detection likewise models worker and network behavior in a single process, and the classification metrics shown for that project belong to its centralized baseline. Thermal regression metrics apply to the recorded telemetry test split only.

The linked project READMEs document each project's assumptions, evaluation protocol, limitations, and reproduction steps. Please consult those details before interpreting or comparing results.
