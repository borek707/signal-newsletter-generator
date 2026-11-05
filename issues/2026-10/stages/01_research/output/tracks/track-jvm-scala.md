# SIGNAL #8 — Track notes: JVM runtime + Scala/Kotlin/build + JVM security (October 2026)

Researcher pass: 2026-11-04. Window: 1–31 Oct 2026. Every link below was opened (WebFetch, curl, `gh api`) or seen in search results; where only a search snippet was seen, that is stated.

Evidence tiers: P0 = artefact itself, P1 = roundup/newsletter, P2 = social/forum reaction.

---

## (a) Sources checked

| Source | Checked | What it yielded |
|---|---|---|
| openjdk.org/emudhra (curl, full text) | Yes | Exact recommended actions + commands; last update 2026/10/24 19:24 UTC. Links CheckCerts.java, Debian bugs 1069251 + 1142266, emudhra.we-have-a-problem.com |
| OpenJDK advisories 2026-10-20 / -21 / -24 | Yes | CVE-2026-91403 (21 Oct), CVE-2026-114820 (24 Oct), both CVSS 9.1, security-libs/java.security; 20 Oct regular CPU |
| cr.openjdk.org/~mr/CheckCerts.java (downloaded, read) | Yes | 84-line program; checks default TrustManager for 4 root CNs; exits 1 on "BAD ROOT" |
| github.com/openjdk/jdk commit 8e492bf50b (gh api) | Yes | "8395690: CA certificate improvements", 2026-10-24, deletes 4 cacerts files (comodoaaaca, emsigneccrootcag3, emsignrootcag1, emsignrootcag2) |
| bugs.openjdk.org/browse/JDK-8395690 | Tried | Login wall, not readable. Used the commit instead |
| Mozilla bug 2083449 (REST API, 69 comments) | Yes | Full timeline, key-gen flaw (<256 integers), 107,107 CT-logged certs (comment 44), eMudhra's revocation argument (comment 43), Chrome root program (comment 50), status page update 6 (comment 61) |
| emudhra.we-have-a-problem.com (Dennis Jackson, Mozilla) | Yes | Vendor block dates, test domains, Oracle fixed build numbers, Debian guidance |
| Oracle CPU Oct 2026 (curl; WebFetch 403) | Yes | 55 Java SE patches, 49 remote unauth; Rev 1 20 Oct; monthly "third Tuesday" CSPU schedule listed |
| Oracle alerts CVE-2026-91403 / -114820 (curl) | Yes | 91403 Rev1 21 Oct; 114820 Rev1 24 Oct, Rev2 30 Oct adds Oracle Database Server, OPatch, etc. GraalVM listed as affected |
| Oracle JSSE Reference Guide (JDK 25, curl) | Yes | `com.sun.net.ssl.checkRevocation` default **false**; `ocsp.enable` default false; `TrustManagerFactory.init(KeyStore)` disables revocation |
| Oracle Java PKI Programmer's Guide | Yes | `PKIXParameters` revocation enabled by default (direct CertPath API use only) |
| GraalVM Native Image CertificateManagement docs | Yes | Trust store captured at build time; runtime override via `javax.net.ssl.trustStore*` |
| Debian bug 1142266 | Yes | ca-certificates-java does not refresh Java keystore; workaround `rm` + `update-ca-certificates --fresh` |
| Red Hat bug 2560322 | Yes | States the 91403 fix "attempted to block only the intermediate CAs ... later found to be insufficient" |
| Guillaume Laforge post (21 Oct) | Yes | Addendum: blocked.certs 16 → 48 SHA-256 fingerprints (alternate DER / malleable ECDSA); revocation off by default |
| Sonatype "limits of fingerprint blocklists" (21 Oct) | Yes | Reproducible blocked.certs bypass by re-encoding (ECDSA s → n−s; RSA NULL param) |
| scala-lang.org JDK certificate advisory (22 Oct, updated 24 Oct) (via gh, scala/scala-lang repo) | Yes | Scala/sbt impact, eed3si9n check repo, Temurin lag on setup-java. Note: co-author from VirtusLab |
| adoptium/temurin#317 | Yes | Temurin fixed builds lagged; container images pending as of 29 Oct |
| Azul blog (27 Oct) | Yes | Timeline; vendor framing ("fix that exists within hours takes weeks") |
| Sectigo AAA removal page | Yes | AAA Certificate Services removed from Chrome/Mozilla in April 2025; Microsoft 25 Oct 2026 |
| openwall oss-security 2026/10/24/2 | Yes | Discussion of Comodo AAA root still in Firefox ESR (reaction only) |
| eMudhra exit | Search + Mozilla comment 37 | Press release 22 Oct (emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business, URL seen in bug comment, page not opened) |
| spring.io blog 21 Sep + blog index + /security | Yes | Patch Thursday definition; Boot 4.0.9 / 4.1.2 posts dated 23 Oct; no October-dated advisories on first page of /security (latest batch 20 Aug, 25 CVEs) |
| quarkus.io blog | Yes | 3.27.6.1 / 3.33.4.1 / 3.40.1.1 emergency releases 19 Oct (also gh releases) |
| Vert.x Oct CVEs | Secondary (safeguard.sh) | 12 vulns fixed 7 Oct, CVE records 15 Oct. P0 Vert.x advisory not opened |
| Micronaut platform releases (gh api) | Yes | v5.2.3 20 Oct, v5.2.4 26 Oct; CVE content not confirmed |
| camel.apache.org security blog 4.23.0 | Yes | 38 CVEs, 28 from Claude via Glasswing at ASF, 16 Oct |
| openjdk.org/projects/jdk/28 + JEPs 401/543–547 (curl) | Yes | Statuses and dates (see register) |
| gh api openjdk/jdk commits | Yes | JEP 544 impl 2026-10-08; JEP 543 2026-10-17; JEP 545+546 2026-10-21 |
| InfoQ Java roundups Oct 5/12/19/26, JEP 543 article, Spring roundup | Yes (P1) | Confirms status transitions, Camel, schedule, TornadoVM |
| Inside Java October index | Yes | JEP-targeted posts, Quality heads-up value classes (27 Oct), FFM pooled arenas (23 Oct) |
| JVM Weekly vol. 197 (29 Oct) | Yes (P1, author at VirtusLab) | Discovery list. Two attribution errors found (see loom, leyden) |
| loom-dev (mail-archive.com mirror; pipermail stops in early 2026) | Yes | Full custom-scheduler thread, 5–27 Oct |
| leyden-dev (mail.openjdk.org/archives hyperkitty) | Yes | stat() report 24 Oct, single message, no replies |
| scala/scala3 releases + scala-lang 3.10 notes (gh) | Yes | 3.10.0 published 2026-10-12T07:29Z; breaking changes; Scala 2 cross-compilation dropped |
| scala-lang.org/blog/scala2-maintenance.html | Yes | 7 Oct, handover Akka → VirtusLab |
| Scala Survey 2026 (VirtusLab) | Partially | 1,056 responses; "most of the community is using some version of Scala 3" (search snippet). Competitor-run |
| TornadoVM blog + gh release | Yes | v8.0.0 published 2026-10-26T21:12Z; blog 27 Oct |
| Maven 3.10.0 release notes + gh | Yes | Tag 2026-10-01; breaking changes verbatim |
| Kotlin / Gradle / sbt (gh releases) | Yes | Only patches/betas/RCs in October |
| JetBrains extension page + Netflix case study (curl) | Partially | Netflix methodology readable; human-only licence wording **not found** on pages I could render |
| This Week in Scala Oct 2026 | No | Search returned only 2025 issues; brief says main session already checked them |
| HN / r/java / r/scala | Searched | No specific October threads surfaced in search for eMudhra-Java or Scala 3.10. No engagement data |

