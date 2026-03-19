<p align="center">
  <img src="https://colab.research.google.com/img/colab_favicon_256px.png" width="80" alt="Colab Logo" />
  <br />
  <strong>×</strong>
  <br />
  <img src="assets/mcp-logo.png" width="80" alt="MCP Logo" />
</p>

<h1 align="center">Colab MCP Recipes</h1>

<p align="center">
  <strong>One prompt → complete notebook on Google's free GPUs.</strong>
  <br />
  Give your AI agent superpowers: free GPU compute, Google ecosystem integration, and zero-setup Python — all through MCP.
  <br /><br />
  <em>106 ready-to-use recipes · Curated by <a href="https://linkedin.com/in/jangtrinh">Jang Trịnh</a></em>
</p>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/🚀_Quick_Start-3_Steps-2196F3?style=for-the-badge" alt="Quick Start" /></a>
  <a href="#-start-here--top-5-picks"><img src="https://img.shields.io/badge/⭐_Start_Here-Top_5-FF6F00?style=for-the-badge" alt="Start Here" /></a>
  <a href="#-full-recipe-catalog-106"><img src="https://img.shields.io/badge/📚_All_Recipes-106-4CAF50?style=for-the-badge" alt="106 Recipes" /></a>
</p>

<p align="center">
  <a href="https://github.com/jangtrinh/colab-mcp-recipes/stargazers"><img src="https://img.shields.io/github/stars/jangtrinh/colab-mcp-recipes?style=social" alt="Stars" /></a>
  <a href="https://github.com/jangtrinh/colab-mcp-recipes/network/members"><img src="https://img.shields.io/github/forks/jangtrinh/colab-mcp-recipes?style=social" alt="Forks" /></a>
  <a href="https://github.com/googlecolab/colab-mcp"><img src="https://img.shields.io/badge/Colab_MCP-Official-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" alt="Colab MCP" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4CAF50?style=flat-square" alt="License" /></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-Welcome-00C853?style=flat-square" alt="PRs Welcome" /></a>
</p>

---

## ⚡ Quick Start

**3 steps. Under 2 minutes.**

### 1. Install the MCP server

```bash
pip install uv
```

### 2. Add to your agent's MCP config

```json
{
  "mcpServers": {
    "colab-mcp": {
      "command": "uvx",
      "args": ["git+https://github.com/googlecolab/colab-mcp"],
      "timeout": 30000
    }
  }
}
```

> 📖 **Setup guides:** [Gemini CLI](setup/gemini-cli.md) · [Claude Code](setup/claude-code.md) · [Cursor / VS Code](setup/cursor.md)

### 3. Copy a recipe prompt and go!

Pick any recipe below, paste the prompt into your AI agent, and watch it build a full notebook on Google's cloud.

---

## ⭐ Start Here — Top 5 Picks

**Not sure where to begin?** These 5 recipes showcase the best of Colab MCP:

| | Recipe | Why this one |
|---|--------|-------------|
| 🔥 | **[CSV → Insights](recipes/data-analysis/csv-to-insights.md)** | Works instantly — upload any CSV, get a full analysis notebook |
| 🧠 | **[Run Llama 3](recipes/generative-ai/run-llama.md)** | Experience free GPU power: run a real LLM with one prompt |
| 🎨 | **[Stable Diffusion](recipes/generative-ai/stable-diffusion.md)** | Visual wow: generate images from text on Colab's GPU |
| 📊 | **[A/B Test Analysis](recipes/data-science/ab-test-analysis.md)** | Business-ready: statistical significance, power analysis, Bayesian |
| 🔗 | **[Colab → GitHub](recipes/multi-mcp/colab-to-github.md)** | Multi-MCP magic: train model → auto-commit results to repo |

---

## 🏗️ How It Works

```mermaid
graph LR
    A[You] -->|Prompt| B[AI Agent]
    B -->|MCP Protocol| C[Colab MCP Server]
    C -->|Creates & Runs| D[Google Colab Notebook]
    D -->|Free GPU/TPU| E[Results & Visualizations]
    
    style A fill:#4285F4,stroke:#333,color:#fff
    style B fill:#EA4335,stroke:#333,color:#fff
    style C fill:#FBBC04,stroke:#333,color:#000
    style D fill:#34A853,stroke:#333,color:#fff
    style E fill:#4285F4,stroke:#333,color:#fff
```

**Works with:** Gemini CLI · Claude Code · Cursor · VS Code Copilot · Any MCP-compatible client

---

## 🔥 Why Colab MCP?

