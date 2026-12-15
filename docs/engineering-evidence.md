# Engineering evidence and project scope

**Portfolio reviewed: 15 December 2026 (JST).** This index distinguishes dated benchmark evidence from current repository status. It is not a fresh execution or independent audit.

## Aqlyra — AI knowledge and retrieval

Public engineering beta; separate frontend/backend release paths. Main source and deployment acceptance are distinct.

- [Architecture](https://github.com/naim-munshi/aqlyra-rag-ai/blob/main/docs/ARCHITECTURE.md)
- [Evaluation-only translation comparison](https://github.com/naim-munshi/aqlyra-rag-ai/pull/265): offline synthetic dense retrieval; Japanese queries against an English-source corpus improved from 7/20 to 12/20 after machine translation. On a separate mixed corpus, all three compared variants achieved 15/20 overall, while translation hurt Japanese-source retrieval. These are not end-to-end answer-quality measurements.
- [Release acceptance](https://github.com/naim-munshi/aqlyra-rag-ai/blob/main/docs/RELEASE_ACCEPTANCE.md) and [security testing](https://github.com/naim-munshi/aqlyra-rag-ai/blob/main/docs/SECURITY_TESTING.md): staged database isolation, authenticated acceptance and independent off-site recovery are not inferred from source CI.
- [Backend CI on December 11 main](https://github.com/naim-munshi/aqlyra-rag-ai/actions/runs/48732470380) and [current public readiness endpoint](https://aqlyra-ai.vercel.app/api/health). A readiness probe is not uptime certification.

## Naim Research Lab — NRL-001

[Public research portfolio](https://github.com/naim-research-lab/research-portfolio) · [Engineering evidence](https://github.com/naim-research-lab/research-portfolio/blob/main/projects/NRL-001/engineering-evidence.md)

Independent, ongoing multilingual retrieval research. The original research repository is intentionally private to protect unpublished work, intellectual property, data rights and experimental integrity. The public portfolio describes real development-stage evaluation and tooling, not confirmed superiority, production savings or a peer-reviewed publication.

## Metriqen — LLM serving

[Case study](https://github.com/naim-munshi/metriqen-llm-serving-optimization/blob/main/docs/PORTFOLIO_CASE_STUDY.md) · [Evidence and release limits](https://github.com/naim-munshi/metriqen-llm-serving-optimization/blob/main/docs/PORTFOLIO_CURRENT_STATUS.md) · [October 31 CI](https://github.com/naim-munshi/metriqen-llm-serving-optimization/actions/runs/41190048685)

Go inference gateway, streaming, cancellation, admission control and local experiments. Benchmark studies identify workload-dependent trade-offs; no causal serving speedup is established. Local prototype; portfolio v1.0 not released.

## CortexLite — native inference

[macOS benchmark](https://github.com/naim-munshi/cortexlite-ai-engine/blob/main/docs/results-macos.md) · [October 20 CI](https://github.com/naim-munshi/cortexlite-ai-engine/actions/runs/39409404218)

35 measured runs across seven configurations. On a small synthetic workload, four-thread throughput was 1.69× the one-thread baseline, with increased per-operation p95 latency. Weight-only INT8 reduced stored model parameter bytes by 37.3%, not total RAM. Graph Recall@10 was 95.2% at ef=64 on 1,000 synthetic vectors, with p95 slightly slower than exact search. Educational scope only.

## IhsanVision.AI — visual anomaly detection

[Evaluation and provenance](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection/blob/main/docs/evaluation.md) · [October 22 CI](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection/actions/runs/39825979515)

PaDiM and PatchCore evaluated on MVTec AD bottle using a documented disjoint validation/test split (67 remaining test images). Image AUROC was 0.9963 and 1.0000 respectively in reported runs; pixel-level F1 was materially lower. Not cross-category validation or a production inspection certification. Source artifacts do not independently reproduce all raw Kaggle evidence.

## Video Scene Search — multimodal retrieval

[Engineering brief](https://github.com/naim-munshi/video-scene-search/blob/main/docs/RECRUITER_BRIEF.md) · [October 28 CI](https://github.com/naim-munshi/video-scene-search/actions/runs/40652467288)

Local visual and speech search with timestamps. Historical three-video experiment and AI-assisted weak labels are exploratory. Fresh human-reviewed evaluation remains necessary.

## Reviewed source revisions

The default-branch heads below were read back on December 15, 2026. These identify the reviewed source, not the deployed version or a new benchmark.

| Project | Source revision | Last source commit (UTC date) |
| --- | --- | --- |
| Aqlyra | [82c9e786](https://github.com/naim-munshi/aqlyra-rag-ai/commit/82c9e786da0b06c417ccaeccaeba6ca87fcdac41) | 2026-12-11 |
| Metriqen | [6a8e7938](https://github.com/naim-munshi/metriqen-llm-serving-optimization/commit/6a8e7938f28edae8f8f2a00f9b4152e059b084f0) | 2026-10-31 |
| CortexLite | [14862213](https://github.com/naim-munshi/cortexlite-ai-engine/commit/148622137c85d725213ff472ab6a50899fada3e7) | 2026-10-20 |
| IhsanVision.AI | [f8f4b882](https://github.com/naim-munshi/ihsanvision-ai-industrial-anomaly-detection/commit/f8f4b882ceba2bc600c2b1ed5e161e531cb2b2bc) | 2026-10-22 |
| Video Scene Search | [ecfc8e95](https://github.com/naim-munshi/video-scene-search/commit/ecfc8e9554f1933732905fab5b191d4b9a482c3b) | 2026-10-28 |

## Earlier learning projects

- [CampusOS](https://github.com/naim-munshi/CampusOS): browser-based student productivity dashboard using HTML, CSS and JavaScript. Not an AI operating system.
- [AI Surveillance System](https://github.com/naim-munshi/ai-surveillance-system): early YOLOv8 project; the README describes detection and video analysis, but implementation and performance have not been verified in this portfolio review.
- Other public repositories include Python learning work and GitHub Classroom exercises; these are not featured engineering deliverables.

## Transparency

Projects use AI-assisted development and research workflows. Inspect source, reproducible commands, test artifacts, provenance and limitations in each repository. Historical measurements retain their original dates. No production certification or independent peer review is claimed from a green CI badge.

[Previous detailed profile snapshot (November 20)](https://github.com/naim-munshi/naim-munshi/blob/4560eb53/README.md)
