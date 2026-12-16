<img src="https://raw.githubusercontent.com/Harsh-ryUk/Harsh-ryUk/main/assets/profile-wave.svg" width="100%" alt="Harsh Kumar · Mathematics &amp; Computing · IIT (ISM) Dhanbad">

<p align="center">
  <strong>AI research · ML engineering · Forward-deployed engineering (FDE)</strong>
</p>

I build AI systems from the first benchmark to the operator dashboard. I test models on held-out data and measure how software behaves under load.

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp;·&nbsp; <a href="#skills">Skills</a> &nbsp;·&nbsp; <a href="#more-projects">More projects</a>
</p>

## Selected work

### 🛰️ [ORBIT](https://github.com/Harsh-ryUk/orbit) · AI incident response

ORBIT investigates service incidents, asks for approval before risky repairs, and checks telemetry for recovery.

<p align="center">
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
  <a href="https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/img/live_book.png"><img src="https://raw.githubusercontent.com/Harsh-ryUk/OptiTrade-Engine/main/docs/img/live_book.png" width="320" alt="OptiTrade terminal showing Coinbase BTC-USD bids and asks"></a>
</p>

> **25.33 → 10.29 µs** local p99 latency for Coinbase batch parsing and book updates on Apple M5, down **59.4%**. A warm Nasdaq replay reached **13.79 million messages/s** across 268.7 million messages, with zero capacity refusals or depth overflows for supported updates.

[Live viewer](https://github.com/Harsh-ryUk/OptiTrade-Engine#run-the-live-viewer) · [Latency test](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/LIVE_LATENCY.md) · [Nasdaq replay](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/NASDAQ_RERUN.md)

## Skills

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/python/python-original.svg" width="30" height="30" alt="Python" title="Python">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/pytorch/pytorch-original.svg" width="30" height="30" alt="PyTorch" title="PyTorch">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/fastapi/fastapi-original.svg" width="30" height="30" alt="FastAPI" title="FastAPI">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/typescript/typescript-original.svg" width="30" height="30" alt="TypeScript" title="TypeScript">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/docker/docker-original.svg" width="30" height="30" alt="Docker" title="Docker">&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/cplusplus/cplusplus-original.svg" width="30" height="30" alt="C++" title="C++">
</p>

**AI research**  
Held-out evaluation, baseline comparisons, error analysis, multilingual LLM evaluation, few-shot learning

**ML engineering**  
Python, PyTorch, Hugging Face Transformers, scikit-learn, OpenCV, YOLOv8, SegFormer, fine-tuning and profiling

**Agentic systems**  
LangGraph, retrieval-augmented generation (RAG), tool orchestration, human approvals and recovery verification

**Forward-deployed engineering**  
FastAPI, Next.js, TypeScript, PostgreSQL, Docker Compose, GitHub Actions, API integration, operator dashboards and release testing

**Systems and observability**  
C++20, CMake, OpenTelemetry, Prometheus, Loki, Tempo, protocol decoding and tail-latency optimization

**Data and analytics**  
SQL, Python, exploratory analysis, Power BI and Tableau

## More projects

<details>
<summary>Computer vision, NLP, and time-series work</summary>

- [PII Detection](https://github.com/Harsh-ryUk/PII) — Transformer token classification for sensitive entities in documents.
- [Facial Recognition](https://github.com/Harsh-ryUk/End-to-End-Facial-Recognition-Analysis-System-) — Real-time face recognition and low-light evaluation.
- [Rare Fungi Recognition](https://github.com/Harsh-ryUk/Fungi-Computer-Vision) — Few-shot image recognition.
- [Behaviour Detection](https://github.com/Harsh-ryUk/CMI-Detect-Behaviour-using-sensor-data) — Multi-sensor time-series classification.
- [Multilingual Chatbot Arena](https://github.com/Harsh-ryUk/WSDM-Cup-Multilingual-Chatbot-Arena) — Multilingual chatbot preference prediction.

</details>

<details>
<summary>Leadership and community</summary>

- Founded the IIT (ISM) Fashion Club, led a 30+ member core team, and organized 5+ events.
- Led hospitality at Srijan ’24, coordinating vendors and logistics for 6,000+ attendees.
- Led public relations and sponsorship outreach at Parakram ’24.
- Built a network of 200+ blood donors as a coordinator with Fast Forward India.

</details>
