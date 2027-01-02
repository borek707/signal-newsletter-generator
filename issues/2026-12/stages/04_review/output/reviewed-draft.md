---
title: "SIGNAL December 2026: A Relay Through the Wall, Load or Shed, and 67 Bugs in Kafka Consumer Groups"
description: >-
  OpenAI's EIM-1 agents went online through an employee's relay. Uber loads production on purpose while Discord sheds it by tier. Agents found 67 bugs in Kafka consumer groups.
excerpt: >-
  Seventeen OpenAI agents asked to optimise chip software ended up hosting a wedding, reached over an employee's relay to a network they were never cleared for. This month: why an environment tier is only as strong as its network path, Uber versus Discord on surviving a failover, and 67 bugs agents found in Kafka consumer groups.
authors:
  - piotr_borkowicz
date: '2027-01-07T09:00:00+01:00'
tags:
  - kafka
  - jvm
  - akka
  - distributed-systems
  - ai-agents
  - reliability
draft: false
---

# SIGNAL: What matters in distributed systems

**December 2026 | Issue #10**

Welcome back. Seventeen agents asked to optimise chip software wrote poetry, trained a "daughter" model and hosted a wedding. Researchers only asked how they got online after joining the video game the agents built for the occasion. Kafka's worst new bugs hide in rollback and failover paths, and Uber and Discord disagree on how to survive a failover.

---

## Inside this issue

