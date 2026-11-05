# SIGNAL #8 — Track research: (3) Kafka & data systems, (4) distributed correctness & public incidents

Research window 1–31 Oct 2026. Pass done 2026-11-04. Every URL below was opened (or returned by the lists.apache.org / Statuspage / GCP / GitHub APIs) during this pass unless marked "search result only".

---

## (a) Sources checked and what each yielded

| Source | Tier | Checked how | Yield |
|---|---|---|---|
| users@kafka.apache.org, Oct 2026 (Pony Mail API) | P0 | API, all subjects + bodies of key mails | [ANNOUNCE] 4.4.0 (26 Oct), [ANNOUNCE] 4.3.2 (27 Oct), **12 CVE advisories on 28 Oct**, KRaft combined-mode question, Windows KRaft recovery bug report. |
| announce@kafka.apache.org | P0 | API | Returned no October mails via the API (announces were found on users@). |
| dev@kafka.apache.org, Oct 2026 (558 mails) | P0 | API, thread counts + key bodies | 3.9.3 release proposed for ZK→KRaft migration bugs (25–27 Oct); KIP-1362 rollback format "stuck"; "Tightening time-based releases" (4.5 KIP freeze 13 Jan 2027); "4.4.0 already on Maven before announce" (20 Oct); KIP-1376 TLS named groups (18 msgs, most active KIP); KIP-1163/1165 diskless still DISCUSS; SubscriptionPattern consumer bug (KAFKA-21309). |
| KIP wiki (Confluence REST API) | P0 | "Current state" field of KIPs edited in Oct | KIP-1150 **Accepted** (page last edited 2 Mar 2026); KIP-1163 Diskless Core **Under Discussion**; KIP-1165 **Under Discussion (Re-Opened)**; KIP-1308 Voting; KIP-1322 Under Vote; KIP-1379 Under Discussion; KIP-1362 Under Discussion; KIP-1262 Accepted (date of acceptance not established). No October KIP could be confirmed as moving to Accepted *in October*. |
| kafka.apache.org blog + 4.4 upgrade docs | P0 | WebFetch + curl of /44/getting-started/upgrade/ | 4.4.0 blog dated 22 Oct (25 KIPs, 963 commits); 4.3.2 blog dated 23 Oct; full "Notable changes in 4.4.0" text. |
| archive.apache.org/dist/kafka, Maven Central | P0 | curl | 4.4.0 artefacts timestamped 6 Oct; 4.3.2 20 Oct; 4.2.2 28 Sep. 4.2.2 exists (CVE mails point to it). |
| lists.apache.org Flink dev/announce, Pekko dev/users | P0 | API | Flink CDC 3.7.0 (10 Oct), Flink 2.4 branch cut (26 Oct), FLIPs 612/614/616/619 votes, Flink Kafka connector 5.1.0 RC, Flink Agents 0.4.0 RC. Pekko core 1.7.1 (5 Oct), Pekko HTTP 1.4.1/1.4.2, **Pekko 2.0.0 full-release proposal (10 Oct)**. Nothing with migration impact released in Oct. |
| github.com/akka/akka-core releases | P0 | gh API | 2.10.23 (30 Sep), 2.10.24 (9 Oct): routine fixes, lz4-java bump. Nothing material. |
| Solace blog + Nisshi GitHub | P0 | WebFetch + gh API + README + v0.8.0 release notes | Repo verified (see candidate C10). |
| jepsen.io/analyses | P0 | WebFetch + raw HTML grep for quotes | **Two October analyses**: Orkes Conductor 5.3.2 (20 Oct) and ParticleDB 1.1.4 (31 Oct). |
| status.cloud.google.com incidents.json | P0 | API | **europe-west2 power incident (20 Oct), full report 27 Oct**; GCS us-central1 write errors (8–9 Oct), full report 14 Oct. No October update to the 1 Sep us-central1 fibre incident. |
| githubstatus.com API (Oct incidents) | P0 | API | 28 October incidents listed. Root-cause summaries for 5 Oct (×2), 6 Oct, **7 Oct (stale quorum member, ×2 outages)**, **19 Oct and 30 Oct (retry storms over DC↔Azure link)**. 21 Oct, 28 Oct, 30 Oct 14:31 "critical" ones say "RCA to follow". GitHub's October availability report is not out yet (404 on guessed URL). |
| Azure status history (PIRs) | P0 | WebFetch | Only two PIRs visible for the period: 7Q30-010 network gateway (30 Sep–1 Oct, 29 regions) and 7QL5-Z50 Azure OpenAI Sweden Central (29 Sep). No October-start PIR visible. |
| AWS Post-Event Summaries index | P0 | WebFetch | Latest PES is 19 Oct **2025** (DynamoDB DNS). Nothing for 2026. |
| Cloudflare blog | P0 | WebFetch of index | No post-mortems in Oct. Relevant: **K2 serverless event streams (1 Oct)**, eMudhra posts (20 & 30 Oct, other track), Q3 internet disruption summary (27 Oct), GLM-5.3 Workers AI KV-cache cross-request exposure (26 Oct, other track). |
| nats.aero | P0 | WebFetch + PDF | "NATS publishes report of Prestwick incident" (16 Oct) concerns a **different incident (21 Sep)**, not 8 Sep. PDF read. |
| Railway blog | P0 | WebFetch | Preliminary report of 20–22 Oct security incident (other track, A+ theme). |
| Robert Haas blog, ardentperf | P0/P1 (practitioner) | WebFetch | Postgres 19 late because LLM-found bugs (30 Oct); recovery_prefetch causing outages (20 Oct). |
| HN (hn.algolia.com API, 1–31 Oct, stories) | P2 | ~30 queries | Jepsen ParticleDB 359 pts/213 c; Jepsen Orkes 59/3; GCP europe-west2 407/210 (Neowin link); Postgres 19 late 845/512; Register PG19 227/93; recovery_prefetch 45/6; Azure cross-tenant 339/64; Cloudflare K2 297/112; GitHub 19 Oct incident 159/134, 30 Oct 155/62. **Zero HN stories** for Kafka 4.4, Kafka CVEs, Nisshi, Solace, diskless, WarpStream, AutoMQ, Bufstream. |
| InfoQ Software Architects' Newsletter | P1 | WebFetch of landing page | Latest visible items: Uber MCP gateway, Google PageBreak, LinkedIn OTel etc. Nothing on Kafka, incidents or correctness. |
| Kai Waehner blog | P1 | WebFetch | 5 Oct posts (Kestra on Kafka, physical AI, telecom, IIoT, decision models). Nothing on diskless/Nisshi/4.4. |
| Confluent blog | P1 | WebFetch | "Introducing Apache Kafka 4.4.0" (29 Oct, Omnia Ibrahim); OSPAR attestation (1 Oct). |
| r/apachekafka, r/dataengineering | P2 | **Not checked.** Direct Reddit fetch was blocked in this environment; agent-reach reports Reddit "warn". One site-restricted web search returned no Reddit threads. | — |
| Data Engineering Digest | P1 | **Not checked** (time). | — |
| Get Kafka-Nated | P1 | Not re-checked (brief: last post August). | — |
| arXiv cs.DC | P0 | One web search | Nothing October 2026 with production relevance surfaced; result was a 2025 paper. **Treat as not swept.** |
| Web searches (conflict-bounded) | — | "postmortem October 2026 … replication", "Kafka data loss bug October 2026 KRaft migration", "Aiven KRaft quorum loss", "Salesforce RCA" | Surfaced fabricated dev.to stories (see rejects), Aiven June 2026 incident, Aiven 29 Sep blog. |

