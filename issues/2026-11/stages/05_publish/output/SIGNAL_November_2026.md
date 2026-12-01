---
title: "SIGNAL November 2026: How Fresh Is Fresh Enough for an Agent, One Old IP in a Kafka Roll, and a JDK Check for This Week"
description: >-
  Check Kafka's JDK exposure this week, set how fresh AI agent reads must be, and see why Reddit's Kafka rolls hit old pod IPs. Plus Akka 26.11 and LLM4S 1.0.
excerpt: >-
  An AI agent checks a balance, a risk flag and an order history, and each answer may describe a different moment. This month: how fresh agent reads must be, why Reddit's Kafka brokers called old pod IPs, and a JDK flaw to check now. Plus Akka 26.11 and LLM4S 1.0.
authors:
  - piotr_borkowicz
date: '2026-12-01T09:00:00+01:00'
tags:
  - kafka
  - jvm
  - akka
  - scala
  - distributed-systems
  - ai-agents
draft: false
---

# SIGNAL: What matters in distributed systems

**November 2026 | Issue #9**

Welcome back. An AI agent checks an account balance, a risk flag and an order history. Each answer may describe a different moment. Before it approves a refund, which one does it trust?

---

## Inside this issue

- **Check this week: Kafka's JDK exposure.** The affected builds can run brokers, Connect, Streams and clients.
- **Agent data freshness.** Decide which reads need the last committed write.
- **Kafka rolling restarts.** Reddit's brokers kept calling old pod IPs.
- **Before upgrading: Akka and LLM4S.** Check Akka's migration points and LLM4S's narrow stability promise.

---

## The Architecture Debate: How Fresh Is Fresh Enough for an Agent?

**One agent, three answers.** The account database says a refund was issued. A Kafka-backed view has not caught up; a search index still shows the original order. Each system may be working as designed, but the agent needs one answer before it acts. [Kai Waehner maps the database, event log and analytical copies](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/).

**Keep the service boundaries.** The database commits a change, change data capture publishes it, and Kafka feeds search and analytics at each consumer's pace. New consumers can join without changing the payment service. The price is a lag window: an agent reading a projection may see a state the database has already changed.

**Bring the reads together.** A converged database can keep operational rows, vectors and analytics within one transactional boundary. A lakehouse can gather more data in one place, but replicated sources may still lag. [Waehner compares where each approach fits](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/).

**Match freshness to the action.** A recommendation can often use an older search result. A refund needs a check against the state that authorizes it. These sources lay out the architecture choices; they do not measure a production agent mistake caused by a stale projection.

**Scalac angle:** Set an acceptable age for each agent read. For payments, refunds and bookings, check authoritative state again in the service that commits the action.

---

## Notes from the Trenches: Nine Brokers, Three Controllers, One Old IP

**Rolling restarts interrupted writes.** After moving Kafka to Kubernetes and KRaft, [Reddit Engineering](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/) saw connectivity errors, consumer lag and partitions below `min.insync.replicas`. Topic settings amplified some failures: a few had only two replicas, while others required all three to stay in sync. Correcting those settings did not end the interruptions.

**The old IP stayed in the path.** A replacement pod kept its hostname but received a new address. Network traces showed brokers calling obsolete pod IPs. The JVM cached DNS answers, and Kubernetes NodeLocal DNSCache could also serve stale ones.

**One cache change helped.** Reddit disabled JVM DNS caching with `sun.net.inetaddr.ttl=0` and left the Kubernetes cache in place. The team repeated each roll type 20 times on Kafka 4.0.0 and Strimzi 0.49.1. Under-minimum-ISR episodes disappeared during broker rolls; controller rolls improved but still had episodes.

**The fix is incomplete.** NodeLocal DNSCache can still serve stale answers, and long segment recovery remains a separate issue. Reddit continues to investigate both.

**Scalac angle:** Treat a rolling restart as a failure test. Run it under load before production.

---

## Signal Over Noise: Three Changes to Act On

### 1. Check this week: Kafka's JDK exposure

