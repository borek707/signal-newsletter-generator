# SIGNAL #8 pre-draft fact checks (checked 2026-11-04)

Quotes are verbatim from the URL named in each section unless marked otherwise. "NOT VERIFIED" means I could not read the primary source.

---

## 1. Apple "Minions" (distributed virtual GPU cloud on idle Apple Silicon)

URLs read:
- https://machinelearning.apple.com/research/distributed-gpu-cloud
- https://arxiv.org/abs/2610.12970
- https://arxiv.org/pdf/2610.12970 (full text, v1)

**Date / venue**
- Apple page: "published October 2026". Research areas: "Speech and Natural Language Processing", "Tools, Platforms, Frameworks". Content type: paper.
- arXiv: submitted 9 Oct 2026, `arXiv:2610.12970v1 [cs.DC]`. Comments: "3 pages, 1 figure, 1 table".
- **No venue is named anywhere** (not on the Apple page, not in the arXiv comments, not in the PDF). It is a 3-page short paper.
- Authors: Jianhua Li, Yun Xing, Girisha De Silva, Ryan Flint, Kai Yuan, Sean Suchter (all Apple, USA).

**Architecture** (PDF, sections 2 and 3)
- Components: "Minions consists of four primary components: Minion Server, PostgreSQL Metadata Store, Minion Executor, and Minion Watchdog."
- Task model: the Server "validates task parameters and asynchronously partitions each task into multiple subtasks. These subtasks, along with their execution metadata, are persisted in the PostgreSQL metadata store."
- Pull model, no central scheduler: "Minion Executors run on macOS devices and dynamically pull eligible subtasks via REST APIs exposed by the Minion Server. This pull-based execution model accommodates the inherently intermittent availability of personal devices while enabling elastic parallelism." and "Minions adopts a pull-based execution model and intentionally avoids a centralized scheduler. Subtask claiming is implemented with an atomic acquirement record in PostgreSQL." Mutual exclusion comes from a unique constraint on `(team, project, task_name, subtask_id)` in table `minion_subtask_acquirement`.
- Executors never touch the DB directly: "To protect the database and keep executors lightweight, Minion Executors never access PostgreSQL directly."
- Workloads: embeddings via the HuggingFace transformers Python API, and LLM completions via Ollama. Inputs and outputs go through S3: "Minions uses AWS S3 as the primary storage layer for GPU inference inputs and outputs."
- Fault tolerance: "executors send regular (five-minute interval) heartbeats to the Minion Server". "When an executor becomes unresponsive—due to network loss, device sleep, power-off, or intentional termination by the device user when full system resources are required—the Watchdog releases the affected subtask back to the queue, allowing other healthy executors to re-acquire and execute it."
- Scheduling: FIFO by default. "Dynamic task binding" lets device owners set preferences: "Preferences are configured on each Minion Executor host device. Since host devices contribute their own compute resources to the Minions ecosystem, device owners can decide which teams/projects to prioritize."
- Observability: Grafana dashboards built on metrics from PostgreSQL.

**How idleness is detected: the paper does not describe any automatic detection.** Participation is voluntary and opt-in: someone runs the Executor, and an executor only drops out through heartbeat loss, sleep, power-off or manual termination. The paper even says: "team members may send Slack messages requesting others to temporarily run the Minion Executor and target a specific project or task."

**Numbers**: there are no device counts, throughput, latency or cost figures. The only figures are qualitative ones in Table 1 ("Operational impact of Minions"):
| Metric | Before Minions | With Minions |
|---|---|---|
| GPU queue time | Hours (up to 10+) | Minutes |
| New GPU requests | Required | None |
| Infrastructure cost | High | Zero |
| Scaling effort | Manual | Organic |
Plus: "Prior to its adoption, some inference jobs experienced queue times exceeding ten hours due to limited centralized GPU availability."

**In use at Apple?** The paper describes internal use but does not use the word "production" for workloads: "Minions has been used to support GPU inference workloads across multiple teams." Abstract: "Our experience shows that idle macOS devices can be transformed into a practical distributed GPU inference platform in environments where centralized GPU resources are constrained." (It mentions "Separate development and production database instances", but that refers to its own metadata DBs.)

**Stated limitations**: there is no limitations section. The only concern it states: "A common adoption concern observed during deployment is data confidentiality when executing workloads on devices outside one's immediate organization. Even for internal workloads, perceived risk can limit participation." Mitigation: team- or org-scoped deployments with dedicated PostgreSQL databases and isolated executor pools. Future work: "Future work will extend Minions to support distributed model training in addition to inference."

