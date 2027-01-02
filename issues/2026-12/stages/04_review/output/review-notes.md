# SIGNAL #10 review notes · 2 January 2027

## Checks
- **Structure:** header, intro, Inside this issue (7 linked bullets), Debate, Trenches, 3 Signals, In the Know (3), Top Resources (2, allowed by `newsletter-structure.md`), footer, References. Order matches #9.
- **Deduplication:** no story repeats across Debate, Trenches, Signals or In the Know. The arXiv paper appears only in the Trenches text and the table of contents.
- **Freshness:**
  - Uber (MATERIAL_UPDATE, SREcon talk in October) is flagged in the text.
  - The California complaint (November) is one context sentence in Trenches.
  - IBM (ordering stopped 9 October) is in In the Know with its dates.
  - No BACKGROUND_ONLY item is presented as news.
- **Scalac angle:** Debate and Trenches both end with concrete steps.
- **Images:** `images.md` has Trenches and Debate prompts plus an optional cover. Each uses one metaphor and at most 3 labels.

## Fact fixes (draft to reviewed)
1. **Akka:** the draft said the licence ran out "for the 2.9 line". Wrong. Only 2.9.0 (23.10.2026) and 2.9.1 (18.12.2026) have converted. The v2.9.2 LICENSE says 27.02.2027 and v2.9.8 says 13.02.2028. The Today bullet, heading and Signal text are corrected.
2. **OpenAI controls:** the draft said "neither source publishes the new controls in detail", but the separate incident report was never read. OpenAI says its updated report describes the circumvented safeguards, so the text now says exactly that.
3. **Specular cost:** softened to "roughly $300 worth of tokens". Vanlightly wrote "roughly $300 equivalent in token spend on my subscription".
4. **Jira check repeated 2.1.2027:** `project=KAFKA AND text ~ "Specular"` returns 0 issues.
5. **Date rule:** removed "December paper". "18 December", "19 December" and "31 December" each appear once.

## Tone fixes (stop-slop pass)
- Intro meta-joiner ("The rest of the month's stories...") replaced with concrete content.
- "The pattern repeated elsewhere" became "The same route shows up on an HPC cluster".
- Inanimate agency removed ("a path ... did the rest").
- Vague declarative removed ("Pressure on the company is rising").
- Passive "they are covered" became "Uber tests them".
- Quotable closer on Netflix replaced with a direct instruction.
- Banned-word grep: "critical" remains as Specular's severity label. "every" remains only in the fixed footer.

## Open items
- **Publish date:** frontmatter says 2027-01-07 09:00. Confirm.
- **OpenAI incident report:** not read. If you want the safeguards named in Trenches, read it first.
- **California complaint:** the "more than 80" figure is confirmed through AP, Computerworld and Malwarebytes coverage of the complaint, not from the PDF directly.
- **Discord figures:** single source, self-reported. The text says so.
- **Cover:** optional. The Trenches image can serve as the featured image.
