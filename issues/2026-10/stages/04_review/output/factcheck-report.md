# SIGNAL #8 (October 2026) fact-check

Draft: `issues/2026-10/stages/03_draft/output/draft.md`. Checked 2026-11-04 against primary sources. Raw source dumps are in `scratchpad/research/src/` (Bugzilla REST JSON, GCP incidents.json, lists.apache.org email.lua, gh API, Jina reads of x.com, openai.com and fbi.gov).

## 1. Problems

Ordered by severity. "Where" uses section names from the draft.

| # | Where | Draft says | Source says | Suggested fix |
|---|---|---|---|---|
| 1 | Trenches para 2 | "Chrome, Microsoft and Apple followed within five days through lists that update on their own." | Chrome did not follow Firefox. Wayne's timeline (bug c2) has the 6 TLS keys in Chrome's CRLSet at 22:46 UTC on 17 Oct, 13 minutes before Firefox's OneCRL entry at 22:59. Dennis Jackson's page (emudhra.we-have-a-problem.com) says: "blocked in Firefox and Chrome since the 17th of October, on Microsoft platforms since the 20th and on Apple products since the 22nd." | "Chrome blocked them through CRLSet the same evening. Microsoft followed on 20 October and Apple on 22 October." Cite emudhra.we-have-a-problem.com or bug c2/c50. |
| 2 | Trenches para 4 | "eMudhra argues that any client checking revocation was never exposed." | c43 (eMudhra): "a relying party that does so has not been exposed **since the revocation**." The keys were recoverable from April 2025 until revocation on 18 Oct 2026, and eMudhra makes no claim about that period. | "eMudhra argues that a client checking revocation has not been exposed since the certificates were revoked." Link [c43](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c43). |
| 3 | Trenches para 4 | "eMudhra [announced it is leaving the public TLS business](…#c37) on 22 October." | The date is correct. eMudhra's press release "eMudhra to Exit global SSL/TLS Certificate Business" is dated 22 Oct 2026 (Jina metadata). But c37 is a community member (q@magicalcodewit.ch) quoting that release, not an eMudhra announcement. eMudhra's own words on the bug are in c43 (25 Oct): "We have taken the decision to exit the public TLS business". c61 adds that eMudhra is still issuing from G1 during the transition. | Link the [press release](https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business) or c43 instead of c37. Optional: "...though it is still issuing from its G1 root while a US client migrates." |
| 4 | In the Know, Conductor | "Conductor's guarantee is exactly-once *visible successful* execution per task" | Jepsen: "Orkes says that for each workflow execution, each instance of a task has **at most one** visible successful execution." The phrase "exactly-once visible successful" appears nowhere in Jepsen. It came from research notes (track-kafka-correctness.md:87). It also breaks the "exactly-once" rule in fact-check-rules §9. | "Orkes promises at most one *visible* successful execution per task, not one execution, so your task code still has to be idempotent." |
| 5 | Debate para 3 + Today bullet 3 | "a database Orkes built with heavy LLM tooling" / "a database built with heavy LLM help" | Jepsen never says "heavy". It says "With LLM assistance, a handful of engineers at Orkes were able to produce a highly sophisticated database system", and its §4.5 discusses the tradeoffs of "relying on LLMs". | "a database Orkes built with LLM assistance" (Today: "built with LLM help"). |
| 6 | Intro + Binance | "Binance lost $6.34 billion through its own wallet signing service" | Binance: "Approximately USD 6.34 billion in digital assets were **impacted**". The draft itself later says $2.85bn was frozen or intercepted. "Lost" overstates the net loss. | "Binance had $6.34 billion drained through its own wallet signing service". |
| 7 | Today bullet 6 + Signals §3 heading | "GitHub is rebuilding Git because agents push 4.9 times more." | GitHub part 1: "Pushes grew 4.9x year over year, from 0.69 billion to 3.35 billion per month." This counts all pushes, by people and agents. GitHub does not attribute the 4.9x to agents alone. | "...because pushes grew 4.9 times in a year" or "because pushes, driven by agents, grew 4.9 times". |
| 8 | Signals §3 para 2 | "The month also showed what the transition costs. On 7 October a replacement node in a database-routing quorum…" | The 7 Oct postmortem names routine machine replacement and a Puppet regression ("a new regression due to an update of our puppet infrastructure"). It says nothing about Azure or the Git migration. The 19 Oct (data centre ↔ cloud region link) and 30 Oct (gateway to Azure Central US) incidents do fit the transition. | Move the 7 Oct incident under a separate lead-in ("GitHub also had three incidents this month"), or keep "transition" for 19 and 30 Oct only. |
| 9 | Trenches para 2 + intro + Today bullet 1 | "The report arrived at 20:06 UTC on 17 October, and Firefox blocked the certificates through OneCRL at 22:59" / "Firefox blocked them in under three hours" | c0: "On 17th October @ 20:06 UTC, Mozilla received a report to certificates@mozilla.org… completed @ 22:59 UTC". That is 2 h 53 min, so the arithmetic holds. But Wayne's timeline (c2) shows the report was first emailed at 18:05 UTC, including directly to a Mozilla contact. | "The report reached Mozilla's incident address at 20:06 UTC…". The "under three hours" claims can stay if scoped to Mozilla's receipt. |
| 10 | In the Know, GCP + Today bullet 7 | "Failover then overloaded the two healthy zones for six hours." | Final report: total impact was 6 h 08 min. The six hours include the zone's own outage and the slow storage recovery, not six hours of overload in zones a/c. Google: "This was not a full regional control-plane outage, but certainly a degraded state." | "Failover then overloaded the two healthy zones, and the region was degraded for six hours." |
| 11 | Trenches para 5 (quote) | "Take one of the following actions immediately, even if you have updated your runtime in the past few days." | openjdk.org/emudhra: "take one of the following actions immediately — even if you have updated your runtime in the past few days." The draft changes the case and swaps the em dash for a comma inside quote marks. | Drop the quote marks and paraphrase, or quote a fragment: OpenJDK says to act "even if you have updated your runtime in the past few days." |
| 12 | Trenches para 4 | "these certificates carry no revocation pointers, so only clients that check every CA in the path, or receive a pushed blocklist, reject them" | c44: "all but two carry no revocation pointer at all… Only clients that check every CA certificate in the path, receive a pushed blocklist, **or have dropped the roots** reject them." | "almost none of these certificates carry a revocation pointer, so only clients that check every CA in the path, get a pushed blocklist or have dropped the roots reject them." |
| 13 | Trenches para 6 | "Temurin's container images were still pending on 29 October." | adoptium/temurin#317, smlambert at 16:38 UTC on 29 Oct: JDK 25 and 21 container images "all platforms ready… (merged)". JDK 17 was "pending compliance testing" for Windows x64, and the 8u/11u GA tags were due 3 Nov. | "some Temurin container images (JDK 17, 11 and 8) were still pending at month end." |
| 14 | Debate para 3 | "After months of fixes, it 'continued to lose committed writes…'" | Jepsen tested 1.1.4 through 1.1.18.11.rc-22 and gives no duration. The test logs are from July and the report is dated 31 Oct, so "months" is plausible but not stated. | "After dozens of releases of fixes" or "By the last version tested". |
| 15 | Debate para 6 | "ParticleDB isn't a JVM system and has no named production users." | Jepsen: ParticleDB 1.0.0 "was deployed as the backing database for some of their Conductor clusters. A few Orkes customers followed suit." The Docker install page described deploying it "for production". "No **named** users" is technically true but implies there are none. | "...and is used mainly inside Orkes' own Conductor clusters." |
| 16 | Signals §3 para 1 | "Each repository lives on five replicas" | GitHub: "a full copy on the local disks of several fileservers, five by default" / "Most repositories have five replicas". | "five replicas by default". |
| 17 | Binance para 4 | "...and that it has engaged an independent review." | Binance: "We are engaging independent security firms for further review." | "...and that it is engaging independent security firms." |
| 18 | Top Resources, OpenAI | "OpenAI's Habitat platform stores over 500 PB on Azure Cosmos DB." / "dedicated containers per team" | The post says Habitat is "a globally distributed storage platform serving over 500 petabytes of data". It does not say all 500 PB sit in Cosmos DB; the largest account "stores 10s of petabytes". Containers were split "at a service or use case boundary", not per team. The failover and failback outages happened in "late 2024". | "Habitat serves over 500 PB, with Azure Cosmos DB underneath" / "dedicated containers per service" / "a late-2024 regional failover that took hours". |
| 19 | In the Know, MCP | "A second advisory covers sessions that were never removed." | There were three advisories on 20 Oct: GHSA-hp8w (CORS/CSRF, high), GHSA-2hm9 (unbounded session retention, DoS, high) and GHSA-w83x (exception-message info disclosure, medium). All three are fixed in 0.18.5 / 1.1.5 / 2.1.0. | "Two more advisories cover sessions that were never removed and leaked exception messages." Optional. |
| 20 | Debate para 2 | Spring "moved its whole portfolio to one monthly release day" | The Spring post is dated **21 September 2026**, so it is September news. The first patch train in the new format was 22 Oct. It is used as context here, which is allowed, but the October anchor is missing. | Add "starting 22 October". |
| 21 | Intro / Today bullet 1 | "two emergency builds in four days" | The advisories are dated 21 Oct (CVE-2026-91403) and 24 Oct (CVE-2026-114820), three days apart. The underlying JDK commits were 20 Oct 21:35 UTC (8395142, blocked.certs) and 24 Oct 16:51 UTC (8395690). "Four days" works only as an inclusive span. | "two emergency builds in three days" or "within four days". Low priority. |
| 22 | Signals §2 | `[EDITORIAL: neutral wording pending Piotr's call]` | This is a placeholder left in the draft. The facts are fine: the scala-lang post of 7 Oct says "Former members of the Scala 2 team at Akka have joined the VirtusLab OSS team" and VirtusLab will maintain 2.12/2.13 "as long as necessary". | Resolve the placeholder before publishing. |
| 23 | Links: Kafka CVE list | `https://kafka.apache.org/cve-list` | Returns 301 → `/cve-list/`, a stub page with a meta refresh to `https://kafka.apache.org/community/cve-list/`. It works in a browser. | Use the canonical `https://kafka.apache.org/community/cve-list/` (4 occurrences). |

