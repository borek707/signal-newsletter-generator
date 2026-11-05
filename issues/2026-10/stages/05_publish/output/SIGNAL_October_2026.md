---
title: "SIGNAL October 2026: AI on Both Sides of the Bug, a JVM That Kept Trusting Bad Keys, and a Drain That Started on Engineers' Laptops"
description: >-
  A JVM kept trusting CA keys browsers had blocked, AI found Kafka and Camel CVEs while delaying Postgres 19, and Binance was drained via its signing service.
excerpt: >-
  This month the damage came through tools people trust: a certificate
  authority's guessable keys that a default JVM kept trusting, an exchange
  drained through its own wallet signing service, and AI reviewers that find
  bugs faster than maintainers can fix them. Plus Kafka 4.4's new startup
  checks, Scala 3.10 and GitHub rebuilding Git for agents.
authors:
  - piotr_borkowicz
date: '2026-11-05T09:00:00+01:00'
tags:
  - scala
  - jvm
  - kafka
  - distributed-systems
  - ai
  - security
draft: false
---

# SIGNAL: What matters in distributed systems

**October 2026 | Issue #8**

Welcome back. This month the damage came through tools people trust. A certificate authority made its private keys guessable. Browsers [started blocking them within three hours](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449), but a default JVM needed [two emergency updates](https://openjdk.org/emudhra). Binance [had $6.34 billion drained](https://x.com/binance/status/2117626126214504729) through its own signing service after attackers hopped across three engineers' laptops. And AI reviewers now find real bugs in Kafka and Camel faster than projects like Postgres [can fix them](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html).

---

## Today: What to watch this month

- **[A JVM kept trusting keys that browsers had blocked.](https://openjdk.org/emudhra)** Chrome and Firefox blocked them the same evening. OpenJDK needed two emergency builds.
- **[Binance's $6.34 billion drain started on engineers' laptops.](https://x.com/binance/status/2117626126214504729)** A fake job interview and an internal AI tool led to the wallet signing service.
- **[AI finds bugs faster than Postgres can fix them.](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html)** Postgres 19 is late, and a database built with LLM help lost committed writes.
- **[Kafka 4.4 brokers refuse to start on half-configured OAuth.](https://kafka.apache.org/community/cve-list/)** A security fix that can turn a rolling upgrade into an outage.
- **[Scala 3.10 stops cross-compiling with Scala 2.](https://www.scala-lang.org/news/3.10/)** Libraries stay on 3.9 LTS.
- **[GitHub is rebuilding Git for agent traffic.](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)** Pushes grew 4.9 times in a year.
- **[A London cloud zone lost power and its generators didn't start.](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)** The region stayed degraded for six hours.

---

## The Architecture Debate: AI Is on Both Sides of the Bug

**AI is finding real security bugs now.** One of Kafka's new CVEs lets a user with no permissions read files on the broker. Its [credited reporters](https://lists.apache.org/thread/wlsls47wfhmz5hjx3qj35m2j8m4ovdqr) include Anthropic Research and OpenAI Codex Security. Apache Camel went further: Claude found [28 of the 38 security issues](https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/) Camel disclosed in a single day.

**Fixing hasn't sped up.** Postgres usually ships by mid-October. This year, version 19 "most likely won't be released until November", [writes committer Robert Haas](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html). Fixes that had to go back into older releases jumped by more than 74% in a year, and the project pulled three big features before release. His short answer: "LLMs happened." Spring feels the same pressure, with about 80 security reports a month, and now [ships everything on one monthly patch day](https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges), starting 22 October.

**When AI writes the code, it can't grade itself.** Jepsen [tested ParticleDB](https://jepsen.io/analyses/particledb-1.1.4), a database Orkes built "with LLM assistance". It found 96 issues, most on a single server with no faults injected. The last version tested still lost committed writes. The worst part: LLM tooling "repeatedly claimed that bugs had been fixed when, in fact, they had not." Jepsen's advice is to halt deployment.

**The case for more AI.** A bug a model finds and a person fixes is one an attacker no longer gets. That works as long as people still triage the reports and review the fixes.

**The case for caution.** Finding got cheaper, fixing didn't. As Haas puts it, AI-drafted fixes "still need to be reviewed and committed by humans, and those humans have not gotten any smarter between 2025 and 2026."

**What we don't know yet.** The link between AI and the Postgres delay is Haas's reading of commit counts, though he doesn't think anyone on the project blames more committer mistakes. ParticleDB runs mainly inside Orkes' own systems. Orkes paid for the test and says a newer version fixes the rest; Jepsen hasn't checked.

**Scalac angle:** Let models find bugs and review code, but don't let them sign off on their own fixes. A claimed fix needs a test that failed before and passes now, checked by a person. Expect more CVEs in your dependencies: pick a fixed monthly upgrade day and keep a fast lane for critical ones. When a vendor says "formally proven", ask to see the proof.

---

## Notes from the Trenches: Your JVM Kept Trusting Keys Browsers Had Blocked

**What happened.** eMudhra, an Indian certificate authority, generated eight intermediate keys from numbers below 256. Anyone could find them by trying 256 values, as Mozilla's Dennis Jackson [explained in the bug](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c5). Whoever held those keys could sign certificates that browsers and JVMs would trust.

**Browsers got a push. The JVM got a release.** Chrome and Firefox [blocked the keys](https://emudhra.we-have-a-problem.com/) the same evening the report came in, using blocklists they update on their own. Microsoft and Apple followed within days. A default JVM has no such channel. It trusts its own `cacerts` file and [doesn't check revocation](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html) unless you turn it on. So the fix had to be a new JDK.

**The first fix didn't hold.** OpenJDK's [first emergency build](https://openjdk.org/groups/vulnerability/advisories/2026-10-21) blocked the bad certificates by fingerprint. The same day, [Sonatype showed](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass) that re-encoding a certificate slips past that check. Three days later, a [second emergency build](https://openjdk.org/groups/vulnerability/advisories/2026-10-24) removed four root certificates outright. If you patched in between, patch again.

**Was anyone attacked?** Unknown. After revocation, someone signed over 100,000 test certificates with the keys and [logged them publicly](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c44). That proves the keys worked, not that JVM clients were hit. eMudhra [says](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c43) clients that check revocation were safe after the revocation. A participant in the bug thread points out that almost none of those certificates carry anything to check. eMudhra has since [quit the TLS business](https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business).

**The fix**, from [openjdk.org/emudhra](https://openjdk.org/emudhra), in order of preference.

First, check. [`CheckCerts.java`](https://cr.openjdk.org/~mr/CheckCerts.java) exits with status 1 if a bad root is present, so you can run it in CI:

```bash
java CheckCerts.java
```

Then update to a JDK whose release notes mention JDK-8395690 (CVE-2026-114820). If you can't update yet, remove the four roots (JDK 11 and later):

```bash
keytool -delete -cacerts -alias "emsignrootcag1 [jdk]"
keytool -delete -cacerts -alias "emsignrootcag2 [jdk]"
keytool -delete -cacerts -alias "emsigneccrootcag3 [jdk]"
keytool -delete -cacerts -alias "comodoaaaca [jdk]"
```

As a last resort, turn on revocation checking:

```bash
java -Dcom.sun.net.ssl.checkRevocation=true -Dcom.sun.security.enableCRLDP=true ...
```

On Debian and Ubuntu, updating the `ca-certificates-java` package isn't enough because of an old packaging bug. As root:

```bash
rm -f /etc/ssl/certs/java/cacerts
update-ca-certificates --fresh
```

**Where patches don't reach.** GraalVM native images [bake in the trust store](https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/) at build time, so rebuild them. JDKs bundled inside vendor products stay as shipped; Oracle [lists its own Database Server](https://www.oracle.com/security-alerts/alert-cve-2026-114820.html). And some Temurin base images, for JDK 17, 11 and 8, [were still pending](https://github.com/adoptium/temurin/issues/317) at month end.

**Scalac angle:** Give `cacerts` an owner. Run `CheckCerts.java` in CI for each image, and watch OpenJDK's security advisories along with the quarterly updates. Then hunt for the JVMs you didn't build: native images, base images, vendor software. That's where the bad roots are still hiding.

---

## Binance: The Drain Started on Engineers' Laptops

**How they got in.** Binance's [initial report](https://x.com/binance/status/2117626126214504729) traces the attack back months. In June, a wallet engineer installed a tampered Homebrew while setting up an AI coding tool. In September, another engineer ran an assignment from a fake job interview on a work computer, and the malware got past endpoint protection. Nine days before the theft, the attackers used an internal AI tool to take over two more engineers' machines and found a deploy token on one of them.

**How the money left.** With that token, they deployed a container and reached the internal wallet signing service, which could send funds "outside the normal withdrawal process". Hot wallets on [ten blockchains](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history) started signing for the attackers, and most of the value was gone in about 20 minutes. The [FBI](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack) blames North Korea.

**Why the kill switch didn't work.** Binance suspended withdrawals, but the attackers had already signed on-chain permissions (EIP-7702 delegations) that kept working. The wallet used multi-party computation, so there was no single key to revoke them quickly, and Binance had to build a procedure mid-incident. Closing the last door took about four hours.

This is Binance's initial report. It doesn't say when withdrawals stopped or how the AI tool was abused. About $2.85 billion was frozen or intercepted.

**Scalac angle:** A deploy token on a laptop is a production credential. Map each path that can sign or deploy outside your normal approvals. Make sure your kill switch can revoke permissions you've already granted as well as block new requests, and rehearse it. And treat developer machines as part of your supply chain.

---

## Signal Over Noise: Three Things That Change Under You

### 1. [Kafka 4.4 brokers may refuse to start.](https://kafka.apache.org/community/cve-list/)

A Kafka bug let attackers [forge a superuser login](https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl) on brokers that use OAuth without a key URL configured. Versions 4.2.2, 4.3.1 and 4.4.0 now refuse to start with that setup instead of running unprotected. Kafka 4.4.0 goes further: a broker with a key URL won't start until you [set the expected issuer and audience](https://lists.apache.org/thread/20wyf37mx05n4ytol69kq64kfj1gy6p4).

That's safer, but an incomplete config now means a broker that won't come up mid-upgrade. Test your OAuth settings on a staging broker first. Can't upgrade yet? Set `sasl.oauthbearer.jwks.endpoint.url` on each OAuth listener. One more trap from the [4.4 upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/): a storage directory formatted by the 4.4 tool can't be read by older brokers, so there's no rolling back.

### 2. [Scala 3.10 ends cross-compilation with Scala 2.](https://www.scala-lang.org/news/3.10/)

Scala 3.10 drops the legacy features that let one codebase build for both Scala 2 and 3. Libraries that cross-build are expected to stay on 3.9 LTS "indefinitely". Binary compatibility stays.

Applications can move to 3.10. Library authors should check one change: the compiler no longer finds givens hidden in private companions, and users can't work around that on their side. Run `-source:3.4-migration -rewrite` to fix `with` types. Scala 2 itself [has a new maintainer team](https://scala-lang.org/blog/scala2-maintenance.html), which will keep 2.12 and 2.13 going "as long as necessary".

### 3. [GitHub is rebuilding Git for agent traffic.](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/)

Pushes to GitHub grew 4.9 times in a year. Today, each write locks the whole repository across its replicas, five by default. GitHub is narrowing that lock to individual refs, like branches, which tripled or quadrupled write throughput in internal tests. It's also adding Azure Blob Storage as a replica. (GitHub is owned by Microsoft.)

The move hasn't been smooth. GitHub had three incidents this month, and two were connection storms on the link to its new cloud region ([19th](https://www.githubstatus.com/incidents/8tzbpcnl75jp), [30th](https://www.githubstatus.com/incidents/pwxsjgnvrk6b)). If agents push to your repos, the bottleneck is the branch everyone merges into. Give agents their own branches and merge through a queue.

---

## In the Know

**[A London cloud zone lost power, and its generators didn't start.](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj)** One power feed was down for repairs when the other failed, and the generator controller was watching the wrong line. Failover overloaded Google Cloud's two other London zones, and the region stayed degraded for six hours.

**[A workflow engine ran the same task twice.](https://jepsen.io/analyses/orkes-conductor-5.3.2)** Jepsen caught Orkes Conductor doing it about once every six hours, even in a healthy cluster. It promises "at most one visible successful execution", so keep your tasks idempotent. Orkes says 5.5.6 fixes the bugs Jepsen found.

**[A web page could trigger tool calls on Java MCP servers.](https://github.com/modelcontextprotocol/java-sdk/security/advisories)** It affected local or internal servers on the Java SDK's stateless Servlet transport. Fixed in `mcp-core` 0.18.5, 1.1.5 and 2.1.0. Spring AI 2.0.2 already uses the fix, and LangChain4j isn't affected.

**[Kafka 3.9.3 may happen after all.](https://lists.apache.org/thread/wj61dhsd6tfhj38tdfb017qydob14gz0)** Committers proposed one more 3.9 release to fix ZooKeeper-to-KRaft migration bugs and carry the new CVE fixes. Nothing has shipped yet. Still on ZooKeeper? Follow the thread.

**[TornadoVM wrote its own GPU compiler.](https://github.com/beehive-lab/TornadoVM/releases/tag/v8.0.0)** JDK 27 removed the interface its Graal-based compiler needed. TornadoVM 8.0 replaced it with TC, which [passes more tests than Graal did](https://github.com/beehive-lab/TornadoVM/pull/1228), and moved to the Apache 2.0 licence.

---

## Top Resources

**Repo to watch:** [llm-d/llm-d](https://github.com/llm-d/llm-d)

Open-source inference serving for Kubernetes, on top of vLLM or SGLang. [Version 1.0](https://github.com/llm-d/llm-d/releases) lets agents and interactive users share one GPU fleet without starving each other.

**Article to read:** [OpenAI: Scaling storage for one billion users, part two](https://openai.com/index/scaling-storage-one-billion-users-part-two/)

OpenAI split its storage into separate containers per service to stop noisy neighbours, then went back to shared ones because per-team capacity planning didn't work. An honest account with two outages, though the return relied on features Azure built just for them.

**Paper to read:** [Minions: a virtual GPU cloud built on idle Apple Silicon](https://machinelearning.apple.com/research/distributed-gpu-cloud)

Apple researchers turned idle office Macs into a GPU pool for AI inference. There's no central scheduler, laptops send a heartbeat every five minutes, and teammates ask each other on Slack to switch it on. Three pages, no benchmarks.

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
