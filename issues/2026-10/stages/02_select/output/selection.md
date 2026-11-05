# Selection — SIGNAL Issue #8, October 2026

Lineup direction approved by Piotr on 2026-11-04 ("wersja sexy"): AI-on-both-sides Debate instead of durable execution, Binance as a main item, GitHub agent-scale Git as a Signal, llm-d and Apple Minions in Top Resources. Awaiting final go-ahead on this file before `03_draft`.

## Theme

**The attack came through the tools you trust.** A certificate authority's keys were guessable, and a JVM kept trusting them after browsers had stopped. An exchange was drained through its own signing service, after attackers moved across engineers' laptops with an internal AI tool. AI reviewers found real bugs faster than Postgres could ship fixes, while a database built with heavy LLM help lost committed writes. And GitHub is rebuilding Git because agents push 4.9 times more than a year ago.

Three legs: AI in the correctness loop (Debate), trust you didn't build (Trenches, Binance), upgrades that change behaviour (Signals).

## Lineup

| Slot | Item | Freshness | Score | Why |
|---|---|---|---|---|
| Debate | **AI is on both sides of the bug.** Finder: a Kafka CVE credited to Anthropic Research and OpenAI Codex Security, 28 of Camel's 38 October CVEs found by Claude. Cost: Postgres 19 late, back-patches +74%, three features reverted. Author: Jepsen found 96 issues in ParticleDB, with LLM tooling "repeatedly" claiming fixes that weren't. | `NEW_THIS_MONTH` (16–31 Oct) | 26 (composite) | Highest-tension story of the month with P0 on both sides and strong reaction (HN 845 Postgres, 359 Jepsen). Real disagreement: Haas himself says nobody believes AI is the *main* cause. |
| Trenches | **eMudhra: the JVM kept trusting keys browsers had blocked.** Two JDK rounds; the first fix was bypassable; revocation off by default; commands to check and fix. | `NEW_THIS_MONTH` (17–24 Oct) | 29 | Best-evidenced story of the issue, every step P0, exact commands, ~7,300 HN points across threads but the JVM angle under-covered. |
| Main item | **Binance: the drain started on engineers' laptops.** Tampered Homebrew (June), fake-interview repo (September), internal AI tool used to take over two more machines (20 Oct), a container deploy token, the wallet signing service. Pausing withdrawals didn't revoke the on-chain EIP-7702 delegation; MPC meant no single key to revoke it fast. | `NEW_THIS_MONTH` (29 Oct; initial report 3 Nov) | 22 → raised by the 3 Nov P0 | Biggest reaction of the month (HN 1,762/1,266). CTO lessons are generic (workstation blast radius, signing paths outside the normal process, kill switches that don't cover delegated authority). Labelled throughout as Binance's initial report. No price/market commentary. |
| Signal 1 | **Kafka's October patch set: forged superuser tokens, and 4.4 brokers that refuse to start.** CVE-2026-110985 (JWT signature skipped without a JWKS URL), CVE-2026-110952 (issuer/audience now mandatory in 4.4.0), allocation caps, KIP-1170 storage-dir rollback trap. | `NEW_THIS_MONTH` (22–28 Oct) | 28 | A rolling upgrade becomes an outage for anyone with incomplete OAUTHBEARER config. The AI credit lives in the Debate only. |
| Signal 2 | **Scala 3.10 ends Scala 2 cross-compilation.** 3.9 LTS is the bridge; cross-built libraries stay on 3.9; implicits in inaccessible companions no longer found. One neutral line on Scala 2 maintenance (see open decision). | `NEW_THIS_MONTH` (12 Oct / 7 Oct) | 27 | The decision every Scala 2 shop now faces, and the reason Scala 2 still needs a maintainer. |
| Signal 3 | **GitHub is rebuilding Git because agents push 4.9× more.** Merges contend on one ref; quorum moves per ref; Azure virtual replica; and what the transition cost in October (7 Oct stale-leader outage, 19/30 Oct retry storms on the DC↔Azure link). | `NEW_THIS_MONTH` (6–30 Oct) | 26 | The clearest non-vendor evidence that agent traffic changes infrastructure. Boundary: per-ref quorum and virtual replicas are in internal testing; "up to 35×" is a benchmark of an architecture in development. Disclose GitHub = Microsoft, storage = Azure. |

Main items: 6 of a maximum 6.

## In the Know (5)

| Item | Freshness | Why |
|---|---|---|
| **GCP europe-west2: generators never started, and "multi-zone" degraded the region** (20 Oct, final report 27 Oct). PLC sensed voltage on the feeder locked out for maintenance; failover saturated zones a and c; regional control planes called into the dead zone; 6 h 08 min, 40 products incl. managed Kafka. | NEW | Best non-JVM incident; too much for a sixth main slot. |
| **Jepsen on Orkes Conductor: tasks ran twice in a healthy cluster** (20 Oct). Guarantee is exactly-once *visible successful* execution per task. Fixed in 5.5.6 per Orkes. | NEW | Durable-execution users' action item. Distinct from the Debate's ParticleDB (different system, different lesson). |
| **MCP Java SDK: cross-origin tool calls on the stateless Servlet transport** (16–20 Oct), fixed in mcp-core 0.18.5 / 1.1.5 / 2.1.0. | NEW | JVM agent users must check the transitive version. |
| **Kafka 3.9.3 proposed for ZK→KRaft migration bugs; rollback-safe KIP-1362 stalled** (25–27 Oct). | NEW (proposed) | For shops still on ZooKeeper. Kept separate from Signal 1 (different line, different audience). State ladder: proposed, not released. |
| **TornadoVM 8.0 writes its own GPU compiler after JVMCI left HotSpot** (26 Oct). | NEW | Closes #7's "no Graal JIT on JDK 27" thread. |

## Top Resources

| Slot | Item | Freshness | Why |
|---|---|---|---|
| Repo to watch | [llm-d/llm-d](https://github.com/llm-d/llm-d), v1.0.0 (20 Oct) | NEW | Kubernetes-native distributed inference: multi-tenant QoS with load shedding for bursty agent workloads, router HA, P/D disaggregation. Apache-2.0, 5.1k stars. Release notes admit not all goals landed. |
| Article to read | [Netflix: TimeSeries tiered storage, from Kafka/Flink to native Cassandra cold reads](https://netflixtechblog.com/timeseries-tiered-storage-journey-kafka-flink-streams-to-native-cassandra-cold-reads-e59d597c9d60) (14 Oct) | NEW | 15+ PB cold tier, hot disk 80% → 7%. A team taking Kafka *out* of a path, with reasons. Read fully before writing the blurb. |
| Paper to read | [Apple: Minions, a virtual GPU cloud on idle Apple Silicon](https://machinelearning.apple.com/research/distributed-gpu-cloud) ([arXiv 2610.12970](https://arxiv.org/abs/2610.12970)), Oct | NEW | Idle office Macs as a fault-tolerant inference pool. Abstract has no numbers: read the PDF before claiming any. |

## Intro / Today only

- Patch cadence context (Oracle CPU 55 Java SE patches and a move to monthly patches, Spring "Patch Thursday", Quarkus out-of-band releases) may appear as one sentence in the Debate or intro, not as its own item.

## Rejected at selection (with reasons)

| Item | Reason |
|---|---|
| Durable execution Debate (JobRunr vs engine) | Replaced by the AI Debate at Piotr's request. JobRunr benchmark is BACKGROUND_ONLY (Jul/Sep). Jepsen Conductor survives in In the Know. |
| OpenAI Habitat II multi-tenancy reversal | Strong (26) but no slot; HN reaction 2. Candidate for a later issue or a Debate if something displaces the current one. |
| Maven 3.10 classpath order, JDK 28 lock-in, Netflix cold tier as Signal | Lost to Kafka/Scala/GitHub on stakes and reaction. Netflix moved to Article. |
| Postgres `recovery_prefetch`, loom pinning, leyden stat(), Cloudflare K2 / Solace-Nisshi, Uber MCP gateway, GitLab Duo CVE, Netflix Pensive, llm-d as news | In the Know cap (5). llm-d appears as the Repo. |
| Kafka video "Kafka Has Queues" | Unverified; no video slot. |
| Earlier rejections | See `../../01_research/output/skipped.md` (Uber IngestionNext Dec 2025, LakeSail, #7 duplicates, Databricks RTM, fabricated Black Friday post, etc.). |

## Deduplication check

- AI-found bugs appear only in the Debate. Signal 1 does not mention the Anthropic/OpenAI credit.
- Kafka: Signal 1 = 4.4/4.3.2/4.2.2 security and upgrade behaviour; In the Know = 3.9.3 migration line. No overlap in content.
- Jepsen: ParticleDB in the Debate, Conductor in In the Know. Different systems, different lessons.
- GitHub: only in Signal 3 (architecture plus its October incidents). Not in In the Know.
- Binance and the Cursor/LiteLLM supply-chain items: no link claimed by anyone, so they are not connected in copy. Cursor/LiteLLM are not used.
- eMudhra: only in the Trenches. The scala-lang JDK advisory is a source inside it, not a separate Scala item.

## Open decision (Piotr)

**Scala 2 maintenance line in Signal 2.** Default if no answer: "Scala 2 has a new maintainer: the Scala 2 team moved to a different company's OSS team, with 2.12 and 2.13 maintained 'as long as necessary'", linking only scala-lang.org, without naming Akka or VirtusLab. The alternative is naming Akka ("Akka handed Scala 2 maintenance on"), which is accurate but sensitive given Scalac's Akka partnership.

## Sources

**Debate**
- primary: [Robert Haas, "Postgres 19 is late, and it's AI's fault"](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) (30 Oct)
- primary: [Jepsen: ParticleDB 1.1.4](https://jepsen.io/analyses/particledb-1.1.4) (31 Oct), §4.5
- primary: [Kafka CVE list](https://kafka.apache.org/cve-list), CVE-2026-112375 credit (users@kafka, 28 Oct)
- primary: [Camel security advisories 4.23.0](https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/) (16 Oct)
- verification: [The Register, Postgres 19 delayed](https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-find-more-bugs-than-humans-can-fix/5303471) (16 Oct)
- primary (context): [Spring, "Releasing Spring for Modern Challenges"](https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges), [Oracle CPU Oct 2026](https://www.oracle.com/security-alerts/cpuoct2026.html)
- community: [HN 50312408](https://news.ycombinator.com/item?id=50312408) (845/512), [HN 50316100](https://news.ycombinator.com/item?id=50316100) (359/213)

**Trenches**
- primary: [Mozilla bug 2083449](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449) (c0, c5, c37, c43, c44)
- primary: [OpenJDK advisories 2026-10-20](https://openjdk.org/groups/vulnerability/advisories/2026-10-20), [2026-10-21](https://openjdk.org/groups/vulnerability/advisories/2026-10-21), [2026-10-24](https://openjdk.org/groups/vulnerability/advisories/2026-10-24)
- primary: [openjdk.org/emudhra](https://openjdk.org/emudhra), [JDK commit 8e492bf50b (JDK-8395690)](https://github.com/openjdk/jdk/commit/8e492bf50b)
- primary: [JSSE Reference Guide](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html) (checkRevocation default false), [GraalVM certificate management](https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/)
- verification: [Sonatype blocklist bypass](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass), [Guillaume Laforge](https://glaforge.dev/posts/2026/10/21/the-emudhra-ca-compromise-why-your-jvm-is-vulnerable-and-how-to-fix-it/), [scala-lang JDK advisory](https://www.scala-lang.org/blog/jdk-certificate-vulnerability.html), [Cloudflare](https://blog.cloudflare.com/emudhra-certificate-compromise/), [adoptium/temurin#317](https://github.com/adoptium/temurin/issues/317)

**Binance**
- primary: [Binance initial findings, 3 Nov](https://x.com/binance/status/2117626126214504729)
- primary: [FBI alert](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack)
- verification: [TRM Labs on-chain timeline](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history), [CNBC, 3 Nov](https://www.cnbc.com/2026/11/03/binance-co-ceo-teng-says-hackers-used-fake-job-interviews-to-steal-6point3-billion-in-crypto.html)
- community: HN 1,762/1,266 (link in `tracks/track-sweep-community.md`), [Wired](https://www.wired.com/story/the-dollar63-billion-binance-hack-was-pulled-off-in-just-20-minutes/)

**Signal 1**
- primary: [CVE-2026-110985 disclosure](https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl) (thread URL to confirm), [Kafka CVE list](https://kafka.apache.org/cve-list), [Kafka 4.4 upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/)

**Signal 2**
- primary: [Scala 3.10 announcement](https://www.scala-lang.org/news/3.10/), [3.10.0 release](https://github.com/scala/scala3/releases/tag/3.10.0), [Scala 2 maintenance post](https://scala-lang.org/blog/scala2-maintenance.html)

**Signal 3**
- primary: [GitHub part 1](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/) (6 Oct), [part 2](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/) (21 Oct), [githubstatus 7 Oct](https://www.githubstatus.com/incidents/djlmxz2zd0j7)
- community: HN 70/20

**In the Know**
- primary: [GCP incident Xs2XTHzAVC9YnafnPyzj](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj), [Jepsen: Orkes Conductor 5.3.2](https://jepsen.io/analyses/orkes-conductor-5.3.2), [MCP Java SDK advisories](https://github.com/modelcontextprotocol/java-sdk/security/advisories), Kafka 3.9.3 dev@ thread (link in `tracks/track-kafka-correctness.md` C8), TornadoVM 8.0.0 release (link in `tracks/track-jvm-scala.md` C9)

## Fact-check carried into drafting

- Binance: say "most of the value left in about 20 minutes; unauthorized transfers continued until 23:56 UTC". Withdrawal-suspension time unknown. Use 6.34 bn (Binance) and note TRM's 6.36 bn at time-of-theft prices only if both appear. 98% replenished per Binance.
- Haas's AI attribution is his reasoned opinion. Quote his own hedge.
- Kafka: confirm the thread URL for CVE-2026-110985; which versions carry the startup check (4.2.2, 4.3.1, 4.4.0).
- MCP: whether Spring AI / LangChain4j already pull a patched mcp-core.
- Apple Minions: read the PDF for numbers and deployment status.
- Netflix cold tier: read fully before writing.
- GitHub: re-check whether part 3 is published before drafting.

## Change during drafting (2026-11-04)

- **Article to read: Netflix → OpenAI Habitat II.** The Netflix post returned 403 to every fetch, and a mirror was refused as bot-check circumvention, so no figure could be verified (search snippets even put the "~500 ms p99" on the *old* design, and "80% → 7%" was found nowhere). OpenAI Habitat II (26/30, verified in research) takes the slot. Netflix can return if Piotr opens it in a browser.
- Facts corrected from `01_research/output/tracks/predraft-facts.md`: Kafka severities (110985 important, 110952 moderate); LangChain4j does not use the MCP Java SDK; Spring AI 2.0.2 / 2.1.0-RC1 pin patched mcp-core 2.1.0; GitHub 19 Oct incident names "one cloud region", not Azure; Minions has no device or throughput numbers and no automatic idle detection; Haas's hedge is about committer mistakes, not about AI.