## 2. Confirmed unchanged

**Intro / Today**
- Private keys were "integers below 256". c5: "The 8 impacted keys all used integers less than 256."
- Kafka 4.4 brokers refuse to start on half-configured OAuth, per CVE-2026-110985 and -110952 Resolution sections and the 4.4 upgrade notes.
- Scala 3.10 ends cross-compilation with Scala 2, and 3.9 LTS is the bridge.
- Postgres 19 is late.

**Debate**
- Kafka: 12 CVEs, all "Issue announced 28 Oct 2026" on the CVE list (114349, 112375, 111551, 111115, 111108, 110985, 116593, 111073, 110952, 115644, 111496, 83525). Kafka 4.4.0 tag dated 13 Oct.
- CVE-2026-112375: "read arbitrary broker files", authenticated principal with no grants, severity important. Credit text matches: "Arthur Chan …, Ada Logics and Anthropic Research (reporter); OpenAI Codex Security - Amy Burnett and Khai Tran (reporter)".
- Camel: 38 advisories published "On 15 October" (blog dated 16 Oct). "Thirteen of the advisories are rated HIGH". The quote "Twenty-eight come from findings made by Claude as part of the Glasswing initiative at the Apache Software Foundation, and ten were reported by security researchers." is verbatim.
- Haas: "most likely won't be released until November" (source uses a curly apostrophe). Back-patched commits rose "by more than 60%". 248 → 433, "more than 74%". "The short answer is that LLMs happened." The three reverts (UPDATE/DELETE FOR PORTION OF, SQL/PGQ, ALTER TABLE … MERGE/SPLIT PARTITION) match. The long LLM quote, "I don't think anyone… main cause." and "particularly concerning" are all verbatim. The blogspot copy is dated 30 Oct and reprints neon.com. The Register covered it on 16 Oct.
- Spring quote "nearly 80 new community provided security reports a month since March" is verbatim.
- Oracle CPU Oct 2026 page: "Security patches are released on the third Tuesday of each month." Next dates are 17 Nov (CSPU), 15 Dec (CSPU), 19 Jan (CPU). The draft says "every month" where the source says "each month", which is fine.
- ParticleDB (Jepsen, 31 Oct): 96 issues. "Most issues required just a single server, single client, and no faults." "continued to lose committed writes during normal operation with the default occ transaction mode" is verbatim. "formally proven" and "no TLA+ specification was available" are verbatim. "LLM tooling repeatedly claimed that bugs had been fixed when, in fact, they had not." is verbatim. Jepsen "recommends users halt further deployment". Funded by Orkes. Orkes claims 1.1.19-rc.13 "resolves all remaining issues", and Jepsen "has not tested this version".

