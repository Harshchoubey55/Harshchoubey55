# Harsh Choubey

Python developer working on LLM agents, RAG and how to test them. B.Tech (Honours) in Computer Science and Engineering (AI and Machine Learning), Manipal University Jaipur, 2026. Before that, a six-month data analyst internship building Power BI dashboards for a hospital.

**Currently researching:** how to test LLM agents. That means golden question sets, injecting failures into the tools an agent calls, and measuring retrieval quality before trusting an answer.

[LinkedIn](https://www.linkedin.com/in/harsh-choubey-278060214/) · [Email](mailto:choubey.harsh.work@gmail.com)

## Projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/venn-dark.svg">
  <img alt="Venn diagram of the tech used across DocLens, Engineering Knowledge Platform, CertiScan and the capstone. Python is in all four; SQLAlchemy and pytest in three; FastAPI, Pydantic and LangGraph shared by DocLens and the Knowledge Platform; PostgreSQL and Docker shared by the Knowledge Platform and the capstone." src="assets/venn-light.svg" width="100%">
</picture>

**[Engineering Knowledge Platform](https://github.com/Harshchoubey55/eng-knowledge-platform)** (current)\
A question-answering and bug-triage assistant for hardware engineering teams, built on a synthetic chip-design document set. It answers from versioned documents with citations, and its LangGraph agents ask a person before any write action. Most of the work went into testing it: a golden question set, injected tool failures, prompt-injection checks and a regression gate that runs in CI.\
`Python` `LangGraph` `MCP` `FastAPI` `PostgreSQL + pgvector` `pytest`

**[DocLens](https://github.com/Harshchoubey55/doclens)**\
Turns receipt photos into structured data you can query in plain English. Compares three ways to extract the fields (fine-tuned LayoutLMv3, a QLoRA-tuned Qwen2.5-VL and Gemini) on the CORD-v2 receipts, and adds a LangGraph agent that answers questions with Text-to-SQL behind a read-only guard.\
`PyTorch` `Transformers` `QLoRA` `LangChain` `LangGraph` `FastAPI`

**[CertiScan](https://github.com/Harshchoubey55/certiscan)**\
Reads steel mill test certificates and checks each value against ASTM limits, the check buyers otherwise do by hand. YOLOv8 finds the tables, OCR reads them, and an ablation showed the errors came from OCR, not layout detection.\
`YOLOv8` `EasyOCR` `Tesseract` `Python` `Flask`

**[Consumer Behaviour Analysis](https://github.com/Harshchoubey55/Consumer-Behavior-Analysis)** (B.Tech capstone)\
Analytics for an online store: tracks shopper behaviour in real time, scores purchase intent and picks which on-page prompt to show, using Thompson Sampling. Events go through Redis Streams to Python analytics workers.\
`Next.js` `Node.js` `Redis Streams` `PostgreSQL` `Python`

**[Land Price Estimation](https://github.com/Harshchoubey55/Land-Price-Estimation-using-Spatial-Feature-Analysis)**\
Estimates land prices from distance to infrastructure, population density and other GIS features. The baseline is formula-based; the ML part is partly built, because historical land price data for India is scarce.\
`GeoPandas` `Rasterio` `scikit-learn`

**[Multilingual News Summarization](https://github.com/Harshchoubey55/Multilingual-News-Summarization-and-Headline-Generation-Using-Transformers)**\
Summarizes news articles and generates headlines with transformer models.\
`Hugging Face Transformers` `PyTorch`

**Satellite image segmentation** (ongoing, not yet public)\
Semantic segmentation of satellite images for land-use classification with U-Net, on limited compute.

### Team and coursework projects

- [SignLang.AI](https://github.com/Harshchoubey55/SignLang.AI): sign language recognition with computer vision (team project)
- [TrafficX](https://github.com/Harshchoubey55/TrafficX): traffic congestion detection by counting vehicles (team project)
- [Sentiment Analysis](https://github.com/Harshchoubey55/sentiment-analysis-HC55-college-assignment-): coursework

## Tools

<div align="center">

**Data Science & Analytics**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Machine Learning & AI**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**GIS & Spatial**

![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square&logo=python&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white)
![Rasterio](https://img.shields.io/badge/Rasterio-2d6a4f?style=flat-square&logo=python&logoColor=white)

**Visualization & Tools**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

**Currently Learning**

![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

## GitHub stats

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Harshchoubey55&theme=tokyonight&hide_border=true&stroke=00d4ff&ring=00d4ff&fire=7fff8c&currStreakLabel=00d4ff" width="49%"/>
<img src="https://github-readme-stats.vercel.app/api?username=Harshchoubey55&show_icons=true&theme=tokyonight&hide_border=true&title_color=00d4ff&icon_color=7fff8c&text_color=c8d6e5" width="49%"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Harshchoubey55&layout=compact&theme=tokyonight&hide_border=true&title_color=00d4ff&text_color=c8d6e5" width="42%"/>

</div>
