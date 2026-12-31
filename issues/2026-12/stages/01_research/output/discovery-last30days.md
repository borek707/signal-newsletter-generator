# SIGNAL #10 (December 2026): discovery pass, 2026-12-31

These are leads only. None of them has been checked against the primary source yet.

## Coverage of this pass

- `/last30days --quick` ran four queries (Scala/JVM, Kafka/distributed systems, agents in production, agents on JVM/Kafka) over 2026-12-01 to 2026-12-31.
- Reddit returned 0 items on every query. X is not configured. Only Hacker News came back, and the Scala/JVM query returned 0 items.
- Exa ran five searches at 6 results each. Most of the usable leads came from Exa.
- Raw files: `~/Documents/Last30Days/*-raw-signal10.md`.

## Kafka and distributed correctness

- Jack Vanlightly, "What I found running Specular on Apache Kafka consumer groups", 2026-12-18, 3 points on HN. This is the strongest Trenches/Debate lead in the pass. https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups
- KAFKA-21954: replicas in a removed log directory can remain in the ELR and cause data loss. Filed 2026-12-29. https://issues.apache.org/jira/browse/KAFKA-21954
- KAFKA-21832: Admin hangs with bootstrap.controllers when the controller leader changes. 2026-12-15. https://issues.apache.org/jira/browse/KAFKA-21832
- KAFKA-21657: KRaft observers busy-poll when no voter responds. 2026-12-03.
- KIP-1347: overriding voter set on storage formatting. Discussion 2026-12-08.
- Kafka 3.9.3 was planned for December, according to Red Hat's November digest. Check whether it shipped.

## Outages

- An Azure outage around 2026-12-14 hit MongoDB, Snowflake and others (Network World). A post-mortem write-up for Azure Storage YG6T-SK8 is dated 2026-12-22. It is a secondary source, so find Microsoft's PIR.
- StarSling, 2026-12-10: Redis came back in two minutes but the workers never reconnected (dev.to).

## Scala / JVM

- Scala 3.9.1 LTS release thread, 2026-12-18. RC1 came out the same day. Scala 3.3.10 LTS thread, 2026-12-14.
- Play 3.0.10 security release (December).
- Scala Times is SoftwareMill's newsletter. SoftwareMill is a competitor, so do not feature it.

## Agents in production

- Firecracker vs gVisor for agent sandboxes (e2b), 2026-12-23. 221 points and 110 comments on HN, the most-discussed item in the pass.
- Trapman, a honeypot maze for AI attack agents, 2026-12-29. 197 points and 54 comments on HN.
- Nubank MCP server for AI agents, 2026-12-15. 133 points and 67 comments on HN. Banking plus MCP fits the regulated angle.
- Anthropic's "shadow company" of agents (the-decoder), 2026-12-23. 102 points and 93 comments on HN.
- OpenAI halts agents ("wedding", "daughter"), WSJ, 2026-12-21. 17 points and 24 comments on HN. Possible follow-up to the swarm stories in #5 and #7.
- PocketOS casebook: a staging task, a production token and nine seconds (Monetal Labs, 2026-12-08). Compare with the "33 public cases" count from Compare the Cloud (2026-12-11).
- arXiv 2612.13458: an unauthorized LLM agent deployment and privilege abuse in an HPC environment, 2026-12-08.

## Agents on the JVM

- Spring AI Agent announced 2026-12-03. ModelGraphAgent deep-dive 2026-12-09.
- Kai Waehner on when to use Apache Flink Agents, 2026-12-08.
- AgentScope Java v2.1.0-beta2, 2026-12-07.

## Next

Run the full source sweep per `_config/sources.md` (newsletters, engineering blogs, Kafka dev list), then write the research brief.