| Without MCP | With Colab MCP |
|---|---|
| Copy-paste code between AI chat and Colab | Agent writes AND runs code directly |
| "Run this locally" = no GPU, OOM errors | **Free T4 GPU**, 12+ GB RAM, sandboxed |
| Results stuck in chat = lost | Persists in a shareable `.ipynb` notebook |
| One tool at a time | **Chain** Colab + GitHub + Sheets + Slack |

> 💡 **For hackers:** Colab MCP = `ssh` for the AI age. Your agent writes code, runs it on cloud GPUs, debugs it, and reports back — in one conversation. [Read the full deep-dive →](docs/why-colab-mcp.md)

---

## 📚 Full Recipe Catalog (106)

> Click a category to expand. Each recipe includes a copy-paste prompt template.

<details>
<summary><strong>🆓 Free GPU/TPU — Deep Learning & Training (13)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Quick Fine-tune](recipes/ml-training/quick-finetune.md) | 🟡 | Fine-tune a HuggingFace model with LoRA on free GPU |
| [Hyperparameter Sweep](recipes/ml-training/hyperparameter-sweep.md) | 🔴 | Automated Bayesian search with Optuna + GPU |
| [Model Comparison](recipes/ml-training/model-comparison.md) | 🟡 | Train & compare 3+ models side-by-side |
| [Image Classifier CNN](recipes/gpu-computing/image-classifier-cnn.md) | 🟡 | Build & train CNN from scratch on CIFAR/custom data |
| [Object Detection YOLO](recipes/gpu-computing/object-detection-yolo.md) | 🟡 | YOLOv8 detection, segmentation, and pose estimation |
| [Text Classification BERT](recipes/gpu-computing/text-classification-bert.md) | 🟡 | Fine-tune BERT for sentiment/spam/topic classification |
| [Sentiment Analysis](recipes/gpu-computing/sentiment-analysis.md) | 🟢 | Batch sentiment analysis on 10K+ texts in seconds |
| [Named Entity Recognition](recipes/gpu-computing/named-entity-recognition.md) | 🟡 | Extract people, orgs, dates from any text |
| [Speech-to-Text (Whisper)](recipes/gpu-computing/speech-to-text-whisper.md) | 🟢 | Transcribe audio/video with OpenAI Whisper large-v3 |
| [Text-to-Speech (Bark)](recipes/gpu-computing/text-to-speech.md) | 🟡 | Generate natural speech from text, multiple voices |
| [Music Generation](recipes/gpu-computing/music-generation.md) | 🟡 | Create original music from text with Meta MusicGen |
| [Video Classification](recipes/gpu-computing/video-classification.md) | 🔴 | Classify video content with VideoMAE transformers |
| [Pose Estimation](recipes/gpu-computing/pose-estimation.md) | 🟡 | Human body pose detection with MediaPipe |

</details>

<details>
<summary><strong>🆓 Free GPU/TPU — Generative AI & LLMs (14)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Run Llama 3](recipes/generative-ai/run-llama.md) | 🟡 | Run open-source LLMs on free GPU (4-bit quantized) |
| [Stable Diffusion](recipes/generative-ai/stable-diffusion.md) | 🟢 | Text-to-image generation with SDXL |
| [ControlNet](recipes/generative-ai/controlnet-image-gen.md) | 🔴 | Guided image generation with edge/depth/pose control |
| [Image Inpainting](recipes/generative-ai/image-inpainting.md) | 🟡 | Remove/replace objects, extend images with AI |
| [Style Transfer](recipes/generative-ai/style-transfer.md) | 🟡 | Apply artistic styles (Van Gogh, Monet) to photos |
| [Face Generation (StyleGAN)](recipes/generative-ai/face-generation-stylegan.md) | 🔴 | Generate and edit photorealistic faces |
| [Text Summarization](recipes/generative-ai/text-summarization.md) | 🟢 | Summarize long documents with BART/LLM |
| [Code Generation](recipes/generative-ai/code-generation.md) | 🟡 | Local code LLM for generation, explanation, bug fixing |
| [RAG Pipeline](recipes/generative-ai/rag-pipeline.md) | 🔴 | Chat with your documents — retrieval + local LLM |
| [Chatbot with Memory](recipes/generative-ai/chatbot-with-memory.md) | 🟡 | Conversational AI with context memory |
| [Vision-Language Model](recipes/generative-ai/vision-language-model.md) | 🔴 | Understand images + text (receipts, charts, UI) |
| [LoRA Merge & Serve](recipes/generative-ai/lora-merge-serve.md) | 🔴 | Merge adapters into base models, push to HuggingFace |
| [Quantize LLM (4-bit)](recipes/generative-ai/quantize-llm.md) | 🔴 | GPTQ/AWQ quantization — 75% size reduction |
| [Embedding Generator](recipes/generative-ai/embedding-generator.md) | 🟡 | Batch embeddings at 3000+ texts/sec on GPU |