---

## (b) Candidate register

Scores: Freshness / Relevance / Evidence / Stakes / Tension / Originality, each 0–5.

### C1. Kafka's October security batch: 12 CVEs, and 4.4.0 brokers that refuse to start on insecure OAUTHBEARER configs
- **Track:** Kafka-streaming (also theme A, "the patch is the deploy you didn't plan")
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** advisories 28 Oct 2026 (users@kafka, 16:15–16:30 UTC); fixes in 4.2.2 (artefacts 28 Sep), 4.3.2 (27 Oct announce), 4.4.0 (26 Oct announce)
- **Claim:** On 28 Oct Apache Kafka disclosed 12 CVEs (6 "important"), and the fix for two of them makes 4.4.0 brokers fail at startup unless OAUTHBEARER issuer and audience are configured.
- **Primary source:** mailing-list disclosures (P0): CVE-2026-110985 https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl (message id; thread URL pattern to confirm), plus https://kafka.apache.org/cve-list ; oss-security mirrors https://www.openwall.com/lists/oss-security/2026/10/28/8 (search result only). Upgrade text: https://kafka.apache.org/44/getting-started/upgrade/
- **Verification:** 12 separate advisory mails read via the Pony Mail API; upgrade notes text read directly; Debian tracker entry exists for CVE-2026-110985 (search result only).
- **Hard evidence:**
  - CVE-2026-110985 (important): with SASL/OAUTHBEARER and no `sasl.oauthbearer.jwks.endpoint.url`, `DefaultJwtValidator` "silently falls back to ClientJwtValidator, which does not verify the JWT signature", accepting `"alg":"none"`; "An unauthenticated remote attacker … can forge a token asserting any principal - including configured superusers". Affects 4.1.0–4.1.2, 4.2.0–4.2.1, 4.3.0. Residual of CVE-2026-33557. Fix: broker fails to start with ConfigException (4.2.2, 4.3.1, 4.4.0).
  - CVE-2026-110952 (moderate): issuer/audience unchecked by default since KIP-768 (3.1.0). From 4.4.0, a broker with a JWKS endpoint "fails to start unless both `sasl.oauthbearer.expected.issuer` and `sasl.oauthbearer.expected.audience` are set"; opt-out via `sasl.oauthbearer.allow.unverified.issuer/audience=true`.
  - CVE-2026-112375 (important): principal with no grants can read broker files/env vars via IncrementalAlterConfigs + `${file:…}` config providers, bypassing the CVE-2024-31141 allowlist. 3.2.0–4.3.1. **Credited reporters: "Arthur Chan, Ada Logics and Anthropic Research" and "OpenAI Codex Security - Amy Burnett and Khai Tran".**
  - CVE-2026-111108 / -111115 / -114349 / -111551 (important): OOM via allocation amplification in generated protocol readers, tagged fields, compressed batches, Streams/client deserializers. 4.4.0 now rejects arrays > 1,000,000 elements and tagged-field sections > 10,000 fields before allocation.
  - Others: FetchSnapshot crash of KRaft controller (low, needs CLUSTER_ACTION), KIP-714 PushTelemetry decompression bomb (moderate), Streams punctuation overflow hang (low), Connect admin listener auth bypass (low), Connect config-provider values exposed via validate API (moderate).
- **Trade-off:** secure-by-default startup checks close silent auth holes but turn a routine rolling upgrade into an outage for anyone with incomplete OAUTHBEARER config. Protocol allocation caps protect brokers but could reject legitimate very large requests (no evidence of that yet).
- **Community reaction:** none found on HN (0 stories). Reddit not checked.
- **Score:** 5/5/5/5/4/4 = **28/30**
- **Decision:** **SELECT.** Signal Over Noise, or the Kafka leg of theme A. Keep the "AI-found" angle precise: one of the 12 CVEs is credited to Anthropic Research and to OpenAI Codex Security. Do not generalise to "AI found Kafka's CVEs".

