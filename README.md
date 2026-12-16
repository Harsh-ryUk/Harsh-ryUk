<img src="https://raw.githubusercontent.com/Harsh-ryUk/Harsh-ryUk/5ccf4b66c18da94b9ca6b6d61a1b550b5b172c40/assets/profile-wave.svg" width="100%" alt="Harsh Kumar · Mathematics &amp; Computing · IIT (ISM) Dhanbad">

<p align="center">
  <strong>AI &amp; LLM research · ML engineering · Forward-deployed engineering (FDE)</strong>
</p>

I evaluate multilingual chatbot responses and build AI agents for incident response. I also work on computer vision and low-latency systems.

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp;·&nbsp; <a href="#llm-evaluation--fine-tuning">LLMs</a> &nbsp;·&nbsp; <a href="#skills">Skills</a> &nbsp;·&nbsp; <a href="#more-projects">More projects</a>
</p>

## Selected work

### 🛰️ [ORBIT](https://github.com/Harsh-ryUk/orbit) · AI incident response

ORBIT investigates service incidents, asks for approval before risky repairs, and checks telemetry for recovery.

<p align="center">
  <img src="https://raw.githubusercontent.com/Harsh-ryUk/Harsh-ryUk/main/assets/incident-flow.svg" width="380" alt="ORBIT workflow for risky repairs — detect, diagnose, approve, verify"><br><br>
  <a href="https://github.com/Harsh-ryUk/orbit/blob/main/docs/screenshots/auth-viewer.jpg"><img src="https://raw.githubusercontent.com/Harsh-ryUk/orbit/main/docs/screenshots/auth-viewer.jpg" width="210" alt="ORBIT incident dashboard showing a rollback awaiting human approval"></a>
</p>

> **80% → 95%** first-pass root-cause accuracy on 100 simulated faults. Verified recoveries rose from **45/68 to 54/68**, with zero wrong, unauthorized, or duplicate actions in 54 dispatches.