Quotes worth using:
1. "Minions adopts a pull-based execution model and intentionally avoids a centralized scheduler."
2. "In practice, teams frequently coordinate executor participation informally. For example, team members may send Slack messages requesting others to temporarily run the Minion Executor and target a specific project or task."
3. "...enabling teams to unlock substantial compute capacity at zero cost using existing hardware." (Conclusion)

---

## 2. Netflix "TimeSeries tiered storage journey" (NOT VERIFIED)

URL: https://netflixtechblog.com/timeseries-tiered-storage-journey-kafka-flink-streams-to-native-cassandra-cold-reads-e59d597c9d60

**I could not read this post.** WebFetch and curl both returned HTTP 403 (Medium bot block). My attempt to use a Medium mirror was denied by the session's permission classifier as bot-check circumvention, so I stopped. I have no verbatim quotes, publish date or authors from the primary source.

What a WebSearch summary said. These are search snippets, not verified, so do not quote them:
- The old design "used Kafka and Flink to stream Parquet to S3 and daily compaction, serving cold reads with roughly 500 ms p99 latency, but added operational cost."
- The reason for moving: "The streaming infrastructure was expensive and added moving pieces that widened the team's on-call scope", which led to the question "Can we read directly from existing Cassandra backups in S3?"
- New design: Cassandra reads directly from its S3 backups once a Time Slice is marked ready for cold storage, and the on-disk copy can be deleted.
- Results: "serves 15+ PB of compressed cold data, and improves p90 latency by about 30%".
- A noise.getoto.net repost is dated 2026/10/14, so the original is probably from around 14 Oct 2026 (unverified).

**Possible discrepancy:** in these snippets, "~500 ms p99" describes the OLD Kafka/Flink cold path, not the new design, and the improvement is quoted as p90 ~30%. The "hot disk 80%->7%" figure does not appear in anything I could see. Piotr needs to open the post in a browser to confirm the date, authors, 15 PB, 80%->7% and p99.

---

## 3. Apache Kafka October 2026 CVEs, 4.4.0 upgrade notes, release dates

Sources:
- CVE list: https://kafka.apache.org/cve-list redirects to https://kafka.apache.org/community/cve-list/
- Announcement threads (users@kafka.apache.org, from Manikumar, 28 Oct 2026; the same mails also went to dev@):
  - CVE-2026-110985: https://lists.apache.org/thread/704qcoyqffbsnqy3xxhxqcbj1wgtftzl (dev@ copy: https://lists.apache.org/thread/9noflvwczrlknbxkz5gc0kgzqg8zzmcx)
  - CVE-2026-110952: https://lists.apache.org/thread/20wyf37mx05n4ytol69kq64kfj1gy6p4 (dev@ copy: https://lists.apache.org/thread/qnvcxdjjhjc1f2g01jspv4o45ppgbtkc)
  - CVE-2026-112375: https://lists.apache.org/thread/wlsls47wfhmz5hjx3qj35m2j8m4ovdqr (dev@ copy: https://lists.apache.org/thread/b2g5k8gc2pq7w5j65nghdvsgxvxz50xd)
  - I found nothing on announce@kafka.apache.org for these CVE IDs.
- Severity appears **only in the mails**. The kafka.apache.org CVE page has no severity field.

### CVE-2026-110985: "Broker silently skips JWT signature verification for SASL/OAUTHBEARER when the JWKS endpoint URL is not configured"
- Severity (mail): **"Severity: important"** (the mail does not say critical)
- Affected: 4.1.0 through 4.1.2, 4.2.0 through 4.2.1, 4.3.0
- Fixed: 4.2.2, 4.3.1, 4.4.0
- Description excerpt: "When that URL is unset (the default) and no verification key resolver is supplied, DefaultJwtValidator silently falls back to ClientJwtValidator, which does not verify the JWT signature, algorithm, or issuer - and the broker starts with no warning or error. This is the residual of CVE-2026-33557, whose fix restored signature verification only on the path where the JWKS endpoint URL is set."
- Impact: "A broker in this state accepts any structurally valid JWT, including "alg":"none" tokens. An unauthenticated remote attacker who can reach the listener can forge a token asserting any principal - including configured superusers - and gain full access to the cluster."
- Mitigation (exact): "Mitigation (all affected versions, no upgrade required): Set sasl.oauthbearer.jwks.endpoint.url for every listener/mechanism that uses OAuthBearerValidatorCallbackHandler, or configure a signature-verifying sasl.oauthbearer.jwt.validator.class."
- "Refuses to start" check, **confirmed for 4.2.2, 4.3.1 and 4.4.0**: "From Apache Kafka 4.2.2, 4.3.1, and 4.4.0: a broker that would fall back to the non-verifying ClientJwtValidator fails to start with a ConfigException instead of running without signature verification (secure by default)."
- Credit: San Zhang (reporter), Kaixuan Li (reporter), Evan Zhou, Confluent (remediation developer)
- Issue announced: 28 Oct 2026

