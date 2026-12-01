# SIGNAL #9 selection · approved 1 December 2026, In the Know shortened after review

Theme: how distributed backends keep their promises when an AI agent acts on replicated data, Kafka restarts, or a JVM dependency changes underneath them.

## Architecture Debate

How fresh must an agent's data be before it acts? Transactional state versus Kafka projections and lakehouse or vector replicas. November 13 and 27 analyses provide the tension. State that measured production incidents caused by stale reads were not established. [Source](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/)

## Notes from the Trenches

Reddit's Kafka rolling restarts on Kubernetes. This is a first-party incident investigation with measured test runs, old pod IPs, JVM and NodeLocal DNS caching, and an explicitly incomplete mitigation. [Source](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

## Signal Over Noise

1. Akka 26.11. Removal of older deprecated APIs, dependency and migration consequences. [Source](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)
2. LLM4S 1.0.0. Seven stable modules for Scala agents and model providers; other modules retain lower stability. [Source](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/)
3. Kafka/JDK CVE-2026-114938. Check JDK and CPU exposure, patch or use documented temporary mitigation. Distinct from Reddit's DNS incident. [Source](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/)

## In the Know

- Akka Runtime 1.7.7 discards late model results after ledger failure or restart. [Source](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)
- Temporal Standalone Nexus Operations entered public preview on Nov 1. [Source](https://temporal.io/blog/standalone-nexus-operations)

The reader chose two short In the Know items after review. Akka Runtime 1.7.6 remains a researched candidate but is omitted from this issue to avoid repeating Akka three times.

## Resources

Tutorial: [OSCAR durable Java agent](https://temporal.io/blog/building-a-reliable-ai-agent-with-oscar). Article: [Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html). Repo: [Tickloom](https://github.com/unmeshjoshi/tickloom).

Pekko 2.0.0 excluded at the user's request. Firepool and Cerebras excluded for weak audience fit. Older Uber MCP Gateway and Kafka 4.4 releases are background.
