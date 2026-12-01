# LinkedIn post draft — SIGNAL #9 (not posted)

An AI agent reads an account balance, a risk flag and an order history. Each answer may be correct for a different moment. Before the agent approves a refund, which one does it trust?

In this SIGNAL issue, we look at when an agent can use a Kafka projection and when it must check the state that authorizes an action.

We also unpack Reddit Engineering's Kafka rolling-restart investigation. A replacement pod had a new IP, but brokers kept reaching the old one through cached DNS. Disabling JVM DNS caching removed under-minimum-ISR episodes during broker rolls in Reddit's repeated tests; controller rolls improved, but the fix is incomplete.

One check for this week: Apache Kafka's JDK advisory covers more than brokers. Connect, Streams and clients can also be exposed when the affected JDK runs on the specified x86-64 CPU feature.

Read SIGNAL #9: https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-9/