### CVE-2026-110952: "Broker does not enforce JWT issuer and audience validation for SASL/OAUTHBEARER by default"
- Severity (mail): **"Severity: moderate"** (not high)
- Affected: mail says "Apache Kafka 3.1.0 before 4.4.0", and the CVE page says "3.1.0 through 4.3.2"
- Fixed: 4.4.0 only
- Key text: "Both options default to unset and have been documented as optional (Importance LOW) since KIP-768 (3.1.0)."
- Impact: "The exposure is realizable mainly in deployments whose JWKS endpoint serves signing keys for more than one issuer (a multi-tenant identity provider, an aggregated/shared JWKS, or shared signing keys)... In a single-issuer deployment where the provider controls the iss claim and issues audience-scoped tokens, exposure is limited."
- Mitigation (exact, CVE page): "Mitigation (all affected versions, no upgrade required): Set both sasl.oauthbearer.expected.issuer (to your provider's exact iss value) and sasl.oauthbearer.expected.audience (to the audience(s) your brokers expect), per listener. Brokers that set these perform exact-match issuer/audience checks and are not affected. Both have been available since 3.1.0."
- "Refuses to start" plus opt-out, **confirmed for 4.4.0 only**: "From Apache Kafka 4.4.0: a broker configured with a JWKS endpoint fails to start unless both sasl.oauthbearer.expected.issuer and sasl.oauthbearer.expected.audience are set (secure by default). Deployments that intentionally do not restrict the issuer and/or audience may opt out per axis with sasl.oauthbearer.allow.unverified.issuer=true and/or sasl.oauthbearer.allow.unverified.audience=true."
- Credit: Kai Aizen, SnailSploit (reporter), Evan Zhou, Confluent (remediation developer)

### CVE-2026-112375: "Unauthorized principal can read arbitrary broker files via IncrementalAlterConfigs"
- Severity (mail): "Severity: important"
- Affected: 3.2.0 through 4.1.2, 4.2.0 through 4.2.1, 4.3.0 through 4.3.1
- Fixed: 4.2.2, 4.3.2, 4.4.0
- Description excerpt: "An IncrementalAlterConfigs (or AlterConfigs) request targeting a BROKER resource reaches the broker's configuration validation before any authorization check is applied to that path... this resolution bypasses the org.apache.kafka.automatic.config.providers allowlist that was added as the mitigation for CVE-2024-31141."
- Scope: "Clusters with no authorizer configured are not affected in practice, because every principal already holds ALTER_CONFIGS there."
- Mitigation (exact): "Upgrade to Apache Kafka 4.2.2, 4.3.2, or 4.4.0. As defense in depth, run brokers under a least-privileged operating-system account so that sensitive files are not readable by the broker process."
- Resolution: "From Apache Kafka 4.2.2, 4.3.2, and 4.4.0: broker configuration changes are authorized (ALTER_CONFIGS on the cluster) before the configuration is validated, and configuration- variable resolution enforces the config-providers allowlist."
- Credit (CVE page): "Arthur Chan (Ada Logics and Anthropic Research) (reporter), OpenAI Codex Security - Amy Burnett and Khai Tran (reporter), Mickael Maison (remediation developer), Manikumar Reddy (remediation developer), Chia-Ping Tsai (remediation developer)"

Context: the CVE page lists 15 Kafka CVEs with 2026 IDs in total. Besides these three, the October batch includes 111551, 111115, 111108, 116593, 111073, 115644 and 111496.