**Trenches**
- c5 quote (Dennis Jackson) is verbatim.
- 6 TLS intermediates trusted by Chrome, Mozilla, Microsoft and Apple (c0).
- 16 certificates: impacted-intermediates.json lists 16, the 8 originals plus Sectigo cross-signs.
- eMudhra: "sat in public, cross-signed, disclosed in CCADB, and covered by two years of WebTrust audits, for approximately 18 months" (c43). c44 disputes the audit span (about 13 months); a link to c43 would help.
- JSSE guide: `com.sun.net.ssl.checkRevocation` default `false`.
- 21 Oct advisory: CVE-2026-91403, CVSS 9.1. blocked.certs approach confirmed by JDK commit 22bc7357ce "8395142: CA Enhancements" (20 Oct), which touches blocked.certs.pem, and by Sonatype.
- Sonatype post dated 21 Oct; the re-encoding bypass is confirmed.
- 24 Oct advisory: CVE-2026-114820. Affected versions include the 21 Oct builds (27.0.1.0.2, 25.0.5.0.2, …).
- Commit 8e492bf50b "8395690: CA certificate improvements" (committed 24 Oct) deletes comodoaaaca, emsigneccrootcag3, emsignrootcag1 and emsignrootcag2.
- Sectigo: AAA "already removed from Google Chrome and Mozilla trust stores in April of 2025."
- c44: 107,107 certificates signed with six of the eight keys, logged 20–21 Oct (after the 18 Oct revocation); 106,050 google.com PoC certificates.
- openjdk.org/emudhra: order of actions, keytool aliases and the Debian rm/update-ca-certificates workaround all match. CheckCerts.java calls `System.exit(1)` on a bad root and supports JDK 8+.
- GraalVM docs: the builder "captures the host environment's default TrustStore and embeds it". A runtime override via `javax.net.ssl.trustStore` also exists, so "changes nothing until you rebuild" is slightly strong but acceptable.
- Oracle alert 114820 Rev 2 (30 Oct) adds Oracle Database Server and OPatch.

