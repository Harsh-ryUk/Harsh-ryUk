# Harsh Kumar

**AI research · ML engineering · Forward-deployed engineering (FDE)**

Mathematics & Computing · IIT (ISM) Dhanbad

I build AI systems from evaluation to deployment. My work spans agentic incident response, computer vision, and low-latency systems, with reproducible benchmarks and demos people can run.

[Selected work](#selected-work) · [Skills](#skills) · [More projects](#more-projects)

---

## Selected work

### 🛰️ [ORBIT](https://github.com/Harsh-ryUk/orbit) · AI incident response

**80% → 95% first-pass root-cause accuracy** on 100 previously unrun simulator faults. Verified recoveries improved from **45/68 to 54/68** among fixable cases, with zero wrong, unauthorized, or duplicate actions across 54 dispatches in the updated simulator run.

Correlates logs, metrics, and traces, routes risky actions through human approval, and verifies recovery from telemetry.

<a href="https://github.com/Harsh-ryUk/orbit/blob/main/docs/screenshots/auth-viewer.jpg"><img src="https://raw.githubusercontent.com/Harsh-ryUk/orbit/main/docs/screenshots/auth-viewer.jpg" width="210" alt="ORBIT incident dashboard showing a rollback awaiting human approval"></a>

[Benchmark and replay instructions](https://github.com/Harsh-ryUk/orbit/blob/main/evaluation/reports/rca_transient_20261209/report.md) · [Dashboard](https://github.com/Harsh-ryUk/orbit#dashboard-nextjs)

### 🛣️ [RoadSense India](https://github.com/Harsh-ryUk/RoadSense-India) · Applied computer vision

**79.87% → 92.26% drivable-area IoU** on all 204 official IDD Lite validation images after fine-tuning SegFormer-B0. A separate Colab T4 video benchmark with an earlier checkpoint improved from **6.95 to 11.05 FPS** and reduced p95 latency from **207.14 to 132.35 ms**.

Combines road-user detection, drivable-area segmentation, and tracking in a video workbench for Indian road scenes.

<a href="https://github.com/Harsh-ryUk/RoadSense-India/blob/main/assets/demo/preview.jpg"><img src="https://raw.githubusercontent.com/Harsh-ryUk/RoadSense-India/main/assets/demo/preview.jpg" width="320" alt="RoadSense India demo showing drivable-area segmentation and tracked road users"></a>

[Recorded demo](https://github.com/Harsh-ryUk/RoadSense-India#see-it-in-action) · [Segmentation evidence](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/idd_lite_finetuned_20261004) · [Video benchmark](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/colab_t4_video_20261001)

### 📈 [OptiTrade](https://github.com/Harsh-ryUk/OptiTrade-Engine) · Low-latency systems

**25.33 → 10.29 µs p99 (−59.4%)** for local Coinbase batch parsing and order-book updates on Apple M5. A separate warm replay processed a **268.7 million-message** Nasdaq ITCH trading day at **13.79 million messages/s**, with zero capacity refusals or depth overflows for supported updates.

A C++20 engine for full-depth order books, market-data capture and replay, and simulated execution.

<a href="https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/img/live_book.png"><img src="https://raw.githubusercontent.com/Harsh-ryUk/OptiTrade-Engine/main/docs/img/live_book.png" width="320" alt="OptiTrade terminal showing Coinbase BTC-USD bids and asks"></a>

[Live viewer](https://github.com/Harsh-ryUk/OptiTrade-Engine#run-the-live-viewer) · [Latency methodology](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/LIVE_LATENCY.md) · [Nasdaq replay](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/NASDAQ_RERUN.md)

---

## Skills

<p>
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/python/python-original.svg" width="24" height="24" alt="Python" title="Python">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/pytorch/pytorch-original.svg" width="24" height="24" alt="PyTorch" title="PyTorch">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/fastapi/fastapi-original.svg" width="24" height="24" alt="FastAPI" title="FastAPI">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/typescript/typescript-original.svg" width="24" height="24" alt="TypeScript" title="TypeScript">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/docker/docker-original.svg" width="24" height="24" alt="Docker" title="Docker">
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/cplusplus/cplusplus-original.svg" width="24" height="24" alt="C++" title="C++">
</p>

- **AI research** — held-out evaluation, reproducible experiments, baseline comparisons, error analysis, multilingual LLM evaluation, and few-shot learning.
- **ML engineering** — Python, PyTorch, Hugging Face Transformers, scikit-learn, and OpenCV. Transformer fine-tuning, token classification, YOLOv8, SegFormer, and model profiling.
- **Agentic systems** — LangGraph, retrieval-augmented generation (RAG), tool orchestration, policy gates, human approvals, and telemetry-based verification.
- **Forward-deployed engineering** — FastAPI, Next.js, TypeScript, PostgreSQL, Docker Compose, and GitHub Actions. API integration, operator dashboards, and release acceptance testing.
- **Systems and observability** — C++20, CMake, OpenTelemetry, Prometheus, Loki, and Tempo. Protocol decoding, replay, profiling, and tail-latency optimization.
- **Data and analytics** — SQL, Python, exploratory analysis, and BI dashboards with Power BI and Tableau.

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
