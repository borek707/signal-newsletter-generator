# Candidate Debate — Issue #8

**Recommended:** Durable execution. Do you trust the engine or your own idempotent steps?
Anchor: Jepsen on Orkes Conductor, 20 Oct (`NEW_THIS_MONTH`, score 28). Full block: `tracks/track-kafka-correctness.md` C3 and `tracks/track-sweep-community.md` N2. Summary and draft Scalac angle: `research-brief.md` §4.

- Side A: the engine owns retries, timers, signals and replay.
- Side B: Jepsen found concurrent duplicate task execution in a healthy cluster and three lost/false-complete bugs (fixed in 5.5.6 per Orkes). The guarantee is "exactly-once *visible successful* execution per task", not exactly-once execution, so steps need idempotency regardless.
- Must disclose: Orkes funded the analysis. Do not transfer Conductor's results to Temporal.
- JobRunr vs Temporal benchmark: `BACKGROUND_ONLY` (12 Jul blog, 30 Sep Foojay). Context sentence at most.

**Alternative:** OpenAI Habitat II, shared → per-tenant → shared multi-tenancy on Cosmos DB (23 Oct, score 26). `tracks/track-agentic-incidents.md` C4.
