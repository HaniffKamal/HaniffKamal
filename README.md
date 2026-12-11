<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=2F81F7&center=true&vCenter=true&width=680&lines=Hi%2C+I'm+Abdullah+Haniff+%F0%9F%91%8B;Research+Officer+%C2%B7+AI%2FML+Engineering;Model+training%2C+inference+%26+LLM+integration;Docker+%C2%B7+AWS+%C2%B7+Terraform+%C2%B7+MLOps" alt="Hi, I'm Abdullah Haniff. Research Officer, AI/ML Engineering. Model training, inference and LLM integration. Docker, AWS, Terraform, MLOps." />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-haniff--kamal-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/haniff-kamal)
[![Email](https://img.shields.io/badge/Email-haniffkamal.abd%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:haniffkamal.abd@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-View_online-2EA44F?style=for-the-badge&logo=githubpages&logoColor=white)](https://haniffkamal.github.io/haniff-kamal-resume/)

</div>

---

### 👨‍💻 About me

```python
class AbdullahHaniff:
    role     = "Research Officer · AI/ML Engineering"
    company  = "MIMOS Berhad"
    location = "Kuala Lumpur, Malaysia 🇲🇾"
    focus    = [
        "Model training & fine-tuning",
        "Inference & multi-model integration",
        "LLM engineering & RAG",
        "MLOps on Docker & AWS",
    ]

    def currently(self):
        return "Building on-premise speech + LLM systems and cloud-hosted RAG services."
```

### ⚡ Highlights

- 🎙️ Fine-tuned a pretrained **ASR model with LoRA**, cutting Malay word error rate from **17.5% to 8.1%** (54% relative).
- 🛡️ Integrated a fine-tuned **anti-spoofing model** reaching **~99% accuracy** and **sub-1% EER**.
- 🧠 Served a **quantised local LLM** with Pydantic-validated, hallucination-guarded outputs, fully on-premise.
- 🔗 Orchestrated **four ML models** across three services in one **FastAPI** pipeline (~4 s per ~6.6 s clip).
- 🐳 Packaged GPU models into multi-stage **CUDA Docker** images and a five-service **Docker Compose** stack.
- ☁️ Deployed a **RAG chatbot on AWS** with **Terraform**, **Ansible** and keyless **GitHub Actions** CI/CD.
- 🏗️ Built a **DevOps bootcamp capstone** on AWS: **Terraform** VPC, **Ansible over SSM** (port 22 never used), and **ECR** releases from **GitHub Actions** behind a Terraform plan gate.

<sub>Speech and LLM metrics are lab benchmarks from a TRL 4 research prototype.</sub>

<details>
<summary><b>🎙️ Speech AI & LLM integration at MIMOS</b> (click to expand)</summary>

<br>

- **Training:** LoRA fine-tuning (Unsloth + PEFT), a learning-rate sweep and a 10-epoch study, evaluated with bootstrap 95% confidence intervals.
- **Inference:** benchmarked five ASR systems and selected one at ~7.4% WER and ~20x real-time on ~4 GB VRAM, ~2.5x faster than the PyTorch baseline.
- **LLM engineering:** schema-first prompting with Pydantic, `temperature=0`, JSON repair and a few-shot fallback; low-confidence transcripts never reach the LLM.
- **Separation of concerns:** forensic verdicts stay rule-based on measured acoustic scores, so the LLM can't decide authenticity or invent numbers.
- **Delivery:** multi-stage CUDA images, health-gated Compose startup and offline image tarballs for air-gapped evaluation.

</details>

<details>
<summary><b>🤖 AI Chatbot Platform: architecture</b> (click to expand)</summary>

<br>

```mermaid
flowchart LR
    V(["Visitor / embedded iframe"]) -->|HTTPS| CF["Cloudflare Tunnel<br/>no inbound ports"]

    subgraph AWS["AWS VPC · provisioned with Terraform"]
        subgraph APP["App host"]
            NG["Nginx<br/>rate limiting"] --> API["FastAPI service"]
            API --> DB[("ChromaDB<br/>ONNX embeddings")]
        end
        subgraph MON["Monitoring host"]
            PR["Prometheus"] --> GF["Grafana"]
        end
        EB["EventBridge + Lambda<br/>nightly stop (FinOps)"]
    end

    CF --> NG
    API --> LLM{"LLM failover"}
    LLM -->|1| G["Hosted LLM · Groq"]
    LLM -->|2| O["Local LLM · Ollama"]
    LLM -->|3| FB["Safe fallback reply"]
    API -. metrics .-> PR
    GF -->|alerts| DC["Discord"]
    GH["GitHub Actions"] -->|"OIDC · SSM · Ansible"| APP
    EB -. "stops nightly" .-> APP
```

RAG with header-aware chunking and an 8-rule anti-hallucination prompt, Terraform-built two-host VPC, keyless CD (OIDC + SSM, zero inbound ports), and Prometheus/Grafana monitoring as code. **Live demo available on request** (the full stack deploys in about 5 minutes).

</details>

---

### 🧰 Tech stack

| Area | Tools |
| :--- | :--- |
| **AI / ML** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![PEFT/LoRA](https://img.shields.io/badge/PEFT%2FLoRA-555555?style=flat-square) |
| **LLM & APIs** | ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-6E40C9?style=flat-square) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) |
| **MLOps & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Cloud & IaC** | ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| **Observability** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **Security** | ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square) |