### Kafka 4.4.0 upgrade notes
URL: https://kafka.apache.org/44/getting-started/upgrade/ (section "Notable changes in 4.4.0")
- KIP-1170: "Storage directories formatted by the kafka-storage tool are no longer forward-compatible. A Kafka broker must be the same version as, or newer than, the kafka-storage tool that formatted its directory, regardless of the --release-version chosen at format time. For further details, please refer to KIP-1170 ."
- "Request size caps": these are **decode allocation limits, not request byte-size caps**, and the same note appears in both the 4.4.0 and 4.3.2 sections: "Protocol message readers now limit array and collection allocations when decoding messages. Arrays and collections with more than 1,000,000 elements and flexible-version tagged-field sections with more than 10,000 fields are rejected before allocation. Arrays and collections are initially allocated with a capacity no greater than 1,000 and grow as needed during decoding."
- broker.id: "The broker.id configuration is deprecated and will be removed in Kafka 5.0. Please use node.id instead. For further details, please refer to KIP-1232 ." and "Tiered storage plugins are now configured with node.id in addition to broker.id . Since broker.id will no longer be passed to RemoteStorageManager and RemoteLogMetadataManager implementations in Kafka 5.0, plugins should read node.id instead."
- OAuth (110952 fix as described in the upgrade notes): "The broker-side OAUTHBEARER JWT validator now fails fast at startup when a JWKS endpoint ( sasl.oauthbearer.jwks.endpoint.url ) is configured but sasl.oauthbearer.expected.audience or sasl.oauthbearer.expected.issuer is not set. Brokers that previously started without these settings will now fail to start until they are configured. To intentionally accept tokens regardless of their audience or issuer, set the new sasl.oauthbearer.allow.unverified.audience or sasl.oauthbearer.allow.unverified.issuer configs (both default false ) to true ."
- Config-provider allowlist (112375 fix): "The org.apache.kafka.automatic.config.providers allowlist is now applied when dynamic broker configurations are validated and applied."
- The 110985 fail-to-start behaviour is **not** mentioned in the upgrade notes. It is documented only in the CVE entry.

### Release announcements (users@kafka.apache.org)
- [ANNOUNCE] Apache Kafka 4.4.0: 2026-10-26 (19:52 UTC), Omnia Ibrahim. https://lists.apache.org/thread/jfjmszz4tx3s7tkhsf943yfx2x7f8brf
- [ANNOUNCE] Apache Kafka 4.3.2: 2026-10-27 (14:48 UTC), Jiunn-Yang Huang. https://lists.apache.org/thread/wygo4w8s0cgrksxy5hd388sttkgqgpwb. It says: "It fixes around 60 issues since the 4.3.1 release, most notably two potential data loss issues in tiered storage size-based retention and time index truncation"
- Also: [ANNOUNCE] Apache Kafka 4.2.2, 2026-09-29, Apoorv Mittal. https://lists.apache.org/thread/fft21spwz58xv6xhlqz3flxn71pxndps

---

## 4. GitHub: agent-scale Git series, October availability report, incidents

**Part 3 of the series: not published on github.blog as of 2026-11-04.**
- Part 1: "Building Git infrastructure for agent-scale development", 6 Oct 2026, Brian Celenza. https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/
- Part 2: "The bridge to agent-scale Git infrastructure", 21 Oct 2026, Eleanor White & Victoria Dye. https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/ . It says (via WebFetch summary): "Coming next week: At GitHub Universe and in the final post in this series, we'll take a tour through that end state, what it does for write throughput, the second-order problems we had to solve to get there..."
- The github.blog/engineering/ listing shows no third post. Third-party coverage of the Universe keynote, such as visualstudiomagazine.com (29 Oct) and techzine.eu, reports "up to 35x higher write throughput", but I did not find a github.blog part 3 post.

**October 2026 availability report: not published yet.** The newest post at https://github.blog/tag/github-availability-report/ is "GitHub availability report: September 2026" (14 Oct 2026, Jakub Oleksy). The 7 Oct status text promises: "We will share a more detailed write-up of these incidents in our monthly availability report".