---

## (b) Candidate register

### C1. eMudhra: the JVM kept trusting what browsers had blocked, and it took two JDK rounds to fix
- **Track:** JVM (security / runtime trust)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** report 17 Oct 2026; OpenJDK advisories 21 Oct and 24 Oct; root removal commit 24 Oct
- **Claim:** Default JVMs trusted chains through eight eMudhra intermediates with trivially recoverable keys after browsers had blocked them, because the JDK ships its own `cacerts` and TLS revocation checking is off by default; OpenJDK's first fix (blocklist the intermediates, 21 Oct) was declared insufficient and replaced by removing four roots (24 Oct).
- **Primary source + type:** [OpenJDK advisory 2026-10-21](https://openjdk.org/groups/vulnerability/advisories/2026-10-21) and [2026-10-24](https://openjdk.org/groups/vulnerability/advisories/2026-10-24) (advisory); [openjdk.org/emudhra](https://openjdk.org/emudhra) (official mitigation); [commit 8e492bf50b, JDK-8395690](https://github.com/openjdk/jdk/commit/8e492bf50b) (diff); [Mozilla bug 2083449](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449) (incident record)
- **Verification:** [CheckCerts.java](https://cr.openjdk.org/~mr/CheckCerts.java) (executable); test domains at [emudhra.we-have-a-problem.com](https://emudhra.we-have-a-problem.com/); [Red Hat bug 2560322](https://bugzilla.redhat.com/show_bug.cgi?id=2560322) states the first fix was insufficient; [Sonatype bypass write-up](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass) explains why
- **Hard evidence:** 8 P-384 keys "all used integers less than 256" (Mozilla comment 5, Dennis Jackson). Firefox blocked via OneCRL 22:59 UTC on 17 Oct. Both CVEs CVSS 9.1. 24 Oct advisory lists `.0.2` builds (27.0.1.0.2, 25.0.5.0.2, 21.0.13.0.2, 17.0.21.0.2) as **affected**, i.e. the 21 Oct emergency builds. Commit 8e492bf50b deletes 4 files from `src/java.base/share/data/cacerts/`. JSSE Ref Guide: `com.sun.net.ssl.checkRevocation` default `false`. 107,107 certificates signed with six of the eight keys were logged to e-Szignó CT logs between 09:40 UTC 20 Oct and 22:02 UTC 21 Oct, 106,050 of them proof-of-concept certs with SAN google.com (Mozilla comment 44, 25 Oct, by a community participant, not Mozilla).
- **Trade-off:** Root removal is blunt: `comodoaaaca` is Sectigo's "AAA Certificate Services", which [Chrome and Mozilla dropped in April 2025](https://www.sectigo.com/resource-library/removal-of-aaa-certificate-services-from-the-microsoft-root-store) but which some legacy chains may still use. Turning on revocation checking adds network calls on the handshake path, and the leaf certs in CT carry no revocation pointer (comment 44), so leaf-only checks find nothing. blocked.certs is cheap but bypassable by re-encoding.
- **Community reaction:** The best tension is in the Mozilla bug. eMudhra (comment 43, 25 Oct): "a relying party that does so [checks revocation] has not been exposed since the revocation ... the exposure is a property of that software." Rebuttal (comment 44): "A client that checks revocation only for the end-entity certificate, a common configuration, finds nothing to check." Chrome root program (comment 50, 27 Oct): blocking was "emergency containment". Oracle forum thread: [Enterprise Manager agent JDK still confirms chain](https://community.oracle.com/mosc/discussion/4601781/cve-2026-91403-emudhra-agent-jdk-in-patch-40186682-still-confirms-chain) (seen in search only, P2). No HN/Reddit engagement found.
- **Score:** Freshness 5 / Relevance 5 / Evidence 5 / Stakes 5 / Tension 5 / Originality 4 = **29/30**
- **Decision:** **SELECT (Trenches).** P0 for every step, a concrete fix, and a real argument about whether revocation-off-by-default is the CA's problem or the runtime's.

### C2. Patch cadence month: Oracle CPU plus monthly CSPU, Spring "Patch Thursday", Quarkus out-of-band, Camel's 38 CVEs
- **Track:** JVM (security operations)
- **Freshness:** `NEW_THIS_MONTH` (Oracle CPU 20 Oct, Quarkus 19 Oct, Camel 16 Oct); `MATERIAL_UPDATE` for Spring (announced 21 Sep, first train 22 Oct)
- **Event date:** 16–23 Oct 2026
- **Claim:** In one week JVM teams got a scheduled quarterly CPU, two out-of-band JDK rounds, a framework moving to a fixed monthly patch day, and LTS emergency releases, so the patch calendar no longer holds.
- **Primary source + type:** [Oracle CPU Oct 2026](https://www.oracle.com/security-alerts/cpuoct2026.html) (advisory); [Spring "Releasing Spring for Modern Challenges"](https://spring.io/blog/2026/09/21/releasing-spring-for-modern-challenges) (announcement); [Quarkus 3.40.1.1](https://quarkus.io/blog/quarkus-3-40-1-1-released/) (release); [Camel security advisories 4.23.0](https://camel.apache.org/blog/2026/10/camel-security-advisories-4.23.0/) (advisory)
- **Verification:** gh releases: quarkus 3.27.6.1 / 3.33.4.1 / 3.40.1.1 all 2026-10-19. Spring blog index shows Boot 4.0.9 and 4.1.2 posts dated 23 Oct. InfoQ roundups (P1).
- **Hard evidence:** Oracle: "55 new security patches for Oracle Java SE. 49 of these ... remotely exploitable without authentication"; Rev 1 20 Oct; page states "Security patches are released on the third Tuesday of each month" with next dates 17 Nov 2026 (CSPU), 15 Dec (CSPU), 19 Jan 2027 (CPU). Spring: "averaged nearly 80 new community provided security reports a month since March"; two-week window "archaic" when "CVEs are exploited in hours instead of days"; new day = "the Thursday after the third Monday of the month". Camel: 38 CVEs (13 HIGH, 25 MEDIUM), "Twenty-eight come from findings made by Claude as part of the Glasswing initiative at the Apache Software Foundation", fixed in 4.23.0 / 4.22.1 / 4.18.5. Quarkus 3.40.1.1 bumps Netty 4.1.139.Final, Vert.x 4.5.35, snappy-java 1.1.10.11, lz4-java 1.11.4.
- **Trade-off:** Fixed monthly days give consumers predictability, but Spring's own post does not say how critical CVEs are handled between trains (the post is silent on out-of-band). Quarkus chose out-of-band the same week.
- **Community reaction:** None found beyond vendor posts. Azul blog (vendor): "a fix that exists within hours takes weeks, sometimes a full quarter, to reach production".
- **Score:** 5 / 5 / 5 / 4 / 4 / 3 = **26/30**
- **Decision:** **CONTEXT** for the Trenches/intro (and the brief's Debate #2 if a non-vendor voice turns up). On its own it is a list of releases.

### C3. Scala 3.10: first Scala Next release ends Scala 2 cross-compilation
- **Track:** Scala-Kotlin
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 12 Oct 2026 (GitHub release published 2026-10-12T07:29:30Z)
- **Claim:** Scala 3.10 removes deprecated Scala-2-compatibility features, so libraries that cross-compile Scala 2 and 3 are expected to stay on 3.9 LTS indefinitely.
- **Primary source + type:** [Scala 3.10 release notes](https://www.scala-lang.org/news/3.10/) (release; read via the scala/scala-lang repo file `_posts/2026-10-12-release-notes-3.10.md`); [GitHub release 3.10.0](https://github.com/scala/scala3/releases/tag/3.10.0)
- **Verification:** PRs linked from release: [#25367](https://github.com/scala/scala3/pull/25367) (inaccessible companion implicits), [#26545](https://github.com/scala/scala3/pull/26545) (`with` type operator error), [#23872](https://github.com/scala/scala3/pull/23872) (Rich* → extension methods), [#24728](https://github.com/scala/scala3/pull/24728) (`->` inline)
- **Hard evidence:** Verbatim: "Cross-compilation between Scala 2 and 3.10 is no longer supported because of the removed legacy features ... it is expected that cross-compiled libraries will remain on Scala 3.9 LTS indefinitely." "Binary compatibility is preserved." "If a library you maintain still hides givens in a private companion, publish a fix before users move to 3.10 - users usually cannot work around it in their own code." `A with B` is now an error; `-source:3.4-migration -rewrite` rewrites to `A & B`. MiMa ≥ 1.2.1 needed. Breaking-change list: 8 items in GitHub release.
- **Trade-off:** Applications gain Scala 3-only stdlib optimisations (inline, extension methods). Library authors who cross-build lose 3.10+ unless they drop Scala 2. Macros and compiler plugins see different trees.
- **Community reaction:** None found on Reddit/contributors in search. Note: release note author is from VirtusLab (competitor); cite scala-lang.org only.
- **Score:** 5 / 5 / 5 / 4 / 4 / 4 = **27/30**
- **Decision:** **SELECT (Signal).** Pair with C4 as one story for Scala 2 shops: 3.9 LTS is the bridge, 3.10 ends cross-building. Correction to brief: the "~20 community-build projects break" figure is not in the release notes; drop it unless sourced.

### C4. Scala 2 maintenance handover (Akka → new maintainer)
- **Track:** Scala-Kotlin
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 7 Oct 2026
- **Claim:** Scala 2.12/2.13 maintenance moved from Akka to VirtusLab, which commits to maintaining both "as long as necessary".
- **Primary source + type:** [scala-lang.org/blog/scala2-maintenance.html](https://scala-lang.org/blog/scala2-maintenance.html) (announcement)
- **Verification:** Links to [Scala 2 maintenance plans](https://www.scala-lang.org/development/#scala-2-maintenance), [2.12.22 planning](https://contributors.scala-lang.org/t/scala-2-12-22-release-planning/7309), [2.13.19 planning](https://contributors.scala-lang.org/t/scala-2-13-19-release-planning/7293)
- **Hard evidence:** Author Tomasz Godzik. Lukas Rytz moves from Akka Representative to Scala 2 Representative on the Core Team. No reason, end date, JDK-support or security SLA stated.
- **Trade-off:** Continuity for 2.13 users vs. no stated SLA. Combined with C3: a Scala 2 shop gets maintenance, but the Scala 3 line it can cross-build to stops at 3.9.
- **Community reaction:** None found (contributors forum search returned nothing for October). Adoption data: [Scala Survey 2026](https://scalasurvey2026.virtuslab.com/) (VirtusLab-run, competitor): 1,056 responses; search snippet says most respondents use some Scala 3 version and that the sample "skews toward early adopters". Spark: no P0 found on Spark's Scala 3 status in October (one search result claimed "Spark 4.0 released May 2026", which is wrong, Spark 4.0 was 2025; disregard).
- **Score:** 5 / 5 / 4 / 3 / 3 / 3 = **23/30**
- **Decision:** **CONTEXT**, one neutral line inside C3 with the scala-lang link and no VirtusLab link. Needs Piotr's call on the Akka framing (Scalac is an Akka partner).

### C5. JDK 28 locks in: Structured Concurrency final, AOT code integrated, ZGC starts at 2 MB
- **Track:** JVM
- **Freshness:** `MATERIAL_UPDATE` (JEP 544 targeted was an #7 selection candidate; integration in October is new). JEP 543/545/546 `NEW_THIS_MONTH` for targeted+integrated.
- **Event date:** JEP 544 implemented 2026-10-08; JEP 543 implemented 2026-10-17; JEP 545+546 implemented 2026-10-21 (single commit); schedule proposal 22 Oct (per InfoQ; jdk-dev message not opened, pipermail archives end early 2026)
- **Claim:** JDK 28 (GA 9 Mar 2027) will ship final structured concurrency with no API change from JDK 27's preview, AOT-compiled code in the AOT cache, and ZGC defaulting to a 2 MB initial heap.
- **Primary source + type:** [JEP 543](https://openjdk.org/jeps/543), [JEP 544](https://openjdk.org/jeps/544), [JEP 545](https://openjdk.org/jeps/545), [JEP 546](https://openjdk.org/jeps/546), [JDK 28 project page](https://openjdk.org/projects/jdk/28/) (JEP / schedule)
- **Verification:** Commits: [JEP 543 cd37d2bb](https://github.com/openjdk/jdk/commit/cd37d2bb07b7a050b4925ed3312c2a8dd7a801b1) "8391460: Implement JEP 543", JEP 544 "8380476: Implement JEP 544" (2026-10-08), "8380289: Implement JEP 545 ... & JEP 546" (2026-10-21) — found with `gh search commits`. All four JEP pages show **Status: Integrated, Release 28**.
- **Hard evidence:** JEP 543: finalised with no changes from JEP 533 (JDK 27). JEP 544: startup 65–80% shorter with AOT code vs 50–70% without, five benchmark apps on 2-core Linux/x64; AOT code loads only if training and production use the same GC and CPU features; AArch64 and x64 only. JEP 545: "We propose that ZGC commit just 2MB for the initial heap, by default"; risk: an app on 128 GB "where the initial heap defaults to 2GB in JDK 25, may experience slower warmup". JEP 546: opt-in (`-XX:+ZAdaptiveHeapSizing`), then default max heap = 100% of physical memory minus reserve. Schedule: RDP1 3 Dec 2026, RDP2 14 Jan 2027, RC 4 Feb, final RC 16 Feb, GA 9 Mar 2027 (project page; status of "proposed vs final" not shown on page).
- **Trade-off:** AOT code needs training-run discipline (same GC, same CPU features). ZGC 2 MB default trades startup for possible slower warmup in apps tuned to large default heaps.
- **Community reaction:** InfoQ quotes Viktor Klang on which failure `join()` reports when several subtasks fail (P1). No other.
- **Score:** 5 / 5 / 5 / 3 / 3 / 3 = **24/30**
- **Decision:** **SELECT (Signal)**, framed as "JDK 28 is feature-locked for these; plan training runs and re-check ZGC tuning". **Brief corrections:** (1) `ShutdownOnFailure`/`ShutdownOnSuccess` → `open()` + `Joiner` happened in JDK 25 (JEP 505), not now; the JDK 28 change is "no API change, drop `--enable-preview`". (2) JEP 547 Lazy Constants is **Candidate** only, not targeted (raw JEP page has no Release field). (3) JEP 545/546 are not just targeted, they are integrated (21 Oct).

### C6. Maven 3.10.0: stricter POM validation and a new classpath order
- **Track:** Scala-Kotlin / build tooling
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 1 Oct 2026 (gh tag `maven-3.10.0` 2026-10-01T08:29Z)
- **Claim:** Maven 3.10.0 fails builds on POM issues that 3.9 only warned about and changes dependency classpath order from depth-first to breadth-first.
- **Primary source + type:** [Maven 3.10.0 release notes](https://maven.apache.org/docs/3.10.0/release-notes.html) (release)
- **Verification:** gh release tag; [maven-integration-testing PR #441](https://github.com/apache/maven-integration-testing/pull/441) (seen in search)
- **Hard evidence:** Verbatim: "many WARNINGs from the 3.9 lineage ... will now FAIL the build"; escape `-Dmaven.resolver.validation=off`. "Dependency classpath ordering changed from 'pre-order' (depth-first) to 'level-order' (breadth-first) ... To restore the previous behavior, add -Daether.system.dependencyVisitor=preOrder". Reproducible builds on by default (default `project.build.outputTimestamp`). Credentials scoped to repository origins (`<repositoryOrigins>`).
- **Trade-off:** Cleaner POMs and Maven 4 alignment vs. silent behaviour change when two JARs on the classpath carry the same class (which one wins can change).
- **Community reaction:** None found.
- **Score:** 5 / 4 / 5 / 4 / 3 / 4 = **25/30**
- **Decision:** **SELECT (Signal)** or strong In the Know. The classpath-order line is the CTO-relevant part.

### C7. loom-dev: a custom virtual-thread scheduler's tail-latency win came from CPU pinning
- **Track:** JVM
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** report 15 Oct 2026; follow-up 23 Oct; thread to 27 Oct
- **Claim:** In a two-carrier benchmark, pinning the stock ForkJoinPool's carriers 1:1 to CPUs matched or beat a per-carrier custom scheduler, so the p99 gain came from pinning, not scheduling.
- **Primary source + type:** loom-dev thread "Experience report: a per-carrier custom VirtualThreadScheduler on an FFM socket transport" ([msg 805](https://www.mail-archive.com/loom-dev@openjdk.org/msg00805.html), [follow-up 811](https://www.mail-archive.com/loom-dev@openjdk.org/msg00811.html), [813](https://www.mail-archive.com/loom-dev@openjdk.org/msg00813.html)) (mailing list; mail-archive.com mirror)
- **Verification:** Method described in full (wrk2 open loop, 10 fresh JVMs per arm/rate, 228/228 trials, Mann-Whitney). No independent replication.
- **Hard evidence:** p99 at 90% load, 1 ms backend: stock 21.39 ms, custom unpinned 13.46 ms, custom pinned 2.58 ms. Follow-up: "in these runs the gain was the pinning. The stock pool with its two workers pinned does as well as ... my scheduler pinned with the 1 ms backend, and better with the 30 ms one." "There is no way to bind the built-in scheduler's workers" (needed `--add-exports` to internal classes to build the pinned stock arm). Custom-scheduler pinned closed-loop saturation 11% lower.
- **Trade-off:** Pinning helps tail near saturation but the built-in scheduler offers no supported way to do it; the custom scheduler SPI is a prototype on the loom `fibers` branch EA build, not in any JDK release.
- **Community reaction:** Alan Bateman (Oracle) on 15 Oct: no benefit at 50/70% load; on 23 Oct asked "Would it be possible to explain on what you are doing here?" Francesco Nigro guessed involuntary preemption of carriers.
- **Score:** 5 / 4 / 4 / 2 / 4 / 5 = **24/30**
- **Decision:** **In the Know** (honest-benchmark lesson). **Correction to JVM Weekly / brief:** the "gain was the pinning" conclusion is the **reporter's own** (Arkadiusz Przychocki, 23 Oct), not Alan Bateman's. Do not attribute it to Bateman.

### C8. leyden-dev: AOT training cost grows with classes × classpath entries
- **Track:** JVM
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 24 Oct 2026
- **Claim:** `ClassLoader::record_result()` calls `os::same_files()` (two `stat()`s) per classpath entry until a match, for every class, making AOT training slow on long classpaths.
- **Primary source + type:** [leyden-dev thread](https://mail.openjdk.org/archives/list/leyden-dev@openjdk.org/thread/XJ7SITDGJM7UCCCY5REJBC7WEZ2XIVIQ/) (mailing list, with reproducer `Generate.java`)
- **Verification:** Reproducer included; no reply, no JBS issue ("I could not find an existing JBS issue"); reporter has no OCA, so no patch posted.
- **Hard evidence:** 20,000 classes: Linux x86_64 Corretto 27 overlayfs 13.2 s (400 JARs) vs 0.48 s (1 JAR) vs 0.53 s (400 JARs, no training). Spring Boot app with 448 JARs: async-profiler attributes 13 s of a 35 s training refresh to this path (macOS); Linux container training 48 s vs 26 s normal start. Local memoization: training-time loading 7.5 s → 0.78 s; Spring Boot training 62.4 s → 48.6 s.
- **Trade-off:** Training is a build-time cost, not a production one; matters for CI pipelines that retrain per build.
- **Community reaction:** None (single message).
- **Score:** 5 / 4 / 3 / 2 / 2 / 5 = **21/30**
- **Decision:** **In the Know at most, as "reported, unconfirmed".** Brief said "400 JARs"; that is the reproducer; the real app had 448.

### C9. TornadoVM 8.0.0 replaces vendored Graal with its own compiler (TC)
- **Track:** JVM
- **Freshness:** `NEW_THIS_MONTH` (follow-up to #7)
- **Event date:** 26 Oct 2026 (gh release 2026-10-26T21:12Z; blog 27 Oct)
- **Claim:** TornadoVM dropped its vendored Graal compiler for a pure-Java bytecode-to-kernel compiler, which unblocks newer class files, Leyden AOT caches and Native Image.
- **Primary source + type:** [TornadoVM blog](https://www.tornadovm.org/blogs/tornadovm-8-0-0-tc-tornadovm-compiler), [GitHub releases](https://github.com/beehive-lab/TornadoVM/releases) (release)
- **Verification:** Test counts in blog; InfoQ roundup (P1).
- **Hard evidence:** Reasons: vendored Graal class reader pinned builds to `--release 22`; JVMCI dependency blocked Leyden AOT and Native Image; 644 files imported Graal. Tests passing: CUDA 1,539 vs 1,516 (Graal); OpenCL 1,057 vs 1,027; Metal 941 vs 942 (one fewer). Throughput 1.06–1.14× Graal on CUDA, 1.04–1.09× on OpenCL (jitLLM). Relicensed to Apache 2.0. JDK 21+.
- **Trade-off:** Owning a compiler is a maintenance burden; Metal is one test behind; JNI libs (cuDNN etc.) not yet in Native Image builds.
- **Community reaction:** None found.
- **Score:** 5 / 3 / 4 / 2 / 3 / 4 = **21/30**
- **Decision:** **In the Know** (closes #7's JVMCI thread). Mention Apache 2.0 relicence.

### C10. FFM: pooled confined arenas make tiny off-heap allocations 6–18× faster in JDK 28
- **Track:** JVM
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** 23 Oct 2026 (Inside Java post; JDK-8385697)
- **Claim:** Small allocations in confined arenas are now served from native-memory pools.
- **Primary source + type:** [Inside Java, Per-Åke Minborg](https://inside.java/2026/10/23/confined-pools/) (blog by OpenJDK engineer; benchmarks in OpenJDK PR #31365, not opened)
- **Hard evidence:** 6.8×–18.6× for 5–20-byte allocations; 5-byte ~1 ns vs ~16 ns on M4. Only confined arenas, only ≤64 bytes by default.
- **Trade-off:** Microbenchmark; author says it does not translate directly to app speedups.
- **Score:** 5 / 4 / 4 / 2 / 2 / 4 = **21/30**
- **Decision:** **REJECT / reserve** (low stakes for CTOs).

### C11. JetBrains Java/Kotlin for VS Code/Cursor 1.0 and Netflix's headless code engine for agents
- **Track:** agentic / tooling
- **Freshness:** `NEW_THIS_MONTH` (1.0 date 15 Oct per JVM Weekly, not verified on a P0 page I could render)
- **Event date:** 15 Oct 2026 (unverified); Netflix evaluation July–Aug 2026
- **Claim:** Netflix measured coding agents with JetBrains' headless code engine as typically 20–30% more efficient (tokens, time).
- **Primary source + type:** [JetBrains case study](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/) (vendor-published), [extension page](https://www.jetbrains.com/idea/extension/)
- **Hard evidence:** Two codebases (internal service + open-source DGS Framework); Claude Code (Opus 5, Sonnet 5) and Codex (GPT-5.6 Sol); LLM-as-judge for correctness; crashed/budget-capped tasks excluded from both arms; "Typically 20–30% more efficient ... up to about 65% in the best case". Netflix "Built the daemon and CLI ... infrastructure that JetBrains hadn't shipped yet". Licence: 30-day trial then IntelliJ IDEA Ultimate. The "human use only / agent licence coming soon" wording was **not found** on pages I could read (JS-rendered).
- **Trade-off:** Paid engine vs open LSPs; vendor-published numbers.
- **Score:** 4 / 4 / 3 / 3 / 3 / 3 = **20/30**
- **Decision:** **CONTEXT** (Theme B, owned by the agentic track). Do not quote licence wording until a P0 is found.

### C12. Quarkus LTS emergency releases + Vert.x 12 CVEs; Micronaut Netty bumps
- **Track:** JVM (frameworks)
- **Freshness:** `NEW_THIS_MONTH`
- **Event date:** Vert.x fixes 7 Oct, CVE records 15 Oct; Quarkus 19 Oct; Micronaut 5.2.3 20 Oct / 5.2.4 26 Oct
- **Claim:** Netty/Vert.x CVEs forced out-of-band LTS releases across three Quarkus streams.
- **Primary source:** [Quarkus 3.40.1.1](https://quarkus.io/blog/quarkus-3-40-1-1-released/) (release). Vert.x detail only via [safeguard.sh](https://www.safeguard.sh/resources/blog/vertx-4-5-35-october-2026-cves-quarkus) (secondary). Micronaut: [platform releases](https://github.com/micronaut-projects/micronaut-platform/releases), CVE content **not confirmed**.
- **Hard evidence:** Quarkus post: "At the time of publishing the announcement, the corresponding CVEs for Netty had not been published yet" (search snippet). Vert.x top: CVE-2026-102469 vertx-db2-client deserialization, CVSS 8.1 (secondary).
- **Score:** 5 / 4 / 3 / 3 / 2 / 2 = **19/30**
- **Decision:** **CONTEXT** inside C2. Micronaut "16 CVEs / request smuggling" from JVM Weekly: **unverified**, do not use.

### C13. JEP 401 value classes: Quality Outreach heads-up for JDK 28
- **Track:** JVM
- **Freshness:** `BACKGROUND_ONLY` (JEP integrated earlier; JEP page last updated 2026-08-07; #5 covered JEP 401)
- **Event date:** heads-up 27 Oct 2026
- **Primary source:** [Inside Java Quality heads-up](https://inside.java/2026/10/27/quality-heads-up/), [JEP 401](https://openjdk.org/jeps/401)
- **Hard evidence:** 30 platform classes (Integer, Optional, LocalDate, Instant...) become value classes under preview; `synchronized` on them throws `IdentityException`; advice to test against JDK 28 with preview on and off.
- **Score:** 2 / 5 / 5 / 3 / 2 / 2 = **19/30**
- **Decision:** **REJECT as news** (covered in #5). Could be a one-line action item in C5 ("run CI with `--enable-preview` on JDK 28 EA").

---

## (c) eMudhra: Problem / Solution fact sheet (Trenches-ready)

### Problem (all P0 unless marked)

- **What broke.** On 30 April 2025 eMudhra generated a batch of 24 intermediates. The eight P-384 keys in the B and C series "all used integers less than 256. That is, the private keys are effectively all-zeroes apart from the last byte" ([Mozilla bug 2083449, comment 5](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c5), Dennis Jackson, 18 Oct). Six are TLS intermediates trusted by Chrome, Mozilla, Microsoft and Apple; two are code-signing, trusted by Microsoft (comment 0). Sectigo had cross-signed them via "AAA Certificate Services", so there are 16 certificates in total ([emudhra.we-have-a-problem.com](https://emudhra.we-have-a-problem.com/)).
- **How long it sat there.** The keys "sat in public, cross-signed, disclosed in CCADB, and covered by ... WebTrust audits, for approximately 18 months" (eMudhra, comment 43). A May 2025 CRL signature failure on the same intermediates was an earlier signal (comment 44).
- **Browser timeline (minutes to days).** Report received 20:06 UTC 17 Oct; Firefox blocked via OneCRL at 22:59 UTC (comment 0). eMudhra revoked all eight 09:24–09:38 UTC 18 Oct; Sectigo revoked cross-signs 14:55 UTC 19 Oct. Microsoft blocked 20 Oct, Apple 22 Oct (Dennis Jackson site). Chrome via CRLSet (comment 50).
- **Why the JVM didn't get that for free.**
  - The JDK ships its own trust store (`lib/security/cacerts`), not the OS or browser one ([openjdk.org/emudhra](https://openjdk.org/emudhra) distinguishes standalone vs OS-packaged runtimes).
  - JSSE revocation checking is off by default: Table 8-3, `com.sun.net.ssl.checkRevocation` — "Revocation checking — false"; "If the TrustManagerFactory.init(KeyStore) method is used, then default PKIX parameters are used with the exception that revocation checking is disabled" ([JSSE Reference Guide, JDK 25](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html)). `ocsp.enable` also defaults to false. (The raw `PKIXParameters` API has revocation on by default, [PKI Programmer's Guide](https://docs.oracle.com/en/java/javase/25/security/java-pki-programmers-guide.html), but that is not the TLS default path.)
  - Note the nuance: the JDK's `cacerts` still contained `comodoaaaca` (Sectigo AAA Certificate Services), which Chrome and Mozilla had already removed in April 2025 ([Sectigo](https://www.sectigo.com/resource-library/removal-of-aaa-certificate-services-from-the-microsoft-root-store)).
- **Two JDK rounds.**
  - 20 Oct: regular quarterly CPU ([OpenJDK advisory 2026-10-20](https://openjdk.org/groups/vulnerability/advisories/2026-10-20); [Oracle CPU](https://www.oracle.com/security-alerts/cpuoct2026.html): 55 Java SE patches, 49 remote unauthenticated).
  - 21 Oct: CVE-2026-91403, CVSS 9.1, out-of-band; affected "27.0.1, 25.0.5, 21.0.13, 17.0.21, 11.0.32.1, 8u504, and earlier", i.e. the builds shipped the day before ([advisory](https://openjdk.org/groups/vulnerability/advisories/2026-10-21); [Oracle alert](https://www.oracle.com/security-alerts/alert-cve-2026-91403.html), also lists GraalVM for JDK 17.0.21/21.0.13 and GraalVM EE 21.3.20). Fix approach: add the compromised certs to `blocked.certs`.
  - 21 Oct, same day: [Sonatype](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass) shows fingerprint blocklists can be bypassed by re-encoding a still-valid certificate (ECDSA s → n−s; RSA without the NULL parameter): "Java rejected the original chain whose intermediate fingerprint was listed, but trusted the chain with the re-encoded intermediate". [Laforge's post](https://glaforge.dev/posts/2026/10/21/the-emudhra-ca-compromise-why-your-jvm-is-vulnerable-and-how-to-fix-it/) addendum: blocked.certs entries grew from 16 to 48 SHA-256 fingerprints to cover "alternate DER and malleable ECDSA signature encodings generated by OpenJDK's BlockedCertsConverter".
  - 24 Oct: CVE-2026-114820, CVSS 9.1; affected now includes "27.0.1.0.2, 25.0.5.0.2, 21.0.13.0.2, 17.0.21.0.2, 11.0.32.1, 8u504, and earlier" — so the 21 Oct emergency builds were themselves still affected ([advisory](https://openjdk.org/groups/vulnerability/advisories/2026-10-24)). Fix: [JDK-8395690 "CA certificate improvements", commit 8e492bf50b](https://github.com/openjdk/jdk/commit/8e492bf50b) removes four roots: `comodoaaaca`, `emsigneccrootcag3`, `emsignrootcag1`, `emsignrootcag2`. Red Hat: earlier fixes "attempted to block only the intermediate CAs ... but they were later found to be insufficient" ([RH 2560322](https://bugzilla.redhat.com/show_bug.cgi?id=2560322)). [Oracle alert 114820](https://www.oracle.com/security-alerts/alert-cve-2026-114820.html) Rev 2 (30 Oct) adds products that **embed** Java: Oracle Database Server 19.3–19.32 / 21.3–21.23 / 23.4.0–23.26.3, OPatch, Autonomous Health Framework, and others: "Additional Oracle products that bundle or embed Java will continue to be added".
- **Fixed build line (Oracle numbering):** 27.0.1.0.3, 25.0.5.0.3, 21.0.13.0.3, 17.0.21.0.3, 11.0.33.0.3, 8u511 b33 ([emudhra.we-have-a-problem.com](https://emudhra.we-have-a-problem.com/); [jdk.java.net/27](https://jdk.java.net/27/) shows 27.0.1.0.3). Other vendors use their own numbers: look for "JDK-8395690, CVE 2026-114820" in the release notes, as the OpenJDK page says.
- **Downstream lag.** Temurin: as of late October JDK 25/21 fixed, JDK 17 pending Windows TCK, JDK 8/11 still in testing; container images pending Docker Hub merge on 29 Oct ([adoptium/temurin#317](https://github.com/adoptium/temurin/issues/317)). The [scala-lang.org advisory](https://www.scala-lang.org/blog/jdk-certificate-vulnerability.html) noted on 24 Oct that on GitHub Actions `setup-java` only `zulu` had fixed builds for all lines.
- **Was it used?** 107,107 certificates signed with six of the eight keys were logged to e-Szignó CT logs 09:40 UTC 20 Oct – 22:02 UTC 21 Oct, 106,050 of them proof-of-concept certs whose only SAN is google.com; "None of them points to eMudhra's OCSP responders or CRLs, and all but two carry no revocation pointer at all" ([comment 44](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c44), community participant, 25 Oct). Claim boundary: these show the keys were usable by anyone after revocation; they are **not** evidence of attacks on JVM clients. Dennis Jackson's page: no CT entries for these intermediates from April 2025 until the report, so CT-enforcing browsers "could not have been attacked"; for non-CT clients "We do not know".
- **The argument (Debate-grade tension).** eMudhra (comment 43, 25 Oct): "a relying party that does so [checks revocation] has not been exposed since the revocation ... the exposure is a property of that software and would apply identically to a key compromise at any CA." Rebuttal (comment 44): leaf-only revocation checks find nothing to check; "Only clients that check every CA certificate in the path, receive a pushed blocklist, or have dropped the roots reject them." Also: eMudhra's CRL/OCSP endpoints returned HTTP 403 to curl/Wget/Python-urllib User-Agents on 24–25 Oct (comment 44), which matters for anyone who turns revocation checking on.
- **eMudhra exit.** Press release **22 Oct** announcing withdrawal from the global SSL/TLS certificate business (referenced in [comment 37](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c37), 22 Oct; news coverage same day). **Brief correction:** the "25 Oct exit statement" is eMudhra's comment 43 on the bug; the exit itself was announced 22 Oct. Status page update 6 (28 Oct): ~30,800 certificates under the affected G3 hierarchies belong to a US client ecosystem moving to the G1 RSA root (comment 61).

### Solution — strictly from [openjdk.org/emudhra](https://openjdk.org/emudhra) (last update 2026/10/24 19:24 UTC)

The page says: for standalone runtimes, "take one of the following actions immediately — even if you have updated your runtime in the past few days." The three options are **alternatives in order of preference**, not three steps.

**0. Check (works on JDK 8+).**
```
# JDK 11+ (single-file source launcher)
java CheckCerts.java
# JDK 8
javac CheckCerts.java && java CheckCerts
```
Source: https://cr.openjdk.org/~mr/CheckCerts.java. It prints `BAD ROOT: ...` for any of "emSign ECC Root CA - G3", "AAA Certificate Services", "emSign Root CA - G1", "emSign Root CA - G2" in the default trust manager and exits with status 1, so it can gate a CI job. (The JDK 8 compile line is ours; the page only says "Run the CheckCerts.java program. It works on JDK 8 and later.")

**1. Preferred: update the runtime.** Install your vendor's update whose release notes "document that it fixes issue JDK-8395690, CVE 2026-114820."

**2. Otherwise: remove the roots.** Back up the keystore first (`$JDK_HOME/lib/security/cacerts` for JDK 11+, `$JDK_HOME/jre/lib/security/cacerts` for JDK 8).
```
# JDK 11 and later
$ keytool -delete -cacerts -alias "emsignrootcag1 [jdk]"
$ keytool -delete -cacerts -alias "emsignrootcag2 [jdk]"
$ keytool -delete -cacerts -alias "emsigneccrootcag3 [jdk]"
$ keytool -delete -cacerts -alias "comodoaaaca [jdk]"

# JDK 8
$ keytool -delete -keystore $JDK_HOME/jre/lib/security/cacerts -alias "emsignrootcag1 [jdk]"
$ keytool -delete -keystore $JDK_HOME/jre/lib/security/cacerts -alias "emsignrootcag2 [jdk]"
$ keytool -delete -keystore $JDK_HOME/jre/lib/security/cacerts -alias "emsigneccrootcag3 [jdk]"
$ keytool -delete -keystore $JDK_HOME/jre/lib/security/cacerts -alias "comodoaaaca [jdk]"
```
"Ignore any error messages saying that a certificate does not exist. Restart any live instances of the runtime." Repeat per installation. (keytool will prompt for the store password; the page does not give one. Laforge's version adds `-storepass changeit`, the JDK default. Not from the official page.)

**3. Or else: check revocation.**
```
# TLS applications
java -Dcom.sun.net.ssl.checkRevocation=true -Dcom.sun.security.enableCRLDP=true ...
# Signed JARs, JDK 17+
$ jarsigner -verify -revcheck -strict $SIGNED_JAR
```

**OS-packaged runtimes.** Arch, Fedora, Gentoo, Oracle Linux, RHEL: "updating the operating system's certificates is likely sufficient." Debian / Ubuntu / Devuan: updating `ca-certificates` + `ca-certificates-java` "is not sufficient" because of a long-standing bug ([Debian 1069251](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1069251), [Debian 1142266](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1142266)); as root:
```
# rm -f /etc/ssl/certs/java/cacerts
# update-ca-certificates --fresh
```
FreeBSD and Homebrew: packages do not use OS certificates; update them directly.

### Supplementary (NOT on the OpenJDK page; each line has its own P0)
- **GraalVM native images:** "During the image building process, the native-image builder captures the host environment's default TrustStore and embeds it into the native executable" ([GraalVM docs](https://www.graalvm.org/latest/reference-manual/native-image/dynamic-features/CertificateManagement/)). So: rebuild on a fixed JDK, or set `-Djavax.net.ssl.trustStore=<cleaned store>` at run time (the docs say if any `javax.net.ssl.trustStore*` property is set at run time, `javax.net.ssl.trustStore` must point to an accessible file). Oracle's alerts list GraalVM for JDK and GraalVM EE as affected products.
- **Embedded JDKs:** Oracle's 114820 alert (Rev 2, 30 Oct) lists Oracle Database Server and OPatch among affected products. Inventory every JRE bundled inside vendor software, CI images and Docker base images (Temurin images lagged, [adoptium/temurin#317](https://github.com/adoptium/temurin/issues/317)).
- **Do not rely on `blocked.certs` alone:** bypassable by re-encoding ([Sonatype](https://www.sonatype.com/blog/the-limits-of-fingerprint-blocklists-a-reproducible-java-certificate-bypass)); OpenJDK's current guidance no longer mentions it.
- **If you enable revocation:** leaf certs in the CT dump carry no revocation pointers, so it is the check on the intermediate that matters; and eMudhra endpoints were filtering some User-Agents (comment 44). Behaviour of JSSE when a CRL/OCSP endpoint is unreachable is an **open question** (not verified here).

### Lesson (draft, for the writer)
Browsers have a push channel for distrust (OneCRL, CRLSet, Play services); a default JVM has a release train. The fix arrived as two emergency JDK builds in four days, and the first one was not enough. The real inventory problem is every JRE you did not build: OS packages, base images, native images, and JDKs embedded in vendor products.

---

## (d) Rejected / demoted items

| Item | Reason |
|---|---|
| JEP 547 Lazy Constants (4th preview) | Status **Candidate**, not targeted; "re-preview with no changes". Brief/JVM Weekly listing it as a JDK 28 item overstates the state. |
| JEP 401 value classes heads-up | `BACKGROUND_ONLY`, covered in #5. At most an action line in C5. |
| Kotlin October | Only 2.4.21 (8 Oct, patch) and 2.5.0-Beta2 (21 Oct). Kotlin 2.4.0 was June. No migration impact found. |
| Gradle | 9.8.1 (7 Oct), 9.8.2 (19 Oct), 8.14.6 (8 Oct) patches; 9.9.0-RC1 (30 Oct). RC out of scope. |
| sbt | 2.0.10–2.0.12 patches and 2.1.0-RC1/RC2 in October; sbt 2.0 itself is not new (scala-lang post 29 Jun "sbt2"). Routine. |
| Quarkus 3.40 LTS | Released 30 Sep (gh), outside window; JVM Weekly: empty migration guide from 3.39. `BACKGROUND_ONLY`. |
| Quarkus 4.0.0.Beta1/Beta2 | Betas out of scope for Signals. |
| Micronaut "Netty 4.2.19, 16 CVEs" | Not confirmed in P0 release notes I could read. Unverified, drop. |
| Grails 8.0.0, WildFly 42, Helidon 27, Apache POI 6, LangChain4j point releases | Routine framework churn. |
| Leyden stat() as Trenches | Single unanswered message, no JBS issue; In the Know at most (C8). |
| Scala Survey 2026 numbers as SIGNAL evidence | Competitor-run (VirtusLab), self-selected sample that "skews toward early adopters"; use only as context with that caveat, or not at all. |
| Spark Scala 3 status | No October P0 found. A search result claimed "Spark 4.0 released May 2026", which is wrong (2025). Not usable. |
| FFM pooled arenas (C10) | Microbenchmark, low CTO stakes. |
| "~20 community-build projects break" on Scala 3.10 | Number not in the release notes or GitHub release; unsourced. |
| eed3si9n/emudhra-emsign-check, distrust-emudhra.sh | Useful, but the official OpenJDK CheckCerts.java + keytool commands cover it; the scala-lang post that promotes them is co-authored by VirtusLab. Prefer OpenJDK. |

---

## (e) Open fact-check questions

1. **Spring first Patch Thursday content.** Spring blog index shows Boot 4.0.9 / 4.1.2 posts dated **23 Oct**, and the definition ("Thursday after the third Monday") gives **22 Oct**. spring.io/security first page shows no October-dated advisories (latest batch 20 Aug, 25 CVEs). Did the 22/23 Oct train fix any CVEs? Check spring.io/security page 2 / per-project release notes.
2. **Oracle monthly CSPU.** The CPU page says patches are "released on the third Tuesday of each month" (CSPU in Nov/Dec, CPU in Jan). When did Oracle start CSPUs, and do they cover Java SE? If new in 2026, this is a strong addition to C2. Not verified.
3. **OpenJDK 20 Oct CPU CVE counts.** WebFetch summary said 51 CVEs (45 OpenJDK + 6 OpenJFX); Azul says 53 CVEs. Recount from the advisory table before printing any number. Oracle's "55 / 49" is verified.
4. **JDK 8 fixed build number.** Sources disagree: 8u511 b33 (Dennis Jackson page, Oracle numbering), 8u512 (JVM Weekly; Zulu 8u512-b08). Print "vendor build documenting JDK-8395690" instead of a single number, or verify per vendor.
5. **Apple block date.** 19 Oct (Azul blog) vs 22 Oct (Dennis Jackson page, InfoQ). Use 22 Oct (Mozilla-affiliated page) or omit.
6. **JSSE fail-open vs fail-closed** when `checkRevocation=true` and the CRL/OCSP endpoint is unreachable or returns 403. Not verified; do not claim either way.
7. **JDK 28 schedule state.** Project page lists dates without saying "proposed"; InfoQ says Reinhold proposed it on 22 Oct with review ending 29 Oct. Confirm it is final on jdk-dev (pipermail archive no longer covers 2026 months after Feb/Mar; use mail.openjdk.org/archives hyperkitty).
8. **JetBrains 1.0 date (15 Oct) and "human-use" licence wording.** Not found on any P0 page I could render. Needs a browser (JS) or the JetBrains blog post URL.
9. **eMudhra press release page** (emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business): URL seen in the Mozilla bug, page itself not opened. Confirm wording "voluntarily withdraw" and date 22 Oct.
10. **eMudhra full incident report** was due within 14 days of 17 Oct (by ~31 Oct). Check bug 2083449 for an attachment filed 31 Oct – 7 Nov; it may change the story (allowed under the 1–7 Nov rule).
11. **107,107 figure provenance.** From a community commenter on the Mozilla bug (comment 44), not Mozilla/Chrome. Attribute as "logged to CT, per analysis posted on Mozilla's incident bug". Do not say "demonstrating exploitation".
12. **Scala 2 handover framing** (competitor + Akka-partner sensitivity): Piotr's call. Facts only, link scala-lang.org.
13. **loom-dev attribution:** JVM Weekly vol. 197 attributes "the pinning was the actual gain" to Alan Bateman; the thread shows it is the reporter's own conclusion. Any copy derived from JVM Weekly must be corrected.
14. **Vert.x CVEs**: only a secondary source read (safeguard.sh). Open the Vert.x GitHub security advisories before citing IDs or CVSS.