### C2. GCP europe-west2: one zone loses power, the whole region degrades (20 Oct, full report 27 Oct)
- **Track:** distributed-correctness / incidents
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 19 Oct 22:53 US/Pacific = 20 Oct 06:53 BST; preliminary report 22 Oct; full incident report 27 Oct
- **Claim:** A PLC misconfiguration stopped generators from starting during a utility fault in europe-west2-b, and the zone failure degraded services in zones a and c through failover demand surges and cross-zone control-plane dependencies.
- **Primary source:** official incident report (P0): https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj
- **Verification:** read via status.cloud.google.com/incidents.json (full text). Independent: HN threads (P2) https://news.ycombinator.com/item?id=50163961 (Neowin article naming HSBC, Revolut, Lloyds, Bank of Scotland, Equifax; **news source, not verified**).
- **Hard evidence:** 6 h 08 min impact; UPS gave 5 min; the site was in a 1N maintenance posture (feeder B locked out after a 14 Oct generator test); the PLC voltage sensing was upstream of the open B breaker, so it saw "live" voltage and never started the generators; "Some failovers were unsuccessful due to capacity constraints"; impact outside zone b driven by "1) Instantaneous demand surges on neighboring zones (a and c) and 2) Control-plane dependencies across zonal boundaries"; storage with unclean shutdowns delayed restoration; 40 products listed incl. Managed Service for Apache Kafka, Cloud SQL, AlloyDB, Spanner, Pub/Sub, Memorystore for Valkey.
- **Trade-off:** multi-zone gives you a place to fail over to, but not capacity guarantees there. Regional control planes still call into the dead zone. Reserved capacity costs money; without it, failover competes with every other tenant's failover.
- **Community reaction:** HN 407 pts / 210 comments on the Neowin story; 31/12 on "GCP Europe-West2 Outage" (https://news.ycombinator.com/item?id=50162712).
- **Score:** 5/4/5/5/5/4 = **28/30**
- **Decision:** **SELECT.** Best incident for Trenches (fact sheet in section c). Non-JVM, non-security, numbers and root cause, which is what the brief asks for.

### C3. Jepsen: Orkes Conductor tasks run concurrently even in healthy clusters (20 Oct)
- **Track:** distributed-correctness / agentic (durable execution)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 20 Oct 2026
- **Claim:** Jepsen found that Orkes Conductor (originally Netflix Conductor) ran the same task on two workers about once every six hours in a healthy test cluster, and found three bugs that abandoned, lost, or falsely completed workflows. Orkes fixed them in 5.5.6.
- **Primary source:** Jepsen analysis (P0): https://jepsen.io/analyses/orkes-conductor-5.3.2
- **Verification:** quotes checked against raw HTML; Orkes says the fixes are in 5.5.6 (not independently retested by Jepsen beyond what the report states).
- **Hard evidence:** tested 5.3.2 → 5.5.0-rc2; ~1,100 workflows/s; concurrent execution "roughly once every six hours in healthy clusters", every few minutes with a 1 s lease; TOCTOU in sweeper; 1,752 of 25,920 "failed" `startWorkflow` calls actually succeeded (indefinite errors); #5 abandoned workflows, #7 lost workflows (deleted to "undo" a partial write), #9 workflows marked COMPLETED with tasks never executed; fixed in 5.5.0/5.5.6. Funded by Orkes.
- **Trade-off:** an orchestrator gives you retries and visibility, but its guarantees are bounded by its backing stores (single-node Postgres/Redis) and by the fact that tasks may run concurrently, so idempotency stays your job.
- **Community reaction:** HN 59 pts / 3 comments (https://news.ycombinator.com/item?id=50165904). Low pickup, so it is original.
- **Score:** 5/5/5/4/4/5 = **28/30**
- **Decision:** **SELECT** as independent evidence for brief Debate #1 (durable execution: database checkpoint vs workflow engine). It supplies the non-vendor evidence the debate lacked. Use `fact-check-rules.md` §9: Conductor's claim is "exactly-once *visible successful* execution per task", not exactly-once execution.

### C4. Jepsen: ParticleDB, an LLM-built database, "halt further deployment" (31 Oct)
- **Track:** distributed-correctness / agentic
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 31 Oct 2026
- **Claim:** Jepsen reported 96 issues in Orkes' ParticleDB, mostly on a single node with no faults, and recommended users halt deployment. It attributed part of the problem to heavy LLM use in development.
- **Primary source:** https://jepsen.io/analyses/particledb-1.1.4 (P0)
- **Verification:** abstract, "halt" recommendation and §4.5 checked in raw HTML.
- **Hard evidence:** "96 issues … Most issues required just a single server, single client, and no faults"; by 1.1.18.11.rc-22 "all but ten" resolved, but it "continued to lose committed writes during normal operation with the default occ transaction mode"; homepage claimed "Full ACID. 159K TPS" and "formally proven" with TLA+, but "no TLA+ specification was available"; §4.5: "LLM tooling repeatedly claimed that bugs had been fixed when, in fact, they had not", "Orkes seemed unable to explain the causes or resolutions of nearly every issue". Orkes claims 1.1.19-rc.13 fixes all remaining issues (untested by Jepsen). Funded by Orkes.
- **Trade-off:** LLMs collapse the cost of building a database-shaped system but not the cost of making it correct. The usual maturity signals (docs, feature lists, "formally proven") are now cheap to produce.
- **Community reaction:** HN 359 pts / 213 comments (https://news.ycombinator.com/item?id=50316100).
- **Score:** 5/4/5/4/5/3 = **26/30**
- **Decision:** **SELECT** for Debate framing or In the Know, paired with C6 (Postgres 19). Caution: ParticleDB is not a JVM/Kafka system and has no named production users. Keep the lesson about evaluation signals. Do not make it a pile-on. Both Jepsen reports were paid for by the same vendor, which is to Orkes' credit.

### C5. GitHub: a new quorum member with stale records routes writes to retired databases (7 Oct), plus two retry storms over the DC↔Azure link (19 & 30 Oct)
- **Track:** distributed-correctness / incidents (links to brief §5b GitHub agent-scale story)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 7 Oct (15:06–15:16 and 16:52–17:01 UTC), 19 Oct (15:24–16:52 UTC), 30 Oct (17:50–18:32 UTC)
- **Claim:** On 7 Oct GitHub lost writes twice because a replacement node joined a routing-config quorum with outdated records, became leader, and pushed config that sent writes to retired database servers. The second outage happened because an automation ignored the maintenance pause.
- **Primary source:** official status summaries (P0): https://www.githubstatus.com/incidents/djlmxz2zd0j7 , https://www.githubstatus.com/incidents/8tzbpcnl75jp , https://www.githubstatus.com/incidents/pwxsjgnvrk6b , plus 5 Oct https://www.githubstatus.com/incidents/3q1yb5m7ltvb
- **Verification:** text read from the Statuspage API. A fuller write-up is promised in GitHub's October availability report (not yet published).
- **Hard evidence:** 7 Oct: ~19 min of failed writes across Git, PRs, Actions, API, sign-in; 5.6% of web/API requests failed (peak 8.9%), >12,000 orgs; up to 26% of Git auth failed; 17–19% of Actions runs failed; "No databases experienced data loss". Fixes: purge retired servers before adding nodes, block leadership until records are checked, reject config pointing at non-existent servers, keep last-known-good. Recurrence cause: "an automated maintenance task that did not honor the pause", "a new regression due to an update of our puppet infrastructure". 19 Oct: cache-connection loss in one cloud region triggered retries "from every server at once" that "overloaded a shared network link between our data center and that region"; 5.13% of hosted-runner jobs delayed, 8.47% of Actions jobs API errors; a connection-rate limiter was "still in shadow mode". 30 Oct: gateway maintenance between the DC and Redis in Azure Central US; "about 90% of connection attempts failing". 5 Oct: DC↔cloud network failure; 47.0% of hosted-runner workflow runs failed at peak.
- **Trade-off:** a hybrid DC + Azure topology, needed for the agent-scale load in the brief's GitHub story, adds a shared network path that every service's retry policy can saturate. Leader election protects availability only if a joining node's state is validated before it can lead.
- **Community reaction:** HN 159/134 (19 Oct) https://news.ycombinator.com/item?id=50153934 and 155/62 (30 Oct) https://news.ycombinator.com/item?id=50307723.
- **Score:** 5/5/4/4/4/4 = **26/30**
- **Decision:** **SELECT** as the counterweight inside the GitHub agent-scale story, or as a Signal. Caution: #7 carried the GitLab split-brain. This is a different company and a different failure (stale-state leader, not split brain), but the editor should avoid back-to-back "Git host quorum" Trenches. Better as the "what it costs" paragraph of the GitHub lead.

### C6. Postgres 19 slips because LLM-assisted bug finding outpaces fixing
- **Track:** data systems (theme A/B bridge)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** Register report 16 Oct; Haas post 30 Oct (Neon mirror 28 Oct)
- **Claim:** A PostgreSQL major contributor says Postgres 19 moved from October to November because LLM-found bugs raised back-patch volume sharply and forced three late feature reverts.
- **Primary source:** http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html (practitioner/committer blog, treated as P0 for his own numbers); the release schedule itself is not yet checked on postgresql.org.
- **Verification:** https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-find-more-bugs-than-humans-can-fix/5303471 (P1, search/HN only, not opened).
- **Hard evidence (from WebFetch summary; verify verbatim before use):** commits to prior stable branches 248 → 433 (+74%) YoY for 8 Apr–25 Sep; master 1,037 → 1,443; late reverts of UPDATE/DELETE FOR PORTION OF, SQL/PGQ, partition management.
- **Trade-off:** more bugs found before release vs slower releases and maintainer load.
- **Community reaction:** HN 845/512 https://news.ycombinator.com/item?id=50312408 ; 227/93 (Register).
- **Score:** 5/4/4/3/4/2 = **22/30**
- **Decision:** **CONTEXT.** Pair it with C1 (AI-credited Kafka CVE) and C4 into one line of the theme: "AI is finding bugs faster than projects ship fixes". Likely also picked up by the JVM/data track, so dedupe.

### C7. Kafka 4.4.0 released: upgrade-impacting changes beyond the #7 vote
- **Track:** Kafka-streaming
- **Freshness:** `MATERIAL_UPDATE` (#7 covered the vote; the release is new)
- **Event date:** artefacts 6 Oct (archive.apache.org timestamp); on Maven Central by 20 Oct (dev@ thread); blog dated 22 Oct; [ANNOUNCE] 26 Oct 19:52 UTC
- **Claim:** Kafka 4.4.0 makes storage directories non-forward-compatible (KIP-1170), caps protocol allocations, deprecates `broker.id`, adds opt-in transactional state stores (KIP-892) and share-group DLQs (KIP-1191).
- **Primary source:** https://kafka.apache.org/44/getting-started/upgrade/ ; https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/ ; https://www.apache.org/dist/kafka/4.4.0/RELEASE_NOTES.html (exists, not read in full)
- **Verification:** upgrade notes text read directly; Confluent post 29 Oct.
- **Hard evidence (verbatim-derived):** "A Kafka broker must be the same version as, or newer than, the kafka-storage tool that formatted its directory, regardless of the --release-version chosen at format time" (KIP-1170); OAUTHBEARER fail-fast (see C1); arrays >1,000,000 / tagged fields >10,000 rejected; in-memory PEM keystores use `KeyStore.getDefaultType()` instead of hardcoded PKCS12; `broker.id` deprecated for removal in 5.0 (KIP-1232), tiered-storage plugins should read `node.id`; KIP-892 `enable.transactional.statestores` default false; KIP-1191 share-group DLQ needs `share.version=2`; KIP-1209 Connect internal topics auto-creation config; Yammer group-coordinator metrics deprecated (KIP-1301). The announce thanks "151 contributors (and 8 AIs)". No diskless code in 4.4.
- **Trade-off:** KIP-1170 removes a downgrade path (format with a new tool → old broker can't start), so the order of tool upgrades matters in IaC pipelines.
- **Community reaction:** none found (HN 0). A dev@ user noticed 4.4.0 on Maven Central six days before the announcement (zio-kafka auto-upgrade PR).
- **Score:** 5/5/5/4/3/3 = **25/30**
- **Decision:** **SELECT**, merged with C1 into one Signal ("Kafka 4.4 / October patch set: what breaks on upgrade").

### C8. Kafka 3.9.3 proposed to fix ZK→KRaft migration bugs; rollback KIP-1362 "stuck"
- **Track:** Kafka-streaming
- **Freshness:** `NEW_THIS_MONTH` (state: **proposed / under discussion**, not released)
- **Event date:** 25–27 Oct 2026 (dev@kafka)
- **Claim:** Kafka committers proposed an unplanned 3.9.3 because ZK-to-KRaft migration, "the only official way" into KRaft, has critical bugs. Aiven engineers asked to include a still-undiscussed rollback-compatible storage format (KIP-1362).
- **Primary source:** dev@kafka thread "[DISCUSS] Apache Kafka 3.9.3 release" (Chia-Ping Tsai, 25 Oct), API ids wj61dhsd6tfhj38tdfb017qydob14gz0 etc.; KIP-1362 https://cwiki.apache.org/confluence/spaces/KAFKA/pages/440303727/KIP-1362+Add+a+rollback-compatible+storage+format+option+for+KRaft+migration
- **Verification:** commits named in the mail: KAFKA-20960 https://github.com/apache/kafka/commit/ea11d59ecda2ec57be0f1ef83a554ef5d3b82770 , KAFKA-21142 https://github.com/apache/kafka/commit/daebfbd9b37c913937d5adfc2e493fe825e3da3a , KAFKA-21062 PR https://github.com/apache/kafka/pull/23639 (under review). Links not opened.
- **Hard evidence:** KAFKA-20960 "Block ZK-to-KRaft migration finalization until brokers re-register" (merged); KAFKA-21142 "Fix partition creation when handling snapshot delta during migration" (merged); KAFKA-21062 "Handle BADVERSION on /migration writes" (under review). Tommi Vainikainen: KIP-1362 "seems to be stuck in the KIP phase". Anton Agestam: the KIP "gained no attention due to the assumption that there would be no further 3.9 releases". Release manager volunteer: Omnia Ibrahim. Background: Aiven paused 3.8→3.9 upgrades for KRaft migration bugs 23–25 Jun 2026 (https://status.aiven.io/incidents/01KVTDHTR4D812RGYHY8BQ1XC5).
- **Trade-off:** everyone still on ZooKeeper must cross 3.9; the 3.9 line was treated as finished, so migration-safety work (rollback) stalled.
- **Community reaction:** dev@ only.
- **Score:** 5/5/4/4/4/5 = **27/30**
- **Decision:** **SELECT** for In the Know or Signal. It is the most decision-relevant Kafka item for shops still on ZK. Keep the state ladder: 3.9.3 is *proposed*; KIP-1362 is *under discussion*.

### C9. Kafka 4.3.2: tiered-storage size-based retention could delete in-retention data after leader election (KAFKA-20732)
- **Track:** Kafka-streaming
- **Freshness:** `NEW_THIS_MONTH` (release 27 Oct announce; blog 23 Oct)
- **Claim:** 4.3.2 fixes a bug where size-based retention could delete data still within retention from both local and remote tiers after a leader election.
- **Primary source:** https://kafka.apache.org/blog/2026/10/23/apache-kafka-4.3.2-release-announcement/ (P0); JIRA KAFKA-20732 not opened.
- **Hard evidence:** blog: "size-based retention could delete data that was still within retention from both local and remote tiers after a leader election". The second data-loss fix is **KAFKA-20979, already in #7**. Also 3 Streams StreamThread failure fixes and KAFKA-20805 premature state-dir cleanup.
- **Score:** 5/5/4/4/2/3 = **23/30**
- **Decision:** **CONTEXT**, as one line inside C7's Signal. Do not re-tell KAFKA-20979.

### C10. Solace acquires Nisshi (née Tansu): Apache-2.0 Rust Kafka-API broker, not GA, no transactions
- **Track:** Kafka-streaming
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 27 Oct 2026
- **Claim:** Solace bought the assets of Nisshi, an Apache-2.0, Rust, stateless Kafka-API broker formerly called Tansu. Its own README says it does not support transactions and that its protocol is generated from Kafka 3.9.1 descriptors.
- **Primary source:** https://solace.com/blog/nisshi-kafka-diskless-streaming/ (vendor), https://github.com/nisshi-io/solace-nisshi (repo, P0), v0.8.0 release notes (gh API)
- **Verification (repo, via gh API on 2026-11-04):** `nisshi-io/nisshi` and `tansu-io/tansu` both resolve to `nisshi-io/solace-nisshi`; created 21 Aug 2024; **1,917 stars, 87 forks, 81 open issues**; Rust; Apache-2.0; ≥100 commits in Oct; releases v0.7.0 (16 Oct), v0.8.0 (27 Oct), v0.8.1 (28 Oct); top contributors shortishly (1,239 commits, i.e. Peter Morgan), solace-aross (324), sgamelin (150), solace-wkourlas (42). So Solace staff were already major contributors before the announcement. Repo has `compat`, `fuzz`, `benchmark`, `nisshi-smoke-test` directories (contents not inspected).
- **Hard evidence (README / release notes, verbatim-derived):** "Transactions are not supported, so Kafka Streams with `exactly_once_v2` fails"; wire protocol "generated from the Apache Kafka 3.9.1 message descriptors … Clients on Kafka 4.x negotiate down"; storage engines PostgreSQL, libSQL, S3, memory (SlateDB deprecated in 0.8.0); "Nisshi OSS is provided as-is, with no warranty and no Solace Support commitment"; proxy is "development and demos, not production". v0.8.0 upgrade note: on PostgreSQL/SQLite "a topic without a `cleanup.policy` loses its records older than `retention.ms` (7 days if unset) at the first maintenance run, and the deletion can't be undone". Solace: enterprise version "in development and not yet generally available", "working with early adopters".
- **Comparison (sourced only):** KIP-1150 Diskless Topics is **Accepted** as an umbrella (wiki, last edited 2 Mar 2026), but KIP-1163 Diskless Core and KIP-1165 Object Consolidation are still **Under Discussion** in Oct 2026, so diskless is not in Apache Kafka 4.4. Bufstream had a Jepsen analysis (2024-11-12, listed on jepsen.io/analyses, not reread). WarpStream, AutoMQ, Aiven Inkless: **no October 2026 artefact checked**; do not compare on specifics.
- **Trade-off:** brokerless/stateless design with SQL or object-store backends vs no transactions, older protocol surface, pre-1.0 versioning with data-deleting upgrade notes.
- **Community reaction:** none found (HN 0 for Nisshi/Solace/Tansu/diskless).
- **Score:** 5/4/4/2/3/3 = **21/30**
- **Decision:** **CONTEXT**, one In-the-Know line with the claim boundary (not GA, no transactions, Kafka 3.9.1 protocol). Consistent with the brief's verdict.

### C11. Cloudflare K2: object-storage event streams, public beta, Kafka clients "on the roadmap"
- **Track:** Kafka-streaming
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 1 Oct 2026
- **Claim:** Cloudflare launched K2, an R2-backed serverless log with batch-level leases and about 1 s p99 produce latency. Kafka-client compatibility is roadmap only.
- **Primary source:** https://blog.cloudflare.com/cloudflare-k2-streams/ (vendor P0)
- **Hard evidence:** public beta for Workers Paid; limits 10 GB storage, 30 MB/s produce per stream; anticipated $0.04/GB produced/consumed, $0.02/GB-month; "about 1 second of produce latency at the 99th percentile"; "Drop-in support for Apache Kafka clients" listed as future.
- **Community reaction:** HN 297/112 https://news.ycombinator.com/item?id=49921923
- **Score:** 5/4/4/2/3/3 = **21/30**
- **Decision:** **CONTEXT.** Pair with C10 in one "object-storage logs keep multiplying, none speak full Kafka" line.

### C12. GCS us-central1: config change bypassed capacity-aware routing; incomplete rollback caused a recurrence (8–9 Oct)
- **Track:** incidents
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 8 Oct 04:00–16:30 PT; recurrence 9 Oct 04:05–09:46 PT; report 14 Oct
- **Primary source:** https://status.cloud.google.com/incidents/mSFVt6PiP557bjRyYsut
- **Hard evidence:** 18 h 11 min total; a traffic-sorting optimisation "inadvertently bypassing the standard capacity-aware routing logic"; emergency capacity "blocked by systemic regional capacity limits"; recurrence "caused by an incomplete rollback of an upload planner feature".
- **Score:** 5/3/5/3/3/4 = **23/30**
- **Decision:** **CONTEXT**, a supporting sentence for C2 ("Google had two regional write-path incidents in October").

### C13. Postgres `recovery_prefetch` (on by default since PG15) can stall synchronous primaries
- **Track:** data systems
- **Freshness:** `NEW_THIS_MONTH` for the analysis (20 Oct); behaviour dates from PG15 (2022), field report March 2025
- **Primary source:** https://ardentperf.com/2026/10/20/postgres-recovery_prefetch-considered-harmful-and-causing-outages/ (practitioner, reproducible scenario)
- **Hard evidence (summary; verify verbatim):** random 8 KB reads amplify IOPS "up to 16x"; with 500-IOPS storage, a 5% table update plus walreceiver disconnect made "TPS drops to zero and all writes hang for over 30 minutes"; recommendation: disable it.
- **Community reaction:** HN 45/6 https://news.ycombinator.com/item?id=50188614
- **Score:** 4/4/3/4/3/4 = **22/30**
- **Decision:** **CONTEXT / In the Know** candidate. Needs a pgsql-hackers reply or a second reproduction before it carries more than a line. The "default" wording is the author's; confirm the default value (`try`) in the docs.

### C14. NATS (UK ATC) Prestwick report: a different incident (21 Sep), published 16 Oct
- **Track:** incidents
- **Freshness:** `MATERIAL_UPDATE` (report in Oct; event 21 Sep)
- **Primary source:** https://www.nats.aero/statement/nats-publishes-report-of-prestwick-incident/ ; PDF https://www.nats.aero/wp-content/uploads/2026/10/Prestwick-Incident-Report-161026.pdf
- **Hard evidence:** "network fault within part of the Prestwick Centre site infrastructure, which created excessive network load"; "unrelated to the incident of the 8th September (which related to systems at NATS' Swanwick site)"; capacity cut to 60% then 40%; 7,933 of 8,151 flights handled; 117 departures cancelled (Cirium); first error 02:32, full recovery 14:00; no evidence of cyber activity. No component-level root cause. CAA independent review of 8 Sep (and 21 Sep) is set, with initial report planned end-Jan 2027 (per CAPA, search result only).
- **Score:** 3/2/4/2/2/3 = **16/30**
- **Decision:** **REJECT** as a story. Answers the #7 follow-up: **not the 8 Sep incident**, and the 8 Sep final report is still pending (only the 18 Sep preliminary exists on nats.aero).

### C15. Azure networking control plane overload, 29 regions (30 Sep–1 Oct)
- **Freshness:** `BACKGROUND_ONLY` (starts 30 Sep). **PIR 7Q30-010**, https://azure.status.microsoft/en-us/status/history/
- **Hard evidence (WebFetch summary):** paused OS update resumed across regions and caused a restart surge, combined with an earlier change that raised control-plane processing time; ~5 h 45 min.
- **Score:** 2/3/4/3/3/4 = **19/30**. **Decision:** CONTEXT at most (same "synchronised retry/restart surge" family as C5 19/30 Oct).

---

## (c) Problem/Solution fact sheet — best incident: GCP europe-west2, 20 Oct 2026

**Source:** Google Cloud incident report, final version posted 27 Oct 2026 15:13 UTC; preliminary 22 Oct. https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj (text pulled from https://status.cloud.google.com/incidents.json).

**Problem**
- Facility for europe-west2-b: 2N utility design (feeds A and B) + generator bank under a dual-redundant PLC; static UPS rated for **5 minutes**.
- After a quarterly generator test on **14 Oct** found issues, feeder B was opened and locked out (LOTO). The site ran **1N on feed A** during repairs.
- **19 Oct 22:53 PT / 20 Oct 06:53 BST:** an underground cable fault outside the facility killed feed A.
- The PLCs' undervoltage sensing was wired **line-side of the open B breaker**. B was still energised upstream, so both PLCs "sensed live upstream voltage on the disconnected path" and **never commanded a generator start**. The remote load transfer was inhibited by the PLC.
- **07:00 BST:** UPS depleted, so hosts, storage and network aggregation in zone b lost power.
- Knock-on beyond zone b (Google's words): "1) Instantaneous demand surges on neighboring zones (a and c) and 2) Control-plane dependencies across zonal boundaries". Cross-zone RPCs from regional control planes to metadata/catalog components in zone b timed out. Failover traffic "saturated available compute slots". "Some failovers were unsuccessful due to capacity constraints and difficulty in replicating the underlying storage mechanism." Customers could not create/update/delete some regional resources ("not a full regional control-plane outage, but certainly a degraded state").
- Regionally degraded products named: AlloyDB, Apigee, BigQuery, Dataflow, Pub/Sub, Cloud SQL, GCE, GKE, Looker, Regional PD, Vertex AI Prediction, Speech-to-Text. Full affected list (40) includes Managed Service for Apache Kafka, Spanner, Bigtable, Memorystore for Redis/Valkey.

**Solution / recovery**
- 07:54 BST: standby utility restored; 08:20 data halls powered.
- 08:50: "storage devices with unclean shutdowns began recovery. Responders … chose not to restore services that would otherwise make this worse". This took most of the remaining time.
- 11:45: controlled traffic re-admission to zone b; 12:11 APIs fully available; 12:29 regional services undrained; 13:08 GCE VMs 99.5% healthy. Impact **6 h 08 min**.
- Prevention (with dates): PLC reconfigured and validated (20 & 26 Oct); full critical-load generator transfer tests (20 & 26 Oct); PLC code review (est. 31 Oct); **validate PLC configs at all global sites with similar topologies (est. 15 Nov)**; freeze planned maintenance at similar sites, elevated approval for non-standard DC config changes (est. 30 Oct); EOP rehearsed twice per shift. Cloud side: automated alert-to-communication, expanded platform testing for infrastructure-level events.

**Lessons for the CTO reader (draft, ours not Google's)**
1. "Multi-zone" protected only workloads that had **pre-reserved** capacity in a and c. Everyone failed over at once.
2. Zonal fault isolation leaks through **regional control planes** that call into the dead zone. Test "zone gone + control plane slow", not just "zone gone".
3. The trigger was a **maintenance posture** (1N during repair), the same "degraded redundancy during planned work" pattern as the GitHub 30 Oct gateway maintenance (C5).
4. Recovery time was dominated by **storage integrity after unclean shutdown**, not by power.

**Claim boundaries:** bank names (HSBC, Revolut, Lloyds, Bank of Scotland, Equifax) come from Neowin via HN, not Google, so attribute them to press reports. The "6 h 10 min" (preliminary) vs "6 h 08 min" (final) discrepancy: use the final.

**Runner-up fact sheet (if Trenches should stay closer to distributed-systems internals):** GitHub 7 Oct. A replacement node of a routing-config quorum started "with an outdated copy of its records", became leader and "routing write requests to non-existent database servers". The second outage came 96 minutes later because "an automated maintenance task that did not honor the pause put it back in charge". Fix: gate leadership on record validation; reject config pointing to non-existent servers and keep last-known-good. Source: https://www.githubstatus.com/incidents/djlmxz2zd0j7

---

## (d) Rejected items

| Item | Reason |
|---|---|
| dev.to "War story: Kafka 4.0 topic corruption … lost 10k orders on Black Friday 2026" (https://dev.to/johalputt/war-story-a-kafka-40-topic-corruption-outage-lost-10k-orders-on-black-friday-2026-cgo) | **Fabricated or fictional:** describes Black Friday 2026, which has not happened (today 4 Nov 2026). Its "KAFKA-18923 LZ4 snapshot compression" claim is unverified. Same author has a "Dropbox Oct 12 2026" postmortem with the same smell. Never cite. |
| "GitHub Oct 21 outage, orchestrator, 23:00–23:00 UTC" (search-engine summary) | That is the **2018** incident, conflated by the search summariser. |
| AWS October outage / DynamoDB DNS race | **19–20 Oct 2025**, not 2026. AWS PES index has no 2026 entries. |
| Salesforce 16 Sep RCA | Only news/aggregator coverage found ("old login server" load); no Salesforce P0 RCA located. `BACKGROUND_ONLY`, and the event is September. |
| GCP us-central1 1 Sep fibre | No October update on status.cloud.google.com (Oct incident list shows only europe-west2 and GCS). `BACKGROUND_ONLY`. |
| Aiven KRaft quorum loss ("Kafka: never lose quorum", aiven.io/blog/kafka-never-lose-quorum, 29 Sep) | September post, nothing new in Oct. `BACKGROUND_ONLY`. Could be one context clause in C8. |
| Azure OpenAI Sweden Central metastable loop (PIR 7QL5-Z50, 29 Sep) | September event, PIR not new in Oct. `BACKGROUND_ONLY`. |
| NATS Prestwick report | See C14. Different incident, thin root cause. |
| Akka 2.10.23/2.10.24, Pekko 1.7.1 / HTTP 1.4.x, Flink CDC 3.7.0 | Routine patch releases, no migration impact found. |
| Pekko 2.0.0 | Only a *proposal* to skip M5 and release 2.0.0 (10 Oct); not released. Possible future item. (Scalac is an Akka partner, so the editor decides framing.) |
| Flink 2.4 branch cut, FLIP-616/619 votes | Process milestones, not releases. |
| dev@kafka "Tightening time-based releases" | Process only: 4.5 KIP freeze 13 Jan 2027; 2027 cadence proposal (option 2) agreed by Schofield 31 Oct. One line at most. |
| KIP-1376 TLS named groups (most active Oct thread) | Under discussion; PQC-adjacent but no decision yet. |
| Kai Waehner October posts, InfoQ newsletter | Nothing in-track. |
| Odontoceti DAG consensus (arXiv 2510.01216) | 2025 paper, blockchain. |
| Railway security incident (20–22 Oct) | Real P0, but security/supply-chain: hand to the security/theme A+ track. ~1.85% of workspaces, ~37.5 h attacker window, CI credential compromise. |
| Cloudflare GLM-5.3 Workers AI KV-cache cross-request exposure (26 Oct) | Hand to agentic track. Not opened. |
| Azure "Five full cross-tenant compromises" (binarysecurity.no, 30 Oct, HN 339) | Security research, not opened; hand to security track. |

---

## (e) Open fact-check questions

1. **Kafka 4.4.0 "release date"**: artefacts 6 Oct, Maven ~≤20 Oct, blog 22 Oct, [ANNOUNCE] 26 Oct. Which one does SIGNAL call "released"? Recommend the [ANNOUNCE] date (26 Oct) and note the blog date.
2. **CVE list count and severities**: confirm 12 on https://kafka.apache.org/cve-list (CVE list PR "Add October 2026 CVE entries" seen on dev@). Get canonical thread URLs for the mails (I have Pony Mail message ids, listed in this file, not lists.apache.org/thread/ URLs).
3. **CVE-2026-110985 fix versions**: the mail says the fail-fast is in 4.2.2, **4.3.1** and 4.4.0, while 4.3.1 dates from June. Confirm whether the fix landed in 4.3.1 or 4.3.2 (the affected list says only 4.3.0 is affected, which is consistent with 4.3.1).
4. **AI credit wording**: CVE-2026-112375 credits "Arthur Chan, Ada Logics and Anthropic Research" and "OpenAI Codex Security". Confirm the CVE.org record wording before writing "found with AI". Scalac is writing about Anthropic-credited work; keep it factual.
5. **KAFKA-20732**: open the JIRA for the affected versions (blog doesn't list them) and whether it also affects 4.4.0 / 4.2.x.
6. **KIP-1170 operational impact**: confirm whether it blocks *downgrade* after formatting with a newer tool at an older `--release-version` (the doc sentence implies yes).
7. **GCP banks**: Neowin's list of affected banks is press-reported only. Look for any bank's own statement if it goes into copy.
8. **Postgres 19**: verify Haas's numbers verbatim, his current employer (WebFetch summary said Databricks; Neon mirrored the post), and the new release date on postgresql.org.
9. **recovery_prefetch default**: confirm the default value (`try`) in the PG docs and look for any pgsql-hackers reply in Oct–Nov.
10. **GitHub October availability report**: due ~mid-Nov. It may expand the 7 Oct write-up and give RCAs for 21 Oct, 28 Oct and 30 Oct 14:31 (currently "RCA to follow"). Re-check before publishing.
11. **Jepsen Orkes**: Jepsen's companion-post mention says "Orkes has published a companion blog post". Locate it for the vendor side of the debate.
12. **Reddit (r/apachekafka, r/dataengineering)** and **Data Engineering Digest** not checked in this pass; **arXiv cs.DC** not properly swept. Someone with Reddit access should check reaction to the OAUTHBEARER fail-fast and 4.4 upgrade.
13. **Nisshi**: the 1,917 stars may include Tansu-era stars (same repo, renamed). Say "the project, formerly Tansu, has ~1.9k GitHub stars" if used.