</details>

<details>
<summary><strong>🆓 Free GPU/TPU — Computer Vision (8)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Image Segmentation (SAM)](recipes/cv/image-segmentation-sam.md) | 🟡 | Segment anything with Meta SAM |
| [OCR Pipeline](recipes/cv/ocr-pipeline.md) | 🟢 | Extract text from images (Tesseract + EasyOCR) |
| [Face Detection & Recognition](recipes/cv/face-detection-recognition.md) | 🟡 | Detect, verify, and analyze faces with DeepFace |
| [Image Super-Resolution](recipes/cv/image-super-resolution.md) | 🟡 | 4x upscaling with Real-ESRGAN |
| [Background Removal](recipes/cv/background-removal.md) | 🟢 | Remove backgrounds from product photos (rembg) |
| [Document Layout Analysis](recipes/cv/document-layout-analysis.md) | 🟡 | Detect tables, titles, figures in documents |
| [Medical Image Analysis](recipes/cv/medical-image-analysis.md) | 🔴 | X-ray classification with Grad-CAM explainability |
| [Satellite Classification](recipes/cv/satellite-classification.md) | 🔴 | Land-use classification from satellite imagery |

</details>

<details>
<summary><strong>📦 Pre-installed ML Ecosystem — Data Science (16)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [CSV → Insights](recipes/data-analysis/csv-to-insights.md) | 🟢 | Auto EDA, visualizations, and key insights |
| [API Data Pipeline](recipes/data-analysis/api-data-pipeline.md) | 🟡 | Fetch → clean → transform → visualize API data |
| [SQL → Dashboard](recipes/data-analysis/sql-to-dashboard.md) | 🟡 | SQL queries → pandas → interactive Plotly charts |
| [Time Series Forecasting](recipes/data-science/time-series-forecasting.md) | 🟡 | Prophet + ARIMA + confidence intervals |
| [Anomaly Detection](recipes/data-science/anomaly-detection.md) | 🟡 | Isolation Forest, LOF, autoencoders |
| [A/B Test Analysis](recipes/data-science/ab-test-analysis.md) | 🟡 | Statistical significance, power analysis, Bayesian |
| [Customer Segmentation](recipes/data-science/customer-segmentation.md) | 🟡 | RFM analysis + K-Means clustering |
| [Survival Analysis](recipes/data-science/survival-analysis.md) | 🔴 | Kaplan-Meier + Cox regression for churn prediction |
| [Causal Inference](recipes/data-science/causal-inference.md) | 🔴 | DoWhy causal analysis beyond correlation |
| [Geographic Visualization](recipes/data-science/geographic-visualization.md) | 🟡 | Interactive maps, choropleths, heatmaps (Folium) |
| [Network Graph Analysis](recipes/data-science/network-graph-analysis.md) | 🟡 | Community detection, PageRank, NetworkX |
| [Text Mining & Word Cloud](recipes/data-science/text-mining-wordcloud.md) | 🟢 | TF-IDF, topic modeling, keyword extraction |
| [Recommendation System](recipes/data-science/recommendation-system.md) | 🟡 | Collaborative + content-based + hybrid |
| [Market Basket Analysis](recipes/data-science/market-basket-analysis.md) | 🟡 | Apriori association rules for retail |
| [Interactive Dashboard](recipes/data-science/interactive-dashboard.md) | 🟡 | Plotly Dash served via ngrok |
| [Animated Chart](recipes/data-science/animated-chart.md) | 🟡 | Bar chart race, animated scatter plots |

</details>

<details>
<summary><strong>📦 Pre-installed Ecosystem — Visualization & Reporting (5)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Report Generator](recipes/automation/report-generator.md) | 🟢 | Auto-generate PDF/HTML reports from data |
| [Infographic Generator](recipes/data-science/infographic-generator.md) | 🟡 | Programmatic infographics for social media |
| [LaTeX Document Generator](recipes/data-science/latex-document-generator.md) | 🟡 | Academic papers and reports with pdflatex |
| [Presentation Slides](recipes/data-science/presentation-slides.md) | 🟡 | Auto-generate reveal.js HTML presentations |
| [Data Quality Check](recipes/automation/data-quality-check.md) | 🟡 | Validate completeness, consistency, anomalies |

</details>