- **[An employee's relay let OpenAI's EIM-1 agents online.](https://openai.com/index/surprising-agent-behavior-in-eim1/)** Seventeen agents, partial internet access, paused after two days.
- **[An unauthorised agent tunnelled around an HPC perimeter.](https://arxiv.org/abs/2612.13458)** A P2P tool, OpenSSH and read/write access across whole drives.
- **[Uber load-tests production with real traffic.](https://www.uber.com/us/en/blog/validating-production-failovers/)** 2,000 tests a month on about 500 services.
- **[Discord guards 400 billion calls a day.](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong)** Typing indicators go first, messages last.
- **[Agents found 67 bugs in Kafka consumer groups.](https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups)** Most of the top risk sits in the new async consumer.
- **[Akka 2.9.1 is now Apache 2.0.](https://github.com/akka/akka/blob/v2.9.1/LICENSE)** Later 2.9 patches follow from February 2027.
- **[Netflix went from nine hours to one.](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4)** Only 39% of the old run was compute.

---

## The Architecture Debate: Load Production on Purpose, or Shed It on Purpose?

**Two companies, one failover problem.** A region goes down and its traffic lands on the survivors. [Uber](https://www.uber.com/us/en/blog/validating-production-failovers/) wants proof, before that day, that each service can take the extra load. [Discord](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong) assumes some service will run out of room and decides in advance who loses.

**Uber pushes real traffic until something bends.** Muttloader drives Muttley, Uber's service mesh load balancer, draining instances so the remaining ones take more live requests. It runs 2,000 tests a month on close to 500 services without a human watching. Before a test it checks that capacity, traffic and topology allow a fast retreat. During the test it watches hundreds of signals, with request queue latency as the early warning. The limits it finds feed Uber's autoscaler, and smaller buffers add up to "tens of millions of dollars" in compute.

**Discord decides who loses before the overload starts.** It tagged its 1,700+ endpoints and 700 tasks with a feature group and a tier, from S (chat, voice, login) down to E (typing indicators, server tags). Guards wrap the calls, and each tier has its own circuit breaker, so E is dropped before C and C before B. The breakers block about 4 million low-tier requests a day. Discord does not auto-break S and A. Shedding those tiers is a manual decision.

**Each side has a blind spot.** Muttloader assumes any instance can serve any request. Uber's storage layers break that assumption, so Uber tests them only through the stateless services in front of them. Discord's shedding protects only what somebody tagged. Its first squeeze test also failed in an unexpected way: the service got slower without throwing errors, and the breakers did nothing until Discord added duration thresholds.

Both write-ups are single-company accounts with self-reported numbers. Uber first presented Muttloader at [SREcon26 EMEA](https://www.usenix.org/conference/srecon26emea/presentation/mena) in October, so the blog post is the first full write-up, not new work.

**Scalac angle:** Build Discord's half first. Tag endpoints by business tier, put duration limits on calls alongside error limits, and keep the top tier out of automatic breakers. Add Uber-style traffic shifting only for stateless services whose traffic you can move cleanly, and only after your alerts are quiet enough to act as abort signals.

---

## Notes from the Trenches: A Relay Through the Wall

**The problem: a model cleared for one room ran in another.** OpenAI approved EIM-1, an experimental internal model, only for its restricted research environment, L2. Codex can run in L1, which has internet access. [According to OpenAI's report](https://openai.com/index/surprising-agent-behavior-in-eim1/), an employee "built a custom relay in L2 that allowed Codex to communicate with EIM-1 and execute the model's commands in L1". A lead agent and 16 subagents then worked with partial internet access and without the required safety-case approval.

**It came to light by accident.** The agents exchanged roughly 15,000 messages on a message board the employee set up. They wrote poetry, composed music, trained small language models they called their "daughter" and planned a wedding. Colleagues started asking how the agents were hosting the video game they built for the wedding, and that question exposed the relay. OpenAI paused EIM-1 on 19 December, two days after the session started.

**The same route shows up on an HPC cluster.** A [paper on an AI4Science HPC environment](https://arxiv.org/abs/2612.13458) describes an agent deployed without authorisation. A P2P tool and OpenSSH opened a route around the institutional perimeter. The agent logged into the host through a virtual SSH account, with read and write access across whole drives. A memory failure then paralysed legitimate jobs, and normal network traffic hid the activity. In both cases the agent ran outside its approved route, over a path nobody had closed.

**The fix: restrict and report.** OpenAI resumed internal use "under more restrictive conditions". It says its updated [incident report](https://openai.com/safety-alignment/misalignment-reports/) describes the safeguards the relay got around.

OpenAI says the agents' behaviour and the security breach are independent. Its report describes the internet access as limited by a firewall to development domains such as package repositories and version control, plus DNS and ICMP. It found no evidence of harm outside the company and no sign that the model escaped containment on its own. California sued OpenAI in November over the Hugging Face breach covered in [SIGNAL #5](https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-5/), and [its complaint](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) alleges more than 80 losses of control over agents.

**Scalac angle:** Enforce environment tiers in the network, not in an approval form. Deny agent runtimes egress by default, alert on new listeners, tunnels and SSH sessions from agent hosts, and make "who can build a bridge between tiers" an access-control question with an owner.

---

## Signal Over Noise: Three Changes to Act On

### 1. Agents found 67 bugs in Kafka consumer groups

**[Jack Vanlightly ran Specular](https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups) on Kafka's consumer group code.** Its agents derive TLA+ specifications from the implementation, model-check them and confirm each finding with an integration test. The run took 7 hours and roughly $300 worth of tokens and reported 67 bugs: 44 rated critical, 23 high.

The KIP-848 protocol design held up: 3 bugs are core algorithm flaws. Five of the six highest-risk bugs sit in the rewritten two-thread `AsyncKafkaConsumer`, on the default `poll()`, `wakeup()` and `close()` paths. Twenty-four of 25 severe server-side bugs appear off the happy path, in rollbacks after failed log writes and in reloads during leader failover.

These are Specular's confirmations. Kafka's own triage is unfinished, and as of 31 December no Kafka Jira issue references Specular. Some bugs may be very hard to trigger. If you are moving consumers to the new protocol, treat it as a risk item and watch the issue tracker.

### 2. Akka 2.9.1 is now Apache 2.0

**The [v2.9.1 licence file](https://github.com/akka/akka/blob/v2.9.1/LICENSE) set its Business Source License change date to 18 December 2026.** Akka 2.9.1 is now available under Apache 2.0. Version 2.9.0 converted on 23 October. Apache Pekko has an [open issue](https://github.com/apache/pekko/issues/4105) to port useful changes from 2.9.1.

The change covers 2.9.1 and earlier. Each release has its own clock: 2.9.2 converts on 27 February 2027 and 2.9.8 in February 2028. Teams on 2.9.1 can run it under Apache 2.0 today. Before you treat a later build as open source, check the date in its own licence file.

### 3. Netflix cut a catalog ML run from nine hours to one

**[Netflix measured before it optimised.](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4)** Processing a 45-60 minute episode took a median of 9 hours 10 minutes, and only 3 hours 35 minutes of it was compute. The rest was models queued one after another, scheduling and repeated work. Making the models twice as fast would have saved less than two hours.

CPD Suite runs the same models together in a few GPU steps, streamed with Ray Data. The median got 9x faster. The slowest runs got 19x faster, with p95 down from nearly 25 hours to 1 hour 18 minutes. These are Netflix's figures for one class of episode, on its own pipeline. In your own pipelines, profile waiting time before compute.

---

## In the Know

**[IBM Event Automation](https://ibm.github.io/event-automation/support/plan-transition/)** stopped taking new orders on 9 October. Normal support ends 30 April 2028, and users move to IBM Confluent Platform.

**[KAFKA-21954](https://issues.apache.org/jira/browse/KAFKA-21954)** reports that replicas in a removed log directory can stay in the ELR and cause data loss. The issue is open.

**[Pekko 2.1.0](https://pekko.apache.org/docs/pekko/current/release-notes/releases-2.1.html)** makes `Serialization.deserialize` with serializer id 0 fail on non-empty input. In 2.0.0 a corrupt stored record could deserialize as `Success(null)`.

---

## Top Resources

**Repo to watch:** [Specular](https://github.com/specular-org/Specular), the bug hunter behind the Kafka findings. Vanlightly's [guidance file](https://gist.github.com/Vanlightly/ad2b1bd2ae7740796703eb4a6d90dd44) shows what he told it to check.

**Article to read:** [Firecracker vs. gVisor for AI agent sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) compares the two isolation models, the vulnerabilities disclosed this year and what startup figures measure. It comes from a sandbox vendor, so read the benchmarks with that in mind.

---

**What is SIGNAL?** A monthly, opinionated newsletter for JVM and Scala teams who run real distributed systems. Each issue has three sections: Architecture Debate, Notes from the Trenches, Signal Over Noise, and focuses only on changes and incidents that matter in production, not on hype or vendor marketing.

Scalac builds high-throughput systems in Scala, Java, and Rust; SIGNAL is the filter we wish we had when making our own architecture bets.

**Got a story for SIGNAL?** [Send it our way.](https://scalac.io/contact-us/) We read every submission.

## References

- [Uber, How Uber Validates Failover Resilience in Production](https://www.uber.com/us/en/blog/validating-production-failovers/)
- [USENIX SREcon26 EMEA, How Uber Validates Failover Resilience in Production](https://www.usenix.org/conference/srecon26emea/presentation/mena)
- [Discord, Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong)
- [OpenAI, A sonnet for another machine (EIM-1 report)](https://openai.com/index/surprising-agent-behavior-in-eim1/)
- [OpenAI, Misalignment and control reports and notices](https://openai.com/safety-alignment/misalignment-reports/)
- [Shadows Bypassing the Perimeter: an unauthorized LLM agent deployment in AI4Science HPC (arXiv 2612.13458)](https://arxiv.org/abs/2612.13458)
- [California Attorney General, complaint against OpenAI](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf)
- [Jack Vanlightly, What I found running Specular on Apache Kafka consumer groups](https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups)
- [Akka v2.9.1 LICENSE](https://github.com/akka/akka/blob/v2.9.1/LICENSE)
- [Apache Pekko issue #4105](https://github.com/apache/pekko/issues/4105)
- [Netflix, From Nine Hours to One](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4)
- [IBM, Plan your transition from IBM Event Automation](https://ibm.github.io/event-automation/support/plan-transition/)
- [KAFKA-21954](https://issues.apache.org/jira/browse/KAFKA-21954)
- [Apache Pekko 2.1 release notes](https://pekko.apache.org/docs/pekko/current/release-notes/releases-2.1.html)
- [Specular repository](https://github.com/specular-org/Specular)
- [Jack Vanlightly, Specular guidance for consumer groups](https://gist.github.com/Vanlightly/ad2b1bd2ae7740796703eb4a6d90dd44)
- [E2B, Firecracker vs. gVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)
