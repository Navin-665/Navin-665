<h1 align="center">Hi, I'm Naveen 👋</h1>
<p align="center"><em>I build AI agents and the tests that tell me when to trust them.</em></p>

## 👨‍💻 About me

I'm an AI engineer in Bengaluru. I spend most of my time on the backend of agent systems, especially how they choose a tool, recover from a failed run, and hand a decision back to a person.

- **Chip design** · I’m exploring how an agent can read a timing or power report and choose the next experiment to improve power, performance, or area (PPA).
- **Agent evaluation** · I’m interested in a simple question about coding agents. Can an agent fix an old issue when it gets the original bug report and never sees the accepted patch?
- **Applied ML** · I like training compact models and measuring where they fail. Customer complaints turned out to be a good test bed for both routing accuracy and reply quality.

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-244C45?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-007C73?style=flat-square&logo=fastapi&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-AB1746?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-146C43?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-155CA8?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-374C9B?style=flat-square&logo=githubactions&logoColor=white)

## 🚀 Featured projects

| Project | What it does | A closer look |
| --- | --- | --- |
| [AI Service Desk](https://github.com/Navin-665/-AI-Service-Desk-Multi-Agent-Customer-Support-Automation-) | Routes e-commerce tickets through a LangGraph workflow that looks up policy and calls support tools. | Follow a ticket trace to see why the agent retried an answer or escalated it to a person. |
| [SentriFormer + SentriMail](https://github.com/Navin-665/sentriformer) | A compact Transformer trained from scratch routes complaints and drafts replies for human review. | Reached **73.7% routing accuracy** across 33 classes on a held-out test set. Always predicting the most common class scored 27.2%. |
| [ReliantRAG](https://github.com/Navin-665/ReliantRAG_AI_Reliability_and_Hallucination_Correction_Framework) | Breaks an LLM answer into factual claims, retrieves evidence, and attempts corrections. | The experiment notebook includes failed runs alongside the verification workflow. |
| [SickleCell-DSGAN](https://github.com/Navin-665/Sickle_cell_image_generation_and_classification) | Generates synthetic blood-cell images to balance a small training set for a ResNet18 classifier. | In the project experiment, sickle-cell recall rose from **45% to 80%** after augmentation. |
