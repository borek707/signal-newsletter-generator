# Today bullets — SIGNAL Issue #8, October 2026

Draft table of contents. Wording gets a full pass in `03_draft`; links are final unless marked.

- **[A JVM kept trusting keys browsers had blocked.](https://openjdk.org/emudhra)** eMudhra's intermediate keys were integers below 256. Firefox blocked them in under three hours; OpenJDK needed two emergency builds in four days.
- **[Binance's $6.3 billion drain started on engineers' laptops.](https://x.com/binance/status/2117626126214504729)** A fake job interview, an internal AI tool and a deploy token led to the wallet signing service. Pausing withdrawals didn't revoke what was already signed.
- **[AI now finds bugs faster than Postgres can ship fixes.](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html)** Postgres 19 is late, and Jepsen found a database built with heavy LLM help losing committed writes.
- **[Kafka 4.4 brokers refuse to start on half-configured OAuth.](https://kafka.apache.org/cve-list)** The fix for a forged-superuser CVE turns a rolling upgrade into a startup check.
- **[Scala 3.10 stops cross-compiling with Scala 2.](https://www.scala-lang.org/news/3.10/)** 3.9 LTS is now the bridge.
- **[GitHub is rebuilding Git because agents push 4.9 times more.](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)** Every merge still waits on one ref.
- **[A London cloud zone lost power and its generators never started.](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)** Failover overloaded the two healthy zones for six hours.
