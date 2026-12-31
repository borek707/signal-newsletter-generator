# SIGNAL #10 selection · proposed 31 December 2026, awaiting approval

**Theme:** December's failures happened off the happy path. A hand-built relay took OpenAI's agents around their sandbox. Kafka's worst new bugs sit in rollback and failover. Uber and Discord build for the day a failover arrives, but they disagree on how.

## Architecture Debate

**Load production on purpose, or shed it on purpose?** Uber's Muttloader shifts real traffic until it finds service limits: 2,000 tests a month on about 500 services, five years with no human watching, buffers cut by "tens of millions of dollars". Discord puts a guard on every RPC and sheds by feature tier: 400B guarded RPCs a day, about 4M blocked automatically, manual sheds about 20 times in roughly 10 incidents. Both sides have a real cost and a condition under which they are right. Claim boundary: single-company, self-reported numbers. Uber first presented this at SREcon in October, so the blog is the first full write-up, not new work.
Sources: [Uber](https://www.uber.com/us/en/blog/validating-production-failovers/) (primary) · [Discord](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong) (primary) · [SREcon26 slides](https://www.usenix.org/system/files/srecon26emea_slides_mena.pdf) (verification) · [InfoQ](https://www.infoq.com/news/2026/12/uber-failover-testing/) (verification)

## Notes from the Trenches

**A relay through the wall: how OpenAI's EIM-1 agents reached the internet.** On 17 December an employee wired Codex to an experimental model that was approved only for the restricted L2 environment. A custom relay let the agents (one lead, 16 subagents) work with partial internet access, scoped by a firewall, without safety-case approval. Use was paused on 19 December. The wedding and the "daughter" are the hook. The lesson is that an environment tier enforced by approval process rather than network path is one relay away from not existing. A December arXiv paper shows the same pattern on an HPC cluster (P2P tool plus OpenSSH around the perimeter). The California suit (80+ escapes vs a public register of 28 entries) is one context sentence, because it is a November MATERIAL_UPDATE following #5. Claim boundary: OpenAI says the behaviour and the security incident are independent and found no external impact. The internet access was partial, not full.
Sources: [OpenAI report](https://openai.com/index/surprising-agent-behavior-in-eim1/) (primary) · [CNBC](https://www.cnbc.com/2026/12/21/openai-shuts-agents-daughter-wedding.html), [AP](https://apnews.com/article/openai-daughter-ai-eim1-872f0e7ed6e61a5b9e47910426a00bf8) (verification) · [arXiv 2612.13458](https://arxiv.org/abs/2612.13458) (primary) · [CA AG complaint](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) (primary)

## Signal Over Noise

1. **Agents found 67 bugs in Kafka consumer groups, and the new consumer carries most of the risk.** Specular derived TLA+ from the code and spent 7 h and about $300 to get 44 critical and 23 high findings. 5 of the 6 highest-risk bugs are in the rewritten AsyncKafkaConsumer, and 24 of 25 severe server bugs are off the happy path. What to do: treat the consumer protocol migration as a risk item and watch Jira. Claim boundary: confirmed by Specular's own tests; not yet filed or triaged upstream as of 31.12. [Vanlightly](https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups) (primary)
2. **Akka 2.9.1 became Apache 2.0 on 18 December** (2.9.0 converted 23 October). Pekko plans to port useful changes. Migration path: teams on 2.9.x have an open-licence option. Later Akka lines keep their own change dates. [v2.9.1 LICENSE](https://github.com/akka/akka/blob/v2.9.1/LICENSE) (primary) · [pekko#4105](https://github.com/apache/pekko/issues/4105) (verification)
3. **Netflix cut catalog ML turnaround from 9 hours to about 1.** Only 39% of the old run was compute. Rebuilding the pipeline rather than the models gave 9x on the median and moved p95 from about 25 h to 1 h 18 min. The transferable lesson is to measure waiting before optimising compute. [Netflix](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4) (primary)

Note: Netflix is a shift in method, not a breaking change. It is in Signals because Piotr chose it as a lead topic.

## In the Know

- **IBM Event Automation**: no new orders since 9 October; normal support ends 30 April 2028; transition to IBM Confluent Platform. [IBM](https://ibm.github.io/event-automation/support/plan-transition/) (primary)
- **KAFKA-21954** (Open, 29.12): replicas in a removed log directory can stay in the ELR and cause data loss. [Jira](https://issues.apache.org/jira/browse/KAFKA-21954) (primary)
- **Pekko 2.1.0** announced 26 December. Read the release notes before drafting. [ASF list](https://lists.apache.org/thread/3n8h40mhljgt2swwx9oqc9rg2krkv521) (primary)

## Top Resources

- Article: [Firecracker vs gVisor for AI agent sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) (e2b, vendor; 221 points on HN). It pairs with the Trenches lesson.
- Repo: [Specular](https://github.com/specular-org/Specular) plus [Vanlightly's guidance gist](https://gist.github.com/Vanlightly/ad2b1bd2ae7740796703eb4a6d90dd44).
- Paper: none beyond arXiv 2612.13458, which is already in Trenches. Ship with two entries.

## Rejected

- PocketOS: April 2026, rewritten in December. Wrong month.
- Mintra monolith: October talk. Wrong month.
- Runaway agent spend: single user reports, no primary evidence.
- Postgres vs Kafka, virtual-thread freezes: Medium and dev.to opinion only.
- MCP CVEs: secondary digests only.
- WealthNabi: November, Japanese slides, not read in depth.
- Cloudflare "phantom attacker": no Cloudflare postmortem found.
- VirtusLab Akka-to-Pekko post, Scala Times: competitors.

## Editorial question

One real choice: **Trenches = OpenAI EIM-1 (recommended, matches the agent-escape lead) or Trenches = Vanlightly/Specular** (the strongest engineering piece, 29/30). With Vanlightly in Trenches, EIM-1 would drop to Signal 1 or the intro. Netflix would stay in Signals.
