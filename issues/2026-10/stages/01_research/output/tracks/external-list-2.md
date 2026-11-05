# External shortlist #2 (pasted by Piotr 2026-11-04), to verify after the research agents finish

Not yet verified unless noted. Check P0, event date, freshness, overlap with #6/#7.

1. llm-d 1.0 (claimed 20 Oct): Kubernetes-native distributed inference over vLLM/SGLang. Multi-tenant QoS, zero-downtime ops (router HA, coordinated upgrades), agent-aware session/KV-cache routing, stable v1 config API. Check: release notes/GitHub tag date, what is GA vs experimental, independent benchmarks, production users.
2. LangChain4j 1.21.0 DecisionModel (2 Oct): **DUPLICATE of #7 Debate.** Only 1.23.0 (OllamaDecisionModel, ConfidenceCascadePlanner, "end of month") could be a follow-up line. Check the 1.22/1.23 release dates.
3. Databricks Real-Time Mode in Spark Declarative Pipelines GA (claimed 29 Oct): continuous processing, ForEach sinks (Redis, Lakebase), "200 ms p99 Kafka to online feature store" (vendor number, own architecture). Vendor product GA, not Apache Spark. Check: Databricks blog/docs date, whether real-time mode exists in OSS Spark (SPARK JIRA / Spark 4.x), the methodology for 200 ms.
4. Kafka 4.4.0 (claimed 22 Oct): 25 KIPs, 963 commits; KIP-1191 share-group DLQ (needs share.version=2), KIP-892 transactional state stores (off by default), KIP-1331 broker-side Streams topology, KIP-909 async DNS bootstrap (not Streams/Connect). Verify against the [ANNOUNCE] mail and release notes. (The Kafka/correctness agent is already covering 4.4.0.)
5. Kafka 4.3.2 (claimed 23 Oct): tiered storage size-retention data loss + time-index truncation data loss. **Time-index bug = KAFKA-20979, already #7 Trenches.** Only "the fix shipped" is new. Tiered-storage retention bug: check JIRA, may be new.
6. TornadoVM 8.0.0 / TC compiler (release 26 Oct, tech write-up claimed 27 Oct): already in brief signal #7; the JVM agent is covering it.
7. Scala 3.3.9 LTS (claimed 28 Oct): backport from 3.9.0, OpenCB 1500+ projects; 3.3.x support to Sep 2027, 3.9.x to Sep 2029+. Check scala-lang release post. Note: brief lists Scala 3.10 as released in October; reconcile both.
8. Oracle CPU 20 Oct: 55 Java SE patches, 49 remotely exploitable without auth; JDK 27.0.1/25.0.5/21.0.13/17.0.21. Already in brief (Theme A), JVM agent verifying.
9. Kafka community digest: Strimzi 1.3.0 (Kafka 4.2.2, cert-manager), Cruise Control 3.1.0 (first release after LinkedIn -> Linux Foundation), Kroxylicious 0.25. In the Know candidates at most; Cruise Control foundation move is the only one with a governance angle. Find which "community digest" this is (Kafka Monthly Digest?).
