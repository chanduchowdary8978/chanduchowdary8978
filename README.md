<!-- GitHub profile README | Chandu Chowdary -->

<div align="center">

# Chandu Chowdary

### AI Engineer · Forward Deployed Engineer · ML Systems

**I build AI systems that connect models, data, software, and real-world workflows.**

Designing, integrating, evaluating, and optimizing intelligent applications — from LLM-powered products and retrieval systems to GPU-aware machine learning and distributed training.

[Portfolio](https://chanduchowdary8978.github.io/BonduChandu/) · [LinkedIn](https://www.linkedin.com/in/chandu-chowdary-bondu/) · [Email](mailto:chanduchowdary8978@gmail.com)

</div>

---

## About

I am a postgraduate student in **Mathematics and Computing at NIT Jalandhar**, with experience and project work spanning applied AI, machine learning, software engineering, and performance-oriented computing.

My work sits at the intersection of **AI engineering and systems engineering**. I enjoy taking a problem from its underlying requirements through data and model selection, application architecture, API and infrastructure integration, evaluation, and debugging.

I build with both the model layer and the surrounding system in mind:

- **AI application engineering:** LLM workflows, RAG pipelines, agents, multimodal interaction, model and tool integration.
- **Applied machine learning:** predictive modeling, feature engineering, calibration, uncertainty estimation, evaluation, and decision policies.
- **ML systems and infrastructure:** distributed-training experiments, communication-cost analysis, model serving, telemetry, and reproducible benchmarks.
- **Performance engineering:** C++20, CUDA, CPU/GPU execution, numerical algorithms, and workload-aware optimization.

I am particularly interested in roles where engineering does not stop at a model or a prototype — where the work involves understanding a real problem, integrating the right systems, shipping a usable solution, and improving it from measured behavior and feedback.

## What I bring to AI Engineer and FDE roles

| Capability | How I apply it |
|---|---|
| Problem-to-product execution | Translate a problem into a working pipeline or application, then validate the complete flow. |
| LLM and agent integration | Build retrieval, orchestration, tool-routing, provider fallback, and multimodal application workflows. |
| Backend and data integration | Connect APIs, relational databases, vector stores, object storage, and background processing. |
| Model quality and evaluation | Use appropriate metrics, validation, calibration, threshold selection, robustness checks, and error analysis. |
| Systems-level debugging | Investigate data, application, model, runtime, and performance issues across the stack. |
| Performance awareness | Reason about compute, memory, synchronization, CPU/GPU trade-offs, and execution overhead. |
| Technical communication | Document architecture, assumptions, limitations, experiments, and operational steps. |

## Selected engineering work

### AI applications, agents, and retrieval systems

**[ChanduRAGSearcher](https://github.com/chanduchowdary8978/ChanduRAGSearcher)**  
An end-to-end document-grounded RAG application built with **FastAPI, LangGraph, Qdrant Cloud, PostgreSQL, Amazon S3, and NVIDIA Nemotron**. Implements document upload and ingestion, extraction and chunking, embeddings, vector retrieval, tenant/owner/group filtering, conversation persistence, provider fallback, guardrails, audit records, and operational status. The ingestion pipeline currently uses FastAPI background tasks rather than a separate durable worker service.

**[Chandu MediGuide Agent](https://github.com/chanduchowdary8978/Chandu-MediGuide-Agent)**  
A multimodal assistant prototype combining **LangGraph, FastAPI, Pinecone, NVIDIA Nemotron, OpenAI, and Tavily**. Integrates PDF retrieval, web search, image observation, speech transcription, and text-to-speech in a single application workflow. It is an educational prototype, not a medical diagnostic system.

### Machine learning systems and optimization

**[Distributed Fraud Detection using LocalSGD](https://github.com/chanduchowdary8978/Distributed-Fraud-Detection-using-LocalSGD-PyTorch)**  
A PyTorch system that studies communication-efficient fraud-model training across five simulated data-center workers. Includes centralized and LocalSGD training, configurable synchronization intervals, network-topology and latency simulation, communication-cost analysis, experiment automation, system telemetry, FastAPI serving, and Docker. The workers and network are simulated; this is not a physical multi-node deployment.

**[AdaLocalSGD — Communication-Efficient Distributed Training](https://github.com/chanduchowdary8978/AdaLocalSGD-Communication-Efficient-Distributed-Training)**  
A research framework comparing fixed and adaptive Local SGD with federated optimization baselines across IID and Non-IID partitions. Supports CIFAR-10, CIFAR-100, TinyImageNet, ResNet models, multi-seed experiments, communication/timing telemetry, statistical comparisons, and reproducible result plots. Worker partitions run within one training process; communication rounds are algorithmic synchronization counts, not measured network traffic.

**[CppML](https://github.com/chanduchowdary8978/CppML)**  
A C++20 numerical computing and machine-learning library with **CPU and CUDA backends** and Python bindings through pybind11. Implements matrix/vector operations, batch-gradient-descent linear regression, Householder QR least-squares solving, a Jacobi-based pseudoinverse, and evaluation metrics. Includes CPU/CUDA and Scikit-learn benchmarks, tests, and workload-dependent backend comparisons.

### Applied ML, reliability, and decision systems

**[Performance-Aware Thermal Throttling Prediction](https://github.com/chanduchowdary8978/Performance-Aware-Thermal-Throttling-Prediction-using-System-Telemetry)**  
Uses HWiNFO system telemetry to predict CPU thermal throttling and CPU package temperature. Builds lag, rolling-window, and trend features to model delayed thermal behavior. The documented regression result is approximately **0.73 °C MAE** and **1.53 °C RMSE** on the reported test setup.

**[Uncertainty-Aware Cardiovascular Risk Decision System](https://github.com/chanduchowdary8978/Uncertainty-Aware-Cardiovascular-Risk-Decision-System)**  
An applied ML pipeline that goes beyond classification scores: probability calibration, bootstrap uncertainty estimation, cost-sensitive threshold selection, robustness checks, and risk-tier decision policies. The project reports an ROC-AUC of approximately 0.80 and documents dataset and modeling limitations.

**[Diabetes Risk Prediction](https://github.com/chanduchowdary8978/Diabetes-Risk-Prediction)**  
A structured-data ML pipeline covering class imbalance, feature engineering, Optuna tuning, PR-AUC-oriented evaluation, probability calibration, threshold selection, SHAP interpretation, subgroup analysis, and robustness checks. The reported XGBoost results are approximately 0.81 ROC-AUC and 0.44 PR-AUC.

### Mathematical foundations and optimization

**[Working on Gradients of ML](https://github.com/chanduchowdary8978/Working-On-Gradients-of-ML)**  
A notebook collection exploring optimization methods used in machine learning, including gradient descent variants, line search, constrained and proximal methods, Newton and quasi-Newton methods, and adaptive/variance-reduced optimizers.

**[Convex Optimization — Math Essentials for Linear Models](https://github.com/chanduchowdary8978/Convex-Optimization-Math-Essentials-for-Linear-Models)**  
Hands-on experiments with linear and logistic regression, batch and mini-batch gradient methods, regularization, polynomial features, and model evaluation. Includes comparisons across optimization approaches and analysis of underfitting and generalization.

## Experience and education

- **M.Tech, Mathematics and Computing — NIT Jalandhar** · 2025–2027 (expected)
- **Machine Learning Internship — ISRO, SDSC SHAR**
- **GATE 2026 — All India Rank 8074**

My academic background supports the mathematical side of machine learning, while my projects focus on translating those ideas into software, experiments, and end-to-end systems.

## Technical toolkit

| Area | Technologies and concepts |
|---|---|
| Programming | Python, C++20, C, SQL, R |
| AI and ML | PyTorch, scikit-learn, XGBoost, LightGBM, TensorFlow/Keras |
| LLM application engineering | LangChain, LangGraph, RAG, embeddings, vector retrieval, tool orchestration, multimodal workflows |
| Model evaluation | Cross-validation, PR-AUC, ROC-AUC, calibration, uncertainty, threshold optimization, SHAP, robustness analysis |
| Backend and APIs | FastAPI, REST APIs, Uvicorn |
| Data and storage | PostgreSQL, SQLite, Qdrant, Pinecone, Amazon S3 |
| Infrastructure | Docker, Docker Compose, Linux, Git, background processing |
| GPU and performance | CUDA, CPU/GPU benchmarking, numerical computing, profiling, execution trade-offs |
| ML systems | LocalSGD, federated optimization methods, synchronization analysis, telemetry, reproducible experiments |
| Optimization | Convex optimization, gradient methods, Newton methods, quasi-Newton methods, adaptive optimizers |

## Current interests

- Building dependable LLM applications and agentic workflows.
- Turning ambiguous operational or business requirements into integrated AI solutions.
- RAG quality, retrieval evaluation, access control, and observability.
- Model evaluation under uncertainty, imbalance, and distribution shift.
- Efficient training and inference across CPU and GPU systems.
- Distributed optimization and communication-performance trade-offs.

## Open to

**AI Engineer · Applied AI Engineer · LLM Engineer · Machine Learning Engineer · Forward Deployed Engineer · AI Solutions Engineer**

I am interested in teams that value end-to-end ownership: understanding the problem, working closely with users and engineers, integrating systems, measuring outcomes, and iterating toward a reliable solution.

---

<div align="center">

[Portfolio](https://chanduchowdary8978.github.io/BonduChandu/) · [LinkedIn](https://www.linkedin.com/in/chandu-chowdary-bondu/) · [Email](mailto:chanduchowdary8978@gmail.com)

*Applied AI · Systems thinking · Engineering execution*

</div>
