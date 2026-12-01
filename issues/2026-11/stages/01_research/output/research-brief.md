# SIGNAL #9 research brief

## §1 Issue metadata

Issue #9, November 2026. Target: early December. Theme: the state behind an agent's decision and the operational details that keep distributed backends available.

## §2 Source coverage

The five required roundups and supplementary sources were checked. See [source coverage](source-coverage.md). `/last30days` was used for HN/GitHub discovery; its targeted Akka/Kafka query yielded no usable November candidates. Reddit Engineering's report was found in the subsequent primary-source sweep.

## §3 Candidate register

Scores use the six 0–5 dimensions in `_config/research-brief-template.md` and are editorial judgments, not audience metrics. Community reaction was not used as technical evidence.

| Candidate / track | Freshness / event | Claim and hard evidence | Primary source and verification | Trade-off / reaction | Score / decision |
|---|---|---|---|---|---|
| Agent read freshness / agentic + Kafka | NEW_THIS_MONTH, Nov 13 and 27 analysis | Database, Kafka and analytical copies answer different freshness needs; no quantified incident established | [Architecture analysis](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/) and [comparison](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/); [Databricks product position](https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work) | More engines and lag versus one transactional boundary; no verified community dispute | 24/30 SELECT with evidence limitation |
| Reddit Kafka rolling restarts / Kafka | NEW_THIS_MONTH, November disclosure | Old pod IP connections during rolls; 20 broker and 20 controller tests | [First-party report](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/); method and limits in report | DNS cache change reduces failures, other failure paths remain; Reddit discussion is disclosure, not independent validation | 28/30 SELECT |
| Akka 26.11 / JVM | NEW_THIS_MONTH, Nov 20 | Removed APIs; BOM 26.11.1; Scala 2.13.18; R2DBC SQL Server support ends | [Release](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html); migration guide linked there | Upgrade fixes and new baseline versus migration work; no reaction used | 26/30 SELECT |
| LLM4S 1.0 / Scala-AI | NEW_THIS_MONTH, Nov 25 | Seven frozen modules; MiMa checks; other modules Beta/Experimental | [Release](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/); [policy](https://llm4s.org/reference/compatibility-policy) | Stable core API versus changing advanced integrations; no verified production reference | 24/30 SELECT |
| Kafka/JDK CVE / JVM-Kafka | NEW_THIS_MONTH, Nov 19 advisory | Exposure depends on affected JDK and AVX-512 VBMI CPU; fixed JDK or JVM flag | [Apache advisory](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/) | Patch rollout versus temporary intrinsic disablement; no reaction used | 25/30 SELECT |
| Akka late model result / agentic | NEW_THIS_MONTH, Nov 20 | Old result could disturb current call after ledger failure or restart | [Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html) | In the Know; mechanism detail limited | 21/30 CONTEXT |
| Akka timestamp eventing / JVM | NEW_THIS_MONTH, Nov 10 | Timestamp consumers could receive full entity history; offset reset behavior changed | [Runtime 1.7.6](https://doc.akka.io/reference/release-notes/runtime/1.7.6.html) | Important operator fix, but Akka already holds main signal | 21/30 CONTEXT |
| Temporal standalone Nexus / Java | NEW_THIS_MONTH for Nov 1 preview | Java client can call durable service without caller workflow | [Announcement](https://temporal.io/blog/standalone-nexus-operations); [Java docs](https://github.com/temporalio/documentation/blob/main/docs/develop/java/nexus/standalone-operations.mdx) | Less orchestration code versus preview API limitations | 20/30 CONTEXT |
| Pekko 2.0 / Scala-JVM | NEW_THIS_MONTH, Nov 5 | Java 17 minimum, drops Scala 2.12 and binary compatibility with 1.x | [Release](https://pekko.apache.org/docs/pekko/current/release-notes/releases-2.0.html) | Major upgrade work; excluded by user editorial choice | 23/30 REJECT |
| Firepool / infrastructure | NEW_THIS_MONTH, Nov 7 paper | Warm GPU pools speed short jobs | [Paper](https://arxiv.org/abs/2611.10832) | Weak transfer to Scalac backend readership | 17/30 REJECT |

## §4 Debate candidate

Agent-read freshness. The explicit systems-of-record plus Kafka argument and the converged operational engine argument are in [candidate debate](candidate-debate.md). The reader decision is per-read freshness. The missing public agent incident is disclosed in the draft.

## §5 Trenches candidate

Reddit's Kafka roll investigation. Symptoms, test environment, observed mitigation and remaining DNS/segment-recovery issues are in [candidate Trenches](candidate-trenches.md) and its first-party report.

## §6 Signal candidates

Akka 26.11, LLM4S 1.0, Kafka/JDK CVE. Each item states the change, operator consequence and action in [candidate signals](candidate-signals.md).

## §7 In the Know candidates

Akka late model result, Akka timestamp eventing, Temporal standalone Nexus preview. These do not repeat the mechanism of the selected Debate or Reddit incident.

## §8 Top resources

Java OSCAR tutorial, deterministic simulation article, Tickloom repo. See [resource research](candidate-resources.md).

## §9 Rejected and skipped

Pekko excluded by the user's editorial choice. Older Uber and October Kafka releases are background. GPU inference infrastructure is outside this issue's reader decision. See [skipped](skipped.md).

## §10 Image list

Two original illustration prompts are in `../../03_draft/output/images.md`. No hero cover selected. Alt text will describe the database-to-projection lag and the stale pod IP path.

## §11 Open fact-check questions

- Verify Reddit disclosure date from the original publication metadata rather than relative Reddit timestamps.
- Confirm whether the Databricks product source gives a concrete freshness guarantee; avoid claiming one if it does not.
- In review, recheck current vendor JDK fix builds for CVE-2026-114938 before publication.
