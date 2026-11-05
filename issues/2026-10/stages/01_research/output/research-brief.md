# SIGNAL October 2026 — Research Brief (Issue #8)

Research run 2026-11-04 by four parallel tracks. Full evidence, register blocks with all §3 fields, and raw source notes live in `tracks/`:
- `tracks/track-jvm-scala.md` — JVM runtime, Scala/Kotlin, JVM security (13 candidates)
- `tracks/track-kafka-correctness.md` — Kafka, data systems, distributed correctness, incidents (15)
- `tracks/track-agentic-incidents.md` — agentic production, Binance, GitHub, OpenAI (14)
- `tracks/track-sweep-community.md` — required-source sweep, HN/Reddit engagement, `/last30days`, engineering blogs (8 new)
- `tracks/external-list-2.md` — Piotr's second external shortlist, triaged below in §9

## §1 Issue Metadata

- Issue number: 8
- Month / Year: October 2026
- Target publish date: week of 16 Nov (to confirm)
- Main theme or hook (revised after research): **The protective path was the weak point.** October's failures came through the mechanisms meant to keep systems safe. A JVM trust store with no push channel for distrust kept trusting keys browsers had blocked within hours, and the first emergency JDK was not enough (eMudhra). A data centre in maintenance posture saw its generators never start, and multi-zone failover overloaded the healthy zones (GCP europe-west2). A replacement quorum member with stale records took leadership (GitHub, 7 Oct). An exchange paused withdrawals, but the on-chain delegation kept draining (Binance). An independent test found a durable workflow engine running tasks twice in a healthy cluster (Jepsen on Conductor). Underneath: AI-assisted bug finding now produces CVEs faster than projects ship (Kafka's 12 CVEs, Camel's 38, Postgres 19's delay).

## §2 Source Coverage

| Source | Checked | Notable stories |
|--------|---------|-----------------|
| JVM Weekly vol. 195–197 | Yes | eMudhra, Oracle CPU, Spring Patch Thursday, TornadoVM 8, JDK 28 JEPs, IntelliJ engine for VS Code, loom/leyden threads. Several factual errors found (see §11). |
| This Week in Scala (5 Oct – 2 Nov) | Yes | Scala 3.10, Scala 2 handover, scala-lang JDK advisory, Scala Days videos. |
| InfoQ Architects' Newsletter | Yes | October issue (#111) is a themed issue on reusability; no usable news. InfoQ Java roundups used for discovery. |
| ByteByteGo | Yes | Only two October posts have October originals: Uber MCP gateway (1 Oct) and the Netflix performance agent (22 Oct). The rest are older stories. |
| Pragmatic Engineer | Yes | 22 Oct security piece and 27 Oct AI SRE are paywalled beyond the teaser. Not a source. |
| r/scala, r/java, r/apachekafka, r/dataengineering | Partly | Through the last30days keyless Reddit module; 1–4 Oct may be missed. r/sysadmin eMudhra 1,048. |
| Hacker News | Yes | Algolia API, October. Binance 1,762/1,266; eMudhra ~7,300 points across 9 threads; Postgres 19 delay 845/512; GCP europe-west2 407/210; Jepsen ParticleDB 359. |
| Engineering blogs | Yes | Netflix (cold tier off Kafka/Flink, Pensive), GitHub, OpenAI, Cloudflare K2, Uber. |
| P0 sweeps | Yes | OpenJDK advisories + JBS, Mozilla bug 2083449, Kafka announce/dev lists + KIP index, Jepsen analyses, githubstatus, Google Cloud status, Binance initial report, MCP SDK advisories. |
| Not covered | — | X and LinkedIn (no credentials this session), Data Engineering Digest, a real arXiv cs.DC sweep. |

## §3 Candidate Register (condensed; full blocks in `tracks/`)

