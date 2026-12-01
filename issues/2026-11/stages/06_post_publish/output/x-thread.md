# X thread draft — SIGNAL #9 (not posted)

1/ An agent checks a balance, a risk flag and an order history. All three answers can be right for different moments. Before it approves a refund, which read needs the last committed write? SIGNAL #9 is live.

2/ Kafka projections let services publish once and feed many consumers. Each consumer moves at its own pace. For recommendations, lag may be fine. For payments and refunds, check authoritative state where the action commits.

3/ Reddit's Kafka rolls exposed a less obvious stale read: brokers kept connecting to old pod IPs after replacements. Turning off JVM DNS caching eliminated under-minimum-ISR episodes in broker-roll tests; controller rolls improved but still had episodes.

4/ Also in this issue: check the JDK inside Kafka brokers, Connect, Streams and clients for CVE-2026-114938. Exposure needs an affected JDK and AVX-512 VBMI hardware. Read the full issue: https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-9/
