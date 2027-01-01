## Ippocratis Saltas, PhD

Senior ML & Data Scientist & Team Lead. I build, validate, and deploy ML systems on complex, noisy, real-world data — from foundation models and probabilistic inference to LLM agents and AI compliance auditing. 40+ papers, 4,000+ citations, 20+ researchers/interns supervised.

**What I do:** Modelling, time-series/images/text, anomaly detection, data analysis, uncertainty quantification, model validation, GenAI integration, and AI governance.

**Stack:** Python · PyTorch · TensorFlow · scikit-learn · Hugging Face · LangChain · CUDA/GPU/HPC · Docker · W&B · Git · CI/CD

---

### AI governance & compliance auditing

| Project | What it does | Links |
|---|---|---|
| **LLM CV-screener audit** | Matched-twin fairness testing across gender, age, nationality, plus accuracy and calibration. Found a 4.9σ age bias that the four-fifths rule missed. Reproducible notebook with auto-generated report. | [Code & Report](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/CV-screener_auditing) |
| **LLM agent validation (financial crime)** | Reusable framework testing accuracy, process compliance, forbidden actions, stability, and prompt injection. A larger model still missed 79% of alerts to escalate. | [Code & Report](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/agent_auditing) |
| **RAG system validation** | Search and model scored separately, unanswerable questions and prompt injection tested. A hidden instruction in a retrieved passage succeeded in 31% of attack runs. | [Code & Report](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/RAG_auditing) |
| **LLM alignment via LoRA fine-tuning** | Fine-tuning an open-weight model to refuse harmful prompts, with safety evaluation against EU AI Act Art. 9 and 15. Measures refusal rate, generalisation to unseen attacks, and side effects on normal performance. | [Code](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/LoRA-alignment) |
| **Threat-intelligence agent audit** | LangChain agent for security alert triage with MITRE ATT&CK mapping, tested under four attack types before deployment. Includes human-in-the-loop middleware for dangerous actions. | [Code](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/agent-threat-audit) |
| **Risk register & oversight checklist** | Auto-generated from audit findings: rated risks, controls, owners, and human-oversight checklist. | [Code](https://github.com/ippocratissaltas/AI-Act-Model-Evaluation/tree/main/governance) |

---

### Deep learning, foundation models

| Project | What it does | Links |
|---|---|---|
| **GraviBERT_Flow — Foundation-model capabilities for noisy time series** *(from scratch)* | One frozen encoder, multiple downstream heads: Bayesian parameter inference via normalising flows, signal detection, classification, and waveform denoising — all from the same pre-trained backbone. Replaces week-long MCMC with sub-minute inference. End-to-end pipeline from pretraining through evaluation to real-data deployment. Pre-trained weights on Hugging Face. | [Code](https://github.com/GraviBERT/GraviBERT_Flow) · [HF](https://huggingface.co/GraviBERTFlow/GraviBERTFlow) |
| **GraviBERT — Novel masked pretraining framework for noisy time series** *(from scratch)* | Self-supervised pre-trained transformer that learns universal structure from noisy time-series data. Up to 15× faster convergence and 47% lower error than training from scratch. Transfers zero-shot across detectors, noise conditions, and signal models without retraining. Published in Machine Learning: Science and Technology. | [Code](https://github.com/GraviBERT/GraviBERT) · [Paper](https://arxiv.org/abs/2512.21390) · [Zenodo](https://zenodo.org/records/18671949) |
| **Diffusion-based time-series denoiser** *(from scratch)* | Conditional UNet + DDIM scheduler for denoising noisy time series. Per-sample uncertainty, robust to non-Gaussian artefacts, transferable across noise distributions without retraining. | [Code](https://github.com/ippocratissaltas/Deep-diffusion-time-series-reconstruction) · [Zenodo](https://zenodo.org/records/24898624) |
| **GPU-accelerated Bayesian inference (CUDA)** (from scratch) | Open-source pipeline for large-scale probabilistic parameter estimation and forecasting. 70% runtime reduction. 2,500+ downloads. | [Code](https://github.com/ippocratissaltas/EMRI_MC) · [Paper](https://arxiv.org/abs/2311.17174) · [Zenodo](https://zenodo.org/records/14039556) |
| **Probabilistic DL for inverse problems** *(from scratch)* | Inferring hidden parameters from noisy tabular data with calibrated Bayesian uncertainty on every prediction. 4,000+ downloads. | [Code](https://github.com/ippocratissaltas/Deep-learning-inference-of-dense-EoS) · [Paper](https://arxiv.org/abs/2405.17908) · [Zenodo](https://zenodo.org/records/11216586) |
| **Anomaly detection in complex systems** *(from scratch)* | Deep CNN classifier for detecting anomaly patterns in 2D data. 95% precision, generalises to unseen data. | [Code](https://github.com/ippocratissaltas/Deep-classifier-for-chaos-and-order) · [Paper](https://arxiv.org/abs/2402.12359) · [Zenodo](https://zenodo.org/records/10602483) | 
| **Weather forecasting (GNN + RNN)** | Graph neural network on weather station networks, >95% temperature forecasting accuracy. Minimal RNN variant compared on the same task. | [GNN](https://github.com/ippocratissaltas/Weather_GNN) · [RNN](https://github.com/ippocratissaltas/minRNNs-for-weather-prediction) |
| **GAN for complex dynamical systems** | Generative model that learns and reconstructs phase spaces of complex dynamical systems. | [Code](https://github.com/ippocratissaltas/Generative-adversarial-network-for-complex-systems) |
| **Bayesian inference toolkit (JOSS)** *(from scratch)* | Open-source, peer-reviewed parameter estimation from noisy tabular data with joint multi-source analysis. | [Code](https://github.com/ippocratissaltas/MGMAMMPOST) · [Paper](https://arxiv.org/abs/2201.07194) · [Zenodo](https://zenodo.org/records/7515195)|

---

### LLM/RAG agents

| Project | What it does | Links |
|---|---|---|
| **RAG knowledge assistant** | Retrieval-augmented assistant for document search & summarisation with vector search and tool-use. Deployed internally to 20+ users. | [Code](https://github.com/ippocratissaltas/A-simple-chatbot-based-on-LLM-and-RAG-architecture-) |
| **arXiv research agent** | Tool-calling agent that searches and summarises arXiv papers on demand (Llama 3.3 70B). | [Code](https://github.com/ippocratissaltas/arxiv_agent) |

---

📄 [LinkedIn](https://linkedin.com/in/ippocratis-saltas) · 🎓 [Google Scholar](https://scholar.google.com/citations?user=NFX_0eYAAAAJ) · 40+ papers · 4,000+ citations

* Note: Repos migrated from a previous Github account.
