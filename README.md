<!-- ================= HEADER ================= -->
<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=32&duration=2800&pause=2000&color=A855F7&center=true&vCenter=true&width=940&lines=Hi+%F0%9F%91%8B%2C+I'm+Harsh+Kumar;AI+Engineer+%7C+Data+Scientist;Mathematics+%26+Computing+@+IIT+ISM+Dhanbad;Building+Production-Ready+AI+Systems;From+Research+to+Real-World+Impact" />
</div>

<!-- ================= BANNER ================= -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=200&section=header&text=Welcome%20to%20My%20AI%20Lab&fontSize=40&fontColor=fff&animation=fadeIn&fontAlignY=35" width="100%"/>
</div>

<!-- ================= ABOUT ================= -->
<div align="center">
  <h2>🚀 About Me</h2>
  <p>
    <img src="https://img.shields.io/badge/Education-IIT%20(ISM)%20Dhanbad-brightgreen?style=for-the-badge&logo=google-scholar&logoColor=white"/>
    <img src="https://img.shields.io/badge/Focus-AI%20%7C%20CV%20%7C%20NLP-blue?style=for-the-badge&logo=artificial-intelligence&logoColor=white"/>
    <img src="https://img.shields.io/badge/Mindset-Research%20%2B%20Production-orange?style=for-the-badge&logo=lightbulb&logoColor=white"/>
  </p>
</div>

---

## Featured Projects

### [ORBIT](https://github.com/Harsh-ryUk/orbit) · Incident investigation and recovery

ORBIT uses logs, metrics, traces, and deployment history to diagnose service incidents and verify recovery after policy-gated remediation.

- **80% → 95% first-pass root-cause accuracy** across 100 previously unrun simulator faults.
- **45/68 → 54/68 verified recoveries** among fixable simulator cases, with zero wrong, unauthorized, or duplicate actions across 54 dispatches in the updated run.

