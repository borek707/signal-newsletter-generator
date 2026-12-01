# Issue #9 — WordPress draft

- **WP post:** 34309 on scalac.io, status **draft**, created 2026-12-01 via the AI Engine MCP endpoint in one `wp_create_post` call.
- **Title:** `THE SIGNAL: What matters in distributed systems | #9`. Slug `the-signal-what-matters-in-distributed-systems-9`. Author 140.
- **Content at creation:** `SIGNAL_November_2026.md` converted to Gutenberg blocks (paragraph, heading with anchors, list, separator, image), same markup as post 34249. H1 dropped. The original stored content was verified identical to the generated HTML (16,066 chars, 27 links).
- **Editorial update pending in WordPress:** The reader later chose two In the Know items. The local publish markdown now omits Akka Runtime 1.7.6 and its reference. The WordPress draft was created before that change and still needs its body updated before publication.
- **Images** (resized to #8 dimensions, alt texts from `03_draft/output/images.md`):
  - 34305 cover 1230×486, featured image only
  - 34306 Debate, under the Debate heading
  - 34307 Trenches, under the Trenches heading
  - 34308 Kafka/JDK, under Signal 1
- **Excerpt:** frontmatter `excerpt` (50 words).
- **Categories:** Agentic AI (3262), Artificial Intelligence (3241), Scala (3098).
- **Yoast:** title `%%title%%`, description = frontmatter `description` (156 chars), focus keyword `kafka`.
- **Kafka advisory rechecked 2026-12-01:** affected JDK table, AVX-512 VBMI condition, components, workaround flag and Java 8/11 statement match the text. No update after 19 November.
- **Preview (logged in):** https://scalac.io/?p=34309&preview=true

## Open before publishing
- Sync the WordPress draft body with the current `SIGNAL_November_2026.md`: remove the Akka Runtime 1.7.6 blurb and reference, then verify the saved preview.
- Cover subtitle reads "What matters in **the** distributed systems" (same as the #7 banner). Kept unchanged as supplied.
- Kafka/JDK illustration shows a Kafka-like logo on the cabinet door, which the prompt excluded.
- Publish date/time, then Publish.