**Binance** (X post "29 October Binance Security Incident: Initial Findings and Response Update", published 3 Nov 14:33 UTC, read via Jina)
- June: tampered Homebrew while installing "a popular AI coding tool". Device replaced and credentials rotated.
- September: fake interview, "assignment" repository, `pyenv` swapped under /opt/homebrew, "0-day malware was not detected by the endpoint security protection tools".
- 20 Oct: "…and used an internal AI tool to gain control over" engineers A and C. "container deployment permission token on his computer".
- 29 Oct: "an internal wallet signing service to initiate transactions outside the normal withdrawal process".
- "five Binance hot wallets" sent XRP 20:05–20:09 UTC.
- EIP-7702 used through the signing service. "suspending withdrawals alone could not stop all unauthorized asset movements". "there was no single private key that could be used to immediately revoke". "developed and executed a specialized procedure".
- Final transfer "finalised on-chain at 23:56 UTC". Delegation cleared "At 00:10 UTC on 30 October 2026".
- USD 6.34bn, USD 2.85bn "frozen or intercepted", "98% of the impacted token assets have been replenished" (as of 31 Oct).
- Report "will remain confidential" in parts. No time given for the withdrawal suspension.
- TRM (29 Oct): "ten blockchains", "most of it in about 20 minutes starting at 20:05 UTC", USD 6.36bn at time-of-theft prices. "These wallets use different chains, key types and signing schemes. All of them produced valid signatures for the attacker within about half an hour."
- FBI (31 Oct, via Jina): DPRK responsible, "The FBI refers to this specific North Korean malicious cyber activity as 'TraderTraitor.'"