<details>
<summary><strong>🔗 Google Ecosystem Integration (17)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Drive File Organizer](recipes/google-integration/drive-file-organizer.md) | 🟢 | Auto-sort, deduplicate, and report on Drive files |
| [Batch Image Processor](recipes/google-integration/batch-image-processor.md) | 🟡 | Resize, compress, watermark Drive photos at scale |
| [Drive Backup](recipes/google-integration/drive-backup.md) | 🟢 | Timestamped ZIP archives with versioning |
| [PDF Merger & Splitter](recipes/google-integration/pdf-merger-splitter.md) | 🟢 | Merge, split, rotate, watermark PDFs |
| [Media Format Converter](recipes/google-integration/media-format-converter.md) | 🟡 | Video/audio transcoding with ffmpeg |
| [Sheets → Analysis → Sheets](recipes/google-integration/sheets-analysis.md) | 🟢 | Pull from Sheets, analyze, write results back |
| [Form Responses Analyzer](recipes/google-integration/form-responses-analyzer.md) | 🟢 | Analyze Google Forms survey responses |
| [Sheets Dashboard Updater](recipes/google-integration/sheets-dashboard-updater.md) | 🟡 | Auto-update Sheets dashboards with computed KPIs |
| [Multi-Sheet Consolidator](recipes/google-integration/multi-sheet-consolidator.md) | 🟡 | Merge data from multiple Google Sheets |
| [BigQuery → ML Pipeline](recipes/google-integration/bigquery-ml-pipeline.md) | 🔴 | Train ML models on BigQuery warehouse data |
| [BigQuery Cost Analyzer](recipes/google-integration/bigquery-cost-analyzer.md) | 🟡 | Audit and optimize BigQuery spending |
| [BigQuery Public Datasets](recipes/google-integration/bigquery-public-datasets.md) | 🟢 | Explore 200+ free public datasets |
| [BigQuery → Dashboard](recipes/google-integration/bigquery-dashboard.md) | 🟡 | Interactive Plotly dashboards from BQ data |
| [Gemini API Playground](recipes/google-integration/gemini-api-playground.md) | 🟢 | Text, multimodal, code gen with Gemini API |
| [Vertex AI Deployment](recipes/google-integration/vertex-ai-deployment.md) | 🔴 | Deploy trained models to production endpoints |
| [Cloud Storage Data Lake](recipes/google-integration/cloud-storage-data-lake.md) | 🟡 | Query Parquet on GCS with DuckDB (no BQ cost!) |

</details>

<details>
<summary><strong>⚡ Zero-Setup Cloud Python (7)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Scheduled Scraper](recipes/automation/scheduled-scraper.md) | 🟡 | Cloud-based web scraper with Drive storage |
| [Email Automation](recipes/utility/email-automation.md) | 🟡 | Gmail API — send reports, parse inbox, extract data |
| [Price Tracker & Alert](recipes/utility/price-tracker.md) | 🟡 | Monitor product prices, alert on drops |
| [RSS Feed Aggregator](recipes/utility/rss-feed-aggregator.md) | 🟢 | Aggregate and summarize news feeds |
| [GitHub Repo Analyzer](recipes/utility/github-repo-analyzer.md) | 🟡 | Commit patterns, contributor stats, repo health |
| [QR Code Generator](recipes/utility/qr-code-generator.md) | 🟢 | Batch QR codes with custom colors and logos |
| [URL Health Checker](recipes/utility/url-health-checker.md) | 🟢 | Monitor uptime, response times, broken links |

</details>

<details>
<summary><strong>👥 Collaboration — Education (11)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Tutorial Generator](recipes/education/tutorial-generator.md) | 🟢 | Interactive coding tutorials on any topic |
| [Code Explainer](recipes/education/code-explainer.md) | 🟢 | Step-by-step visual code breakdowns |
| [Quiz Maker](recipes/education/quiz-maker.md) | 🟢 | Auto-graded coding quizzes with widgets |
| [Workshop Kit](recipes/education/workshop-kit.md) | 🟡 | Instructor + student notebooks for live workshops |
| [Algorithm Visualizer](recipes/education/algorithm-visualizer.md) | 🟡 | Animated sorting, searching, pathfinding |
| [Data Structures Playground](recipes/education/data-structures-playground.md) | 🟢 | Interactive trees, graphs, linked lists |
| [Math Visualizer](recipes/education/math-visualizer.md) | 🟡 | Calculus, linear algebra, statistics plots |
| [Interview Prep Kit](recipes/education/interview-prep.md) | 🟡 | 21 coding problems + timed mock interviews |
| [SQL Practice](recipes/education/sql-practice.md) | 🟢 | Auto-graded SQL exercises with SQLite |
| [Regex Tester](recipes/education/regex-tester.md) | 🟢 | Test, explain, and learn regex patterns |
| [Git Simulator](recipes/education/git-simulator.md) | 🟡 | Safe sandbox for learning Git workflows |

