# November AI and distributed systems shortlist

Editorial criterion: a dated, verifiable change or production lesson about distributed backend systems Scalac's readers run. The implementation language does not decide eligibility. AI infrastructure for model providers needs a clear connection to application state, messaging, service failure, or backend operations.

## Excluded from the proposed issue

- Firepool concerns GPU pod startup, isolation and allocation for agent training and inference jobs. This is distributed infrastructure, but Scalac's documented work and SIGNAL's readership center on application backends, Kafka, Akka, JVM operations, and event-driven systems. The GPU scheduling lesson has no demonstrated transfer to a decision these readers make. Do not select it for Debate or Trenches.
- Cerebras disaggregated inference concerns hardware placement for prompt processing and token generation. Its connection to Scalac's backend delivery is similarly unestablished. Do not select it as the architecture debate.

## Earlier exploratory leads, retained for audit

- **Firepool · excluded, Nov 7.** Seconds of GPU work can require 20–35 seconds of pod startup even with a cached image. In a paired H200 benchmark warm reuse cut p90 startup from 59.1 to 3.5 seconds. In a sampled production peak, warm or standby capacity served 94.7% of 3,206 requests. [Paper](https://arxiv.org/abs/2611.10832)
- **Alternative lead · Anthropic Messages API · MATERIAL_UPDATE, November engineering report on September cutover.** Compare two implementations on shadow traffic when different generated text can be valid. The team instrumented checkpoints and reports roughly 70% lower CPU per request in the measured region. [Engineering report](https://www.anthropic.com/research/migrating-api-to-rust)
- **Disaggregated inference · excluded, Nov 17 production announcement.** AMD GPUs process the prompt and Cerebras CS-3 generates tokens. Cerebras reports 5x tokens per megawatt on its deployment. [Deployment](https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference)
- **Signal · Modelplane · NEW_THIS_MONTH, Nov 9 application.** Last30days surfaced a CNCF Sandbox application about serving inference across clusters. The application is the dated event. What should the routing layer do when capacity exists but model weights are cold? [Application](https://github.com/cncf/sandbox/issues/550)

Last30days returned six Hacker News stories and two GitHub items. Its web backend was unavailable. Firepool, Cerebras and Anthropic were verified independently through primary sources. This targeted pass is input for editorial selection.