**Signals**
- CVE-2026-110985: severity important. Affected versions 4.1.0–4.1.2, 4.2.0–4.2.1 and 4.3.0. Fixed in 4.2.2, 4.3.1 and 4.4.0 with "fails to start with a ConfigException". The upgrade-free mitigation (set the JWKS URL) is stated.
  - The quotes match the lists.apache.org email exactly, including the hyphen in "any principal - including configured superusers". The kafka.apache.org CVE page uses an em dash; the draft links the email, so this is OK.
- CVE-2026-110952: severity moderate. KIP-768 / 3.1.0 matches, as do the multi-issuer JWKS scoping and the 4.4.0-only fail-to-start quote.
- 4.4 upgrade notes: the 1,000,000-element array limit (also in 4.3.2), `broker.id` deprecated for 5.0, and the KIP-1170 quote is verbatim. The issuer/audience fail-fast is in the notes. The 110985 ClientJwtValidator check is not, so the draft's claim holds.
- Scala 3.10 (12 Oct): both cross-compilation quotes and the "accessible at the call site" quote are verbatim. Binary compatibility is preserved. `A with B` is an error, and `-source:3.4-migration -rewrite` is correct. MiMa 1.2.1 matches. The "publish a fix… - users usually cannot work around it…" quote is verbatim with a hyphen.
- Scala 2 maintenance (7 Oct): "as long as necessary".
- GitHub part 1 (6 Oct): 0.69bn → 3.35bn pushes/month, Actions "ran 3.26 billion times in September", three-phase commit with quorum, "up to 35 times" in "internal benchmarks", "Merges contend on one reference."
- GitHub part 2 (21 Oct): repository-wide lock, per-reference serialization, "3–4x higher throughput" in internal testing, "virtual replica" making object storage (Azure Blob) a quorum member. The blog feed through 4 Nov shows no part three.
- Status 7 Oct: outdated records, routing to retired servers, "did not honor the pause". Outage 1 ended 15:16 and outage 2 began 16:52 UTC, so 96 minutes is correct.
- Status 19 Oct: "immediately retried them from every server at once", shared link overloaded, connection limit "still in shadow mode".
- Status 30 Oct: gateway maintenance to Redis in Central US Azure, "about 90% of connection attempts failing".

