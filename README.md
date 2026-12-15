<p align="center">
  <img src="assets/profile-banner.svg" alt="Md Naim — AI Systems Developer and Independent Researcher" width="100%">
</p>

<p align="center">
  <a href="https://aqlyra-ai.vercel.app/">Aqlyra · Live application</a> &nbsp; | &nbsp;
  <a href="https://github.com/naim-research-lab/research-portfolio">Research portfolio</a> &nbsp; | &nbsp;
  <a href="docs/engineering-evidence.md">Engineering evidence</a>
</p>

## About

I am an information engineering student at Tokyo Polytechnic University, Japan (expected graduation: March 2028), building and evaluating AI systems across application development, retrieval, inference infrastructure and machine learning.

My focus is **reliable, efficient AI systems**: from practical software and model integration to reproducible experiments, performance trade-offs and failure analysis.

## Selected engineering & research

| Project | Engineering focus | Evidence / status |
| :--- | :--- | :--- |
| **[Aqlyra](https://github.com/naim-munshi/aqlyra-rag-ai)** | Multilingual RAG, document Q&A, citations, full-stack AI | [Live beta](https://aqlyra-ai.vercel.app/) · [Evaluation](https://github.com/naim-munshi/aqlyra-rag-ai/pull/265) |
| **[Naim Research Lab](https://github.com/naim-research-lab/research-portfolio)** | Budget-aware multilingual retrieval, AI evaluation | [Research hub](https://github.com/naim-research-lab/research-portfolio) · Ongoing, unpublished |
| **[Metriqen](https://github.com/naim-munshi/metriqen-llm-serving-optimization)** | Go LLM serving gateway, streaming, admission control | [Case study](https://github.com/naim-munshi/metriqen-llm-serving-optimization/blob/main/docs/PORTFOLIO_CASE_STUDY.md) · Local prototype |
| **[CortexLite](https://github.com/naim-munshi/cortexlite-ai-engine)** | C/C++ inference, vector search, multithreading | [35-run benchmark](https://github.com/naim-munshi/cortexlite-ai-engine/blob/main/docs/results-macos.md) · Educational engine |
| **[IhsanVision.AI](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection)** | Visual anomaly detection, model serving | [PaDiM / PatchCore evaluation](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection/blob/main/docs/evaluation.md) · Prototype |
| **[Video Scene Search](https://github.com/naim-munshi/video-scene-search)** | CLIP, Whisper, FAISS, timestamped retrieval | [Engineering brief](https://github.com/naim-munshi/video-scene-search/blob/main/docs/RECRUITER_BRIEF.md) · Local prototype |

## Featured research — NRL-001

**Budget-Aware Multilingual Retrieval**

How can an AI retrieval system balance evidence quality and computational resources across English, Japanese and Bengali?

The project investigates multilingual model evaluation, controlled retrieval comparisons, operation accounting and failure analysis. Development experiments and metric audits are documented; confirmatory scientific validation remains outstanding.

[Research overview and technical work →](https://github.com/naim-research-lab/research-portfolio)

The original research repository is intentionally private to protect unpublished work, intellectual property, dataset rights and experimental integrity. The public hub shares a non-confidential research and engineering overview.

## Technical focus

| Domain | Technologies and methods |
| :--- | :--- |
| AI & ML | PyTorch, embeddings, RAG, CLIP, Whisper, anomaly detection |
| Systems & inference | Go, C11, C++17, concurrency, streaming, vector indexing |
| Application engineering | Python, FastAPI, TypeScript, React, Next.js |
| Data & infrastructure | PostgreSQL, pgvector, Redis, Docker, GitHub Actions |
| Evaluation & reliability | Retrieval metrics, controlled benchmarks, automated tests, failure analysis |

## Engineering evidence

- **Aqlyra:** documented synthetic retrieval comparisons and December 11 main-branch CI; application remains an engineering beta.
- **CortexLite:** 1.69× four-thread wall throughput on a small synthetic macOS workload, with increased per-operation latency (October 20).
- **Metriqen:** documented workload-dependent serving trade-offs; no proven causal speedup.
- **IhsanVision.AI:** reported MVTec AD bottle-category model evaluations; not generalized to production or other categories.

[Full evidence, dates, scope and limitations →](docs/engineering-evidence.md)

## 日本語 / Japanese introduction

東京工芸大学工学部工学科情報コースに在籍し、2028年3月卒業予定です。生成AI、多言語情報検索、LLMの推論基盤、画像認識などの個人開発・研究に取り組んでいます。実装だけでなく、性能評価、再現性、障害分析、セキュリティにも関心があります。

現在は、英語・日本語・ベンガル語を対象とした多言語情報検索の研究を進めています。未発表の研究内容を保護するため、研究本体は非公開とし、公開ポートフォリオで研究概要と技術的な取り組みを紹介しています。

[研究ポートフォリオ](https://github.com/naim-research-lab/research-portfolio) · [開発プロジェクト](https://github.com/naim-munshi?tab=repositories)

---

<sub>AI-assisted development and research workflows are used. Project-specific evidence and limitations are documented transparently. Portfolio documentation reviewed 15 December 2026; historical measurements retain their original dates.</sub>
