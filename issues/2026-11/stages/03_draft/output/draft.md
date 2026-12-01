# SIGNAL: What matters in distributed systems

**November 2026 | Issue #9**

Welcome back. An AI agent can check an account balance, read a risk flag and search a customer's history. Each answer may describe a different moment. Before the agent approves a refund, which one does it trust?

**Also:** [Reddit found why routine Kafka restarts interrupted writes](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/). [Akka 26.11](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html) changes the upgrade path, and [LLM4S 1.0](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/) draws a new stability boundary for Scala agents.

---

## Today's Brief

- **[How fresh must an agent's data be before it acts?](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/)** Decide which reads need the last committed write and which can tolerate replication lag.
- **[Reddit's Kafka brokers kept calling old pod IPs.](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)** Rolling restarts exposed JVM and Kubernetes DNS caching.
- **[Akka 26.11 removes deprecated APIs.](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)** Check dependencies, Scala version and BOM before upgrading.
- **[LLM4S 1.0 draws a stability boundary for Scala agents.](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/)** Seven modules now carry its compatibility promise.
- **[Kafka deployments need a JDK exposure check.](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/)** A November advisory covers brokers, Connect, Streams and clients.
- **[A restarted Akka agent could receive an old model result.](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)** Runtime 1.7.7 fixes the race.
- **[Deterministic simulation makes rare distributed failures repeatable.](https://martinfowler.com/articles/deterministic-simulation-testing.html)** A Java article and repository show the method.

---

## The Architecture Debate: How Fresh Is Fresh Enough for an Agent?

**One agent, three possible answers.** Suppose the account database says a refund was issued, while a Kafka-backed view has not caught up and a search index still shows the original order. Each system may be behaving as designed. The agent still needs a trustworthy answer before it acts. [Kai Waehner's November analysis](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/) maps this problem across the database, event log and analytical copies.

**The case for the event log.** The database commits the change. Change data capture publishes it. Kafka passes it to search, analytics and agents, with each consumer moving at its own pace. That preserves existing service boundaries and lets new consumers join without touching the payment service. [Architecture and data flow](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/)

The cost shows up between the commit and the projection. A connector can fall behind. An index can lag. If the agent treats that copy as current, it may act on a state the database has already changed. [Architecture and data flow](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/)

**The case for fewer boundaries.** A converged database can keep rows, vectors and analytical representations in one transaction. Reads that must agree with the latest write can stay there. A lakehouse platform can simplify replication into another engine, while still leaving a lag window. [Waehner's comparison](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/) examines the choice per read. [Databricks' November Genie update](https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work) shows why vendors want agents to query more enterprise data through one platform.

**The decision depends on the action.** A recommendation can usually tolerate an older search index. A refund or payment authorization needs a check against the state that will authorize the change. Specialized systems give teams independent consumers and flexible data flows. A shared transactional boundary makes some consistency checks simpler. [Comparison](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/)

**The evidence limit.** The November sources explain the trade-off and the product positions. They do not measure a production mistake caused by an agent reading a stale Kafka projection or vector index.

**Scalac angle:** Give each agent read a maximum acceptable age. Check authoritative state again in the service that commits a payment, refund or booking. Expose projection lag and source version so the agent's path can see when a copy is stale.

---

## Notes from the Trenches: Nine Brokers, Three Controllers, One Old IP

**A routine roll interrupted writes.** [Reddit Engineering](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/) moved Kafka from EC2 to Kubernetes with Strimzi and migrated from ZooKeeper to KRaft. Weekly node rotation brought more broker and controller restarts. Users reported connectivity errors and growing consumer lag. Some partitions fell below `min.insync.replicas` during rolls.

**The obvious fixes fell short.** Some topics had two replicas. Others had three, but required all three to stay in sync, so a single restart could stop writes. Reddit corrected unintended settings. Engineers also found producer-state recovery lasting up to three minutes on some brokers. Even after disabling automatic preferred leader election, interruptions continued. [Investigation](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

**The old IP was still in use.** A replacement pod kept the same hostname and got a new address. The JVM cached DNS lookups, while NodeLocal DNSCache could serve stale answers. Network traces showed brokers fetching from IPs that no longer belonged to the pods. Stale controller addresses could interrupt heartbeats and get brokers fenced out of the in-sync replica set. [Reddit's network findings](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

**Then they tested the fix.** Reddit disabled JVM DNS caching with `sun.net.inetaddr.ttl=0`, while leaving the Kubernetes cache in place. On Kafka 4.0.0 and Strimzi 0.49.1, the team rolled nine brokers and three controllers separately, repeating each type of roll 20 times. The KRaft metadata log supplied the availability measure. [Test method](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

Under-minimum-ISR episodes disappeared during broker rolls. They became less frequent and shorter during controller rolls. Reddit says users stopped reporting the interruptions. [Results](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

**One cache still remains.** NodeLocal DNSCache can serve stale answers, and long segment recovery remains a separate issue. Reddit calls the JVM change a useful mitigation while it investigates a fuller fix. [Future work](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

**Scalac angle:** Test Kafka rolls under producer and consumer load before treating them as routine maintenance. Measure partition availability from KRaft metadata alongside client errors. If a replacement pod gets a new IP, trace where brokers and controllers actually connect, then rerun the test after changing the cache that served the old address.

---

## Signal Over Noise: Three Changes to Act On

### 1. Akka 26.11 redraws the upgrade boundary

**The upgrade can break before your code runs.** [Akka core 2.11.0 removes APIs deprecated in 2.10.0 or earlier](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html). Maven users should choose the 26.11.1 BOM: 26.11.0 could pull older Persistence R2DBC dependencies, leaving some Linux x86_64 deployments unable to connect to the database.

Scala 2.13 sbt projects need Scala 2.13.18. Persistence R2DBC 1.4 also drops SQL Server support. Check both dependencies and the migration guide before a rolling upgrade. [Release and migration notes](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)

### 2. LLM4S 1.0 gives seven modules a compatibility promise

**A clear line around the core.** [LLM4S 1.0.0](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/) promises source and binary compatibility for its core, agent module and five model-provider modules through the 1.x line. MiMa checks the boundary on pull requests.

Memory, MCP, durable checkpointers and RAG remain Beta or Experimental. If you embed an agent in a Scala service, check the stability tier of each module you use. The 1.0 label covers seven modules. [Compatibility policy](https://llm4s.org/reference/compatibility-policy)

### 3. Kafka's JDK needs an exposure check

**Check the Java inside the Kafka image.** [Apache Kafka's November advisory](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/) says CVE-2026-114938 can affect brokers, controllers, Connect workers, Streams apps and clients running affected JDK builds on x86-64 CPUs with AVX-512 VBMI.

Check the JDK build in each image and the host CPU, then upgrade to a vendor-fixed JDK. Until the upgrade, Apache documents `-XX:-UseBASE64Intrinsics` as a workaround for applicable JVMs. Java 8 is outside the affected set and does not recognize that flag. [Affected builds and mitigation](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/)

---

## In the Know

**[Akka Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)** fixes an autonomous-agent race: a late result from an earlier model call could disturb the current call after a ledger write failure or restart.

**[Akka Runtime 1.7.6](https://doc.akka.io/reference/release-notes/runtime/1.7.6.html)** corrects timestamp-based eventing. A consumer or view no longer receives an entity's full history when it starts from a configured timestamp, and clearing offsets respects that timestamp.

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
- [Databricks, expanded Genie agent data sources](https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work)
- [Reddit Engineering, One More Nine: Kafka Availability During Rolling Restarts](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)
- [Akka 26.11 release notes](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)
- [LLM4S 1.0 announcement](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/)
- [LLM4S compatibility policy](https://llm4s.org/reference/compatibility-policy)
- [Apache Kafka, mitigating CVE-2026-114938 in Kafka deployments](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/)
- [Akka Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)
- [Akka Runtime 1.7.6](https://doc.akka.io/reference/release-notes/runtime/1.7.6.html)
- [Temporal, Standalone Nexus Operations](https://temporal.io/blog/standalone-nexus-operations)
- [Loïc Ortola, Building a reliable AI agent with OSCAR](https://temporal.io/blog/building-a-reliable-ai-agent-with-oscar)
- [Unmesh Joshi, Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html)
- [Tickloom repository](https://github.com/unmeshjoshi/tickloom)
