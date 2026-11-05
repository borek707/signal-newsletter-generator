# Candidate Signals — Issue #8

Working heading: "Three upgrades that change behaviour". Details: `research-brief.md` §6.

1. Kafka October patch set: 12 CVEs incl. forged superuser JWT (CVE-2026-110985); 4.4.0 refuses to start on incomplete OAUTHBEARER config; KIP-1170 rollback trap. 28 Oct / 22 Oct. Score 28 (+25 merged). `tracks/track-kafka-correctness.md` C1, C7.
2. Scala 3.10 ends Scala 2 cross-compilation; 3.9 LTS is the bridge; Scala 2 maintainer change as one neutral line (framing pending Piotr). 12 Oct / 7 Oct. Score 27. `tracks/track-jvm-scala.md` C3, C4.
3. MCP Java SDK advisories: cross-origin tool calls (stateless Servlet transport), session DoS; fixed mcp-core 0.18.5/1.1.5/2.1.0. 16–20 Oct. Score 26. `tracks/track-agentic-incidents.md` C5.

Alternates:
- Maven 3.10.0 classpath order + strict POM validation (1 Oct, 25). `tracks/track-jvm-scala.md` C6.
- JDK 28 lock-in: JEP 544/543/545/546 integrated, ZGC 2 MB initial heap; AOT-cache caveats from XPipe (24 + 25). `tracks/track-jvm-scala.md` C5, `tracks/track-sweep-community.md` N6.
- Netflix moves its cold tier off Kafka/Flink (14 Oct, 26). `tracks/track-sweep-community.md` N4.
- Kafka 3.9.3 proposed + KIP-1362 stalled (27). Proposed state only.
