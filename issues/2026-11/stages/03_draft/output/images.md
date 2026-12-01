# SIGNAL #9 · image direction and final prompts

## Visual reference: published SIGNAL #8

Inspected the [published issue](https://scalac.io/blog/the-signal-what-matters-in-distributed-systems-8/) and its actual [cover](https://scalac.io/wp-content/uploads/2026/11/the-signal-cover-oct-1230x486.png), [Debate illustration](https://scalac.io/wp-content/uploads/2026/11/signal-debate-1230x692.jpg), [Trenches illustration](https://scalac.io/wp-content/uploads/2026/11/signal-notes-trenches-1230x692.jpg), and [Binance illustration](https://scalac.io/wp-content/uploads/2026/11/signal-binance-1230x692.jpg). The published cover differs from its old draft prompt: it is a black typographic banner, while the story illustrations use warm paper and black marker drawing. Match what was published.

### Cover grammar

- Wide banner, approximately 1230 × 486 (2.53:1), with a flat black field.
- Large, low-contrast deep-red geometric rectangles cropped by the edges. They sit behind the type and give the banner depth without gradients.
- Centered editorial type: small red, widely spaced month and year; very large white, widely spaced uppercase `THE SIGNAL`; smaller red subtitle. The official Scalac mark sits low and to the right.
- No scene, diagram, characters or issue-story montage on the cover. Use the real Scalac logo asset in layout; do not ask a generator to invent or redraw it.

### Interior illustration grammar

- Wide 16:9 frame (the published images are 1230 × 692). Warm off-white paper with faint physical grain; near-black, thick, visibly uneven marker outlines. Short diagonal hatching gives boxes and ground weight. Minimal black stick figures and exaggerated physical props. Nothing glossy or geometrically perfect.
- One clear visual metaphor per image. Main action occupies the middle band and reads at thumbnail size. Generous empty paper above and below it.
- A large, hand-lettered **black uppercase observation at the top**, and a large **red uppercase consequence or twist at the bottom**. This two-line rhetoric is part of the series, not a caption added outside the image. Keep each line short and use only essential small labels inside the scene.
- Red (`#D7261E` or the published equivalent) marks the causal detail: a bad key, bug slips, a switch, or signed papers. Black carries everything else. No vendor logos, robot heads, UI dashboards, gradients, neon, 3D, stock imagery or generic circuit patterns.
- Check exact spelling after generation, especially small labels. If lettering is wrong, correct the image before publication. Keep the typography clear within the safe margins for web cropping.

## 0. Featured cover

**Prompt**

> Use case: ads-marketing. Asset type: featured image for SIGNAL #9 on the Scalac blog, wide banner in the precise visual grammar of the published October SIGNAL cover. Aspect ratio about 2.53:1. Flat near-black background. A few large flat deep-red rectangles crop into the frame from left, bottom and upper-right, with no gradients. Centered stack of sharply legible, widely tracked sans-serif uppercase typography. Top line in red, verbatim: `NOVEMBER 2026`. Main title in white, verbatim: `THE SIGNAL`. Subtitle in red, verbatim: `What matters in distributed systems`. Leave quiet space in the lower-right for the official Scalac logo to be placed from the real brand asset later; do not draw, imitate or invent a logo. Restrained composition, no illustration, icons, people, texture or extra text.

**Alt:** THE SIGNAL, November 2026. What matters in distributed systems.

## 1. Architecture Debate · agent data freshness

**Editorial idea:** A copied answer can be valid for an earlier moment and still be unsafe for the next action. This is a conceptual illustration, not a depiction of a documented production agent incident.

**Prompt**

> Use case: illustration-story. Asset type: 16:9 story illustration for SIGNAL #9, matching the three published interior illustrations of SIGNAL #8. Warm, faintly textured off-white paper; rough, thick black marker drawing with short hatching; simple solid-black stick figure; red as the only accent. Large hand-lettered black uppercase title across the top, verbatim: `THE DATABASE MOVED ON.` Large hand-lettered red uppercase line across the bottom, verbatim: `THE AGENT'S COPY DIDN'T.` In the middle, one left-to-right physical metaphor: a sturdy database cabinet on the left has a fresh receipt stamped `REFUNDED` in red; a narrow conveyor carrying that update is still travelling toward a copy tray on the right; beside the tray, a small black stick-figure agent reaches for an older receipt in the tray marked `OPEN`, beside a simple refund button. The new receipt has not reached the agent's tray. The contrast between committed state and delayed copy must read at thumbnail size. Only the two small in-scene labels `REFUNDED` and `OPEN`; no other words, logos, robot face, complex architecture diagram, gradients or photorealism. Keep safe margins around both headline lines.

**Alt:** A refund is already recorded in the database, but the agent reaches for an older copy before the update arrives.

## 2. Notes from the Trenches · Reddit's Kafka rolling restarts

**Editorial idea:** The hostname survived the restart, while a cached address still pointed to the old pod. Show that one failure path, not the full Kafka cluster or test method.

**Prompt**

> Use case: illustration-story. Asset type: 16:9 story illustration for SIGNAL #9, in the same hand-drawn style and composition as the published October SIGNAL interior images. Warm, faintly grainy off-white paper; rough thick black marker strokes, sparse diagonal hatching, one solid-black stick-figure operator, red as the only accent. Top black hand-lettered uppercase line, verbatim: `THE POD MOVED.` Bottom red hand-lettered uppercase line, verbatim: `THE CACHE DIDN'T.` In the middle, a broker box on the left sends a thick black connection line through a small cache box toward an empty dotted outline of the old pod; the final arrow stubbornly lands on a red `OLD IP` tag. To the right, a new pod stands intact and unconnected, with a small `NEW POD` label. The operator looks at the misdirected line. Small labels only: `BROKER`, `CACHE`, `OLD IP`, `NEW POD`. No charts, ISR counters, crowded cluster topology, vendor logos, gradients, photorealism or robots. Keep the action bold and readable at thumbnail size, with ample margin for the two headline lines.

**Alt:** During a Kafka roll, a broker still connects to the old pod IP while the replacement pod waits at a new address.

## 3. Signal Over Noise · Kafka/JDK CVE

**Editorial idea:** The urgent action is to inspect and update the JDK inside Kafka processes; a Kafka code upgrade does not fix a JDK vulnerability. Exposure also depends on the CPU, which the article explains.

**Prompt**

> Use case: illustration-story. Asset type: optional 16:9 SIGNAL #9 story illustration, visually identical in medium and layout to the published October SIGNAL interiors. Warm off-white grainy paper; thick imperfect black marker linework, short cross-hatching, one black stick-figure engineer, red as the only accent. Large black hand-lettered uppercase line at top, verbatim: `KAFKA ISN'T THE PATCH.` Large red hand-lettered uppercase line at bottom, verbatim: `CHECK THE JDK INSIDE.` Center: the engineer opens the front of one plain Kafka server cabinet. Inside is a small package labelled `AFFECTED JDK` with a single red crack, resting on a large processor chip labelled `AVX-512`. Show these two parts as the exposure condition; the cracked JDK package is the focal point. Only those two small in-scene labels. No false claim that every machine is exposed; no exploding server, exploit scene, vendor logo, coffee-cup logo, scary skull, gradients, glossy UI or dense architecture diagram. Wide safe margins for exact title and bottom line.

**Alt:** An engineer checks the JDK inside Kafka processes; the patch belongs to the Java runtime rather than Kafka code.

## Production checks

- Generate the cover and each story illustration as separate assets. Compare each draft side by side with the actual #8 images above, especially the typography, marker texture, visual density and red accent.
- Verify all text in the images exactly. Do not publish a misspelled headline or fabricated Scalac logo.
- Keep both main story images. The CVE image is optional if the blog layout becomes too image-heavy; the approved story order and copy do not depend on it.

## Generated assets · 1 December 2026

The built-in image generator produced four final project assets in `../../05_publish/output/images/`:

- `signal-09-cover.png` · 1620 × 640. User-supplied final cover copied byte-for-byte from `~/Downloads/THE SIGNAL (Wordpress) (4).png` on 1 December, replacing the generated version. The generated cover and its unbranded base are in `images/drafts/`.
- `signal-09-debate.png` · 1672 × 941.
- `signal-09-trenches.png` · 1672 × 941. A follow-up edit clarified the replacement pod; the initial version is in `images/drafts/`.
- `signal-09-kafka-jdk.png` · 1672 × 941, optional article image.

The generated story illustrations have been inspected for headline and label spelling. The cover is the user's supplied artwork, kept unchanged.