**In the Know**
- GCP europe-west2 (20 Oct; final report 27 Oct): feed B locked out (LOTO), cable fault on feed A, PLC sensed live upstream voltage on feed B so generators got no start command. Failover saturated the other zones, control-plane RPCs went to the offline zone, "Some failovers were unsuccessful due to capacity constraints". "6 hours, 08 minutes". The final list has 40 products including "Managed Service for Apache Kafka".
- Jepsen Conductor (20 Oct): "roughly once every six hours in healthy clusters" in Jepsen's setup. Three serious bugs (abandon, forget, mark completed). 5.5.6 patches. "originally built by Netflix".
- MCP Java SDK GHSA-hp8w (20 Oct): Stateless Servlet transport, `text/plain` with no preflight, no Origin validation or auth. Fixed in 0.18.5, 1.1.5 and 2.1.0.
- Spring AI pom: v2.0.1 has `mcp.sdk.version` 2.0.0, while v2.0.2 and v2.1.0-RC1 have 2.1.0.
- LangChain4j's langchain4j-mcp pom has no io.modelcontextprotocol dependency.
- Kafka 3.9.3: Chia-Ping Tsai, 25 Oct: "critical bugs related to ZK migration", "the only official way to encourage users to get into KRaft". On 2 Nov he wrote "backport the CVE fixes to 3.9". Mickael Maison, 2 Nov: "it's not marked as supported anymore".
- KIP-1362: wiki says "Under Discussion". The VOTE thread (13 Aug) has two +1s (Basani, Harmadás), both non-binding per research notes, and was bumped on 27 Oct.
- TornadoVM v8.0.0 published 26 Oct. PR #1228 (merged 23 Oct) shows CUDA RTX 4090 at 1,539 vs Graal 1,516 and has a Leyden / native image section. #1266 moves the licence to Apache 2.0. The JVMCI removal in JDK 27 is in Issue #7 (2026-09).

**Top Resources**
- llm-d v1.0.0 (20 Oct): the flow-control quote is verbatim. Router HA and DisaggregatedSet for prefill/decode are present. "although not all of that was accomplished" supports "not every goal landed". Runs on vLLM/SGLang.
- OpenAI Habitat: shared → dedicated → shared by default, capacity planning "failed to scale organizationally", hot key throttling, request tiering QoS, "A new improved serverless mode Azure Cosmos DB team built for us", failover "would take several hours", failback "triggered another serious outage".
- Minions (arXiv 9 Oct; 3 pages, all Apple authors): REST pull, PostgreSQL unique constraint, watchdog, five-minute heartbeats, "intentionally avoids a centralized scheduler", Slack quote (truncated before "and target a specific project or task"), "Hours (up to 10+)" → "Minutes", no device or throughput numbers.

**Freshness**
Every main item has an October 2026 event date:
- eMudhra: 17–24 Oct.
- Binance: 29 Oct; report 3 Nov.
- Kafka CVEs: 28 Oct.
- Camel: 15 Oct.
- Postgres/Haas: mid–late Oct.
- ParticleDB: 31 Oct.
- Conductor: 20 Oct.
- Scala 3.10: 12 Oct. Scala 2: 7 Oct.
- GitHub: 6 and 21 Oct; incidents 7, 19 and 30 Oct.
- GCP: 20 Oct.
- MCP: 20 Oct.
- Kafka 3.9.3: 25 Oct – 2 Nov.
- TornadoVM: 26 Oct.
- llm-d: 20 Oct.
- Minions: 9 Oct.
- OpenAI: about 23–24 Oct (HN 24 Oct). The page date was not readable.

Only exception: Spring (21 Sep), used as context; see row 20.

## 3. Link check

curl -L with a Chrome UA, 4 Nov 2026.