**Inspect every Kafka JVM.** [Apache Kafka's advisory](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/) says CVE-2026-114938 can affect brokers, controllers, Connect workers, Streams apps and clients when both conditions hold: an affected JDK build and an x86-64 CPU with AVX-512 VBMI. Kafka itself needs no code change.

Check the JDK in each image and the host CPU. Upgrade affected deployments to a vendor-fixed JDK; Apache documents `-XX:-UseBASE64Intrinsics` as a temporary workaround. Java 8 and 11 are outside the affected set, and Java 8 does not recognize the flag.

### 2. Akka 26.11: check the exceptions before a rolling upgrade

**Rolling updates remain supported.** [Akka's release notes](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html) say its modules remain backward compatible with 25.10 apart from removed APIs and connectors. Core 2.11 removes APIs deprecated in 2.10 or earlier. Maven users should use the 26.11.1 BOM: 26.11.0 could resolve older Persistence R2DBC dependencies and prevent database connections on some Linux x86_64 deployments.

Scala 2.13 sbt projects need Scala 2.13.18. Persistence R2DBC 1.4 drops SQL Server support; Alpakka 11.0.0 removes the Pravega, IronMQ, Spring Web and Huawei Push Kit connectors. Check those exceptions against your dependencies before the roll.

### 3. LLM4S 1.0 freezes a small agent core

**Seven modules carry the 1.x compatibility promise.** [LLM4S 1.0.0](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/) covers `@Stable` APIs in its core, agent and five provider modules. Within `llm4s-agent`, that stable surface is limited to building and running agents, results, handoffs, run IDs, settings and attaching guardrails.

Graph runtime, checkpointers, human review and run queue remain Experimental; memory, MCP and RAG are Beta or Experimental. The release requires Scala 3 and JDK 21. Check the [API stability tier](https://llm4s.org/reference/compatibility-policy) before adding it to a service.

---

## In the Know

**[Akka Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)** fixes an autonomous-agent race: a late result from an earlier model call could disturb the current call after a ledger write failure or restart.

**[Temporal Standalone Nexus Operations](https://temporal.io/blog/standalone-nexus-operations)** entered public preview on 1 November. A Java service can call a durable operation without creating a caller workflow. Check preview API limits before adopting it.

---

## Top Resources

**Tutorial to try:** [Building a reliable AI agent with OSCAR](https://temporal.io/blog/building-a-reliable-ai-agent-with-oscar) builds a Java refund workflow with Stripe, a human approval pause and recovery after process restart. The marketplace is fictional; the code demonstrates the integration pattern.

**Article to read:** [Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html) shows how a Java implementation can control time, network and storage faults to replay a distributed failure.

**Repo to watch:** [Tickloom](https://github.com/unmeshjoshi/tickloom) contains the simulation code used by that article. Inspect the tests before applying the technique to your own protocol.

---

**What is SIGNAL?** A monthly, opinionated newsletter for JVM and Scala teams who run real distributed systems. Each issue has three sections: Architecture Debate, Notes from the Trenches, Signal Over Noise, and focuses only on changes and incidents that matter in production, not on hype or vendor marketing.

Scalac builds high-throughput systems in Scala, Java, and Rust; SIGNAL is the filter we wish we had when making our own architecture bets.

**Got a story for SIGNAL?** [Send it our way.](https://scalac.io/contact-us/) We read every submission.

## References

- [Kai Waehner, Kafka and the database as source of truth for AI agents](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/)
- [Kai Waehner, Where operational and analytical data for AI agents lives](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/)
- [Reddit Engineering, One More Nine: Kafka Availability During Rolling Restarts](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)
- [Apache Kafka, mitigating CVE-2026-114938 in Kafka deployments](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/)
- [Akka 26.11 release notes](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)
- [LLM4S 1.0 announcement](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/)
- [LLM4S compatibility policy](https://llm4s.org/reference/compatibility-policy)
- [Akka Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)
- [Temporal, Standalone Nexus Operations](https://temporal.io/blog/standalone-nexus-operations)
- [Loïc Ortola, Building a reliable AI agent with OSCAR](https://temporal.io/blog/building-a-reliable-ai-agent-with-oscar)
- [Unmesh Joshi, Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html)
- [Tickloom repository](https://github.com/unmeshjoshi/tickloom)