[Benchmark & replay](https://github.com/Harsh-ryUk/orbit/blob/main/evaluation/reports/rca_transient_20261209/report.md) · [Dashboard](https://github.com/Harsh-ryUk/orbit#dashboard-nextjs)


---

### 🛣️ [RoadSense India](https://github.com/Harsh-ryUk/RoadSense-India) · Applied computer vision

RoadSense detects and tracks road users and maps drivable areas in Indian road footage.

<p align="center">
  <a href="https://github.com/Harsh-ryUk/RoadSense-India/blob/main/assets/demo/preview.jpg"><img src="https://raw.githubusercontent.com/Harsh-ryUk/RoadSense-India/main/assets/demo/preview.jpg" width="320" alt="RoadSense India demo showing drivable-area segmentation and tracked road users"></a>
</p>

> **79.87% → 92.26%** drivable-area IoU on 204 IDD Lite validation images after fine-tuning SegFormer-B0. In a separate T4 video test with an earlier checkpoint, throughput rose from **6.95 to 11.05 FPS** and p95 latency fell from **207.14 to 132.35 ms**.

[Recorded demo](https://github.com/Harsh-ryUk/RoadSense-India#see-it-in-action) · [Validation](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/idd_lite_finetuned_20261004) · [Video benchmark](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/colab_t4_video_20261001)


---

### 📈 [OptiTrade](https://github.com/Harsh-ryUk/OptiTrade-Engine) · Low-latency systems

This C++20 engine builds full-depth order books from live Coinbase data and replays Nasdaq trading sessions.

<p align="center">
  <a href="https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/img/live_book.gif"><img src="https://raw.githubusercontent.com/Harsh-ryUk/OptiTrade-Engine/main/docs/img/live_book.gif" width="320" alt="Recorded OptiTrade terminal showing Coinbase BTC-USD bids and asks"></a>
</p>

> **25.33 → 10.29 µs** local p99 latency for Coinbase batch parsing and book updates on Apple M5, down **59.4%**. A warm Nasdaq replay reached **13.79 million messages/s** across 268.7 million messages, with zero capacity refusals or depth overflows for supported updates.

[Live viewer](https://github.com/Harsh-ryUk/OptiTrade-Engine#run-the-live-viewer) · [Latency test](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/LIVE_LATENCY.md) · [Nasdaq replay](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/NASDAQ_RERUN.md)

## LLM evaluation & fine-tuning

I study how language models respond to changes in prompts, context, and task-specific training. My focus areas include **multilingual preference prediction**, **LLM fine-tuning**, and **agent evaluation**.

- **Prompt experiments** · I tested six ways of presenting remediation options to Laya across 12 simulated incidents, with and without a proposed diagnosis. [ORBIT experiment](https://github.com/Harsh-ryUk/orbit/blob/main/evaluation/reports/laya_prompt_ablation.md)
- **Human preferences** · Predicting which of two chatbot responses a user prefers across languages. [Multilingual Chatbot Arena](https://github.com/Harsh-ryUk/WSDM-Cup-Multilingual-Chatbot-Arena)
- **Transformer fine-tuning** · I fine-tuned SegFormer-B0 for road segmentation and compared it with a pretrained baseline on the same validation images. [Training and evaluation](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/idd_lite_finetuned_20261004)

## Skills

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/python/python-original.svg" width="28" height="28" alt="Python" title="Python">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/pytorch/pytorch-original.svg" width="28" height="28" alt="PyTorch" title="PyTorch">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/scikitlearn/scikitlearn-original.svg" width="28" height="28" alt="scikit-learn" title="scikit-learn">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/opencv/opencv-original.svg" width="28" height="28" alt="OpenCV" title="OpenCV">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/fastapi/fastapi-original.svg" width="28" height="28" alt="FastAPI" title="FastAPI">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/postgresql/postgresql-original.svg" width="28" height="28" alt="PostgreSQL" title="PostgreSQL"><br>
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/typescript/typescript-original.svg" width="28" height="28" alt="TypeScript" title="TypeScript">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/react/react-original.svg" width="28" height="28" alt="React" title="React">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/docker/docker-original.svg" width="28" height="28" alt="Docker" title="Docker">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/githubactions/githubactions-original.svg" width="28" height="28" alt="GitHub Actions" title="GitHub Actions">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/prometheus/prometheus-original.svg" width="28" height="28" alt="Prometheus" title="Prometheus">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/cplusplus/cplusplus-original.svg" width="28" height="28" alt="C++" title="C++">
</p>

**LLMs & applied AI**  
Prompt design, multilingual preference modeling, evaluation datasets, prompt ablations, retrieval-augmented generation (RAG), LangGraph and tool orchestration

**ML research & engineering**  
Python, PyTorch, Hugging Face Transformers, scikit-learn, token classification, few-shot learning, held-out evaluation and error analysis

**Computer vision**  
OpenCV, YOLOv8, SegFormer, semantic segmentation, object tracking, mixed-precision training and inference profiling

**Forward-deployed engineering**  
FastAPI, React, Next.js, TypeScript, PostgreSQL, Docker Compose, GitHub Actions, API integration, human approval workflows and release testing

**Systems & observability**  
C++20, CMake, OpenTelemetry, Prometheus, Loki, Tempo, distributed tracing, market-data replay and tail-latency optimization

**Data & analytics**  
SQL, exploratory analysis, Power BI and Tableau

## More projects

<details>
<summary>Computer vision, NLP, and time-series work</summary>

- [PII Detection](https://github.com/Harsh-ryUk/PII) — Transformer token classification for sensitive entities in documents.
- [Facial Recognition](https://github.com/Harsh-ryUk/End-to-End-Facial-Recognition-Analysis-System-) — Real-time face recognition and low-light evaluation.
- [Rare Fungi Recognition](https://github.com/Harsh-ryUk/Fungi-Computer-Vision) — Few-shot image recognition.
- [Behaviour Detection](https://github.com/Harsh-ryUk/CMI-Detect-Behaviour-using-sensor-data) — Multi-sensor time-series classification.

</details>

<details>
<summary>Leadership and community</summary>

- Founded the IIT (ISM) Fashion Club, led a 30+ member core team, and organized 5+ events.
- Led hospitality at Srijan ’24, coordinating vendors and logistics for 6,000+ attendees.
- Led public relations and sponsorship outreach at Parakram ’24.
- Built a network of 200+ blood donors as a coordinator with Fast Forward India.

</details>