**7 Oct incident** (https://www.githubstatus.com/incidents/djlmxz2zd0j7), "Incident with Git Operations, Pull Requests and Actions", impact: critical. Text from the resolved update:
- "On October 7, 2026, GitHub had two outages of write operations with the same cause, totaling about 19 minutes. The first ran from 15:06 to 15:16 UTC (about 10 minutes) and the second from 16:52 to 17:01 UTC (about 9 minutes)."
- "In the first outage, 5.6% of all web and API requests failed, peaking at 8.9%, and more than 12,000 organizations saw failed requests. Up to 26% of Git authentication requests failed, and 17% of Actions workflow runs failed with infrastructure errors. In the second outage, 6.2% of web and API requests failed, peaking at 9.3%, and more than 11,000 organizations were affected."
- Root cause: "GitHub relies on an internal service that keeps track of which database servers should receive new and updated data. While replacing machines that run this service as part of regular maintenance, one of the new machines started with an outdated copy of its records, which still listed database servers we had already retired. When this node came online, it incorrectly modified routing configuration with the outdated records, routing write requests to non-existent database servers."
- Recurrence: "At 16:52 UTC, an automated maintenance task that did not honor the pause put it back in charge, and the outage happened again. We shut that machine down at 17:02 UTC and have since removed it, and the automation now honors the pause, which was a new regression due to an update of our puppet infrastructure."
- The second outage also has its own entry (https://www.githubstatus.com/incidents/qpfv5p86dmrl), which points back to djlmxz2zd0j7.

**19 Oct incident** (https://www.githubstatus.com/incidents/8tzbpcnl75jp), "Degraded availability for GitHub Actions, GitHub Pages and Webhooks", impact: critical, 15:24 to 16:52 UTC:
- "5.13% of jobs on GitHub-hosted runners were delayed in starting, and 0.02% of workflow runs failed. During the first 30 minutes, 8.47% of requests to the Actions jobs REST API returned errors."
- "An internal Actions service that stores logs and run status lost connections to some of its cache servers in one cloud region and immediately retried them from every server at once. The resulting surge of new connections overloaded a shared network link between our data center and that region, which also disrupted other services that use the same link."
- "We were already in the process of rolling out a limit on how quickly this service can open new connections, but it was still in shadow mode (logging only, not enforcing) at the time of the incident."
- Note: this entry says "one cloud region" and does **not** name Azure.

**30 Oct incident** (https://www.githubstatus.com/incidents/pwxsjgnvrk6b), "Incident with Actions, Pages, and Webhooks", impact: major, 17:50 to 18:32 UTC, resolved 19:23 UTC:
- "The impact was triggered by maintenance on a cloud network gateway connecting an Actions service in the GitHub data center to Redis clusters in the Central US Azure region. The service's Redis client retried aggressively and redialed those connections. That produced a connection storm that saturated the gateway, with about 90% of connection attempts failing. Other services sharing the same network path were degraded as well."
- "We have already reduced the number of connection retries in the impacted service and are further improving retry behavior with jittered backoff, shorter connect timeouts, and retry budgets."
- A separate 30 Oct incident, "Disruption with GitHub services" (https://www.githubstatus.com/incidents/nxy2l0ssxm10, critical, 14:31 to 15:02 UTC), only says "A detailed root cause analysis will be shared as soon as it is available." It has no root cause yet.

---

## 5. MCP Java SDK October 2026 advisories, and Spring AI / LangChain4j

Source: https://github.com/modelcontextprotocol/java-sdk/security/advisories (details via the GitHub API)

All three were published on 2026-10-20. **None has a CVE ID assigned** (`cve_id: null`). All affect `io.modelcontextprotocol.sdk:mcp-core` with the same ranges: >= 0.11.0 < 0.18.5, >= 1.0.0 < 1.1.5, >= 2.0.0 < 2.1.0. **Patched: 0.18.5, 1.1.5, 2.1.0**, all released 2026-10-16.

| GHSA | Severity | Summary |
|---|---|---|
| GHSA-hp8w-r5wh-cw9q | High (CVSS 7.1) | "Default stateless Servlet transport accepts browser cross-origin tool calls": `HttpServletStatelessServerTransport` parsed JSON-RPC regardless of Content-Type, so a `text/plain` no-cors browser request could trigger `tools/call` |
| GHSA-w83x-jw8h-w4rj | Moderate (CVSS 5.3) | "Server/client session dispatch returns raw handler exception messages (and the full cause chain) to the peer → information disclosure" (affects server and client sessions; the stateless server transport is not affected) |
| GHSA-2hm9-qff2-hrpj | High (no score shown) | "Unbounded session retention in the Streamable HTTP transport allows an initialize flood DoS": a session is stored on every `initialize`, with "no idle timeout, no cap on the number of sessions, and no background reaper" |

Earlier advisories, for context: GHSA-5q7x-232h-f834 and GHSA-4x8c-5vv7-973f (19 Aug 2026), GHSA-8jxr-pr72-r468 (7 Apr 2026), GHSA-hv2w-8mjj-jw22 (30 Mar 2026).

**Spring AI** (releases: v2.0.2 and v2.1.0-RC1, both 2026-10-23)
- Root pom at tag v2.0.2: `<mcp.sdk.version>2.1.0</mcp.sdk.version>`, which is patched.
- Root pom at tag v2.1.0-RC1: `<mcp.sdk.version>2.1.0</mcp.sdk.version>`, which is patched.
- For comparison, v2.0.1 (2026-08-21) used 2.0.0, which is vulnerable.

**LangChain4j 1.23.0** (released 2026-10-28)
- **It does not depend on `io.modelcontextprotocol` mcp-core at all.** I cloned tag 1.23.0, and no pom.xml references `modelcontextprotocol`. `langchain4j-mcp` has its own client implementation, and its pom depends only on `dev.langchain4j` modules and Jackson. The only `io.modelcontextprotocol` strings are `_meta` key names in tests. So these advisories do not apply to LangChain4j through a transitive dependency.
- Later LangChain4j releases exist: 1.19.5, 1.19.4, 1.11.12 and 1.5.4, all on 2026-11-02.

---

## 6. Kafka 3.9.3 proposal and KIP-1362

**3.9.3 [DISCUSS] thread**: https://lists.apache.org/thread/wj61dhsd6tfhj38tdfb017qydob14gz0 (dev@kafka.apache.org)
- Proposed by **Chia-Ping Tsai**, 2026-10-25: "There are some critical bugs related to ZK migration, so I'd like to open a discussion for the 3.9.3 release."
- JIRAs he listed:
  - "KAFKA-20960: Block ZK-to-KRaft migration finalization until brokers re-register (merged)"
  - "KAFKA-21142: Fix partition creation when handling snapshot delta during migration (merged)"
  - "KAFKA-21062: Handle BADVERSION on /migration writes (under review)" (PR #23639)
- "My sense is that ZK migration is the only official way to encourage users to get into KRaft, so keeping it working is a strong reason to do a release."
- Tommi Vainikainen asked whether KIP-1362 could go into 3.9.3: "It seems to be stuck in the KIP phase, so the pull request is also stuck." Chia-Ping replied: "If the KIP passes the vote, we can definitely include it in 3.9.3 :)"
- Anton Agestam (Aiven), 27 Oct: "it is currently impossible to make routine node replacements (e.g. in face of a single-node loss) during the migration or dual-write phases. See https://issues.apache.org/jira/browse/KAFKA-20762."
- Support came from Gergely Harmadás, Omnia Ibrahim (who volunteered as release manager) and Gaurav Narula.
- Chia-Ping, 2 Nov: "We are going to backport the CVE fixes to 3.9 and I believe that is a good reason to make a 3.9.3 release. Hence, I will start the release plan for 3.9.3 and open another thread once the plan is ready." Related JIRA: KAFKA-21381 "Backport CVE fixes to 3.9".
- Mickael Maison, 2 Nov: "3.9.0 was released 2 years ago and it's not marked as supported anymore... considering the current trends it's likely there will be more, so will we consider making a 3.9.4 release?"

**KIP-1362: "Add a rollback-compatible storage format option for KRaft migration"**
- Wiki: https://cwiki.apache.org/confluence/spaces/KAFKA/pages/440303727/KIP-1362+Add+a+rollback-compatible+storage+format+option+for+KRaft+migration. Page says "Current state : Under Discussion". JIRA: KAFKA-20762. Reference PR #22751. Last page edit: 2026-08-17.
- KIP index (Kafka Improvement Proposals page, edited 2026-11-02): listed as "Under discussion".
- Author: Anton Agestam (Aiven).
- DISCUSS thread: https://lists.apache.org/thread/bq27on99lf5b24d16zt5g5hnysd30c3w (2026-07-09)
- VOTE thread: https://lists.apache.org/thread/l4rnhw5681w1smjrkqwxkfl909r18sfk (2026-08-13). So far it has only two **non-binding** +1s (Muralidhar Basani, Gergely Harmadás). Anton bumped the thread on 27 Oct: "Now that another 3.9 release is being planned, I'm bumping this thread to see if it can get enough attention that it can be approved and included."
- Motivation (wiki): "it has been observed in production systems that node replacements during a KRaft migration, when following the documented procedures, breaks the ability to roll back." and the format tool "unconditionally writes meta.properties with version=1".

---

## 7. TornadoVM 8.0.0

- Release: https://github.com/beehive-lab/TornadoVM/releases/tag/v8.0.0, published 2026-10-26 (21:12 UTC). The notes are headed "26/10/26".
- Release notes items:
  - "#1228: [compiler] Replace the Graal compiler with TC, TornadoVM's own Java bytecode to kernel compiler"
  - "#1266: Relicense TornadoVM under the Apache License, Version 2.0"
- PR #1228 (mikepapadim, merged 2026-10-23), https://github.com/beehive-lab/TornadoVM/pull/1228: "TornadoVM compiles kernels with **TC**, its own compiler, and no longer depends on Graal or JVMCI." "All tests run with TC only and no fallback."
  - Test table, "PASS counts from `tornado-test`":
    | Device | Graal (develop) | TC before the removal | This PR |
    |---|---|---|---|
    | CUDA, RTX 4090 | 1516 | 1534 | 1539 |
    | OpenCL, RTX 4090 | 1027 | 1053 | 1057 |
    | OpenCL, Intel UHD 770 (no fp64) | 932 | 930 | 934 |
    | Metal, Apple M3 Pro | 942 | 941 | not rerun since the removal (needs the Mac) |
  - So the 1,539 vs 1,516 claim is correct: it is the CUDA RTX 4090 pass count, comparing TC in that PR with Graal on develop. The figures are in the PR, not in the release notes.
- PR #1266 (relicence), https://github.com/beehive-lab/TornadoVM/pull/1266: "Moves the whole project to the **Apache License, Version 2.0**. Until now the API and tooling were Apache 2.0, while `tornado-runtime`, `tornado-drivers` and the TC compiler modules were GPLv2 (with Classpath Exception). The GPL was originally needed because TornadoVM's compiler built on Graal/JVMCI. With Graal and JVMCI removed in #1228, that reason is gone." It also says: "**Maintainers should confirm that the CLA covers relicensing those contributions**, and that the University approves the relicense."

---

## 8. Scala 3.10

URL: https://www.scala-lang.org/news/3.10/. Date: "Monday 12 October 2026", by Wojciech Mazur, VirtusLab.
- Scala 2 cross-compilation: "Cross-compilation between Scala 2 and 3.10 is no longer supported because of the removed legacy features."
- Libraries on 3.9 LTS: "If you publish a library and want the longest support window, Scala 3.9 LTS remains the recommended version to build against." and "Some libraries might remain cross-compilable, but it is expected that cross-compiled libraries will remain on Scala 3.9 LTS indefinitely." Also: "Scala 3.9 LTS continues as the long-term publishing baseline."
- Implicit scope (heading "Inaccessible companion implicits are no longer found"): "When implicit search looks into a type's companion, it now only considers instances that are accessible at the call site. Scala 3.9 already reported this under -deprecation ; Scala 3.10 stops finding those instances ."
- Other context: "We are happy to announce Scala 3.10.0 , the first release of the new Scala Next series." "Binary compatibility is preserved: libraries compiled with earlier Scala 3 versions keep working". Scala 3.11 is "expected around March or April 2027".

---

## 9. Robert Haas, "Postgres 19 is late and it's AI's fault"

URL: http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html. Dated Friday, October 30, 2026. The post says it is a cross-post: "[This blog post originally appeared at https://neon.com/blog/postgres-19-is-late-and-its-ais-fault]"

(a) Delay:
- "Over the past decade, the timing of PostgreSQL major releases has become very predictable: no earlier than the middle of September, and no later than the middle of October. This year is going to be different. PostgreSQL 19 most likely won't be released until November, and it's not impossible that the project could decide to postpone the release further."
- Late reverts: "UPDATE/DELETE FOR PORTION OF, SQL Property Graph Queries (SQL/PGQ), and ALTER TABLE … MERGE PARTITION/SPLIT PARTITION were all reverted between August 27 and September 15."
- "The short answer is that LLMs happened."

(b) Commit statistics:
- "Between April 8th, 2025 and September 25, 2025, there were 1037 commits to PostgreSQL's master branch and 724 commits to REL_18_STABLE. In 2026, during the same date range, there were 1443 commits to the master branch and 1169 commits to REL_19_STABLE. In other words, if you look at the number of commits that went into the master branch only between feature freeze and September 25th, it actually declined slightly from last year to this year, but the number of back-patched commits jumped by more than 60%."
- "In the same time period, during 2025, there were 248 commits to REL_17_STABLE, and during 2026, there were 433 commits to REL_18_STABLE. In other words, the number of commits being back-patched not just to the release in progress but also to at least one prior release jumped by more than 74% in a single year."

(c) The "hedge". **It is not a hedge that AI isn't the main cause. It says the opposite.** The hedge is about committers making more mistakes:
- "It's possible that some of this jump is the result of committers making more mistakes this year than they did last year, but I don't think anyone who works on the project really believes that's the main cause. Rather, it seems likely that PostgreSQL committers were about as conservative in 2026 as they were in preceding years, but a lot more of the mistakes they made were quickly found by LLMs."
- Also: "In the end, I don't think that the delay in shipping PostgreSQL 19 is particularly concerning. It is not a long delay in the grand scheme of things, and it emerges directly from the project's concern for quality."

(d) What projects should do. **There is no concrete prescription.** The closest passages:
- "...how are we ever going to catch up, and how will PostgreSQL continue to innovate? Right now, I'm not sure. What I do know is that I, and many others, are working really hard to figure it out."
- "There's no escaping the fact that LLMs are going to require every PostgreSQL developer – and some extent, every software developer on earth – to raise their game. Every feature that we write from now until the end of our careers will be scrutinized by AI, and things that would have escaped forever unnoticed in an earlier era will now be found, perhaps in a matter of hours. That's both a challenge and an opportunity."
- On fixes: "LLMs can draft fixes, but those fixes aren't always correct or compliant with PostgreSQL standards. So, they still need to be reviewed and committed by humans, and those humans have not gotten any smarter between 2025 and 2026."

---

## 10. Apache Camel advisories (4.23.0)

URL: https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/. Post dated 2026-10-16, by Andrea Cosentino.
- Title: "Apache Camel security advisories: 38 CVEs fixed in 4.18.5, 4.22.1 and 4.23.0"
- "On 15 October we published 38 security advisories for Apache Camel. All of them are fixed in 4.22.1 , 4.18.5 and 4.23.0 , and we recommend upgrading."
- "Thirteen of the advisories are rated HIGH and twenty-five MEDIUM. Twenty-eight come from findings made by Claude as part of the Glasswing initiative at the Apache Software Foundation, and ten were reported by security researchers."
- "The 4.14.x LTS line reached end of life after 4.14.9 and does not receive these fixes. 35 of the 38 advisories affect 4.14.x"
- Wording: the post says "the Glasswing initiative at the Apache Software Foundation". The phrase "Project Glasswing" does not appear in the post.

---

## Claims that turned out different from the brief

1. **Minions**: no venue is named, and there are no device, throughput or latency numbers; the only figures are the qualitative ones in Table 1. There is no automatic idleness detection, because participation is a voluntary opt-in executor. There is no limitations section, only the data-confidentiality adoption concern. The paper describes internal multi-team use without the word "production".
2. **Netflix**: not verified (403). Search snippets suggest the ~500 ms p99 belongs to the OLD Kafka/Flink cold path, and the new design's gain is reported as roughly 30% better p90. I found no source for "hot disk 80%->7%".
3. **Kafka severities**: the official mails rate CVE-2026-110985 "important" (not critical) and CVE-2026-110952 "moderate" (not high). The CVE page has no severity field.
4. **CVE-2026-110952 affected range**: the mail says "3.1.0 before 4.4.0" and the CVE page says "3.1.0 through 4.3.2". The fix is in 4.4.0 only, and that part is confirmed.
5. **"Request size caps" in 4.4.0** are decode allocation caps (1,000,000 elements, 10,000 tagged fields, initial capacity 1,000), not request byte limits. The same note also ships in 4.3.2.
6. **The 110985 fail-to-start check** (4.2.2, 4.3.1, 4.4.0) is confirmed, but only in the CVE advisory. The 4.4.0 upgrade notes mention only the 110952 issuer/audience fail-fast.
7. **CVE-2026-112375 credits** include "Anthropic Research" next to Ada Logics, plus OpenAI Codex Security.
8. **GitHub**: there is no part 3 on github.blog yet, and no October availability report yet (the latest is September, published 14 Oct). The 19 Oct write-up says "one cloud region" and does not name Azure. Only the 30 Oct write-up names "the Central US Azure region".
9. **MCP Java SDK**: none of the three October advisories has a CVE ID. LangChain4j 1.23.0 does not use the MCP Java SDK at all. Spring AI 2.0.2 and 2.1.0-RC1 pin mcp-core 2.1.0, which is patched.
10. **KIP-1362** is still "Under discussion", with only non-binding votes. Chia-Ping's 2 Nov reason for 3.9.3 is the CVE backports, on top of the ZK-migration bugs.
11. **Haas**: the "hedge" points the other way. He says the mistakes theory is not believed to be the main cause and that LLM bug-finding is. He gives two back-patch figures: "more than 60%" for the current release branch and "more than 74%" for back-patches to older branches too. He offers no concrete recommendation for projects. The post is a cross-post from neon.com.
12. **Camel**: the post says "the Glasswing initiative at the Apache Software Foundation", not "Project Glasswing". The 38 are "security advisories" (the title calls them "38 CVEs"), and the post date is 16 Oct (it says the advisories were published 15 Oct).