---

### 📌 Featured projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| 🤖 [**ai-chatbot-devops**](https://github.com/HaniffKamal/ai-chatbot-devops) | RAG chatbot microservice with 3-tier LLM failover, Terraform-built AWS infrastructure, keyless CI/CD and Grafana monitoring. Live demo on request. | `FastAPI` `ChromaDB` `Docker` `AWS` `Terraform` |
| 🏗️ [**devops-bootcamp-project**](https://github.com/HaniffKamal/devops-bootcamp-project) | DevOps bootcamp capstone: Terraform-built AWS VPC, Ansible over SSM, keyless GitHub Actions CI/CD to private ECR, and Prometheus/Grafana monitoring. [Docs](https://docs.haniffkamal.my) | `Terraform` `Ansible` `AWS` `Docker` `GitHub Actions` |
| 🧠 [**NLP_Analysis**](https://github.com/HaniffKamal/NLP_Analysis) | NLP behavioural-analysis pipeline for ASR transcripts: sentiment, emotion and intent classifiers feeding a deterministic rules engine. | `Python` `Transformers` |
| 📄 [**resume-as-code**](https://github.com/HaniffKamal/resume-as-code) | Version-controlled resumes: JSON validated in CI, then published as HTML and PDF on GitHub Pages (customised fork). | `GitHub Actions` `JSON Resume` |
| ⚙️ [**Virtual_Pneumatic_System**](https://github.com/HaniffKamal/Virtual_Pneumatic_System) | Final-year project: web-based pneumatic control simulator with PID control and live parameter tuning. | `Python` `Flask` `JavaScript` |

<details>
<summary><b>🎓 Education & certifications</b> (click to expand)</summary>

<br>

**Universiti Teknikal Malaysia Melaka (UTeM)**
- Bachelor of Computer Engineering (Hons.), 2022 – 2025: UTeM Entrepreneurship Award for the IQRA recitation-recognition project
- Diploma in Electronic Engineering, 2019 – 2022

**Certifications**
- Infratify DevOps Bootcamp 2026 (Cohort 2): certificate of completion · [final project](https://github.com/HaniffKamal/devops-bootcamp-project)
- CompTIA SecurityX (CASP+)
- Cisco Ethical Hacker
- ISC2 Certified in Cybersecurity (CC): training certificate of completion

</details>

---

### 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=HaniffKamal&theme=transparent&hide_border=true&ring=2F81F7&fire=FF9900&currStreakLabel=2F81F7" alt="GitHub streak stats for HaniffKamal" />

</div>

<div align="center">
<sub>Thanks for visiting · Feel free to reach out on LinkedIn or email!</sub>
</div>
