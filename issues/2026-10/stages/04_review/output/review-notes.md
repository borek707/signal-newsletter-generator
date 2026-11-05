# Review notes — Issue #8 (October 2026)

Reviewed `03_draft/output/draft.md` against primary sources, `voice.md`, `fact-check-rules.md` and `newsletter-structure.md`. Output: `reviewed-draft.md`. Full fact-check with source quotes, confirmed list and link table: `factcheck-report.md`. True as of 2026-11-04.

## Fact-check: corrections made

| Where | Draft said | Source says | Fix |
|---|---|---|---|
| Trenches | "Chrome, Microsoft and Apple followed within five days" | Chrome's CRLSet blocked the keys at 22:46 UTC on 17 Oct, 13 min *before* Firefox (bug c2; emudhra.we-have-a-problem.com) | Chrome 22:46, Firefox 22:59, Microsoft 20 Oct, Apple 22 Oct |
| Trenches | eMudhra: revocation-checking client "was never exposed" | c43: "has not been exposed since the revocation" | Verbatim quote, linked to c43 |
| Trenches | Exit announcement linked to bug c37 | c37 is a community member quoting the release | Linked eMudhra's own press release (22 Oct) |
| Trenches | CT-logged certs "carry no revocation pointers"; two client types reject them | c44: "all but two"; three client types incl. "have dropped the roots" | Wording from c44 |
| Trenches | OpenJDK quote with changed case and em dash replaced | "take one of the following actions immediately — even if…" | Paraphrase + verbatim fragment |
| Trenches | Report "arrived" at 20:06 | 20:06 is Mozilla's receipt (c0); first email 18:05 (c2) | "reached Mozilla's incident address" |
| Trenches | Temurin images pending on 29 Oct | JDK 25/21 merged 29 Oct; 17, 11, 8 pending | Scoped to 17, 11, 8 |
| In the Know | Conductor "exactly-once *visible successful*" | Jepsen: "at most one visible successful execution"; §9 bans unscoped exactly-once | Verbatim Jepsen wording |
| Debate, Today | ParticleDB built with "heavy" LLM tooling | Jepsen: "With LLM assistance" | Quoted Jepsen |
| Debate | "After months of fixes" | Jepsen tested 1.1.4 → 1.1.18.11.rc-22, no duration | "By the last version Jepsen tested" |
| Debate | ParticleDB "has no named production users" | Deployed in Orkes' own Conductor clusters and by a few customers | "runs mainly inside Orkes' own Conductor clusters" |
| Debate | Spring's monthly day as October news | Post dated 21 Sep; first train 22 Oct | "with the first train on 22 October" |
| Intro, Binance | Binance "lost $6.34 billion" | "impacted"; $2.85bn frozen or intercepted | "had $6.34 billion drained" |
| Binance | "has engaged an independent review" | "We are engaging independent security firms for further review" | Source wording |
| Today, Signal 3 | "agents push 4.9 times more" | Pushes (all, not only agents) grew 4.9x | "Pushes grew 4.9 times in a year"; heading reworded |
| Signal 3 | 7 Oct outage as a cost of "the transition" | Routine machine replacement + Puppet regression; unrelated to Azure | Split: 7 Oct as its own incident; 19 and 30 Oct as the cloud-move incidents |
| Signal 3 | "five replicas" | "five by default" | "by default" |
| Today | GCP overloaded healthy zones "for six hours" | 6 h 08 min is total impact incl. storage recovery | "the region stayed degraded for six hours" |
| Top Resources | Habitat "stores over 500 PB on Azure Cosmos DB"; containers "per team" | "serving over 500 petabytes"; split "at a service or use case boundary"; outages "late 2024" | Corrected all three |
| In the Know | MCP: "a second advisory" | Three advisories on 20 Oct | "Two more advisories" |
| Intro, Today | "two emergency builds in four days" | Advisories 21 and 24 Oct | "within four days" |
| Links | `kafka.apache.org/cve-list` | Redirect stub | Canonical `/community/cve-list/` (4×) |

Confirmed unchanged (sample): Kafka 12 CVEs on 28 Oct, 110985/110952/112375 quotes, severities and fixed versions; Camel 38 advisories, 13 high, Glasswing quote; Haas figures and quotes; Oracle "third Tuesday of each month"; ParticleDB quotes, 96 issues, 1.1.19-rc.13 untested; Binance timeline (20:05, 23:56, 00:10), $6.34bn, $2.85bn, 98%; TRM $6.36bn, ten chains, "about half an hour"; FBI TraderTraitor; GitHub 0.69 → 3.35bn, 3.26bn Actions runs, 3–4x, 35x, 96 min, 19/30 Oct quotes; GCP 6 h 08 min, 40 products incl. Managed Kafka, PLC mechanism; Scala 3.10 quotes; MCP fixed versions and Spring AI pins; TornadoVM 1,539 vs 1,516, Apache 2.0; llm-d release quote; Minions quotes.

## Link check

All URLs resolve. openai.com, fbi.gov and x.com block scripted requests (403 / JS shell); all three were read through a reader proxy and exist. bugzilla.mozilla.org read via REST API.

## Tone pass

- Month mentions in the body cut to two (Oracle's "October Critical Patch Update" as a proper name, and the 17 October report date); other dates made relative.
- `every` / `never` / `all` removed outside verbatim quotes and the fixed footer.
- Passive voice rewritten ("The project reverted…", "the compiler stops finding…").
- No em or en dashes outside code. No banned words from `voice.md` outside quotes.
- No gendered pronouns for people whose pronouns aren't stated (Haas, Binance engineers).
- Scala 2 line kept neutral (no company names), placeholder removed.

## Structure checks

- Order: Header, Intro, Today, Debate, Trenches, Binance (extra main item, like #7's follow-up), Signals, In the Know, Top Resources, Footer, References.
- Today 7, Signals 3, In the Know 5, Top Resources 3. Main items 6 of 6.
- Debate, Trenches and Binance end with a concrete Scalac angle.
- Dedup: AI-found CVEs only in Debate; eMudhra only in Trenches; Jepsen ParticleDB (Debate) vs Conductor (In the Know); GitHub only in Signal 3.
- Freshness: every main item is an October event; Binance's 3 Nov report updates the 29 Oct story.
- Claim boundaries in prose: Debate ("Some of this is still inference"), Trenches (107,107 certs not evidence of JVM attacks), Binance ("This is an initial report"), Signal 3 (internal testing, part three unpublished, GitHub = Microsoft), In the Know (Kafka 3.9.3 and KIP-1362 not shipped), Top Resources (Habitat not copyable as is; Minions has no numbers).
- `images.md`: banner (subtitle without "the"), Debate, Trenches, optional Binance.

## Open before publish

1. **Publish date** — target week of 16 Nov; frontmatter `date` is `TBD`.
2. **GitHub part 3 and October availability report** — if either appears before publish, re-check Signal 3 ("part three isn't out yet") and the 7 Oct incident detail.
3. **Binance** — a full post-mortem or withdrawal-resumption update before publish would change "This is an initial report".
4. **Kafka 3.9.3** — if the release plan or a vote starts, update the In the Know line.
5. **OpenAI Habitat II date** — page date not machine-readable; HN submission 24 Oct. Not stated in copy.
6. **KIP-1362 votes** — "two non-binding" taken from the vote thread read in research; re-check if the vote moves.
7. **Scala 2 framing** — neutral default used; Piotr can still choose to name Akka.
