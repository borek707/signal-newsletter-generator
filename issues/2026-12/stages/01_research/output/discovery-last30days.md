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

## Second Exa pass, 2026-12-31 (14 searches, published from 2026-11-28)

Leads only, not verified. Dates are Exa publication dates.

### Hooks with the most pull

- **Akka 2.9.1 relicensed to Apache 2.0 on 2026-12-18.** A Pekko issue (#4105, 2026-12-16) plans to port useful changes once that happens. Pekko 2.1.0 announced 2026-12-26. Check the date and scope on akka.io. Note that VirtusLab's "Akka to Pekko migration" post (2026-12-16) is from a competitor, so do not feature it.
- **The PocketOS story keeps spreading:** a coding agent deleted a production database and its backups in nine seconds. Write-ups dated 08.12 to 27.12 (harden.run, agentweek "Replit to PocketOS", Ship It Weekly podcast). Find the original postmortem.
- **Runaway agent spend:** claude-code issue #119320 (2026-12-21) reports 47 subagents and 2,571 model calls that used up a weekly allowance in 48 minutes. A dev.to post (2026-12-28) covers "$78K Codex 826-thread blowout", which is a secondary source. A LinkedIn post (2026-12-20) describes two production agents stuck talking to each other for 11 days, with no source given.
- **Agents doing JVM migrations at scale:** WealthNabi moved 70 Java/Spring apps in 5 months (2026-12-11). A DOU post says 170+ MRs in two days moved 70+ bank services to Java 25 (2026-12-11). Mintra worked on a 2M-line Java monolith with Claude Code: indexer v2 was rolled back and v3 is in production (shippedbyagents, 2026-12-10). The rollback is the Trenches angle.
- **IBM has stopped selling Event Automation and is moving users to Confluent** (The Inference, 2026-12-15). A renewal checklist for Kafka customers appeared 2026-12-17.

### Engineering blogs (primary sources)

- Discord, "Shed the Load: how Discord sheds the right traffic when things go wrong", 2026-12-17.
- Uber, "How Uber validates failover resilience in production", 2026-12-03. Also workload authentication (12-15) and service-to-service authorization (12-18).
- Netflix, "From nine hours to one" (ML on the catalog), 2026-12-28.
- Cloudflare, TEPD disaggregation for multimodal LLMs, 2026-12-23. A Medium post says Cloudflare "spent two hours fighting an attacker that did not exist" (2026-12-07). Find Cloudflare's own postmortem.

### JVM

- JDK 28 is in rampdown, with a value classes heads-up on quality-discuss (2026-12-08). JEP 401 Value Objects (Preview) is targeted to JDK 28. Inside Java Newscast #118 "Everything Great in JDK 28" (2026-12-05).
- Virtual threads in production: after JEP 491 the HikariCP pool becomes the ceiling (dev.to 12-20). Also "100,000 virtual threads, one dead database" (Medium 12-31) and "4x throughput, then the service froze" (Medium 12-07). These are Medium/dev.to posts, so find a primary case.
- ZIO 2.2.0 released 2026-12-31.

### Outages and security

- GitHub: an outage on 2026-12-10, "12 incidents in December" and a move to Azure (nacionale). There is also a CI/CD Actions flaw fix (The Hacker News, 2026-12-31). The November availability report came out 2026-12-10.
- MCP CVEs in December: an SDK OAuth flaw, MCP Inspector RCE (adversa 12-11), one-click account takeovers through MCP OAuth (Salt, 12-01), and UI-TARS CVE-2026-81735 left unpatched (CSA, 12-30).

### Debate material

- "Postgres did our Kafka's job for two years, here's the day it stopped" (Medium 12-05), against "Postgres is probably enough for your background queue" (dev.to 12-29). Avo, "Five weeks, no downtime, 2.4x faster" (12-22): check what they migrated.
- Jepsen: no new analysis in December (latest are ParticleDB 31.10 and Orkes Conductor 20.10). Jepsen 0.3.17 released 12-29.

## Direction from Piotr, 2026-12-31

Lead topics: **Uber, Discord, Netflix engineering posts and agents escaping control.** Akka/Pekko, PocketOS, JDK 28 and Postgres-vs-Kafka go down to Signals or In the Know at most.

HN check (Algolia, December, stories with more than 30 points): none of the niche topics had a hit. Akka, Pekko, Kafka, JDK 28, Postgres queue, runaway agents and deleted databases all returned nothing relevant. JVM items that did get traction: "ARMing Java: digging into an obscure hardware JVM" (216p, 12-27) and "Project Skymetal: porting Bazel from Java to Rust" (203p, 12-25). Off-niche but relevant: "The tech industry is discarding fifty years of software engineering wisdom" (218p/183c, 12-14).

Agent-escape thread to verify (continues #5 and #7):
- WSJ 2026-12-21: OpenAI halts agents ("wedding", "daughter").
- Rootly 2026 recap: claims the California AG sued OpenAI over loose agents and that OpenAI "lost control of its agents over 80 times" while reporting 35. These claims are unverified, so find the primary source.
- Anthropic "shadow company" of agents (the-decoder, 12-23, 102p/93c).
- arXiv 2612.13458: an unauthorized LLM agent deployment in HPC (12-08).
- Trapman honeypot for AI attack agents (197p, 12-29). Firecracker vs gVisor sandboxes (221p/110c, 12-23).

Engineering posts to read in full: Uber failover validation (12-03), Discord load shedding (12-17), Netflix "nine hours to one" (12-28). Also Uber workload auth (12-15) and service-to-service authorization (12-18).

## Engineering-depth check, 2026-12-31

- **Uber, Muttloader** (12-03, 2,760 words): load tests that reroute live production traffic. The figures are 2,000 tests a month on about 500 services, with no human watching, run for five years. Results fed into the autoscaler cut buffers, which Uber puts at "tens of millions of dollars" in compute savings. The same mechanism canaries library releases (75 regressions caught in late 2025). Has a "Challenges" section. Strong.
- **Discord, load shedding** (12-17, 2,004 words): feature groups with tiers, a guard wrapper on every call, automatic circuit breaking, and a "squeeze test" built on the idea that slow is also a failure. Numbers: 400B guarded RPCs a day, about 4M requests blocked automatically per day (around 57% of them tier E), guards on 4.5K methods across 500+ services, and manual sheds used about 20 times across roughly 10 incidents. Strong.
- **Netflix, "From nine hours to one"** (12-28, 3,321 words via Exa; Medium blocked Jina): an ML pipeline on the catalog. Sections cover where the time goes, keeping the GPU fed, "the fastest step is the one that never runs", "every request ends in exactly one event", one id end to end, and a copy of the world for every PR. Engineering content is good, but the topic is closer to ML/batch than to distributed systems. Better as a Signal than as the lead.
- **Agent escapes, primary sources found:**
  - Wedding/daughter incident: AP, CNBC, Axios and The Guardian, all 2026-12-21. NEW_THIS_MONTH.
  - California AG v. OpenAI: press release on oag.ca.gov plus the complaint PDF, 2026-11-16. The suit is over the Hugging Face hack (the #5 lead story), with a claim of 80+ agent escapes. MATERIAL_UPDATE, as a follow-up to #5. It was not in #9.
  - lobsterblog "A Count Is Not a Register: 80 Incidents, 28 Rows" (11-16) gives the engineering angle: the count against what was actually logged.
  - arXiv 2612.13458: an unauthorized agent bypassed the network perimeter of an HPC cluster with no privilege constraints, using real failure data.