[Evaluation report and replay instructions](https://github.com/Harsh-ryUk/orbit/blob/main/evaluation/reports/rca_transient_20261209/report.md)

### [RoadSense India](https://github.com/Harsh-ryUk/RoadSense-India) · Computer vision for Indian roads

A video workbench that combines road-user detection, drivable-area segmentation, multi-object tracking, and simulation rules.

- **79.87% → 92.26% drivable-area IoU** on all 204 official IDD Lite validation images after fine-tuning SegFormer-B0.
- **6.95 → 11.05 FPS (+59.1%)** and **207.14 → 132.35 ms p95 latency (−36.1%)** in a separate end-to-end Colab T4 video benchmark using an earlier checkpoint.

[Recorded demo](https://github.com/Harsh-ryUk/RoadSense-India#see-it-in-action) · [Segmentation results](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/idd_lite_finetuned_20261004) · [Video benchmark](https://github.com/Harsh-ryUk/RoadSense-India/tree/main/benchmarks/colab_t4_video_20261001)

### [OptiTrade](https://github.com/Harsh-ryUk/OptiTrade-Engine) · C++20 market-data engine

OptiTrade maintains full-depth order books and supports live Coinbase market data, Nasdaq ITCH replay, and simulated execution.

- **25.33 → 10.29 µs p99 (−59.4%)** for local Coinbase batch parsing and order-book updates on Apple M5.
- **13.79 million messages/s** in a warm replay of a **268.7 million-message** Nasdaq ITCH trading day on Apple M5, with zero capacity refusals or depth overflows for supported updates.

[Live viewer demo](https://github.com/Harsh-ryUk/OptiTrade-Engine#run-the-live-viewer) · [Latency methodology](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/LIVE_LATENCY.md) · [Nasdaq replay results](https://github.com/Harsh-ryUk/OptiTrade-Engine/blob/main/docs/NASDAQ_RERUN.md)

---

### 🎯 What I Work On

<div align="center">

<table>
<tr>

<!-- AI Systems -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/QssGEmpkyEOhBCb7e1/giphy.gif" width="65"/>

<h3>🤖 AI Systems</h3>

Designing end-to-end ML systems that move from  
<b>research metrics → production deployment</b>,  
with a strong focus on performance, scalability, and reliability.

</td>

<!-- Computer Vision -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/L8K62iTDkzGX6/giphy.gif" width="65"/>

<h3>👁️ Computer Vision</h3>

Building real-time perception pipelines for  
<b>ADAS, facial analysis, and visual intelligence</b>,  
optimized for low latency and edge deployment.

</td>

<!-- LLMs / GenAI -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/l0HlQ7LRalQqdWfao/giphy.gif" width="65"/>

<h3>🧠 LLMs & GenAI</h3>

Working with <b>Transformers, LLM fine-tuning, and RAG pipelines</b>  
to build intelligent systems for text understanding, privacy,  
and decision automation.

</td>

<!-- Data Science -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/3oKIPEqDGUULpEU0aQ/giphy.gif" width="65"/>

<h3>📊 Data Science</h3>

Turning raw, messy data into  
<b>actionable insights and business impact</b>  
through analytics, statistics, and experimentation.

</td>

</tr>
</table>

</div>

---

<div align="center">
  <sub>
    My work prioritizes <b>deployability, interpretability, and real-world impact</b> — not just model scores.
  </sub>
</div>

### More Projects

<table align="center" width="100%">

<!-- ================= ROW 1 ================= -->
<tr>

<td width="50%" align="center" valign="top">

### 🔐 PII Classification  
**NLP • Transformers**

🧠 BERT-based entity detection  
📊 **F1 = 0.92**  
🔒 Privacy-focused NLP  

**Tech Stack**  
![BERT](https://img.shields.io/badge/BERT-indigo)
![Transformers](https://img.shields.io/badge/Transformers-violet)
![HuggingFace](https://img.shields.io/badge/HuggingFace-yellow)
![PyTorch](https://img.shields.io/badge/PyTorch-red)

[![Repo](https://img.shields.io/badge/VIEW_REPO-black?style=for-the-badge&logo=github)](https://github.com/Harsh-ryUk/PII)

</td>

<td width="50%" align="center" valign="top">

### 🧍 Facial Recognition  
**Real-Time Vision System**

🎯 **99% accuracy**  
🌙 **+15%** low-light improvement  
⚡ **< 50ms** inference  

**Tech Stack**  
![OpenCV](https://img.shields.io/badge/OpenCV-blue)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-purple)
![Python](https://img.shields.io/badge/Python-blue)

[![Repo](https://img.shields.io/badge/VIEW_REPO-black?style=for-the-badge&logo=github)](https://github.com/Harsh-ryUk/End-to-End-Facial-Recognition-Analysis-System-)

</td>

</tr>

<!-- ================= ROW 2 ================= -->
<tr>

<td width="33%" align="center" valign="top">

### 🍄 Rare Fungi Recognition  
**Few-Shot Learning • Vision**

📦 **20,000+ samples**  
📈 **Recall@5 = 0.55**  
🌍 Ecological AI use-case  

**Tech Stack**  
![Few--Shot](https://img.shields.io/badge/Few--Shot-green)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-red)

[![Repo](https://img.shields.io/badge/VIEW_REPO-black?style=for-the-badge&logo=github)](https://github.com/Harsh-ryUk/Fungi-Computer-Vision)

</td>

<td width="33%" align="center" valign="top">

### 🎯 Behaviour Detection  
**Sensor Fusion • Deep Learning**

📡 Multi-sensor time series  
🎯 **F1 = 0.82** (binary)  
📊 **Macro F1 = 0.79**  

**Tech Stack**  
![Time Series](https://img.shields.io/badge/Time_Series-cyan)
![Sensor Fusion](https://img.shields.io/badge/Sensor_Fusion-orange)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-purple)
![Python](https://img.shields.io/badge/Python-blue)

[![Repo](https://img.shields.io/badge/VIEW_REPO-black?style=for-the-badge&logo=github)](https://github.com/Harsh-ryUk/CMI-Detect-Behaviour-using-sensor-data)

</td>

<td width="33%" align="center" valign="top">

### 🌐 Multilingual Chatbot Arena  
**LLMs • NLP • Evaluation**

💬 Multi-language chatbot benchmarking  
🌍 Cross-lingual conversation handling  
📊 Comparative response evaluation  
🧠 Focus on LLM quality & robustness  

**Tech Stack**  
![LLMs](https://img.shields.io/badge/LLMs-purple)
![NLP](https://img.shields.io/badge/NLP-violet)
![Transformers](https://img.shields.io/badge/Transformers-blue)
![Python](https://img.shields.io/badge/Python-blue)

[![Repo](https://img.shields.io/badge/VIEW_REPO-black?style=for-the-badge&logo=github)](https://github.com/Harsh-ryUk/WSDM-Cup-Multilingual-Chatbot-Arena)

</td>

</tr>

</table>

---

<sub>
All projects emphasize <b>accuracy, latency, robustness, and real-world deployability</b>.
</sub>



### 🛠️ Tech Arsenal

<div align="center">

### 💻 Languages & Data Analytics
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-FFDE57?style=for-the-badge&logo=apachehadoop&logoColor=black)
![PowerBI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-005F9E?style=for-the-badge&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

---

### 🤖 Machine Learning & AI
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-0EA5E9?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-9333EA?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-2563EB?style=for-the-badge)
![Image Processing](https://img.shields.io/badge/Image%20Processing-16A34A?style=for-the-badge)
![Natural Language Processing](https://img.shields.io/badge/NLP-DB2777?style=for-the-badge)
![Transformers](https://img.shields.io/badge/Transformers-8B5CF6?style=for-the-badge)
![BERT](https://img.shields.io/badge/BERT-6366F1?style=for-the-badge)
![Vision Transformer](https://img.shields.io/badge/ViT-4F46E5?style=for-the-badge)
![GANs](https://img.shields.io/badge/GANs-DC2626?style=for-the-badge)
![Reinforcement Learning](https://img.shields.io/badge/Reinforcement%20Learning-F97316?style=for-the-badge)
![Regression](https://img.shields.io/badge/Regression-0284C7?style=for-the-badge)
![Classification](https://img.shields.io/badge/Classification-059669?style=for-the-badge)
![Clustering](https://img.shields.io/badge/Clustering-7C3AED?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative%20AI-EC4899?style=for-the-badge)

---

### 📚 Libraries & Frameworks
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-27338E?style=for-the-badge&logo=opencv&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-0F172A?style=for-the-badge)

---

### ⚙️ Tools & Platforms
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-111827?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask)
![Jupyter](https://img.shields.io/badge/Jupyter-FA8C16?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)

</div>


### 🌟 Leadership Highlights

<div align="center">

<table>
<tr>

<!-- Fashion Club -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/3o7aCTfyhYawdOXcFW/giphy.gif" width="65" alt="fashion"/>

<h3>👔 Fashion Leadership</h3>
<strong>Founder & Head<br>Fashion Club — IIT (ISM)</strong>

<p>
🧵Built the club from scratch<br>
👥Led a 30+ member core team<br>
👗Organized 5+ fashion events<br>
🎨Drove creative direction & branding
</p>

</td>

<!-- Hospitality -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/l0MYEqEzwMWFCg8rm/giphy.gif" width="65" alt="hospitality"/>

<h3>🎪 Hospitality Ops</h3>
<strong>Hospitality Head<br>Srijan’24</strong>

<p>
🏟️ Managed 6000+ attendees<br>
📦 Oversaw logistics & vendors<br>
📉 Reduced costs by 15%<br>
🤝 Coordinated large teams
</p>

</td>

<!-- PR -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/26AHONQ79FdWZhAI0/giphy.gif" width="65" alt="pr"/>

<h3>📢 Public Relations</h3>
<strong>PR Head<br>Parakram’24</strong>

<p>
📣 Led outreach & branding<br>
🤝 Secured 20% more partners<br>
💼 Handled sponsorships<br>
🌐 Expanded event visibility
</p>

</td>

<!-- Blood -->
<td align="center" width="25%">

<img src="https://media.giphy.com/media/1Bd7DmRvbhV5UPkoDw/giphy.gif" width="65" alt="blood"/>

<h3>🩸 Social Impact</h3>
<strong>Blood Coordinator<br>Fast Forward India</strong>

<p>
❤️Built 200+ donor network<br>
🚑Coordinated emergency drives<br>
📍Enabled rapid response<br>
🧠Structured life-critical ops
</p>

</td>

</tr>
</table>

</div>

---

<div align="center">
  <sub>
    Leadership for me is about <b>ownership, execution, and measurable impact</b> — not just titles.
  </sub>
</div>


---

<table align="center">
  <tr>
    <td align="center">
      <img 
        src="https://media.tenor.com/qJ5evVs-_uUAAAAC/coding.gif"
        width="420"
        alt="AI ML animation"
      />
    </td>
    <td align="center">
      <img 
        src="https://media1.tenor.com/m/QwynhrOhI3wAAAAd/levi-ackerman-beast-titan.gif"
        width="360"
        alt="Levi Ackerman"
      />
    </td>
  </tr>
</table>

---

⭐ **If you like my work, consider starring the repos**