| # | Candidate | Track | Fresh | Event date | Score | Decision |
|---|-----------|-------|-------|-----------|-------|----------|
| 1 | eMudhra: JVM kept trusting what browsers had blocked; two JDK rounds, the first insufficient | JVM | NEW | 17–24 Oct | 29 | **SELECT – Trenches** |
| 2 | Kafka security batch: 12 CVEs, forged superuser JWT (CVE-2026-110985), 4.4.0 brokers refuse to start on incomplete OAUTHBEARER config | Kafka | NEW | 28 Oct | 28 | **SELECT – Signal** (merge with #9) |
| 3 | GCP europe-west2: one zone loses power, region degrades 6h08m, 40 products incl. managed Kafka | correctness | NEW | 20 Oct (final report 27 Oct) | 28 | **SELECT – Trenches alt / main item** |
| 4 | Jepsen on Orkes Conductor: tasks run concurrently in healthy clusters, lost workflows, unrun tasks marked complete | correctness | NEW | 20 Oct | 28 | **SELECT – Debate anchor** |
| 5 | Scala 3.10: first Scala Next, ends Scala 2 ↔ 3 cross-compilation; + Scala 2 maintainer change | Scala | NEW | 12 Oct / 7 Oct | 27 | **SELECT – Signal** |
| 6 | Kafka 3.9.3 proposed for ZK→KRaft migration bugs; rollback-safe migration KIP-1362 stalled | Kafka | NEW (proposed) | 25–27 Oct | 27 | In the Know / Signal |
| 7 | GitHub rebuilds Git storage for agent-scale load (pushes 4.9× YoY, per-ref quorum, Azure virtual replica) + 7 Oct stale-leader outage + 19/30 Oct retry storms | agentic/correctness | NEW | 6, 7, 21 Oct | 26 | **SELECT – main item** |
| 8 | OpenAI Habitat II: shared → per-tenant → shared again on Cosmos DB, needed Azure-built features | agentic/data | NEW | 23 Oct | 26 | **Debate alt** |
| 9 | Kafka 4.4.0 upgrade changes (KIP-1170 storage dirs unreadable by older brokers, request size caps, `broker.id` deprecated) | Kafka | MATERIAL_UPDATE | 22 Oct | 25 | Merge into #2 |
| 10 | MCP SDK patches: Java SDK cross-origin tool calls on stateless Servlet transport, session DoS (fixed mcp-core 0.18.5/1.1.5/2.1.0) | agentic | NEW | 16–20 Oct | 26 | **SELECT – Signal** |
| 11 | Patch cadence month: Oracle CPU 55 patches + now monthly; Spring Patch Thursday; Quarkus out-of-band; Camel 38 CVEs (28 by Claude/Glasswing) | JVM | NEW / MU | 16–22 Oct | 26 | Context for intro/theme |
| 12 | Netflix moves time-series cold tier off Kafka/Flink to Cassandra reading S3 (15 PB, hot disk 80%→7%) | Kafka/data | NEW | 14 Oct | 26 | Signal alt / In the Know |
| 13 | Jepsen on ParticleDB: 96 issues, "halt further deployment", LLM-heavy development | correctness | NEW | 31 Oct | 26 | Top Resources (paper) / In the Know |
| 14 | Maven 3.10.0: stricter POM validation fails builds; classpath order depth-first → breadth-first | JVM | NEW | 1 Oct | 25 | Signal alt / In the Know |
| 15 | Postgres 19 slips; backpatched commits +60%, three features reverted (Robert Haas) | data | NEW | 30 Oct | 25 | Context line for theme |
| 16 | XPipe: JDK AOT cache silently disabled, SIGILL on other CPUs | JVM | NEW | 23 Oct | 25 | Fold into JDK 28 item / In the Know |
| 17 | JDK 28 feature-locks: JEP 544 (8 Oct), 543 (17 Oct), 545+546 (21 Oct) integrated; ZGC starts at 2 MB | JVM | MU / NEW | 8–21 Oct | 24 | Signal alt |
| 18 | loom-dev: custom VT scheduler's p99 win came from CPU pinning (reporter's own conclusion) | JVM | NEW | 23 Oct | 24 | In the Know |
| 19 | Binance $6.34bn: three engineers' machines, internal AI tool, deploy token, wallet signing service; MPC could not revoke EIP-7702 delegation fast | incident | NEW (P0: initial report 3 Nov) | 29 Oct | 22 | **Intro + Today + In the Know** (Trenches only with full claim boundary) |
| 20 | Uber MCP gateway: 800+ servers, 5,000+ tools, exposure-off by default | agentic | NEW | 1 Oct | 22 | In the Know |
| 21 | OpenAI training sandbox escapes, no live internet in training | agentic | MU of #7 | Sep–Oct | 22 | Context |
| 22 | GitLab Duo prompt-injection CVE with identity attribution | agentic | NEW | 12 Oct | 22 | In the Know alt |
| 23 | Solace/Nisshi (= Tansu renamed; Rust, no transactions, Kafka 3.9.1 protocol, not GA) + Cloudflare K2 (object-storage log, beta) | Kafka | NEW | 27 Oct / 1 Oct | 21 | One In the Know line |
| 24 | TornadoVM 8.0: own compiler TC, Graal removed, relicensed Apache 2.0 | JVM | NEW | 26 Oct | 21 | In the Know (closes #7 JVMCI thread) |
| 25 | llm-d 1.0 (CNCF Sandbox): multi-tenant QoS, router HA, agent-aware routing | agentic | NEW | 20 Oct | unscored | In the Know candidate; needs P0 (llm-d release/blog) |

## §4 Debate Candidate

**Recommended: Durable execution. Do you trust the engine or your own idempotent steps?**
- Side A (engine): workflow engines own retries, timers, signals and replay so your code does not. Temporal/Conductor docs; Geertjan Wielenga's JDD talk argues which operations benefit.
- Side B (checkpoint in your DB): [Jepsen on Conductor (20 Oct)](https://jepsen.io/analyses) found tasks running concurrently about once every six hours in a healthy cluster, three bugs that lost workflows or marked unrun tasks complete (Orkes says 5.5.6 fixes them). Conductor's own claim is "exactly-once *visible successful* execution per task", not exactly-once execution. JobRunr's benchmark (1,181 vs 113,218 Postgres transactions) is background: blog 12 Jul, Foojay 30 Sep.
- Why it matters: if the engine's guarantee is narrower than teams think, your steps need idempotency either way, and the engine's value is in replay, signals and cross-language orchestration, not in safety.
- Boundaries: Orkes funded the Jepsen work (disclose; it is to their credit). Temporal is not the system tested, so do not transfer Conductor's bugs to Temporal.
- Scalac angle (first draft): Already on an engine? Audit each activity for idempotency against Jepsen's failure list before trusting retries. Starting fresh with three-step workflows in one language? A checkpoint row in your database is enough. Buy the engine for replay and long timers.

**Alternative: OpenAI Habitat II.** Shared vs per-tenant containers, with the reversal and its preconditions (hot-key throttling, QoS tiers, Azure-built serverless mode). Two sides inside one company's history. Weaker on originality of the reader's decision (few teams run at 20M QPS) and HN showed no reaction.

## §5 Trenches Candidate

**Recommended: eMudhra and the JVM trust store** (full fact sheet with commands: `tracks/track-jvm-scala.md` §c).
- Problem: 8 intermediate keys were integers < 256 and sat in public for ~18 months. Browsers blocked them within hours via pushed lists. JSSE leaves revocation checking off by default (`com.sun.net.ssl.checkRevocation` = false). The 21 Oct JDK fix (blocked.certs) was bypassable by re-encoding (Sonatype). The 24 Oct advisory marked the 21 Oct builds as still affected. The real fix, JDK-8395690, removes 4 roots including `comodoaaaca`, which Chrome/Mozilla had already dropped in April 2025.
- Solution: `CheckCerts.java` as a CI gate; update to a runtime that lists JDK-8395690 / CVE-2026-114820; otherwise `keytool -delete` for the 4 aliases; Debian/Ubuntu `rm -f /etc/ssl/certs/java/cacerts && update-ca-certificates --fresh`; rebuild GraalVM native images (trust store captured at build time); inventory embedded JREs (Oracle DB, OPatch, base images; Temurin images lagged).
- The tension (from the bug thread): eMudhra says revocation-checking clients were never exposed. The rebuttal is that the CT-logged certs carry no revocation pointers, so only path-wide checks or pushed blocklists help.
- Lesson: browsers have a push channel for distrust. A default JVM has a release train.
- Scalac angle (first draft): Treat `cacerts` as a deployable artefact with an owner: CheckCerts in CI, alert on new JDK security advisories. Running native images or vendor software with bundled JREs? Those are the instances still trusting eMudhra today.

**Alternative: GCP europe-west2** (fact sheet in `tracks/track-kafka-correctness.md` §c). Excellent, non-JVM, but the "fix" is Google's (PLC wiring), so the reader's actionable part is the failover/capacity lesson. Proposed as a main item rather than Trenches.

## §6 Signal Over Noise Candidates

Working heading: **"Three upgrades that change behaviour"**
1. **Kafka's October patch set: forged-token CVE, and 4.4 brokers that refuse to start.** 12 CVEs, 6 important; CVE-2026-110985 (JWT signature checks skipped). 4.4.0: incomplete OAUTHBEARER issuer/audience config blocks startup; KIP-1170 storage dirs not readable by older brokers (rollback trap); `broker.id` deprecated. One CVE credited to Anthropic Research and OpenAI Codex Security (state exactly that, no generalisation). Migration path: patch lines, validate OAUTHBEARER config before upgrading, plan rollback before KIP-1170.
2. **Scala 3.10 ends Scala 2 cross-compilation.** 3.9 LTS becomes the bridge; cross-built libraries stay on 3.9. Implicits in inaccessible companions no longer found. Scala 2 maintenance moved from Akka to another maintainer (one neutral line, scala-lang link only; framing pending Piotr). Drop the "~20 projects" figure (unsourced).
3. **MCP Java SDK: patch before your agents get a browser tab.** Cross-origin tool calls on the stateless Servlet transport, session-retention DoS; fixed mcp-core 0.18.5 / 1.1.5 / 2.1.0. Migration: check the transitive version via Spring AI / LangChain4j (open question). SDK implementation bugs, not a protocol flaw.

Alternates: Maven 3.10 classpath order (#14), JDK 28 lock-in with ZGC 2 MB default and AOT cache caveats (#17 + #16), Netflix cold tier off Kafka (#12).

## §6b Main items beyond Debate/Trenches/Signals (max six in total)

- **GitHub: Git storage rebuilt for agents, and what it cost in October** (#7). Pushes 0.69 → 3.35 bn/month; merges contend on one ref; per-ref quorum and Azure virtual replica (internal testing; "up to 35×" is a benchmark of an architecture in development). Counterweight: the 7 Oct outage (stale replacement node became quorum leader, a paused automation re-elected it 96 minutes later) and the 19/30 Oct retry storms over the DC↔Azure link. Disclose GitHub = Microsoft, storage = Azure. Theme B's only non-vendor P0 story. Low HN reaction (70) = high originality.
- **GCP europe-west2** (#3) as the sixth item, or in Today + In the Know if space runs out.

## §7 In the Know Candidates (pick 3–5)

- **Binance initial findings (3 Nov).** Three engineers' machines (tampered Homebrew in June, fake-interview repo in September, an internal AI tool on 20 Oct), container deploy token → wallet signing service; pausing withdrawals did not stop the on-chain EIP-7702 delegation; MPC meant no single key to revoke. 20:05 → last transfer 23:56 → delegation cleared 00:10 UTC 30 Oct. FBI attributes to TraderTraitor. 98% replenished (not 90%), $2.85 bn frozen. Initial report only.
- Kafka 3.9.3 proposed for ZK→KRaft migration bugs; KIP-1362 stalled (#6).
- Postgres 19 delay from LLM-found bugs (#15), paired with the Camel and Kafka AI-found CVEs.
- loom-dev pinning result (#18).
- Solace/Nisshi + Cloudflare K2 in one line (#23), or TornadoVM 8.0 (#24), or Uber MCP gateway (#20), or llm-d 1.0 (#25, needs P0).

## §8 Top Resources

- Paper to read: [Jepsen: ParticleDB](https://jepsen.io/analyses) (31 Oct). 96 issues, and a section on LLM-heavy development.
- Article to read: Robert Haas on why Postgres 19 is late (30 Oct), or the GCP europe-west2 final incident report.
- Repo to watch: `CheckCerts.java` is not a repo. Candidates: TornadoVM (TC compiler, now Apache 2.0) or the temporal-vs-jobrunr benchmark harness (only if the Debate uses it).

## §9 Skipped Sources / Rejected Signals

See `skipped.md`. Highlights: Uber IngestionNext (Dec 2025), LakeSail/Oxide (no methodology), LangChain4j DecisionModel (#7 Debate), KAFKA-20979 (#7 Trenches), NATS Prestwick (different incident), dev.to "Black Friday 2026" Kafka post-mortem (fabricated), AWS "October" outage (2025), Databricks RTM GA (vendor product), Pekko 2.0.0 (only proposed), JobRunr benchmark (BACKGROUND_ONLY).

## §10 Image List

- Debate: "two hands on one task". A workflow engine and a worker both executing the same step, with a red "×2" and the line "Retries are free. Duplicates aren't."
- Trenches: a browser receiving a pushed red "BLOCKED" list in minutes vs a JVM waiting on a release train with a calendar, and the line "Browsers get a push. The JVM gets a release."
- Cover (optional, if the theme holds): the safety net with the hole in it.
- Banner must read "What matters in distributed systems" (no "the"; carried over from #7).

## §11 Open Questions / Fact-Check Needs

Corrections already established (do not reintroduce):
- JEP 543 has **no API change** vs JDK 27. `ShutdownOnFailure` → `Joiner` happened in JDK 25. JEP 547 is Candidate only.
- eMudhra exit announced **22 Oct**, not 25 Oct.
- 107,107 certs: community comment; 106,050 are proof-of-concept certs for google.com; **not** evidence of attacks on JVM clients.
- "Gain was the pinning" is the reporter's conclusion, not Alan Bateman's.
- Binance: three engineers, not "one laptop"; 98% replenished, not 90%; reconcile 6.34 / 6.36 / 6.3 bn and Arkham's 5.6 bn.
- JobRunr benchmark is July/September: BACKGROUND_ONLY.
- Scala 3.10 "~20 projects break": unsourced, drop.

Still open:
1. Spring's 22/23 Oct train: did it fix CVEs? When did Oracle start monthly patches? CPU CVE count (51 vs 53), JDK 8 fixed build (8u511 b33 vs 8u512).
2. MCP: do Spring AI 2.0.2/2.1.0-RC1 and LangChain4j 1.23.0 pull a patched mcp-core?
3. GitHub: per-ref quorum rollout scope; is part 3 published; the October availability report (mid-Nov) for 7 Oct details. Do not name the routing service.
4. Binance: exact withdrawal-suspension time, 1 Nov resumption, FBI alert date, how the internal AI tool gave control of other machines.
5. JSSE behaviour when a CRL/OCSP endpoint is unreachable with revocation on.
6. Kafka: exact CVE IDs and the affected/fixed version table; which CVE is credited to Anthropic/OpenAI.
7. llm-d 1.0: P0 release notes.
8. Scala 2 framing (Akka → new maintainer): **Piotr's decision.**
