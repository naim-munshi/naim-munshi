# Md Naim

**AI Systems Engineer & Independent Researcher**  
RAG · LLM Serving · Multilingual Retrieval  
Tokyo Polytechnic University · Tokyo, Japan · Class of 2028

I build and evaluate AI systems with a focus on reliability, computational efficiency and practical applications.  
My work spans generative AI, inference infrastructure and multilingual retrieval research.

東京工芸大学工学部工学科情報コースに在籍し、2028年3月卒業予定です。生成AI・LLM推論基盤・多言語情報検索の開発と研究に取り組んでいます。  
信頼性と計算効率を重視したAIシステムの設計・実装・評価に関心があります。

[Live application](https://aqlyra-ai.vercel.app/) · [Research portfolio](https://github.com/naim-research-lab/research-portfolio) · [Engineering evidence](docs/engineering-evidence.md)

---

## Featured projects

| Project | Technical focus | Evidence |
| --- | --- | --- |
| **[Aqlyra](https://github.com/naim-munshi/aqlyra-rag-ai)** | Full-stack AI, hybrid RAG, source-grounded document Q&A | [Live beta](https://aqlyra-ai.vercel.app/) · [Architecture](https://github.com/naim-munshi/aqlyra-rag-ai/blob/main/docs/ARCHITECTURE.md) |
| **[Metriqen](https://github.com/naim-munshi/metriqen-llm-serving-optimization)** | Go inference gateway, streaming, admission control and cancellation | [LLM serving case study](https://github.com/naim-munshi/metriqen-llm-serving-optimization/blob/main/docs/PORTFOLIO_CASE_STUDY.md) |
| **[CortexLite](https://github.com/naim-munshi/cortexlite-ai-engine)** | C/C++ neural inference, INT8 weights, vector search and concurrency | [35-run macOS benchmark](https://github.com/naim-munshi/cortexlite-ai-engine/blob/main/docs/results-macos.md) |
| **[IhsanVision.AI](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection)** | Industrial visual anomaly detection with PaDiM and PatchCore | [Model evaluation](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection/blob/main/docs/evaluation.md) |
| **[Video Scene Search](https://github.com/naim-munshi/video-scene-search)** | Multimodal retrieval with CLIP, Whisper and FAISS | [Engineering brief](https://github.com/naim-munshi/video-scene-search/blob/main/docs/RECRUITER_BRIEF.md) |

## Research & innovation

### [Naim Research Lab — NRL-001](https://github.com/naim-research-lab/research-portfolio)

**Budget-Aware Multilingual Retrieval** · Ongoing independent research

Investigating how retrieval systems can balance evidence quality and computational resources across English, Japanese and Bengali. The work includes multilingual model experiments, controlled baseline comparisons, resource accounting and failure analysis.

[Research overview](https://github.com/naim-research-lab/research-portfolio/blob/main/projects/NRL-001/README.md) · [Technical evidence](https://github.com/naim-research-lab/research-portfolio/blob/main/projects/NRL-001/engineering-evidence.md)

The original research repository is intentionally private to protect unpublished work, intellectual property, data rights and experimental integrity. Only non-confidential material is public. Confirmatory scientific validation remains outstanding.

## Technical skills

| Domain | Technologies & methods |
| --- | --- |
| Programming | Python · Go · C11 · C++17 · TypeScript · JavaScript |
| AI & ML | PyTorch · RAG · embeddings · CLIP · Whisper · anomaly detection |
| Systems | LLM inference · vector search · concurrency · streaming APIs |
| Application & infrastructure | FastAPI · Next.js · React · PostgreSQL · pgvector · Redis · Docker · GitHub Actions |
| Evaluation | Retrieval metrics · controlled benchmarks · automated tests · failure analysis |

## Engineering evidence

- **Aqlyra:** synthetic offline retrieval experiment, Japanese queries against English-source documents: 7/20 to 12/20 after machine translation. Not end-to-end answer accuracy.
- **CortexLite:** 1.69× four-thread throughput on a small synthetic macOS workload (October 20, 2026), with increased per-operation latency.
- **Metriqen:** documented serving trade-offs; no established causal speedup.
- **IhsanVision.AI:** reported bottle-category model evaluations; not general industrial validation.

[Detailed evidence, source revisions, CI links and limitations →](docs/engineering-evidence.md)

Aqlyra is an engineering beta; the other featured engineering projects are local, educational or applied ML prototypes within their documented scope. CI success is not production certification.

## Links

[GitHub repositories](https://github.com/naim-munshi?tab=repositories) · [Naim Research Lab](https://github.com/naim-research-lab/research-portfolio) · [Aqlyra](https://aqlyra-ai.vercel.app/)

---

<sub>AI-assisted development and research workflows are used. Portfolio reviewed 15 December 2026; historical measurements retain their original dates.</sub>
