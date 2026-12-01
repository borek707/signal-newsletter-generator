# SIGNAL #9 · editorial and fact-check review

Reviewed 1 December 2026 against the stage 04 checklist. The publishable text is in [reviewed-draft.md](reviewed-draft.md). The stage 03 draft remains the original editorial snapshot.

## Changes made

- Preserved the approved main stories. After review, the reader shortened In the Know to Akka Runtime 1.7.7 and Temporal. Runtime 1.7.6 was removed because two Akka Runtime blurbs beside the Akka 26.11 Signal made the section feel repetitive. No replacement story was added.
- Removed repeated month wording from the Debate and Kafka advisory paragraphs.
- Applied the reader's second editorial pass: removed the redundant `Also` line; replaced seven Today bullets with a four-item `Inside this issue` reading guide; cut repeated source links and prose from the Debate; compressed the Reddit account and its Scalac angle; moved the Kafka/JDK CVE to Signal #1 with `Check this week` in both the guide and heading.
- Added the official Akka compatibility and rolling-update scope, the Alpakka connector removals, and the narrower `llm4s-agent` stable surface plus Scala 3/JDK 21 requirements. Removed the Databricks reference after cutting its unused sentence. The approved story lineup remains intact.

## Verification

- Structure: 4 `Inside this issue` bullets by the reader's explicit request, 1 Debate, 1 Trenches story, exactly 3 Signals, 2 In the Know items, tutorial/article/repo, fixed footer, and References. The four-bullet guide and two-item In the Know are reader-approved exceptions to the standing blueprint. Debate and Trenches end with concrete Scalac angles.
- Freshness: the Debate's two analyses were published November 13 and 27; Reddit published its investigation in November; Akka 26.11 shipped November 20; LLM4S 1.0 shipped November 25; Apache Kafka issued the JDK advisory November 19. Akka Runtime 1.7.7 shipped November 20. Temporal's October 26 announcement explicitly places Public Preview on November 1.
- Technical claims were checked against first-party sources linked inline and in References: [Reddit Engineering](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/), [Akka](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html), [Akka Runtime 1.7.7](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html), [LLM4S](https://llm4s.org/news/2026/11/25/llm4s-1.0.0/), [Apache Kafka](https://kafka.apache.org/blog/2026/11/19/mitigating-cve-2026-114938-java4shell-in-apache-kafka-deployments/), and [Temporal](https://temporal.io/blog/standalone-nexus-operations). The Debate identifies its missing production measurement; the Reddit story identifies remaining failure paths; the Temporal item says Public Preview.
- Akka's release notes explicitly support rolling Akka Cluster updates, backward compatibility with 25.10 apart from removed APIs/connectors, the 26.11.1 BOM, Scala 2.13.18, R2DBC SQL Server removal, and the four named Alpakka connector removals. LLM4S's 1.0 announcement explicitly limits stable `llm4s-agent` APIs and states Scala 3 plus JDK 21. Apache Kafka's advisory confirms the two-part JDK/CPU exposure condition and says Java 8 and 11 are unaffected.
- Resource sources match their linked article and repository. The illustration briefs were rewritten after visual inspection of the four published images in SIGNAL #8: a black typographic cover and three paper-and-marker story comics with black top lines and red bottom lines. `03_draft/output/images.md` contains prompts and generation notes. Four #9 image assets are in `05_publish/output/images/`, including the optional Kafka/JDK CVE illustration. The user replaced the generated cover with their own final PNG; the copy in the repo is byte-identical to the supplied file.
- The user-supplied cover says `What matters in the distributed systems`, while the issue heading says `What matters in distributed systems`. The cover is stored unchanged at the user's request; confirm the intended wording when assembling the publish file.
- All 13 unique URLs remaining in the revised draft returned HTTP 200 on 1 December.

No unresolved factual claim blocks a review decision. Recheck the Kafka advisory's affected-JDK guidance immediately before publication.
