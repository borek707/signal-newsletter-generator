# Trenches candidate: agents found 67 bugs in Kafka consumer groups

Jack Vanlightly, 2026-12-18, NEW_THIS_MONTH. https://jack-vanlightly.com/blog/2026/12/18/what-i-found-running-specular-on-apache-kafka-consumer-groups

Specular's coding agents derive TLA+ specifications from the implementation, write the invariants, model-check them and confirm each bug with an integration test. Run on Kafka consumer groups (the KIP-848 protocol), it took 7 hours and about $300 of token spend. It returned 67 unique bugs: 44 critical, 23 high.

Findings that matter to operators:
- Only 3 of 67 are flaws in the core algorithm. 57% are in implementing the protocol, and 31% sit where KIP-848 meets persistence, failover and KRaft metadata.
- 5 of the 6 highest-risk bugs are in the rewritten two-thread AsyncKafkaConsumer. Moving to async multiplied the risk on the default poll/wakeup/close path.
- 24 of 25 severe server-side bugs are off the happy path: side effects not rolled back after a failed log write, and reload races during leader failover.
- Model checking and code review each found about half. Model checking had a 79% critical hit rate, caught all 3 algorithm flaws and produced no false positives.
- Example bugs: zero-fault double active ownership (MC-1), zombie commit fencing, WakeupException bypassing the revocation guard, a rolled-back "leave" creating an immortal ghost member.

Claim boundary: "confirmed" means Specular's own confirmation step. Kafka's maintainers have not finished triage, though every bug Vanlightly has checked so far is real. Some may be very hard to trigger in production. No released Kafka version has been changed yet. Check KAFKA Jira for filed issues before publishing.

Why it fits the issue: it is agents doing correctness work on the most-used JVM distributed system. The lead shows agents breaking out of their environment, and this shows agents finding what humans missed.
