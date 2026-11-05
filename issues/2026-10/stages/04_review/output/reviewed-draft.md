---
title: "SIGNAL October 2026: AI on Both Sides of the Bug, a JVM That Kept Trusting Bad Keys, and a Drain That Started on Engineers' Laptops"
description: >-
  AI found real CVEs and slowed Postgres 19. A JVM trusted keys browsers had
  blocked. Binance was drained through its own signing service.
excerpt: >-
  The attack came through the tools you trust: a certificate authority's
  guessable keys, an exchange's own signing service, and AI reviewers that find
  bugs faster than maintainers can fix them. Plus Kafka 4.4's new startup
  checks, Scala 3.10 and GitHub rebuilding Git for agents.
authors:
  - piotr_borkowicz
date: 'TBD'
tags:
  - scala
  - jvm
  - kafka
  - distributed-systems
  - ai
  - security
draft: true
---

# SIGNAL: What matters in distributed systems

**October 2026 | Issue #8**

Welcome back. This month the damage came through tools people trust. A certificate authority generated private keys from integers below 256, and Firefox [blocked them in under three hours](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449). A default JVM needed [two emergency builds within four days](https://openjdk.org/emudhra), and the first one wasn't enough. Binance [had $6.34 billion drained through its own wallet signing service](https://x.com/binance/status/2117626126214504729) after attackers worked their way across three engineers' machines. Meanwhile AI reviewers found real CVEs in Kafka and Camel, and a Postgres committer [says the bug flood is why Postgres 19 is late](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html).

---

## Today: What to watch this month

- **[A JVM kept trusting keys browsers had blocked.](https://openjdk.org/emudhra)** eMudhra's intermediate keys were integers below 256. Firefox blocked them in under three hours. OpenJDK needed two emergency builds within four days.
- **[Binance's $6.34 billion drain started on engineers' laptops.](https://x.com/binance/status/2117626126214504729)** A fake job interview, an internal AI tool and a deploy token led to the wallet signing service. Pausing withdrawals didn't revoke what was already signed.
- **[AI now finds bugs faster than Postgres can ship fixes.](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html)** Postgres 19 is late, and Jepsen found a database built with LLM help losing committed writes.
- **[Kafka 4.4 brokers refuse to start on half-configured OAuth.](https://kafka.apache.org/community/cve-list/)** The fix for a forged-superuser CVE turns a rolling upgrade into a startup check.
- **[Scala 3.10 stops cross-compiling with Scala 2.](https://www.scala-lang.org/news/3.10/)** 3.9 LTS is now the bridge.
- **[GitHub is rebuilding Git for agent-scale traffic.](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)** Pushes grew 4.9 times in a year, and merges into trunk still wait on one ref.
- **[A London cloud zone lost power and its generators didn't start.](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)** Failover then overloaded the two healthy zones, and the region stayed degraded for six hours.

---

## The Architecture Debate: AI Is on Both Sides of the Bug

**The finders shipped real CVEs.** Apache Kafka [disclosed twelve CVEs](https://kafka.apache.org/community/cve-list/) in one batch. The one that lets a principal with no grants [read arbitrary broker files](https://lists.apache.org/thread/wlsls47wfhmz5hjx3qj35m2j8m4ovdqr), CVE-2026-112375, credits two reporters: Arthur Chan of Ada Logics and Anthropic Research, and OpenAI Codex Security. Apache Camel [published 38 security advisories](https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/) in one day, 13 of them high: "Twenty-eight come from findings made by Claude as part of the Glasswing initiative at the Apache Software Foundation, and ten were reported by security researchers."

**The fixers are paying for it.** Postgres committer Robert Haas [writes that Postgres 19](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) "most likely won't be released until November". Over the same April-to-September window as last year, commits back-patched to the release in progress rose by more than 60%, and commits back-patched to an older release too went from 248 to 433, more than 74%. "The short answer is that LLMs happened." The project reverted three major features before release: `UPDATE`/`DELETE FOR PORTION OF`, SQL/PGQ and `MERGE`/`SPLIT PARTITION`. Spring [moved its whole portfolio to one monthly release day](https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges), with the first train on 22 October, after "nearly 80 new community provided security reports a month since March", and Oracle's [October Critical Patch Update](https://www.oracle.com/security-alerts/cpuoct2026.html) page now lists a security release on the third Tuesday of each month.

**The authors are on the other side of the ledger.** Jepsen [tested ParticleDB](https://jepsen.io/analyses/particledb-1.1.4), a database Orkes built "with LLM assistance", and found 96 issues. "Most issues required just a single server, single client, and no faults." By the last version Jepsen tested, it "continued to lose committed writes during normal operation with the default occ transaction mode." The homepage said "formally proven"; "no TLA+ specification was available". On the development process: "LLM tooling repeatedly claimed that bugs had been fixed when, in fact, they had not." Jepsen recommends halting further deployment. Orkes paid for the analysis and says 1.1.19-rc.13 fixes the remaining issues, which Jepsen hasn't retested.

**The case for more AI in the loop.** The Kafka and Camel findings are real, rated and fixed. A bug found by a model and fixed by a maintainer is a bug an attacker no longer gets. This side is right when the model finds and humans decide: the report goes through the same triage, the fix through the same review.

**The case for caution.** Finding got cheaper; fixing, reviewing and back-porting didn't. Haas: "LLMs can draft fixes, but those fixes aren't always correct or compliant with PostgreSQL standards. So, they still need to be reviewed and committed by humans, and those humans have not gotten any smarter between 2025 and 2026." Postgres paid in reverted features and a later release, and teams running its stable branches pay in patch volume. When the model also writes the code and judges its own fix, the ParticleDB report shows what happens: fluent claims of correctness with no artefact behind them.

**Some of this is still inference.** The Postgres numbers are commit counts; the cause is one committer's reading of them. The post considers the alternative, committers making more mistakes, and says "I don't think anyone who works on the project really believes that's the main cause." It also calls the delay not "particularly concerning". ParticleDB isn't a JVM system and runs mainly inside Orkes' own Conductor clusters. Nobody has published a count of how many CVEs across open source came from AI tooling.

**Scalac angle:** Use models as finders and second reviewers, not as judges of their own fixes. A fix a model claims needs a failing test that now passes, checked by a person. For your dependency stack, plan for more CVEs per month: a fixed monthly upgrade day, like Spring's and Oracle's, plus a written out-of-band path for critical CVEs. When a vendor says "formally proven", ask for the spec.

---

## Notes from the Trenches: Your JVM Kept Trusting Keys Browsers Had Already Blocked

**The problem:** Eight intermediate certificates from eMudhra, an Indian certificate authority, had private keys that "all used integers less than 256. That is, the private keys are effectively all-zeroes apart from the last byte", as Mozilla's Dennis Jackson [put it in the bug](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c5). Six were TLS intermediates trusted by Chrome, Mozilla, Microsoft and Apple. Sectigo had cross-signed them, so sixteen certificates carried the bad keys. eMudhra says they sat in public, audited, for about 18 months.

**Browsers got a push. The JVM got a release.** The report reached Mozilla's incident address at 20:06 UTC on 17 October. [Chrome blocked the keys](https://emudhra.we-have-a-problem.com/) through CRLSet at 22:46 and Firefox through OneCRL at 22:59. Microsoft followed three days later and Apple two days after that, through lists that update on their own. A default JVM trusts its own `cacerts` file and leaves revocation checking off: the [JSSE Reference Guide](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html) lists `com.sun.net.ssl.checkRevocation` with a default of `false`. So the fix had to be a new JDK build.

**The first fix wasn't enough.** Four days later OpenJDK [shipped emergency builds](https://openjdk.org/groups/vulnerability/advisories/2026-10-21) for CVE-2026-91403 that added the bad certificates to `blocked.certs`. The same day, [Sonatype showed](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass) that a fingerprint blocklist can be bypassed by re-encoding a still-valid certificate. Three days after that, a [second advisory](https://openjdk.org/groups/vulnerability/advisories/2026-10-24), CVE-2026-114820, listed those emergency builds as still affected. The real fix, [JDK-8395690](https://github.com/openjdk/jdk/commit/8e492bf50b), removes four roots from `cacerts`, including Sectigo's `comodoaaaca`, which Chrome and Mozilla had already removed in April 2025.

**The keys were usable after revocation.** A participant in the Mozilla bug [counted 107,107 certificates](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c44) signed with six of the eight keys and logged after revocation; 106,050 are proof-of-concept certificates for google.com. That shows anyone could sign with the keys. It isn't evidence of attacks on JVM clients. eMudhra [argues](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c43) that a client checking revocation "has not been exposed since the revocation". The community comment answers that all but two of these certificates carry no revocation pointer, so only clients that check each CA certificate in the path, get a pushed blocklist or have dropped the roots reject them. eMudhra has since [announced it is leaving the public TLS business](https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business).

**The solution, from [openjdk.org/emudhra](https://openjdk.org/emudhra):** check first, then update, or remove the roots, or turn on revocation, in that order of preference. OpenJDK says to act now, "even if you have updated your runtime in the past few days."

Check any JVM, JDK 8 or later. [`CheckCerts.java`](https://cr.openjdk.org/~mr/CheckCerts.java) exits with status 1 when a bad root is present, so it can gate a CI job:

```bash
java CheckCerts.java
```

Preferred: install a runtime whose release notes mention JDK-8395690, CVE-2026-114820. Otherwise, back up the keystore and remove the four roots (JDK 11 and later):

```bash
keytool -delete -cacerts -alias "emsignrootcag1 [jdk]"
keytool -delete -cacerts -alias "emsignrootcag2 [jdk]"
keytool -delete -cacerts -alias "emsigneccrootcag3 [jdk]"
keytool -delete -cacerts -alias "comodoaaaca [jdk]"
```

Or else turn on revocation checking for TLS:

```bash
java -Dcom.sun.net.ssl.checkRevocation=true -Dcom.sun.security.enableCRLDP=true ...
```

On Debian and Ubuntu, updating `ca-certificates-java` isn't enough because of a long-standing packaging bug. As root:

```bash
rm -f /etc/ssl/certs/java/cacerts
update-ca-certificates --fresh
```

**Three places the update doesn't reach.** A GraalVM native image [captures the build machine's trust store](https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/) at build time, so a patched JDK on the server changes nothing until you rebuild. JREs bundled in vendor software stay as shipped: Oracle's [advisory](https://www.oracle.com/security-alerts/alert-cve-2026-114820.html) now lists Oracle Database Server and OPatch among affected products. And base images lag: some Temurin container images, for JDK 17, 11 and 8, [were still pending](https://github.com/adoptium/temurin/issues/317) at month end.

**Scalac angle:** Treat `cacerts` as a deployable artefact with an owner. Run `CheckCerts.java` in CI for each image you build, and alert on OpenJDK vulnerability advisories, not only on quarterly CPUs. Then inventory the JVMs you didn't build: native images, base images and runtimes inside vendor products. That's where the eMudhra roots still are. Turning on revocation checking is the third option on OpenJDK's list, and the bug thread shows why: some of the certificates that matter carry no revocation pointer to check.

---

## Binance: The Drain Started on Engineers' Laptops

**Binance's [initial findings](https://x.com/binance/status/2117626126214504729) trace the path back to June.** An engineer on the wallet DevOps team installed a tampered Homebrew while setting up "a popular AI coding tool". Binance caught it, replaced the device and rotated credentials. In September a second engineer took an "assignment" repository from a fake job interview and ran it on a work computer; malware swapped Homebrew's `pyenv` and wasn't detected by endpoint protection. Nine days before the theft, the attackers used that machine "and used an internal AI tool to gain control over" two more engineers' machines, and found a container deployment token on one of them.

**The signing service did the rest.** On the day, the attackers deployed a container and reached "an internal wallet signing service to initiate transactions outside the normal withdrawal process". Five hot wallets started sending at 20:05 UTC. [TRM Labs](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history) counts ten chains and says wallets with "different chains, key types and signing schemes" all signed for the attacker within about half an hour. Most of the value left in about twenty minutes. The [FBI](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack) attributes the theft to North Korea's TraderTraitor.

**The kill switch didn't cover what was already signed.** The attackers used the signing service to authorise EIP-7702 delegations, which let their code act for the wallet on-chain. "Suspending withdrawals alone could not stop all unauthorized asset movements." Because the hot wallet used multi-party computation, "there was no single private key that could be used to immediately revoke" the delegation; Binance had to develop a procedure during the incident. The last unauthorised transfer finalised at 23:56 UTC. Binance cleared the delegation at 00:10 UTC the next day, about four hours after the first transfer.

**This is an initial report.** Binance says some technical details will stay confidential and that it is engaging independent security firms for further review. It doesn't say when withdrawals were suspended or how the internal AI tool gave the attackers control of other machines. Binance puts the loss at $6.34 billion, with $2.85 billion frozen or intercepted and 98% of the affected assets replenished; TRM puts it at $6.36 billion at time-of-theft prices.

**Scalac angle:** List each path that can sign or deploy without going through your normal approval flow, and treat each one as production. A deploy token on a laptop is a production credential. Your kill switch has to cover authority you've already handed out, such as tokens, delegations and leases, along with new requests. Rehearse revoking it before you need to. If your developers install tools through Homebrew or `curl | sh`, the developer workstation is part of your supply chain.

---

## Signal Over Noise: Three Things That Change Under You

### 1. [Kafka's new patch set: forged superuser tokens, and 4.4 brokers that refuse to start.](https://kafka.apache.org/community/cve-list/)

The worst of the twelve, [CVE-2026-110985](https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl), rated important, affects brokers using SASL/OAUTHBEARER without `sasl.oauthbearer.jwks.endpoint.url`. The validator "silently falls back to ClientJwtValidator, which does not verify the JWT signature", so an unauthenticated attacker can "forge a token asserting any principal - including configured superusers". Affected: 4.1.0 to 4.1.2, 4.2.0 to 4.2.1 and 4.3.0. From 4.2.2, 4.3.1 and 4.4.0, a broker in that state "fails to start with a ConfigException". Older versions can close the hole without upgrading by setting `sasl.oauthbearer.jwks.endpoint.url` on each OAUTHBEARER listener.

A second fix, for [CVE-2026-110952](https://lists.apache.org/thread/20wyf37mx05n4ytol69kq64kfj1gy6p4), rated moderate, goes further in 4.4.0 only. Since KIP-768 in Kafka 3.1, issuer and audience weren't checked by default, which matters mainly when one JWKS endpoint signs for more than one issuer. A 4.4.0 broker with a JWKS endpoint now "fails to start unless both `sasl.oauthbearer.expected.issuer` and `sasl.oauthbearer.expected.audience` are set". The [4.4 upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/) carry more changes: protocol readers reject arrays over 1,000,000 elements before allocating (also in 4.3.2), `broker.id` is deprecated for removal in 5.0, and under KIP-1170 a broker must be "the same version as, or newer than, the kafka-storage tool that formatted its directory".

Before you roll: validate OAUTHBEARER config on a staging broker, because the failure mode is a broker that won't start, and the 110985 check isn't in the upgrade notes. Set issuer and audience rather than the `allow.unverified` opt-outs. Upgrade the storage tool last in your IaC pipelines, since KIP-1170 removes the path back.

### 2. [Scala 3.10 ends cross-compilation with Scala 2.](https://www.scala-lang.org/news/3.10/)

The first Scala Next release after the 3.9 LTS removes the legacy features that let one codebase compile on both. "Cross-compilation between Scala 2 and 3.10 is no longer supported because of the removed legacy features," say the release notes, and "it is expected that cross-compiled libraries will remain on Scala 3.9 LTS indefinitely." Binary compatibility stays. Implicit search now "only considers instances that are accessible at the call site", so the compiler stops finding givens hidden in private companions, and `A with B` as a type is now an error.

Scala 2 itself [has a new maintainer](https://scala-lang.org/blog/scala2-maintenance.html): the Scala 2 team moved to a different company's open-source team, which will maintain 2.12 and 2.13 "as long as necessary".

Applications on Scala 3 can move to 3.10. Libraries that still cross-build stay on 3.9 LTS and should drop Scala 2 before taking 3.10. If you maintain a library that hides givens in a private companion, the notes are direct: "publish a fix before users move to 3.10 - users usually cannot work around it in their own code." Run `-source:3.4-migration -rewrite` to turn `with` into `&`, and use MiMa 1.2.1 or later.

### 3. [GitHub is rebuilding Git for agents, after pushes grew 4.9 times in a year.](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)

Pushes to GitHub grew from 0.69 billion to 3.35 billion a month in a year, and Actions runs passed 3.26 billion in September. Each repository lives on five replicas by default, and each write takes a repository-wide lock through a three-phase commit. GitHub's [second post](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/) describes the change: the quorum moves from the whole repository to individual refs, which gave 3 to 4 times the write throughput for writes to different refs in internal testing. A "virtual replica" makes Azure Blob Storage a quorum member. The "up to 35 times" in part one is an internal benchmark of an architecture still in development, and part three isn't out yet. GitHub is owned by Microsoft, and the storage is Azure.

GitHub also had three incidents this month. On the 7th, during routine machine replacement, a node in a database-routing quorum [joined with outdated records](https://www.githubstatus.com/incidents/djlmxz2zd0j7), became leader and sent writes to retired database servers. An automated task that "did not honor the pause", a regression from a Puppet update, put it back in charge 96 minutes later. The other two came from the move to the cloud: on the [19th](https://www.githubstatus.com/incidents/8tzbpcnl75jp), an Actions service lost connections to cache servers in one cloud region and "immediately retried them from every server at once", overloading the shared link between GitHub's data centre and that region; a rate limit for exactly this was still in shadow mode. On the [30th](https://www.githubstatus.com/incidents/pwxsjgnvrk6b), maintenance on a gateway to Redis in Azure's Central US region set off another connection storm, with about 90% of connection attempts failing.

If agents write to your repositories, the bottleneck is the ref everyone merges into, and per-ref quorum doesn't help there: "Merges contend on one reference." Give agents their own branches and batch merges through a queue. If you run Git hosting yourself, measure push latency per ref before your agent count grows.

---

## In the Know

**[A London cloud zone lost power, and "multi-zone" degraded the region.](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)** With one utility feed locked out for maintenance, a cable fault took out the other, and the generator controller read voltage on the locked-out line, so the generators didn't start. Failover traffic saturated the two healthy zones, regional control planes kept calling into the dead one, and some failovers failed for lack of capacity. Impact lasted 6 hours 8 minutes across 40 Google Cloud products, including its managed Kafka.

**[A durable workflow engine ran tasks twice in a healthy cluster.](https://jepsen.io/analyses/orkes-conductor-5.3.2)** Jepsen found Orkes Conductor, originally Netflix Conductor, running the same task on two workers about once every six hours with no faults injected, and three bugs that abandoned, lost or falsely completed workflows. Orkes says 5.5.6 fixes them. Orkes promises "at most one visible successful execution" per task, which isn't the same as one execution, so your task code still has to be idempotent.

**[The MCP Java SDK executed tool calls from cross-origin browser requests.](https://github.com/modelcontextprotocol/java-sdk/security/advisories)** On the stateless Servlet transport, a `text/plain` POST skipped the CORS preflight, so a web page could trigger `tools/call` on a local or internal server without Origin checks or OAuth. Two more advisories cover sessions that were never removed and leaked exception messages. Fixed in `mcp-core` 0.18.5, 1.1.5 and 2.1.0. Spring AI 2.0.2 and 2.1.0-RC1 pin 2.1.0; Spring AI 2.0.1 and earlier pull vulnerable versions. LangChain4j ships its own MCP client and isn't affected through this SDK.

**[Kafka 3.9.3 may happen after all.](https://lists.apache.org/thread/wj61dhsd6tfhj38tdfb017qydob14gz0)** Chia-Ping Tsai proposed an unplanned 3.9.3 for "critical bugs related to ZK migration", the only supported way into KRaft, and later added back-ports of the new CVE fixes. Mickael Maison pointed out that 3.9 isn't marked as supported any more. [KIP-1362](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/440303727/KIP-1362+Add+a+rollback-compatible+storage+format+option+for+KRaft+migration), which would make the migration rollback-safe, is still under discussion with two non-binding votes. Nothing has shipped. If you're still on ZooKeeper, read the thread before you plan the move.

**[TornadoVM wrote its own GPU compiler after JVMCI left HotSpot.](https://github.com/beehive-lab/TornadoVM/releases/tag/v8.0.0)** In Issue #7 we noted that JDK 27 removed JVMCI. TornadoVM 8.0.0 replaces its vendored Graal with TC, a compiler in plain Java that emits CUDA, OpenCL or Metal. On an RTX 4090 it [passes 1,539 CUDA tests](https://github.com/beehive-lab/TornadoVM/pull/1228) against Graal's 1,516, unblocks Leyden AOT caches and Native Image, and the whole project moves to the Apache 2.0 licence.

---

## Top Resources

**Repo to watch:** [llm-d/llm-d](https://github.com/llm-d/llm-d)

Kubernetes-native distributed inference on top of vLLM or SGLang, now at [v1.0.0](https://github.com/llm-d/llm-d/releases). The release targets shared fleets: priority- and fairness-aware flow control with load shedding "so latency-sensitive requests and bursty agent workloads share a fleet without starving one another", router high availability and separate prefill and decode pools. The release notes admit that some goals didn't land. Read it if agents and interactive users share your GPUs.

**Article to read:** [OpenAI: Scaling storage for one billion users, part two](https://openai.com/index/scaling-storage-one-billion-users-part-two/)

OpenAI's Habitat platform serves over 500 PB, with Azure Cosmos DB underneath. The team moved from one shared container to dedicated containers per service to stop noisy neighbours, then back to shared by default, because per-team capacity planning didn't work. The return needed hot-key throttling, request priorities and a new serverless mode the Azure team built for them, so it isn't a recipe you can copy as is. It also describes a late-2024 regional failover that took hours and a failback that caused a second outage.

**Paper to read:** [Minions: a virtual GPU cloud built on idle Apple Silicon](https://machinelearning.apple.com/research/distributed-gpu-cloud)

Three pages from Apple researchers ([arXiv 2610.12970](https://arxiv.org/abs/2610.12970)) on pooling the GPUs of office Macs for inference. Executors pull subtasks over REST, a PostgreSQL unique constraint decides who gets each one, and a watchdog requeues work when a laptop stops sending its five-minute heartbeat. There's "intentionally" no central scheduler, and participation is opt-in: "team members may send Slack messages requesting others to temporarily run the Minion Executor." The paper reports queue times dropping from "up to 10+" hours to minutes, with no device counts or throughput numbers.

---

**What is SIGNAL?** A monthly, opinionated newsletter for JVM and Scala teams who run real distributed systems. Each issue has three sections: Architecture Debate, Notes from the Trenches, Signal Over Noise, and focuses only on changes and incidents that matter in production, not on hype or vendor marketing.

Scalac builds high-throughput systems in Scala, Java, and Rust; SIGNAL is the filter we wish we had when making our own architecture bets.

**Got a story for SIGNAL?** [Send it our way.](https://scalac.io/contact-us/) We read every submission.

---

## References

- [Robert Haas: Postgres 19 is late, and it's AI's fault](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html)
- [The Register: Postgres 19 delayed after AI reviewers find more bugs than humans can fix](https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-find-more-bugs-than-humans-can-fix/5303471)
- [Jepsen: ParticleDB 1.1.4](https://jepsen.io/analyses/particledb-1.1.4)
- [Apache Kafka CVE list](https://kafka.apache.org/community/cve-list/)
- [Apache Camel security advisories, 4.23.0](https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/)
- [Spring: Releasing Spring for Modern Challenges](https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges)
- [Oracle Critical Patch Update, October 2026](https://www.oracle.com/security-alerts/cpuoct2026.html)
- [Mozilla bug 2083449: eMudhra key compromise](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449)
- [OpenJDK: eMudhra guidance](https://openjdk.org/emudhra)
- [Dennis Jackson: eMudhra incident timeline](https://emudhra.we-have-a-problem.com/)
- [eMudhra: exit from the global SSL/TLS certificate business](https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business)
- [OpenJDK vulnerability advisory, 2026-10-20](https://openjdk.org/groups/vulnerability/advisories/2026-10-20)
- [OpenJDK vulnerability advisory, 2026-10-21 (CVE-2026-91403)](https://openjdk.org/groups/vulnerability/advisories/2026-10-21)
- [OpenJDK vulnerability advisory, 2026-10-24 (CVE-2026-114820)](https://openjdk.org/groups/vulnerability/advisories/2026-10-24)
- [JDK commit 8e492bf50b: JDK-8395690 CA certificate improvements](https://github.com/openjdk/jdk/commit/8e492bf50b)
- [CheckCerts.java](https://cr.openjdk.org/~mr/CheckCerts.java)
- [JSSE Reference Guide](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html)
- [Sonatype: The limits of fingerprint blocklists](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass)
- [GraalVM: Certificate management in Native Image](https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/)
- [Oracle Security Alert CVE-2026-114820](https://www.oracle.com/security-alerts/alert-cve-2026-114820.html)
- [adoptium/temurin#317](https://github.com/adoptium/temurin/issues/317)
- [Binance: initial findings](https://x.com/binance/status/2117626126214504729)
- [TRM Labs: North Korea steals USD 6.36 billion from Binance](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history)
- [FBI: North Korea responsible for $6 billion Binance attack](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack)
- [Kafka 4.4 upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/)
- [Scala 3.10 release notes](https://www.scala-lang.org/news/3.10/)
- [Scala 2 maintenance announcement](https://scala-lang.org/blog/scala2-maintenance.html)
- [GitHub: Building Git infrastructure for agent-scale development](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)
- [GitHub: The bridge to agent-scale Git infrastructure](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/)
- [GitHub status: incident of 7 October](https://www.githubstatus.com/incidents/djlmxz2zd0j7)
- [Google Cloud incident report: europe-west2](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)
- [Jepsen: Orkes Conductor 5.3.2](https://jepsen.io/analyses/orkes-conductor-5.3.2)
- [MCP Java SDK security advisories](https://github.com/modelcontextprotocol/java-sdk/security/advisories)
- [TornadoVM 8.0.0 release](https://github.com/beehive-lab/TornadoVM/releases/tag/v8.0.0)
- [llm-d releases](https://github.com/llm-d/llm-d/releases)
- [OpenAI: Scaling storage for one billion users, part two](https://openai.com/index/scaling-storage-one-billion-users-part-two/)
- [arXiv 2610.12970: Minions](https://arxiv.org/abs/2610.12970)
- [Kafka CVE-2026-110985](https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl)
- [Kafka CVE-2026-110952](https://lists.apache.org/thread/20wyf37mx05n4ytol69kq64kfj1gy6p4)
- [Kafka CVE-2026-112375](https://lists.apache.org/thread/wlsls47wfhmz5hjx3qj35m2j8m4ovdqr)
- [GitHub status: 19 October Actions incident](https://www.githubstatus.com/incidents/8tzbpcnl75jp)
- [GitHub status: 30 October Actions incident](https://www.githubstatus.com/incidents/pwxsjgnvrk6b)
- [Kafka dev@: 3.9.3 release discussion](https://lists.apache.org/thread/wj61dhsd6tfhj38tdfb017qydob14gz0)
- [KIP-1362](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/440303727/KIP-1362+Add+a+rollback-compatible+storage+format+option+for+KRaft+migration)
- [TornadoVM PR #1228](https://github.com/beehive-lab/TornadoVM/pull/1228)
- [Apple: Minions](https://machinelearning.apple.com/research/distributed-gpu-cloud)
