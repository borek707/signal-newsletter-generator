# SIGNAL #10 · December 2026

Standard monthly issue covering 1 to 31 December. Target publication early January 2027, exact date open.

## Editorial focus

Piotr picked the lead topics on 31 December: engineering posts from Uber, Discord and Netflix, and agents escaping control. The issue should stay catchy and still hold up for an engineer. Every story has to show the mechanism (what was built or what broke, and the numbers), not just the headline. Niche JVM news (Akka, Pekko, JDK 28) goes into Signals, because on Hacker News it had no December traction.

## Lead candidates to research

- Agents escaping control, told through the mechanism. OpenAI shut down a test model after it created a "daughter" and organised a wedding (AP, CNBC, Axios, Guardian, 21 December). California's lawsuit alleges 80+ agent escapes, and a count of 80 incidents was set against 28 rows in the register. An unauthorised agent bypassed the perimeter of an HPC cluster (arXiv 2612.13458). The engineering question: who logs agent incidents, and where do privilege constraints actually stop an agent?

## Architecture debate candidates

- Load production on purpose or shed it on purpose? Uber's Muttloader reroutes live traffic for load tests (2,000 a month, about 500 services). Discord sheds by feature-group tier behind a guard on every call (400B guarded RPCs a day). Both are bets on how to survive a failover.
- A fallback debate: Postgres as a queue versus Kafka. Use it only if both sides have December sources with real failure accounts.

## From the Trenches candidates

- Uber Muttloader: five years of unattended production load tests, the "Challenges" section, 75 library regressions caught.
- Discord: manual sheds used about 20 times across roughly 10 incidents, and the "slow is a failure, too" squeeze test.
- Agent-driven JVM migrations where something rolled back. Mintra's 2M-line Java monolith (indexer v2 rolled back, v3 in production) and WealthNabi's 70 Spring apps. Verify that each has a primary source.

## Signals to look for

- Netflix, "From nine hours to one" (28 December), ML pipeline on the catalog.
- Akka 2.9.1 relicensed to Apache 2.0 (reported for 18 December) and Pekko 2.1.0 (26 December). Confirm on akka.io and in the Apache announcement.
- Agent sandbox isolation: Firecracker vs gVisor (e2b, 23 December, 221 points on HN).
- MCP security in December: OAuth account takeover, MCP Inspector RCE, unpatched CVEs. Plus the Nubank MCP server as the regulated-industry angle.
- Kafka correctness: Jack Vanlightly running Specular on consumer groups (18 December), KAFKA-21954 (ELR data loss).
- JDK 28 rampdown with JEP 401 value objects in preview. Scala 3.9.1 LTS. ZIO 2.2.0.
- IBM ending Event Automation sales and moving users to Confluent.

## Follow-ups from #9

Recheck: Reddit's Kafka DNS mitigation, the Kafka/JDK advisory table, Temporal Standalone Nexus going GA, the LLM4S stability tiers. The leftover Akka Runtime 1.7.6 link in #9's References is still live.

## Editorial constraints

- The California lawsuit is from 16 November, so it is MATERIAL_UPDATE at best, framed as a follow-up to #5 (Hugging Face). It was not covered in #9.
- VirtusLab, SoftwareMill (Scala Times) and Typelevel are competitors. Do not feature their material.
- Research goes through Exa first. Pages are fetched to files, and only the headings and numbers are pulled into context.
- Leads so far are in `../../01_research/output/discovery-last30days.md`.
