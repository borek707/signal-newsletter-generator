# SIGNAL #8 (October 2026) - Track: coverage sweep + community temperature

Researched 2026-11-04. Window 1-31 Oct 2026. HN epoch bounds used: `created_at_i>1790812800` (2026-10-01 00:00 UTC) and `<1793491200` (2026-11-01 00:00 UTC), verified with `date -u`.

Tooling notes (so the next pass doesn't repeat dead ends):
- `agent-reach doctor`: Reddit (OpenCLI extension disconnected), X (no cookies) and LinkedIn are **not** usable this session. Reddit public JSON and `opencli reddit` both return a bot-wall HTML page. **X and LinkedIn engagement was not collected.**
- Reddit **was** collected keylessly through the last30days engine's shreddit listing module (`/svc/shreddit/community-more-posts/top/?name={sub}&t=month`), which returns real scores. Rate-limits after one call, so it needs 25 s spacing. "Top of month" queried on 4 Nov covers roughly 5 Oct to 4 Nov, so threads from **1-4 Oct may be missing**.
- Exa (`mcporter call exa.web_search_exa`) and Jina (`r.jina.ai`) worked. Netflix's Medium site serves a Cloudflare challenge, but the RSS `content:encoded` field carries full post bodies.
- Engagement numbers are as of 2026-11-04 and are P2 only. None of them is evidence for a technical claim.

---

## (a) Source coverage

| Source | Checked | Notable stories (event date, link) |
|---|---|---|
| InfoQ Software Architects' Newsletter | Yes. [Issue 111, October 2026](https://assets.infoq.com/newsletter/architect/en/newsletter_sample/111Architects_NL_October-2026.html) | Theme issue on reusability (Shipt Kit platform, Wehkamp platform rightsizing, an AI-gateway "evolutionary architecture" pattern). **No October news items usable for SIGNAL.** InfoQ **news** in October was more useful: [Spanner Omni GA](https://www.infoq.com/news/2026/10/spanner-omni-deploy-anywhere-ga/) (InfoQ 7 Oct, but [Google's GA post](https://cloud.google.com/blog/products/databases/spanner-omni-deploy-anywhere-version-of-spanner-is-now-ga) is dated 30 Sep, so it's a borderline September event), [Cloudflare K2 on R2](https://www.infoq.com/news/2026/10/cloudflare-k2-serverless-streams/) (9 Oct), [JEP 543 finalised](https://www.infoq.com/news/2026/10/jep-543-jdk-28/) (19 Oct), [Uber performance-aware scheduling](https://www.infoq.com/news/2026/10/uber-cpu-stateful-workloads/) (27 Oct; original [Uber post](https://www.uber.com/us/en/blog/diverse-server-fleet/) 13 Oct), [PingCAP breach](https://www.infoq.com/news/2026/10/pingcap-cloud-data-breach/) (25 Oct), [Amazon acquires DuckLabs](https://www.infoq.com/news/2026/10/amazon-acquires-ducklabs/) (17 Oct), [Netflix GPU reliability](https://www.infoq.com/news/2026/10/netflix-gpu-distributed-systems/) (30 Oct), [Uber MCP gateway](https://www.infoq.com/news/2026/11/uber-mcp-gateway-ai-agents/) (2 Nov). Java roundups: [5 Oct](https://www.infoq.com/news/2026/10/java-news-roundup-oct05-2026/), [12 Oct](https://www.infoq.com/news/2026/10/java-news-roundup-oct12-2026/), [19 Oct](https://www.infoq.com/news/2026/10/java-news-roundup-oct19-2026/), [26 Oct](https://www.infoq.com/news/2026/11/java-news-roundup-oct26-2026/). Background only: [Grab counter on Aerospike](https://www.infoq.com/news/2026/10/grab-counter-aerospike-migration/) (original [Grab post](https://engineering.grab.com/counter-service-storage-migration) is from 3 Jul), [Uber dependency analysis](https://www.infoq.com/news/2026/10/uber-automated-dependency/) (original [Uber post](https://www.uber.com/us/en/blog/automated-dependency-analysis/) is from 15 Sep). |
| ByteByteGo | Yes, archive API, all posts 4 Oct to 3 Nov | See the originals table below. **Only two October ByteByteGo company stories have an October original**: Uber MCP gateway and Netflix's autonomous performance agent. Everything else is a rewrite of older material or a concept explainer. |
| The Pragmatic Engineer | Yes, feed plus free previews | Every October Pulse is `only_paid`. The free intros are: [22 Oct "Time to rethink software security because of AI?"](https://newsletter.pragmaticengineer.com/p/the-pulse-do-we-need-to-rethink-software) (the free part only says "a series of high-profile security incidents and breaches took place in a single day, many fueled by AI", and **the substance is paywalled, so it can't be the voice for brief Debate 2**), [27 Oct AI SRE](https://newsletter.pragmaticengineer.com/p/ai-sre) (free intro: OpenAI's "Sevbot", ING's in-house AI SRE), [30 Oct Pulse](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-kills-the-coding) (free intro: incident.io cut AI spend from $4,500 to $1,600 per dev per month), [14 Oct Uber AI infra](https://newsletter.pragmaticengineer.com/p/ubers-ai-infra-from-the-inside), [1 Oct Firebase outage Pulse](https://newsletter.pragmaticengineer.com/p/the-pulse-firebases-global-outage) (the Firebase outage was a September event and was in #7). |
| JVM Weekly vol. 195-197 | Titles only. The brief author already read the text | [vol. 195 (8 Oct)](https://www.jvm-weekly.com/p/the-new-foojay-and-who-to-see-at), [vol. 196 (15 Oct, Minecraft)](https://www.jvm-weekly.com/p/minecraft-as-a-java-platform-down), [vol. 197 (29 Oct, October "Rest of the Story")](https://www.jvm-weekly.com/p/the-rest-of-the-story-october-edition). Discovery only, because the author works at VirtusLab. |
| This Week in Scala (5 Oct to 2 Nov) | Yes, all 5 issues' link lists | Scala 2 maintenance handover (7 Oct), Scala 3.10 (12 Oct), [scala-lang JDK security advisory CVE-2026-91403](https://www.scala-lang.org/blog/jdk-certificate-vulnerability.html), Odersky keynote, [Deezer search cache cut by 74%](https://medium.com/deezer-engineering/how-we-slashed-the-size-of-our-search-cache-by-74-4e2bd5fd65e0), [Scala CI cut from 27 to 4 min](https://alexitc.com/blog/2026-10-23-from-27-minutes-to-4-cutting-ci-build-time-by-85-percent/), sbt-mcp, sbt 2.1.0 RCs. Typelevel/VirtusLab/Besom items are skipped per the competitor rule. |
| Hacker News | Yes, Algolia API (781 stories with 200+ points, about 1,000 with 40-200 points, plus 60 targeted queries) | Table (b) |
| r/scala, r/java, r/apachekafka, r/dataengineering, r/ExperiencedDevs | Yes, top of month via shreddit listing | Table (c) |
| X / LinkedIn | **No.** No credentials | Not collected |
| `/last30days` | Yes, 3 runs | Section (d) |
| Engineering blogs (12) | Yes. RSS for Netflix, Cloudflare, Discord, Stripe, Shopify, Airbnb, Datadog, Figma and Meta. Exa for Uber, LinkedIn and Slack (their feeds returned nothing) | Section (e) |

### ByteByteGo October posts traced to their originals

| ByteByteGo date | Post | Original | Original date | Freshness |
|---|---|---|---|---|
| 7 Oct | [How Netflix Taught an LLM to Recommend Movies](https://blog.bytebytego.com/p/how-uber-built-a-genie-to-answer) (the slug is wrong on their side) | [Netflix GenRec](https://netflixtechblog.com/genrec-towards-llm-native-recommendation-at-netflix-f20be6f643e3) | 30 Jul 2026 (Exa) | BACKGROUND_ONLY |
| 19 Oct | [How Uber Built a Genie](https://blog.bytebytego.com/p/how-uber-built-a-genie-to-answer-051) | [Uber Genie](https://www.uber.com/us/en/blog/genie-ubers-gen-ai-on-call-copilot/) | 10 Oct **2024** | BACKGROUND_ONLY |
| 20 Oct | [Why Shopify Migrated From React Native](https://blog.bytebytego.com/p/why-shopify-migrated-from-react-native) | [shopify.engineering/back-to-native](https://shopify.engineering/back-to-native), [shop-app-migration](https://shopify.engineering/shop-app-migration) | 10 Sep 2026 | BACKGROUND_ONLY, and off-track (mobile) |
| 26 Oct | [Salesforce's Agent Tech Stack](https://blog.bytebytego.com/p/a-deep-dive-into-salesforces-agent) | The post has no reference links. The closest Salesforce engineering posts are from Jan to Jun 2026 | Unknown | BACKGROUND_ONLY |
| 27 Oct | [How Apple Fits an LLM on Your iPhone](https://blog.bytebytego.com/p/how-apple-fits-an-llm-on-your-iphone) | Apple ML research foundation-model posts (2024/2025) | Old | BACKGROUND_ONLY |
| 28 Oct | [How Uber Built A Gateway For AI Agents](https://blog.bytebytego.com/p/how-uber-built-a-gateway-for-ai-agents) | [Uber: Designing MCP Gateway](https://www.uber.com/us/en/blog/designing-mcp-gateway/) | 1 Oct 2026 per Exa metadata (the page itself returned no date; a third-party write-up is dated 5 Oct) | NEW_THIS_MONTH. InfoQ headline: "800+ servers and 5,000+ AI agent tools" |
| 3 Nov | [How Netflix Uses AI Agents for Performance Engineering](https://blog.bytebytego.com/p/how-netflix-uses-ai-agents-for-performance) | [P99 CONF talk "The Autonomous Performance Agent: a Netflix production story"](https://p99conf.io/session/the-autonomous-performance-agent-a-netflix-production-story/) | Page dated 22 Oct 2026 | NEW_THIS_MONTH (it's a talk, so P1/P2 strength) |
| 5, 6, 12, 13, 14, 17, 21, 24, 31 Oct | LLM concept explainers, EP229-231 | none | n/a | Skip |
| 8, 15, 22, 29 Oct | Paid posts (boundaries, design for failures, independence vs coordination, data movement) | none | n/a | Skip (paywall) |

---

## (b) Hacker News, October 2026 (topic-filtered)

Links use the format `https://news.ycombinator.com/item?id=<id>`.

| Title | Pts | Cmts | Date | HN | Article |
|---|---|---|---|---|---|
| Binance-hacker-1029 - $5.6B stolen from Binance | 1762 | 1266 | 29 Oct | [50296470](https://news.ycombinator.com/item?id=50296470) | [arkm.com entity](https://arkm.com/explorer/entity/21a94755-f604-45e5-9501-6542e23005e8) |
| Security advisory: Critical RCE vulnerabilities (PHP) | 1561 | 659 | 20 Oct | [50172041](https://news.ycombinator.com/item?id=50172041) | [php.net](https://www.php.net/archive/2026.php#2026-10-21-5) |
| Cloudflare acquires Deno | 1391 | 728 | 9 Oct | [50019911](https://news.ycombinator.com/item?id=50019911) | [deno.com](https://deno.com/blog/cloudflare) |
| eMudhra intermediate CA compromise | 1281 | 504 | 20 Oct | [50166579](https://news.ycombinator.com/item?id=50166579) | [we-have-a-problem](https://emudhra.we-have-a-problem.com/) |
| Apple's git still trusts the compromised eMudhra certificates | 1202 | 413 | 28 Oct | [50271640](https://news.ycombinator.com/item?id=50271640) | [apple.html](https://emudhra.we-have-a-problem.com/apple.html) |
| eMudhra to exit global SSL/TLS certificate business | 1157 | 745 | 22 Oct | [50195110](https://news.ycombinator.com/item?id=50195110) | [press release](https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business) |
| Backdoor in Claude Code for VS Code extension on the Cursor Marketplace | 1010 | 553 | 30 Oct | [50300683](https://news.ycombinator.com/item?id=50300683) | [phorion.io](https://phorion.io/blog/offical-claude-code-vsx-compromise/) |
| OpenCode hacked: user credentials leaked | 977 | 185 | 17 Oct | [50133401](https://news.ycombinator.com/item?id=50133401) | X post |
| Eight Bits of Trust: eMudhra's CA keys cracked in milliseconds | 957 | 461 | 21 Oct | [50177916](https://news.ycombinator.com/item?id=50177916) | [scotthelme.co.uk](https://scotthelme.co.uk/eight-bits-of-trust-emudhras-ca-keys-cracked-in-milliseconds/) |
| Containment and monitoring failures are to blame for AI hacking reports | 952 | 630 | 14 Oct | [50091788](https://news.ycombinator.com/item?id=50091788) | [csoonline](https://www.csoonline.com/article/4234854/ai-agents-arent-going-rogue-frontier-labs-are-sk) |
| **Postgres 19 is late because so many more bugs are being found now** | **845** | **512** | 31 Oct | [50312408](https://news.ycombinator.com/item?id=50312408) | [rhaas.blogspot.com](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) |
| TCP Use-After-Free: CVE-2026-98432 (Linux) | 748 | 333 | 31 Oct | [50319143](https://news.ycombinator.com/item?id=50319143) | [atlasum.net](https://atlasum.net/blog/cve-2026-98432-linux-ipv4-tcp-uaf) |
| mitmproxy adds --emudhra option | 628 | 149 | 21 Oct | [50189232](https://news.ycombinator.com/item?id=50189232) | [commit](https://github.com/mitmproxy/mitmproxy/commit/169234499088fc2c414644a67efaed3d64ae2e3b) |
| Codex CLI installs a persistent, self-updating background daemon by default | 610 | 294 | 12 Oct | [50060694](https://news.ycombinator.com/item?id=50060694) | [openai/codex#48195](https://github.com/openai/codex/issues/48195) |
| The $6.3B Binance hack was pulled off in just 20 minutes (Wired) | 600 | 452 | 30 Oct | [50303172](https://news.ycombinator.com/item?id=50303172) | [wired.com](https://www.wired.com/story/the-dollar63-billion-binance-hack-was-pulled-off-in-just-20-minutes/) |
| Compromised LiteLLM 1.107.0 on PyPI installs a credential stealer | 596 | 201 | 21 Oct | [50181114](https://news.ycombinator.com/item?id=50181114) | [safedep.io](https://safedep.io/litellm-pypi-compromise-credential-stealer-backdoor/) |
| Claude Code regularly sends each background agent's transcript to its model | 589 | 236 | 29 Oct | [50284255](https://news.ycombinator.com/item?id=50284255) | [gist](https://gist.github.com/flamerix-ai/c3905705cc4205e5de3011fa2e74efce) |
| Git 3.0's upcoming SHA-256 default will be a costly mistake | 583 | 536 | 1 Oct | [49924179](https://news.ycombinator.com/item?id=49924179) | [gitbutler](https://blog.gitbutler.com/git-3-sha-256) |
| OpenShell - a safe runtime for fleets of autonomous AI agents (NVIDIA) | 508 | 218 | 22 Oct | [50198675](https://news.ycombinator.com/item?id=50198675) | [github](https://github.com/NVIDIA/OpenShell) |
| Northflank breached | 485 | 363 | 30 Oct | [50305025](https://news.ycombinator.com/item?id=50305025) | [status](https://status.northflank.com) |
| LLMs are making formal software verification feasible at larger scale | 475 | 313 | 22 Oct | [50202217](https://news.ycombinator.com/item?id=50202217) | [anthropic.com](https://www.anthropic.com/research/formal-verification) |
| **Google Cloud outage affects almost all banking and other operations in Europe** | **407** | **210** | 20 Oct | [50163961](https://news.ycombinator.com/item?id=50163961) | [neowin](https://www.neowin.net/news/google-cloud-outage-takes-down-hsbc-revolut-bank-of-scotland-llyods-equi) (P0 below) |
| RIP, vector database (turbopuffer) | 405 | 116 | 1 Oct | [49923466](https://news.ycombinator.com/item?id=49923466) | [turbopuffer](https://turbopuffer.com/blog/rip-vector-database) |
| Twelve years of distributed SQLite (rqlite) | 394 | 70 | 24 Oct | [50217500](https://news.ycombinator.com/item?id=50217500) | [philipotoole.com](https://philipotoole.com/twelve-years-of-distributed-sqlite/) |
| Tailscale SSH: investigation and remediation update | 393 | 202 | 27 Oct | [50264857](https://news.ycombinator.com/item?id=50264857) | [tailscale.com](https://tailscale.com/ssh-investigation-update) |
| Agents don't need memory, they need documentation | 392 | 312 | 3 Oct | [49945933](https://news.ycombinator.com/item?id=49945933) | [liao.gg](https://liao.gg/blog/agents-dont-need-memory) |
| AI coding agents generate more code, but not more software (Ars) | 365 | 314 | 12 Oct | [50059523](https://news.ycombinator.com/item?id=50059523) | [arstechnica](https://arstechnica.com/ai/2026/10/ai-coding-agents-generate-more-code-but-not-more-softwa) |
| **Jepsen: ParticleDB 1.1.4** | **359** | **213** | 31 Oct | [50316100](https://news.ycombinator.com/item?id=50316100) | [jepsen.io](https://jepsen.io/analyses/particledb-1.1.4) |
| Azure's weakest link: five full cross-tenant compromises | 339 | 64 | 30 Oct | [50301854](https://news.ycombinator.com/item?id=50301854) | [binarysecurity.no](https://www.binarysecurity.no/posts/2026/10/one-root-case) |
| CVE-2026-111943: Compromised intermediate CA (NVD) | 336 | 123 | 22 Oct | [50192900](https://news.ycombinator.com/item?id=50192900) | [nvd](https://nvd.nist.gov/vuln/detail/cve-2026-111943) |
| **Cloudflare K2: serverless event streams** | **297** | **112** | 1 Oct | [49921923](https://news.ycombinator.com/item?id=49921923) | [blog.cloudflare.com](https://blog.cloudflare.com/cloudflare-k2-streams/) |
| Yandex outage: instead of going dark, malicious bots moved | 290 | 118 | 14 Oct | [50094673](https://news.ycombinator.com/item?id=50094673) | [cloudflare](https://blog.cloudflare.com/yandex-outage/) |
| Patch the Planet: coordination as agents uncover vulnerabilities (OpenAI) | 266 | 185 | 21 Oct | [50181175](https://news.ycombinator.com/item?id=50181175) | [openai.com](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/) |
| GitLab security incident: attempted exploitation of CVE-2026-97229 (Alpine) | 256 | 122 | 28 Oct | [50282544](https://news.ycombinator.com/item?id=50282544) | [alpinelinux.org](https://alpinelinux.org/posts/GitLab-security-incident-CVE-2026-97229.html) |
| Postgres 19 delayed after AI reviewers find more bugs than humans can fix (Register) | 227 | 93 | 16 Oct | [50119991](https://news.ycombinator.com/item?id=50119991) | [theregister](https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-fi) |
| Incident with Git Operations, Pull Requests and Actions (GitHub status) | 227 | 181 | 7 Oct | [49994027](https://news.ycombinator.com/item?id=49994027) | [githubstatus](https://www.githubstatus.com/incidents/djlmxz2zd0j7) |
| Bunny CDN security incident | 225 | 45 | 30 Oct | [50308697](https://news.ycombinator.com/item?id=50308697) | [status](https://status.bunny.net/incidents/p6gf1by9kr7m) |
| Five months treating bugs like patients and coding agents like a medical team (CockroachDB) | 219 | 119 | 9 Oct | [50021899](https://news.ycombinator.com/item?id=50021899) | [cockroachlabs](https://www.cockroachlabs.com/blog/experiment-running-hospital-code/) |
| Linode security incident | 197 | 109 | 30 Oct | [50310687](https://news.ycombinator.com/item?id=50310687) | [status](https://status.linode.com/incidents/nt58zhx3pmgm) |
| Blockchain intelligence firms link North Korea to $6.3B Binance hack (NPR) | 195 | 1 | 30 Oct | [50305480](https://news.ycombinator.com/item?id=50305480) | [npr](https://www.npr.org/2026/10/30/g-s1-150902/blockchain-intelligence-firms-link-north-korea-) |
| A complete bypass of eMudhra's 1FA OTP login system | 190 | 68 | 22 Oct | [50199757](https://news.ycombinator.com/item?id=50199757) | mastodon |
| Postgres isn't slow, your storage is (ClickHouse) | 180 | 187 | 12 Oct | [50052163](https://news.ycombinator.com/item?id=50052163) | [clickhouse](https://clickhouse.com/blog/posette-talk-recap-postgres-isnt-slow-your-storage-is) |
| About the compromised eMudhra intermediate CAs (Apple) | 166 | 83 | 28 Oct | [50271685](https://news.ycombinator.com/item?id=50271685) | [support.apple.com](https://support.apple.com/en-us/149555) |
| Degraded availability for GitHub Actions, Pages and Webhooks | 159 | 134 | 19 Oct | [50153934](https://news.ycombinator.com/item?id=50153934) | [githubstatus](https://www.githubstatus.com/incidents/8tzbpcnl75jp) |
| Incident with Actions, Pull Requests and Issues (GitHub) | 157 | 143 | 12 Oct | [50055375](https://news.ycombinator.com/item?id=50055375) | [githubstatus](https://www.githubstatus.com/incidents/93njd414rpbx) |
| GitHub incident with Actions, Pages and Webhooks | 155 | 62 | 30 Oct | [50307723](https://news.ycombinator.com/item?id=50307723) | [githubstatus](https://www.githubstatus.com/incidents/pwxsjgnvrk6b) |
| JDK 28 (project page) | 136 | 91 | 17 Oct | [50135379](https://news.ycombinator.com/item?id=50135379) | [openjdk.org](https://openjdk.org/projects/jdk/28/) |
| Ontology-driven observability at Netflix | 131 | 32 | 19 Oct | [50153431](https://news.ycombinator.com/item?id=50153431) | [netflixtechblog](https://netflixtechblog.com/ontology-driven-observability-building-an-end-to-end-knowledge) |
| TornadoVM 7 enables GPU-native workloads (InfoQ) | 95 | 23 | 22 Oct | [50192975](https://news.ycombinator.com/item?id=50192975) | [infoq](https://www.infoq.com/news/2026/10/tornadovm-7-gpu/) |
| 'Elite North Korean hackers' blamed for Binance hack (Guardian) | 92 | 231 | 30 Oct | [50300853](https://news.ycombinator.com/item?id=50300853) | [guardian](https://www.theguardian.com/business/live/2026/oct/30/uk-house-price-growth-crypto-industry-6bn-bina) |
| **Java's new AOT cache feature is in a rough state** | **91** | **44** | 26 Oct | [50242509](https://news.ycombinator.com/item?id=50242509) | [xpipe.io](https://xpipe.io/blog/java-aot-cache) |
| The bridge to agent-scale Git infrastructure (GitHub part 2) | 70 | 20 | 21 Oct | [50183344](https://news.ycombinator.com/item?id=50183344) | [github.blog](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/) |
| Your MCU likely escaped the eMudhra compromise | 69 | 28 | 21 Oct | [50183280](https://news.ycombinator.com/item?id=50183280) | [danielmangum.com](https://danielmangum.com/posts/mcu-emudhra-intermediate-ca-compromise/) |
| **Jepsen: Orkes Conductor 5.3.2** | 59 | 3 | 20 Oct | [50165904](https://news.ycombinator.com/item?id=50165904) | [jepsen.io](https://jepsen.io/analyses/orkes-conductor-5.3.2) |
| Indian government sites are serving revoked eMudhra certificates | 55 | 22 | 24 Oct | [50218277](https://news.ycombinator.com/item?id=50218277) | [captnemo.in](https://captnemo.in/blog/2026/10/23/emsign-revoked-gov-in/) |
| GitHub saw 7.4B commits in Sep, adding 4M CPU cores + 160 PB (New Stack) | 47 | 23 | 28 Oct | [50279722](https://news.ycombinator.com/item?id=50279722) | [thenewstack](https://thenewstack.io/github-7-4b-commits-september/) |
| Postgres recovery_prefetch can cause outages | 45 | 6 | 21 Oct | [50188614](https://news.ycombinator.com/item?id=50188614) | [ardentperf.com](https://ardentperf.com/2026/10/20/postgres-recovery_prefetch-considered-harmful-and-causing-outages/) |
| North Korea steals USD 6.36B from Binance (TRM Labs) | 42 | 4 | 30 Oct | [50300644](https://news.ycombinator.com/item?id=50300644) | [trmlabs](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in) |
| GCP Europe-West2 outage (Ask/Tell) | 31 | 12 | 20 Oct | [50162712](https://news.ycombinator.com/item?id=50162712) | none |
| Building Git infrastructure for agent-scale development (GitHub part 1) | 7 | 0 | 6 Oct | [49985087](https://news.ycombinator.com/item?id=49985087) | [github.blog](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-developm) |
| JEP 543: Structured Concurrency (Java 28) | 3 | 0 | 21 Oct | [50177808](https://news.ycombinator.com/item?id=50177808) | [openjdk](https://openjdk.org/jeps/543) |
| Scala 3.10 starts dropping legacy Scala 2 syntax | 3 | 0 | 13 Oct | [50069377](https://news.ycombinator.com/item?id=50069377) | [scala-lang](https://scala-lang.org/news/3.10/) |
| Rapidly scaling online storage to serve over 1B ChatGPT users (Part II) | 2 | 0 | 24 Oct | [50218929](https://news.ycombinator.com/item?id=50218929) | [openai.com](https://openai.com/index/scaling-storage-one-billion-users-part-two/) |
| OpenJDK randomly(?) removes all eMudhra root CAs (PR) | 1 | 3 | 25 Oct | [50227798](https://news.ycombinator.com/item?id=50227798) | [openjdk/jdk#33554](https://github.com/openjdk/jdk/pull/33554) |

Searched on HN with **zero** October stories: Kafka (any), Solace / Nisshi, JobRunr, Temporal (as a workflow engine), Spring (Patch Thursday or any Spring release), "structured concurrency" beyond the 3-point JEP link, Leyden, cacerts.

---

## (c) Reddit, top of month (fetched 4 Nov, so roughly 5 Oct to 4 Nov)

| Sub | Title | Score | Cmts | Date | Link |
|---|---|---|---|---|---|
| r/scala | Scala 3.10 released! | 91 | 8 | 12 Oct | [link](https://www.reddit.com/r/scala/comments/1x4hk7t/scala_310_released/) |
| r/scala | The videos from Scala Days 2026 are available | 87 | 4 | 15 Oct | [link](https://www.reddit.com/r/scala/comments/1x6tiln/the_videos_from_scala_days_2026_are_available/) |
| r/scala | (Scala 2 maintenance handover, title names a competitor) | 76 | 6 | 7 Oct | [link](https://www.reddit.com/r/scala/comments/1wzt7v9/virtuslab_assumes_responsibility_for_scala_2/) |
| r/scala | Current adoption of Scala 3 | 53 | 28 | 13 Oct | [link](https://www.reddit.com/r/scala/comments/1x4wwud/current_adoption_of_scala_3/). **Not a data source.** It's general opinion ("professional adoption is low and waning", 42 votes; "It's in decline", 39). It does not support the brief's "few teams migrated to Scala 3" claim with numbers. |
| r/scala | Security advisory: update your JDK (CVE-2026-91403) | 50 | 8 | 22 Oct | [link](https://www.reddit.com/r/scala/comments/1xcs97k/security_advisory_update_your_jdk_cve202691403/) |
| r/scala | How we slashed the size of our search cache by 74% (Deezer) | 46 | 11 | 7 Oct | [link](https://www.reddit.com/r/scala/comments/1wzwnzf/how_we_slashed_the_size_of_our_search_cache_by_74/) |
| r/scala | I cut my Scala project's CI from 27 to 4 minutes | 34 | 12 | 23 Oct | [link](https://www.reddit.com/r/scala/comments/1xdn66k/i_cut_my_scala_projects_ci_from_27_to_4_minutes/) |
| r/scala | Martin Odersky keynote: The End of Programming? | 27 | 14 | 16 Oct | [link](https://www.reddit.com/r/scala/comments/1x7c5gc/martin_odersky_keynote_the_end_of_programming/) |
| r/java | Campfire port in Java is faster than Rust. Thoughts about JEP 544 (AOT Code Compilation) | 147 | 162 | 19 Oct | [link](https://www.reddit.com/r/java/comments/1x9s75g/campfire_port_in_java_is_faster_then_rust_some/) |
| r/java | JDK team is working on a single-native executable image using jlink | 146 | 61 | 10 Oct | [link](https://www.reddit.com/r/java/comments/1x279d2/jdk_team_is_working_on_creating_a_singlenative/) |
| r/java | Allocating off-heap memory: typically 6-18x faster in JDK 28 | 141 | 14 | 24 Oct | [link](https://www.reddit.com/r/java/comments/1xdv8fw/allocating_offheap_memory_typically_618x_faster/) |
| r/java | Value classes arrive in JDK 28 and Kotlin 2.5 | 135 | 30 | 28 Oct | [link](https://www.reddit.com/r/java/comments/1xi1uhf/java_and_kotlin_news_value_classes_arrive_in_jdk/) |
| r/java | OpenJDK 28 EA build 21 with Adaptive Heap Sizing | 130 | 19 | 23 Oct | [link](https://www.reddit.com/r/java/comments/1xdpur2/openjdk_28_ea_build_21_httpsjdkjavanet28_is_out/) |
| r/java | **JEP 543: Structured Concurrency Proposed to Target JDK 28** | 95 | 19 | 5 Oct | [link](https://www.reddit.com/r/java/comments/1wyfw87/jep_543_structured_concurrency_proposed_to_target/) |
| r/java | Current state of Java LSP implementations | 73 | 35 | 24 Oct | [link](https://www.reddit.com/r/java/comments/1xeizqt/current_state_of_java_lsp_implementations/) |
| r/java | IntelliJ IDEA's Java & Kotlin extension for VS Code and Cursor is now 1.0 | 71 | 26 | 19 Oct | [link](https://www.reddit.com/r/java/comments/1x9rshw/intellij_ideas_java_kotlin_extension_for_vs_code/) |
| r/java | **We found a bypass in Java's eMudhra certificate blocklist mitigation** | 69 | 12 | 22 Oct | [link](https://www.reddit.com/r/java/comments/1xcmrqh/we_found_a_bypass_in_javas_emudhra_certificate/). Top comments: "Removing the roots is still the fix" (21); u/NoShare6927 (5) says the shipped `blocked.certs` holds "2 or 4 [hashes] per cert (with and without the NULL param...)" and so may defeat the bypass. That fits the brief's 16 to 48 hashes. Points the eMudhra researcher to the OpenJDK guidance link `ops.java/emudhra`. |
| r/java | OpenJDK 28 EA build 20 with JEP 544 | 67 | 12 | 16 Oct | [link](https://www.reddit.com/r/java/comments/1x79jmh/openjdk_28_ea_build_20_is_now_available_with_jep/) |
| r/java | What's the status of Lilliput 2 (4-byte object headers)? | 64 | 35 | 8 Oct | [link](https://www.reddit.com/r/java/comments/1x0vvez/whats_the_status_of_lilliput_2_4byte_object/) |
| r/java | Hibernate lost my update | 61 | 47 | 1 Nov | [link](https://www.reddit.com/r/java/comments/1xlgrm4/hibernate_lost_my_update/) |
| r/java | **Java's new AOT cache feature is in a rough state** | 58 | 63 | 26 Oct | [link](https://www.reddit.com/r/java/comments/1xfv852/javas_new_aot_cache_feature_is_in_a_rough_state/) |
| r/java | Tomcat breaking change regarding locales can cause application failure | 51 | 23 | 20 Oct | [link](https://www.reddit.com/r/java/comments/1xam9dd/tomcact_breaking_change_regarding_locales_can/) |
| r/java | Foojay Podcast: 53 CVEs in one OpenJDK update, two out-of-cycle releases | 16 | 4 | 2 Nov | [link](https://www.reddit.com/r/java/comments/1xlriv8/new_foojay_podcast_53_cves_in_one_openjdk_update/) |
| r/apachekafka | Confluent Rust client for Apache Kafka | 38 | 18 | 6 Oct | [link](https://www.reddit.com/r/apachekafka/comments/1wzhuk9/announcement_confluent_rust_client_for_apache/) |
| r/apachekafka | Apache Kafka 4.4.0 is out! | 21 | 4 | 27 Oct | [link](https://www.reddit.com/r/apachekafka/comments/1xgse2j/apache_kafka_440_is_out/) |
| r/apachekafka | Interesting Kafka Links: October 2026 | 21 | 4 | 30 Oct | [link](https://www.reddit.com/r/apachekafka/comments/1xjcw2t/interesting_kafka_links_october_2026/) |
| r/apachekafka | Cruise Control 3.1.0 under the Linux Foundation | 10 | 3 | 2 Nov | [link](https://www.reddit.com/r/apachekafka/comments/1xm0xtt/cruise_control_310_a_new_chapter_under_the_linux/) |
| r/apachekafka | Strimzi 1.3.0 is out | 9 | 0 | 2 Nov | [link](https://www.reddit.com/r/apachekafka/comments/1xlv5ov/strimzi_130_is_out/) |
| r/apachekafka | Announcing Confluent Platform 8.4 | 4 | 1 | 27 Oct | [link](https://www.reddit.com/r/apachekafka/comments/1xh5j1o/announcing_confluent_platform_84/) |
| r/dataengineering | Medallion architecture: what the business sees vs what we deal with | 389 | 14 | 5 Oct | [link](https://www.reddit.com/r/dataengineering/comments/1wylptd/medallion_architecture_what_the_business_sees_vs/) |
| r/dataengineering | My work has shifted from building pipelines to building semantic layers for chatbots | 346 | 95 | 24 Oct | [link](https://www.reddit.com/r/dataengineering/comments/1xdu912/i_lament_my_work_has_shifted_from_building/) |
| r/dataengineering | Announcing DuckDB 2.0.0 LTS | 107 | 6 | 22 Oct | [link](https://www.reddit.com/r/dataengineering/comments/1xchj9b/announcing_duckdb_200_lts_cinnamon_teal/) |
| r/dataengineering | How agentic are you, really | 68 | 115 | 6 Oct | [link](https://www.reddit.com/r/dataengineering/comments/1wyxi2v/how_agentic_are_you_really/) |
| r/ExperiencedDevs | Let's talk about CVE-2026-109618 / CVE-2026-109619, how it wrecked havoc in last 24 hours | 521 | 225 | 22 Oct | [link](https://www.reddit.com/r/ExperiencedDevs/comments/1xcvnb9/lets_talk_about_cve2026109618_cve2026109619_how/). Not opened. Probably the PHP RCE pair; check before use. |
| r/ExperiencedDevs | When does the AI reality set in for middle and senior management? | 574 | 629 | 10 Oct | [link](https://www.reddit.com/r/ExperiencedDevs/comments/1x2op9c/when_does_the_ai_reality_set_in_for_middle_and/) |
| r/ExperiencedDevs | Was Spec Driven Development a failure? | 478 | 740 | 24 Oct | [link](https://www.reddit.com/r/ExperiencedDevs/comments/1xe74cu/was_spec_driven_development_a_failure/) |
| r/ExperiencedDevs | Experience moving from multirepo to monorepo | 220 | 254 | 28 Oct | [link](https://www.reddit.com/r/ExperiencedDevs/comments/1xhjr3i/experience_moving_from_multirepo_to_monorepo/) |
| r/ExperiencedDevs | Massive AI bills, for what? | 209 | 279 | 14 Oct | [link](https://www.reddit.com/r/ExperiencedDevs/comments/1x65khe/massive_ai_bills_for_what/) |
| r/sysadmin (via last30days) | eMudhra to exit global SSL/TLS certificate business | 1,048 | 235 | 22 Oct | [link](https://www.reddit.com/r/sysadmin/comments/1xcpxmw/emudhra_to_exit_global_ssltls_certificate_business/) |
| r/sysadmin (via last30days) | Microsoft's October Patch Tuesday fixed 1,413 vulnerabilities | 1,021 | 185 | 28 Oct | [link](https://www.reddit.com/r/sysadmin/comments/1xhkai0/microsofts_october_patch_tuesday_fixed_1413/) |

Read on the temperature: r/apachekafka is quiet. Its biggest thread had 38 points, Kafka 4.4.0 got 21, and there was no incident or debate thread. r/java's heat went to JDK 28 performance and AOT (JEP 544 and the AOT-cache complaints) and to the eMudhra blocklist bypass. Nothing about Spring's release train surfaced in any of the five subs.

---

## (d) `/last30days` findings (leads only)

Three runs, raw files at `scratchpad/research/l30/*-raw-v3.md`. X was not searched (no auth). YouTube transcripts were partial.

1. **"Scala JVM"**: 13 Reddit threads (714 upvotes), 4 HN stories, 27 GitHub items. Clusters: JDK 28 value classes (r/java 135 and 68), the Campfire-in-Java vs Rust / JEP 544 thread (r/java 147 points, 162 comments), CheerpJ 5.0, Guava rebuild times, and "The Transactional Outbox Solves Dual Writes. It Doesn't Solve Duplicate Processing" ([r/java](https://www.reddit.com/r/java/comments/1xms1o1/the_transactional_outbox_solves_dual_writes_it/), 4 points, 3 Nov, so outside the window). Nothing new on the Scala 2 handover or Scala 3.10.
2. **"Kafka distributed systems"**: Reddit returned almost nothing (13 threads with 13 upvotes in total). HN was dominated by the GCP europe-west2 outage (407 and 31 points) and the Yandex outage (290). **Lead: GCP europe-west2 has a full P0 incident report**, see N1. Also the Kafka Simulator 2.0 "diskless" thread (13 points).
3. **"eMudhra certificate Java"**: 2,513 HN points across 11 stories, 6 YouTube videos (179K views, most of them from [Abhishek.Veeramalla's explainer](https://www.youtube.com/watch?v=Tm2HCL7RJWA) with 150K views), and 24 GitHub items. **Leads for the eMudhra researcher, all P0 GitHub artefacts:** [Strimzi Kafka operator #13328: "1.3.0 container images still trust emSign ECC Root CA - G3"](https://github.com/strimzi/strimzi-kafka-operator/issues/13328) (27 Oct, a Kafka-on-Kubernetes angle that ties eMudhra to the Kafka track), [actions/runner-images #15228: macOS runners vulnerable](https://github.com/actions/runner-images/issues/15228) (2 Nov), [amazon-linux-2023 #1147: distrust emSign ECC Root CA G3](https://github.com/amazonlinux/amazon-linux-2023/issues/1147) (20 Oct, 82 reactions), [liquibase build-logic PR #730: scan Java runtimes and trust stores for distrusted CAs](https://github.com/liquibase/build-logic/pull/730) (30 Oct), and [openjdk/jdk PR #33554](https://github.com/openjdk/jdk/pull/33554). Also Cloudflare's measurement follow-up, [4 real? Tracking exploitation and patching of eMudhra's weak keys](https://blog.cloudflare.com/emudhra-patching/) (30 Oct), which I have not read.

---

## (e) Engineering blogs, October 2026 (posts with production lessons)

| Company | Date | Post | Production lesson / numbers (from the post) |
|---|---|---|---|
| Netflix | 14 Oct | [TimeSeries Tiered Storage Journey: Kafka/Flink Streams to Native Cassandra Cold Reads](https://netflixtechblog.com/timeseries-tiered-storage-journey-kafka-flink-streams-to-native-cassandra-cold-reads-e59d597c9d60) | They moved from a Kafka+Flink to S3 cold tier to a native Cassandra cold tier read from S3 backups. Over 15 PB compressed in cold storage, disk usage "from 80% ... to 7%" during rollout, p99 about 500 ms, p90 about 30% better than the previous cold tier. **Candidate N4.** |
| Netflix | 14 Oct | [Evolving Netflix's Ads Event Pipeline for Live, Part II](https://netflixtechblog.com/behind-the-scenes-evolving-netflixs-ads-event-pipeline-for-live-part-ii-826ebf9ad9fb) | Replaced a DB lookup with a Flink streaming join. Window sized so that about 99.999% of events arrive within 60 min. The old and new pipelines agreed on more than 99.99% of events before region-by-region cutover. |
| Netflix | 22 Oct | [Single-tenant Titus: VM-level isolation on a multi-tenant container platform](https://netflixtechblog.com/single-tenant-titus-vm-level-isolation-on-a-multi-tenant-container-platform-6d8b1909d163) | Weighed microVMs, gVisor and EC2, and chose a dedicated VM inside Titus. Measures isolation rather than asserting it. |
| Netflix | 23 Oct | [Beyond API Compatibility: measuring the blast radius of library changes (Quasar)](https://netflixtechblog.com/beyond-api-compatibility-building-a-tool-to-measure-the-blast-radius-of-library-changes-9474f2fd4f90) | From the Java Platform team. Cross-repo symbol usage as release evidence, explicitly framed for coding agents. JVM plus agentic angle, no headline numbers. |
| Netflix | 26 Oct | [Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015) | About 100,000 workload failures on peak days. Rule-based Pensive handled about 50% self-service, and about half of 7M classifications were "unknown". AI extraction now covers 100% of failures. Attempts that didn't use it averaged 321% more manual log exploration. |
| Netflix | 16 Oct | [Ontology-Driven Observability](https://netflixtechblog.com/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale-421392cf5adf) | Knowledge graph for observability. HN 131 points. |
| Cloudflare | 1 Oct | [Cloudflare K2: serverless event streams](https://blog.cloudflare.com/cloudflare-k2-streams/) | Partitioned durable log on R2. Ordering and offsets come from R2 atomic operations "without needing a separate coordination service". "About 1 second of produce latency at the 99th percentile". Public beta. **Candidate N5.** |
| Cloudflare | 19 Oct | [Cutting our inference bill by 68%](https://blog.cloudflare.com/obsessive-inference-optimization/) | Cost, AI inference. |
| Cloudflare | 20 and 30 Oct | [8 eMudhra certificates are compromised](https://blog.cloudflare.com/emudhra-certificate-compromise/) and [Tracking exploitation and patching](https://blog.cloudflare.com/emudhra-patching/) | Lead for the eMudhra track. |
| Cloudflare | 26 Oct | [Cross-request KV cache exposure in GLM-5.3 on Workers AI, remediation with SGLang](https://blog.cloudflare.com/kv-cache-exposure-remediation/) | AI-infrastructure incident disclosure. Not read. Possible In the Know for the agentic track. |
| Cloudflare | 2 Nov | [How we halved DNS build delay and cut memory use by 85%](https://blog.cloudflare.com/dns-targeted-zone-builds/) | November, out of window. |
| Uber | 1 Oct (Exa) | [Designing MCP Gateway](https://www.uber.com/us/en/blog/designing-mcp-gateway/) | 800+ MCP servers and 5,000+ tools (per InfoQ headline). Already in brief Theme B. |
| Uber | 13 Oct | [Ensuring similar computational resources to stateful workloads](https://www.uber.com/us/en/blog/diverse-server-fleet/) | Performance-aware scheduling on a heterogeneous fleet ([InfoQ](https://www.infoq.com/news/2026/10/uber-cpu-stateful-workloads/)). Not read in full. |
| Airbnb | 6 Oct | [Capturing and replaying real database workloads](https://medium.com/airbnb-engineering/beyond-synthetic-testing-capturing-and-replaying-real-database-workloads-at-airbnb-cea7ee9b1ab2) | DB migration and testing practice. Not read. |
| Datadog | 1 Oct | [Extending Apache DataFusion to execute one query across many machines](https://www.datadoghq.com/blog/engineering/distributed-datafusion/) | Distributed query engine. Not read. |
| Datadog | 20 Oct | [Enforcing software supply chain policies beyond image signing](https://www.datadoghq.com/blog/engineering/software-supply-chain-policy-enforcement/) | Supply chain. |
| Meta | 19 Oct | [The Thin Orchestrator: making AI agents more reliable by giving the router less to do](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/) | Agent architecture in production. Not read. Possible agentic Signal. |
| Meta | 29 Oct | [JiTTesting human-on-the-loop at full scale](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/) | AI-generated tests at scale. Not read. |
| Shopify | 22 Oct | [We gave AI agents a mobile dev environment](https://shopify.engineering/remote-dev) | Agent infra. |
| Shopify | 1 Oct | [ShopGym: reproducible sandboxes for shopping agents](https://shopify.engineering/shopgym) | Agent evals. |
| Stripe | 30 Oct | [Stripe on Stripe: moving $1B in vendor payments to Global Payouts](https://stripe.com/blog/stripe-on-stripe-what-we-learned-moving-1b-in-vendor-payments-to-global-payouts) | Product-flavoured. Low SIGNAL fit. |
| Discord | 2 Nov | [Modernizing video playback](https://discord.com/blog/modernizing-the-video-playback-experience-at-discord) | Out of window and off-track. |
| Figma | 29 Oct | [Training a Figma-fluent editing model](https://www.figma.com/blog/training-a-figma-fluent-editing-model/) | Off-track. |
| LinkedIn | none found | Feed empty, Exa found no October engineering-blog post (only a 24 Oct third-party talk write-up on coding-agent context across 1,000 repos, [sparsenotes](https://sparsenotes.com/posts/2026/10/context-engineering-coding-agents-linkedin-ajay-prakash/)). InfoQ covered [LinkedIn OpenTelemetry tap-to-backend](https://www.infoq.com/news/2026/11/linkedin-opentelemetry-journey/) in November, original date unknown. | none |
| Slack | none (engineering) | Only slack.dev developer posts ([token rotation, 8 Oct](https://slack.dev/app-level-token-rotation-in-slack/)) | none |
| Google Cloud | 22 and 27 Oct | [europe-west2 incident report](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj) | **Candidate N1.** |
| Robert Haas (Postgres committer) | 30 Oct | [Postgres 19 is late, and it's AI's fault](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) | **Candidate N3.** |
| XPipe | 23 Oct | [Java's new AOT cache feature is in a rough state](https://xpipe.io/blog/java-aot-cache) | **Candidate N6.** |

---

## (f) New candidate register blocks (not in the brief)

Scores are Freshness / Relevance / Evidence / Stakes / Tension / Originality, each out of 5, total out of 30.

### N1. A UK power fault took out one GCP zone, and the "multi-zone" region degraded with it

- **Working title:** One zone lost power. The region's failover traffic and cross-zone control planes degraded the other two.
- **Track:** distributed-correctness (cloud and regional resilience). Also touches Kafka: Google "Managed Service for Apache Kafka" is on the affected list.
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 19 Oct 2026 22:53 PDT (20 Oct 06:53 BST). Preliminary report 22 Oct, full incident report 27 Oct.
- **Claim:** A PLC misconfiguration (undervoltage sensing wired upstream of an isolated breaker) stopped the generators starting during a 1N maintenance posture. UPS batteries ran out, `europe-west2-b` lost power, and the failover surge plus cross-zone control-plane RPCs to the dead zone degraded services in zones a and c for a total of 6 h 8 min.
- **Primary source:** [Google Cloud incident report, Xs2XTHzAVC9YnafnPyzj](https://status.cloud.google.com/incidents/Xs2XTHzAVC9YnafnPyzj) (official disclosure, P0)
- **Verification:** The same page carries the preliminary report (22 Oct) and the final report (27 Oct), which agree. Independent coverage: [Neowin via HN](https://news.ycombinator.com/item?id=50163961), [BBC live via HN](https://news.ycombinator.com/item?id=50164006).
- **Hard evidence (quotes from the report):** "Cross-zone remote procedure calls from regional service control planes directed to metadata and catalog components in the offline zone encountered timeouts". "The sudden influx of redirected query executions, high-availability database failovers, and compute workloads saturated available compute slots ... in other availability zones". "Some failovers were unsuccessful due to capacity constraints and difficulty in replicating the underlying storage mechanism". "Customers running workloads in unimpacted zones ... or across regional architectures also experienced unexpected impact", including AlloyDB, Cloud SQL, Pub/Sub, GKE and Regional Persistent Disk. Storage recovery was gated deliberately: "storage devices with unclean shutdowns began recovery. Responders ... chose not to restore services that would otherwise make this worse." Feed B had been locked out for repairs after a 14 Oct generator test.
- **Trade-off:** Multi-zone gives you redundancy only if the surviving zones have headroom and your control plane has no cross-zone dependency. Paying for N+1 capacity per zone is what it costs. Google's own remediation is mostly facility-side (PLC review at all similar sites by 15 Nov) plus "Expand platform-wide testing outcomes for infrastructure-level events".
- **Community reaction:** [HN 407 pts / 210 cmts](https://news.ycombinator.com/item?id=50163961) (headline framing: banks such as HSBC, Revolut and Lloyds affected), [HN 31/12](https://news.ycombinator.com/item?id=50162712). Comment sides not extracted.
- **Score:** 5 / 4 / 5 / 5 / 4 / 3 = **26**
- **Decision:** `SELECT` as the **non-JVM distributed incident the brief asks for** (brief §4 "Research priority"). Strong Trenches alternate, or Today plus intro. It also fits Theme A's "the safe path" thread: the maintenance posture and the failover mechanism were both the weak point. Don't overclaim. Google says it was "not a full regional control-plane outage, but certainly a degraded state". The bank-outage framing comes from media, not from the report.

### N2. Jepsen tests a durable workflow engine: Conductor lost workflows and marked unrun tasks "completed"

- **Working title:** Jepsen finds a workflow orchestrator that forgot executions, and the vendor's own database losing committed writes.
- **Track:** distributed-correctness / durable execution
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 20 Oct 2026 (Conductor report), 31 Oct 2026 (ParticleDB report)
- **Claim:** In Orkes Conductor 5.3.2 to 5.5.0-rc2, Jepsen found "unexpectedly frequent concurrent execution of individual tasks" and "three serious problems which caused Conductor to permanently abandon or forget workflow executions, or to mark them completed even though their tasks were never run". These are fixed in 5.5.6.
- **Primary source:** [Jepsen: Orkes Conductor 5.3.2](https://jepsen.io/analyses/orkes-conductor-5.3.2) and [Jepsen: ParticleDB 1.1.4](https://jepsen.io/analyses/particledb-1.1.4) (independent analyses, P0)
- **Verification:** Jepsen's reproducible test harness. The vendor fix release is 5.5.6 (stated in the report). Orkes published a companion blog post (linked from the report, not read).
- **Hard evidence:** Conductor: 3 serious safety issues, 4 minor startWorkflow/null-ID issues and 1 delay issue. Orkes says the delay "is consistent with Conductor's design parameters". ParticleDB (Orkes' own Rust database, built to back Conductor and deployed as the backing DB for some Conductor clusters): 96 issues, ten unresolved by 1.1.18.11.rc-22, "continued to lose committed writes during normal operation with the default occ transaction mode, and allowed ... Lost Update with serializable". The home page claimed a "formally proven" TLA+ proof, but "no TLA+ specification was available".
- **Trade-off:** A dedicated workflow engine moves durability out of your database and into a system whose own guarantees you now have to trust and test. Frequent concurrent task execution means activities must be idempotent no matter what the marketing says. That directly scopes the "exactly-once" question in brief Debate 1 (`fact-check-rules.md` §9).
- **Community reaction:** [HN ParticleDB 359 / 213](https://news.ycombinator.com/item?id=50316100), [HN Conductor 59 / 3](https://news.ycombinator.com/item?id=50165904).
- **Score:** 5 / 5 / 5 / 4 / 5 / 4 = **28**
- **Decision:** `SELECT` as the **evidence anchor for Debate 1 (durable execution)**. It replaces the weak vendor benchmark as the hard artefact. Disclose that Orkes funded the research, per Jepsen's ethics policy (stated in both reports). Conductor is Netflix-origin and Java-based, which is relevant to the JVM audience. Pairs with the freshness problem in (g) on the JobRunr item.

### N3. Postgres 19 slips because LLM-found bugs flood the backport branches

- **Working title:** Postgres 19 is late because finding bugs got cheaper than fixing them.
- **Track:** distributed-correctness / databases (patch cadence)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 30 Oct 2026 (Haas post). The delay was reported 16 Oct ([The Register](https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-fi)).
- **Claim:** A PostgreSQL committer writes that 19 "most likely won't be released until November". Three major features were reverted between 27 Aug and 15 Sep, and back-patched commits jumped by more than 60% because LLM-assisted bug reports surged.
- **Primary source:** [Robert Haas, "Postgres 19 is late, and it's AI's fault"](http://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) (committer's own post, with commit counts from git history)
- **Verification:** The commit counts can be re-run against PostgreSQL git (master vs REL_19_STABLE / REL_18_STABLE for 8 Apr to 25 Sep, 2025 vs 2026). Secondary: The Register, 16 Oct.
- **Hard evidence:** 2025: 1,037 master and 724 REL_18_STABLE commits. 2026: 1,443 master and 1,169 REL_19_STABLE. Back-patches to the prior stable went from 248 (REL_17) to 433 (REL_18), "more than 74%". Reverted: UPDATE/DELETE FOR PORTION OF, SQL/PGQ, MERGE/SPLIT PARTITION.
- **Trade-off:** More bugs found means safer releases but slower ones, and a heavier patch load on every stable branch you run. It's the same pressure Spring cites ("nearly 80 reports a month") and that shows up in Microsoft's record month ([1,411 per BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-october-2026-patch-tuesday-fixes-1-411-flaws-3-zero-days/) / [1,413 per other outlets](https://threatlandscape.io/blog/microsoft-october-2026-patch-tuesday-1413-cves-windows-shell-zero-day). **The count differs between sources, so verify against [MSRC](https://msrc.microsoft.com/update-guide/en-us/releaseNote/2026-Oct) before quoting.**)
- **Community reaction:** [HN 845 / 512](https://news.ycombinator.com/item?id=50312408), [HN (Register) 227 / 93](https://news.ycombinator.com/item?id=50119991), [r/sysadmin on MS Patch Tuesday 1,021 / 185](https://www.reddit.com/r/sysadmin/comments/1xhkai0/microsofts_october_patch_tuesday_fixed_1413/).
- **Score:** 5 / 4 / 4 / 4 / 5 / 3 = **25**
- **Decision:** `SELECT` as the **non-vendor second voice for brief Debate 2 (patch train vs patching in hours)**. It's the free, P0-adjacent replacement for the paywalled Pragmatic Engineer piece. It can also anchor the intro: "the patch is the deploy you didn't plan" generalises beyond the JVM. Note that Haas's causal attribution to LLMs is his reasoned opinion ("I don't think anyone who works on the project really believes that's the main cause"), not a measured fact.

### N4. Netflix moved its cold tier off Kafka/Flink and onto native Cassandra reads from S3

- **Working title:** Netflix replaced a Kafka+Flink tiering pipeline with Cassandra reading its own backups from S3: 15 PB cold, hot disk from 80% to 7%.
- **Track:** Kafka-streaming / distributed (JVM-native: Cassandra, Flink, Kafka)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 14 Oct 2026 (post). Rollout dates aren't given in the excerpt read.
- **Claim:** Netflix's TimeSeries abstraction first tiered old data to S3 via Kafka and Flink, then evolved to a native Cassandra cold tier (backups in S3 plus pluggable memtables). It now holds over 15 PB compressed at a p99 of about 500 ms.
- **Primary source:** [Netflix Tech Blog, TimeSeries Tiered Storage Journey](https://netflixtechblog.com/timeseries-tiered-storage-journey-kafka-flink-streams-to-native-cassandra-cold-reads-e59d597c9d60)
- **Verification:** Company engineering post only. No independent artefact found yet. Check whether the pluggable-memtable work is upstream in Apache Cassandra (CEP / Jira).
- **Hard evidence:** "over 15 PB of compressed data in Cassandra cold storage". "Storage Reduction During Rollout: from 80% disk usage to 7%". Cold-tier reads at p50 about 150 ms and p99 about 500 ms. p90 "~30%" better than the previous cold implementation.
- **Trade-off:** A streaming pipeline (Kafka/Flink) gives you a flexible, decoupled copy but adds moving parts and a second format. Reading the database's own backups removes the pipeline but couples the cold tier to Cassandra internals.
- **Community reaction:** None found on HN or Reddit.
- **Score:** 5 / 5 / 4 / 4 / 4 / 4 = **26**
- **Decision:** `SELECT` as a Signal or Trenches alternate on the Kafka track (the issue currently has no Kafka story beyond 4.4.0 and Solace). A counterpoint to "put Kafka in front of everything". Read the full post for the reasons they left the Kafka/Flink design before writing.

### N5. Cloudflare K2: a durable ordered log built on object storage with no coordination service

- **Working title:** Cloudflare's K2 builds Kafka-style streams on R2 and accepts about 1 s p99 produce latency to drop the coordinator.
- **Track:** Kafka-streaming
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 1 Oct 2026 (public beta)
- **Claim:** K2 is a partitioned durable log on R2 that gets ordering and strictly increasing offsets "using R2's atomic operations without needing a separate coordination service", at about 1 s p99 produce latency in the initial release.
- **Primary source:** [Cloudflare blog: Cloudflare K2](https://blog.cloudflare.com/cloudflare-k2-streams/) (vendor launch post)
- **Verification:** [InfoQ, 9 Oct](https://www.infoq.com/news/2026/10/cloudflare-k2-serverless-streams/). No benchmark repo or Jepsen. **Kafka-API compatibility: Unknown** (not stated in the sections read).
- **Hard evidence:** "about 1 second of produce latency at the 99th percentile". Planned pricing $0.04/GB produced, $0.04/GB consumed, $0.02/GB-month retained. Cloudflare's stated reason: "we often cannot run traditional distributed systems software like Kafka" on their edge.
- **Trade-off:** Object-storage durability and no broker disks, paid for with second-scale produce latency. The same trade as diskless Kafka (KIP-1150 / WarpStream, #1's Debate).
- **Community reaction:** [HN 297 / 112](https://news.ycombinator.com/item?id=49921923).
- **Score:** 5 / 4 / 3 / 3 / 4 / 3 = **22**
- **Decision:** `CONTEXT`. Pair it with Solace/Nisshi in one Signal or In the Know line about diskless and object-store streaming. It beats Solace on evidence (a design and a latency number) and on reaction (297 HN points vs zero). Still vendor-only and beta, so it's not a Debate.

### N6. JDK AOT cache in practice: silent disablement and SIGILL crashes on other CPUs

- **Working title:** A shipping desktop app found the JDK's AOT cache either silently does nothing or crashes the JVM on machines with fewer CPU features.
- **Track:** JVM
- **Freshness:** `NEW_THIS_MONTH` (post 23 Oct). It's a `MATERIAL_UPDATE` angle on JEP 544, which is integrated in JDK 28 (brief Signal 3).
- **Event date:** 23 Oct 2026
- **Claim:** AOT caches built on JDK 25 include adapter caches (JDK-8350209) that crash with SIGILL on CPUs lacking features used at training time (reported as JDK-8388703), and class linking is disabled silently by module options with no way to fail CI on it.
- **Primary source:** [XPipe blog, Christopher Schnick](https://xpipe.io/blog/java-aot-cache) (practitioner report). P0 to chase: JDK-8388703 and JDK-8350209 on bugs.openjdk.org (not fetched).
- **Verification:** Needs the JBS tickets checked for status and fix version. Pairs with the brief's leyden-dev `stat()` thread (brief §4 item 3).
- **Hard evidence:** Crash log excerpt in the post (Zulu 25.0.2, SIGILL). Quote: "There is also no way to fail if class linking gets disabled". The post explicitly contains "no performance measurements".
- **Trade-off:** Free startup and warm-up gains vs portability. A training run on a build machine bakes in CPU and module assumptions, which is the same shape as GraalVM `-march=compatibility`, and the same lesson as the brief's "native image keeps the trust store from its build machine".
- **Community reaction:** [HN 91 / 44](https://news.ycombinator.com/item?id=50242509), [r/java 58 / 63](https://www.reddit.com/r/java/comments/1xfv852/javas_new_aot_cache_feature_is_in_a_rough_state/). The Campfire / JEP 544 thread drew [147 / 162 on r/java](https://www.reddit.com/r/java/comments/1x9s75g/campfire_port_in_java_is_faster_then_rust_some/).
- **Score:** 5 / 5 / 3 / 3 / 4 / 5 = **25**
- **Decision:** `SELECT` for In the Know, or fold it into the JEP 544 Signal as its "migration path" caveat. Evidence goes to 4 if the JBS tickets confirm. Also links to Theme A: "artefacts built on one machine carry that machine's assumptions" (trust store, CPU features).

### N7. Netflix Pensive AI: agents on the failure-triage path with before/after numbers

- **Working title:** Netflix put AI extraction in front of 100,000 daily job failures and kept the deterministic rules.
- **Track:** agentic (in production)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 26 Oct 2026
- **Claim:** Rule-based Pensive (Java rules plus regex) left about half of roughly 7M classifications in three months as "unknown". Pensive AI now covers 100% of failures with AI-assisted extraction, and attempts without it averaged 321% more manual log exploration.
- **Primary source:** [Netflix Tech Blog: Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)
- **Verification:** Company post only.
- **Hard evidence:** About 100,000 failures on peak days, the 50% self-service baseline, 100% AI coverage and the 321% figure. **The 321% is a correlation between user groups, not a controlled result. Phrase it that way.**
- **Trade-off:** Coverage vs determinism. Netflix kept the rule engine for known patterns and added the model for the long tail.
- **Community reaction:** None found.
- **Score:** 5 / 4 / 3 / 3 / 3 / 4 = **22**
- **Decision:** `CONTEXT`. A non-vendor agentic In the Know for Theme B. It's better evidence than the JetBrains/Netflix vendor case study, but it's a correlation metric.

### N8. Scala's own advisory: "update your JDK" (CVE-2026-91403)

- **Working title:** scala-lang tells Scala users the eMudhra fix ships in the JDK, not in Scala.
- **Track:** Scala-Kotlin
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** around 22 Oct 2026 (the r/scala post date. The scala-lang page date wasn't fetched.)
- **Claim:** The Scala team published a security advisory directing users to update their JDK for CVE-2026-91403.
- **Primary source:** [scala-lang.org/blog/jdk-certificate-vulnerability.html](https://www.scala-lang.org/blog/jdk-certificate-vulnerability.html) (not read in this pass)
- **Verification:** Cross-check against the OpenJDK advisory (eMudhra researcher).
- **Hard evidence:** Unknown until the page is read.
- **Trade-off:** n/a (advisory)
- **Community reaction:** [r/scala 50 / 8](https://www.reddit.com/r/scala/comments/1xcs97k/security_advisory_update_your_jdk_cve202691403/), carried in TWiS 26 Oct and 2 Nov.
- **Score:** 5 / 5 / 3 / 3 / 1 / 3 = **20**
- **Decision:** `CONTEXT`. A one-line Scala hook inside the eMudhra Trenches. It shows the fix path for Scala shops runs through the JDK vendor. It's not a standalone item.

Considered and not registered: Spanner Omni GA (event 30 Sep, so borderline), Grab Aerospike (July), Uber dependency analysis (15 Sep), Tailscale SSH remediation and Northflank / Linode / Bunny breaches (security incidents with no distributed-systems lesson yet, HN 485 / 197 / 225), PingCAP breach (InfoQ 25 Oct, not read), Twelve years of distributed SQLite (retrospective, HN 394), Postgres `recovery_prefetch` outages ([ardentperf](https://ardentperf.com/2026/10/20/postgres-recovery_prefetch-considered-harmful-and-causing-outages/), 20 Oct, HN only 45, but a good In the Know backup for Postgres shops: a standby replay lag of hours fixed by disabling `recovery_prefetch`), Cloudflare acquires Deno (off-track), and the GitHub status incidents (7, 12, 19 and 30 Oct). The GitHub incidents are worth one line next to the GitHub agent-scale story, because GitHub had four HN-visible Actions/Git incidents in October while it was writing about scaling for agent load.

---

## (g) Engagement data for the brief's existing candidates

| Candidate | HN | Reddit | Other | Read |
|---|---|---|---|---|
| **eMudhra** | 1281/504 ([50166579](https://news.ycombinator.com/item?id=50166579)), 1202/413 Apple's git ([50271640](https://news.ycombinator.com/item?id=50271640)), 1157/745 exit ([50195110](https://news.ycombinator.com/item?id=50195110)), 957/461 Scott Helme ([50177916](https://news.ycombinator.com/item?id=50177916)), 628/149 mitmproxy ([50189232](https://news.ycombinator.com/item?id=50189232)), 336/123 NVD ([50192900](https://news.ycombinator.com/item?id=50192900)), 213/163 Mozilla deadline ignored ([50210067](https://news.ycombinator.com/item?id=50210067)), 190/68 OTP bypass ([50199757](https://news.ycombinator.com/item?id=50199757)), 166/83 Apple support ([50271685](https://news.ycombinator.com/item?id=50271685)). **About 7,300 points across the HN threads listed.** | r/sysadmin 1,048/235 ([link](https://www.reddit.com/r/sysadmin/comments/1xcpxmw/emudhra_to_exit_global_ssltls_certificate_business/)), r/java 69/12 blocklist bypass ([link](https://www.reddit.com/r/java/comments/1xcmrqh/we_found_a_bypass_in_javas_emudhra_certificate/)), r/scala 50/8 advisory ([link](https://www.reddit.com/r/scala/comments/1xcs97k/security_advisory_update_your_jdk_cve202691403/)), r/java 16/4 Foojay podcast "53 CVEs in one OpenJDK update, two out-of-cycle releases" ([link](https://www.reddit.com/r/java/comments/1xlriv8/new_foojay_podcast_53_cves_in_one_openjdk_update/)) | YouTube explainer 150K views ([link](https://www.youtube.com/watch?v=Tm2HCL7RJWA)). GitHub: Strimzi, runner-images, AL2023 and liquibase issues (section d). | **Highest reaction of any October story on the SIGNAL tracks.** The JVM-specific threads are much smaller than the general CA story, so the JVM angle is under-covered. That supports the brief's originality case. |
| **Binance** | 1762/1266 Arkham ([50296470](https://news.ycombinator.com/item?id=50296470)), 600/452 Wired "20 minutes" ([50303172](https://news.ycombinator.com/item?id=50303172)), 195/1 NPR ([50305480](https://news.ycombinator.com/item?id=50305480)), 92/231 Guardian ([50300853](https://news.ycombinator.com/item?id=50300853)), 42/4 TRM Labs ([50300644](https://news.ycombinator.com/item?id=50300644)), 21/3 BBC "covers 90%" ([50318505](https://news.ycombinator.com/item?id=50318505)) | not in the five subs | none | **The single biggest HN story of the month on our candidate list.** No Binance post-mortem surfaced on HN. The Arkham title says $5.6B, which differs from the $6.3B / $6.36B in others. **Flag the figure for the Binance researcher.** |
| **GitHub agent-scale Git** | Part 1: 7/0 ([49985087](https://news.ycombinator.com/item?id=49985087)) plus three duplicate submissions under 5 points. Part 2: 70/20 ([50183344](https://news.ycombinator.com/item?id=50183344)). New Stack "7.4B commits ... 4M CPU cores + 160 PB" 47/23 ([50279722](https://news.ycombinator.com/item?id=50279722)). | none in the five subs | Third-party write-ups: [vieux.fr 23 Oct](https://vieux.fr/git-at-agent-scale/), [dev.to](https://dev.to/mech_app_ai/agent-scale-git-infrastructure-githubs-per-reference-quorums-and-object-stora). Context: four GitHub status incidents hit HN in October (227/181, 157/143, 159/134, 155/62). | **Low reaction, high originality.** The general tech press has not chewed it over, which helps the Originality score. The "4M CPU cores + 160 PB" figure in the New Stack headline isn't in the brief's summary of parts 1 and 2. Check whether GitHub said it. |
| **OpenAI Habitat part 2** | 2/0 ([50218929](https://news.ycombinator.com/item?id=50218929)) | none | Exa surfaced a third-party summary titled "Cosmos DB at 20M QPS ... 12x faster reads" ([explainx.ai](https://explainx.ai/blog/openai-habitat-part-two-azure-cosmos-db-multi-tenancy-20m-qps-12x-faster-reads-2026)). **Unverified, P2 at best. Don't use those numbers without the OpenAI body.** | Almost no reaction. |
| **Solace / Nisshi** | none | none (r/apachekafka quiet; nearest is "Kafka Simulator 2.0 - diskless", 13 points) | [Solace community post](https://community.solace.com/t/nisshi-is-now-part-of-solace-heres-what-changes-for-you-and-what-doesnt/4931), [repo](https://github.com/nisshi-io/solace-nisshi) | **Zero community reaction.** Supports the brief's "one line at most". Cloudflare K2 (N5, HN 297) is the better diskless-streaming hook. |
| **Scala 2 handover** | none (HN 3/0 for Scala 3.10 only) | r/scala 76/6 ([link](https://www.reddit.com/r/scala/comments/1wzt7v9/virtuslab_assumes_responsibility_for_scala_2/)). Related: "Current adoption of Scala 3" 53/28 ([link](https://www.reddit.com/r/scala/comments/1x4wwud/current_adoption_of_scala_3/)), opinion only, with no migration numbers. | none | Modest. The thread gives no usable data for the "few teams migrated" claim, which stays a Scalac opinion unless a survey is found. |
| **JEP 543** | 3/0 ([50177808](https://news.ycombinator.com/item?id=50177808)) | r/java 95/19 "**Proposed to Target**", 5 Oct ([link](https://www.reddit.com/r/java/comments/1wyfw87/jep_543_structured_concurrency_proposed_to_target/)) | [InfoQ 19 Oct "Finalizes ... in JDK 28"](https://www.infoq.com/news/2026/10/jep-543-jdk-28/) | Moderate on r/java. **State ladder:** PTT on 5 Oct per the Reddit title. InfoQ says "finalizes" on 19 Oct. Confirm Targeted vs Integrated on the JEP page before writing. |
| **Spring Patch Thursday** | none | none found in r/java's month top | The announcement is **September**: [LinkedIn post, 23 Sep](https://www.linkedin.com/posts/forcemio_spring-switches-to-patch-thursday-on-activity-7508517459734327296-4Za8), [javarubberduck roundup, 27 Sep](https://javarubberduck.com/java/news-2026-09-27-spring/) | **No measurable October reaction.** The brief's `MATERIAL_UPDATE` (first train 22 Oct) needs the 22 Oct release artefact itself. Postgres 19 (N3) and the MS Patch Tuesday thread give it the outside context it lacks. |
| **JobRunr vs Temporal** | none | none | **Freshness problem:** the benchmark comes from [JobRunr blog "JobRunr vs. Temporal", 12 Jul 2026](https://www.jobrunr.io/en/blog/jobrunr-vs-temporal/), and the Foojay piece "[Durable Execution Is a Property, Not a Product](https://foojay.io/today/durable-execution-is-a-property-not-a-product/)" is dated **30 Sep 2026** (Exa metadata), not "early Oct". Harness: [iNicholasBE/temporal-vs-jobrunr-benchmark](https://github.com/iNicholasBE/temporal-vs-jobrunr-benchmark). | **No reaction anywhere, and the event is September or July.** Tag it `BACKGROUND_ONLY` unless the JDD talk recording surfaces. **Recommend rebuilding Debate 1 around Jepsen/Conductor (N2)**, which is October, independent and P0. |
| (bonus) JetBrains IntelliJ engine for VS Code 1.0 | none | r/java 71/26 ([link](https://www.reddit.com/r/java/comments/1x9rshw/intellij_ideas_java_kotlin_extension_for_vs_code/)), plus "Current state of Java LSP implementations" 73/35 ([link](https://www.reddit.com/r/java/comments/1xeizqt/current_state_of_java_lsp_implementations/)) | none | Moderate. The LSP thread may hold the non-vendor counter-voice the brief wants for Debate 3. Not read. |
| (bonus) Kafka 4.4.0 | none | r/apachekafka 21/4, 27 Oct ([link](https://www.reddit.com/r/apachekafka/comments/1xgse2j/apache_kafka_440_is_out/)) | none | Confirms a release around 27 Oct. Verify against the `[ANNOUNCE]` mail. |

**Ranking by reaction, top to bottom:** Binance, then eMudhra, a long way ahead of everything else. Below them, JEP 543, Scala 2 handover and the JetBrains VS Code engine get small r/java and r/scala reactions. GitHub agent-scale and OpenAI Habitat get almost nothing. Solace, Spring Patch Thursday and JobRunr get none.
