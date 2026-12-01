# SIGNAL #9 — social snippets (drafts, not posted)

1. An agent can read a balance, a risk flag and an order history that each describe a different moment. Before it approves a refund, which read must reflect the last committed write? [SIGNAL #9](https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-9/)

2. Reddit replaced a Kafka pod, kept its hostname and gave it a new IP. Brokers still called the old address. The JVM DNS cache was one part of the path; disabling it fixed broker rolls in repeated tests, while controller rolls improved only partly. [The incident in SIGNAL #9](https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-9/)

3. Treat a Kafka rolling restart as a failure test. Run it under load and watch where brokers actually connect after a pod gets a new address. [SIGNAL #9](https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-9/)