</details>

<details>
<summary><strong>👥 Collaboration — Research (5)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Paper Reproducer](recipes/research/paper-reproducer.md) | 🔴 | Reproduce ML paper results from scratch |
| [Literature Review](recipes/research/literature-review.md) | 🟡 | Automated survey with Semantic Scholar API |
| [Experiment Journal](recipes/research/experiment-journal.md) | 🟢 | Structured experiment tracking |
| [Dataset Card Generator](recipes/research/dataset-card-generator.md) | 🟢 | Auto-generate HuggingFace-style dataset docs |
| [ArXiv Summarizer](recipes/research/arxiv-summarizer.md) | 🟡 | Fetch and summarize papers by topic |

</details>

<details>
<summary><strong>🔒 Sandboxed Execution — Security & Data (6)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Synthetic Data Generator](recipes/security/synthetic-data-generator.md) | 🟡 | Realistic fake data for testing (Faker + SDV) |
| [PII Detector & Anonymizer](recipes/security/pii-detector.md) | 🟡 | Detect and mask personal information (Presidio) |
| [Log File Analyzer](recipes/security/log-file-analyzer.md) | 🟡 | Parse server logs, detect errors and attacks |
| [JWT Debugger](recipes/security/jwt-debugger.md) | 🟢 | Decode, validate, and test JWT tokens safely |
| [Dataset Deduplication](recipes/security/dataset-deduplication.md) | 🟡 | Fuzzy matching to find near-duplicate records |
| [Encryption Lab](recipes/security/data-encryption-lab.md) | 🟡 | AES, RSA, hashing — learn crypto hands-on |

</details>

<details>
<summary><strong>🔗 Multi-MCP Chains (5)</strong></summary>

| Recipe | Difficulty | Description |
|--------|-----------|-------------|
| [Colab → GitHub](recipes/multi-mcp/colab-to-github.md) | 🔴 | Train on GPU → commit model + metrics to repo |
| [Scrape → Analyze → Email](recipes/multi-mcp/scrape-analyze-report-email.md) | 🟡 | End-to-end data pipeline with email delivery |
| [BigQuery → Colab → Sheets](recipes/multi-mcp/bigquery-colab-sheets.md) | 🟡 | Enterprise data → ML predictions → Sheets dashboard |
| [GitHub Issues → Analysis](recipes/multi-mcp/github-issues-analysis.md) | 🟡 | Auto-analyze repo health from issue/PR data |
| [Slack Alert → Investigation](recipes/multi-mcp/slack-alert-investigation.md) | 🔴 | Alert-triggered automated incident investigation |

</details>

---

## 🧠 System Prompts

Supercharge your recipes with pre-built agent personas:

| Prompt | Best For | What It Does |
|--------|----------|-------------|
| [Data Analyst](prompts/system-prompts/data-analyst.md) | Data Science recipes | Thinks in pandas, asks clarifying questions about data |
| [ML Engineer](prompts/system-prompts/ml-engineer.md) | GPU/Training recipes | Optimizes for GPU memory, picks best architectures |
| [Researcher](prompts/system-prompts/researcher.md) | Research recipes | Structures experiments, cites papers, tracks results |
| [Educator](prompts/system-prompts/educator.md) | Education recipes | Explains concepts, adds interactive widgets, progressive difficulty |

> 💡 **Pro tip:** Combine a system prompt + a recipe for best results. Example: Use the ML Engineer prompt with the Quick Fine-tune recipe.

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- 📝 Recipe template and format guidelines
- ✅ Quality checklist for new recipes
- 🏷️ How to add new categories

**Every recipe should be something you'd star.** ⭐

---

## 📜 License

MIT © [Jang Trịnh](https://linkedin.com/in/jangtrinh)

---

<p align="center">
  <img src="assets/mcp-logo.png" width="40" alt="MCP" />
  <br /><br />
  <strong>If this helped you, give it a ⭐ — it helps others discover these recipes!</strong>
  <br /><br />
  <a href="https://linkedin.com/in/jangtrinh">LinkedIn</a> · 
  <a href="https://github.com/googlecolab/colab-mcp">Official Colab MCP</a> · 
  <a href="https://modelcontextprotocol.io">MCP Protocol</a>
  <br /><br />
  <sub>Made with 🧡 by <a href="https://linkedin.com/in/jangtrinh">Jang Trịnh</a> — Founder @ EaseUI · Ex-Head of Design @ Elfie</sub>
</p>