| URL | Status | Note |
|---|---|---|
| http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html | 200 | |
| https://arxiv.org/abs/2610.12970 | 200 | |
| https://bugzilla.mozilla.org/show_bug.cgi?id=2083449 (+ #c5, #c37, #c44) | 200 | Content verified via REST API |
| https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/ | 200 | |
| https://cr.openjdk.org/~mr/CheckCerts.java | 200 | |
| https://cwiki.apache.org/…/KIP-1362+… | 200 | |
| https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html | 200 | |
| https://github.blog/…/building-git-infrastructure-for-agent-scale-development/ | 200 | |
| https://github.blog/…/the-bridge-to-agent-scale-git-infrastructure/ | 200 | |
| https://github.com/adoptium/temurin/issues/317 | 200 | |
| https://github.com/beehive-lab/TornadoVM/pull/1228 | 200 | |
| https://github.com/beehive-lab/TornadoVM/releases/tag/v8.0.0 | 200 | |
| https://github.com/llm-d/llm-d | 200 | |
| https://github.com/llm-d/llm-d/releases | 200 | |
| https://github.com/modelcontextprotocol/java-sdk/security/advisories | 200 | |
| https://github.com/openjdk/jdk/commit/8e492bf50b | 200 | |
| https://jepsen.io/analyses/orkes-conductor-5.3.2 | 200 | |
| https://jepsen.io/analyses/particledb-1.1.4 | 200 | |
| https://kafka.apache.org/44/getting-started/upgrade/ | 200 | |
| https://kafka.apache.org/cve-list | 301 → 200 stub | Meta refresh to /community/cve-list/; use the canonical URL (row 23) |
| https://lists.apache.org/thread/20wyf37mx05n4ytol69kq64kfj1gy6p4 | 200 | |
| https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl | 200 | |
| https://lists.apache.org/thread/wj61dhsd6tfhj38tdfb017qydob14gz0 | 200 | |
| https://lists.apache.org/thread/wlsls47wfhmz5hjx3qj35m2j8m4ovdqr | 200 | |
| https://machinelearning.apple.com/research/distributed-gpu-cloud | 200 | |
| https://openai.com/index/scaling-storage-one-billion-users-part-two/ | **403** | Bot block. Page exists; full body read via r.jina.ai |
| https://openjdk.org/emudhra | 200 | |
| https://openjdk.org/groups/vulnerability/advisories/2026-10-20 | 200 | References only. This is the regular 20 Oct CPU advisory with no eMudhra CVE; consider dropping it from References. |
| https://openjdk.org/groups/vulnerability/advisories/2026-10-21 | 200 | |
| https://openjdk.org/groups/vulnerability/advisories/2026-10-24 | 200 | |
| https://scala-lang.org/blog/scala2-maintenance.html | 200 | |
| https://scalac.io/contact-us/ | 200 | |
| https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges | 200 | |
| https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj | 200 | |
| https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack | **403** | Bot block. Page exists (dated 31 Oct), read via r.jina.ai; Binance's post also links it |
| https://www.githubstatus.com/incidents/8tzbpcnl75jp | 200 | |
| https://www.githubstatus.com/incidents/djlmxz2zd0j7 | 200 | |
| https://www.githubstatus.com/incidents/pwxsjgnvrk6b | 200 | |
| https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/ | 200 | |
| https://www.oracle.com/security-alerts/alert-cve-2026-114820.html | 200 | |
| https://www.oracle.com/security-alerts/cpuoct2026.html | 200 | |
| https://www.scala-lang.org/news/3.10/ | 200 | |
| https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass | 200 | |
| https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-…/5303471 | 200 | Content not re-read (references only) |
| https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history | 200 | |
| https://x.com/binance/status/2117626126214504729 | 200 (JS shell) | Content read via r.jina.ai: title "29 October Binance Security Incident: Initial Findings and Response Update", published 2026-11-03 |

## 4. Could not verify / caveats

- **OpenAI Habitat part II publication date.** No date appeared in the Jina text. The HN submission was 24 Oct UTC, and the content is consistent with October.
- **KIP-1362 votes.** I counted two +1 replies in the August vote thread (Basani, Harmadás). I relied on predraft-facts.md for both being non-binding and did not open each reply body.
- **Binance X post.** Read through the r.jina.ai rendering, not the native X UI. CNBC coverage was not needed because the text was available.
- **"Microsoft 20 Oct / Apple 22 Oct" dates.** These come from Dennis Jackson's page (Mozilla-affiliated). Azul reportedly says Apple 19 Oct (track-jvm-scala.md item 5). I did not open Azul.
- **The Register article.** Not re-read. It sits only in References.
