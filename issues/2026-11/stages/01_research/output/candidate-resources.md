# Tutorial, article and repo of the month · SIGNAL #9

## Tutorial · Building a reliable AI agent with OSCAR

Published Nov 18. Loïc Ortola develops a Java customer-support agent that reads an order, calls Stripe, records status and waits for human approval in a durable Temporal workflow. It shows where retries, process restarts and external side effects enter the agent loop. The marketplace is a teaching example, so present it as a runnable architecture walkthrough rather than a production case study. The Temporal product perspective should be attributed. [Tutorial](https://temporal.io/blog/building-a-reliable-ai-agent-with-oscar)

## Article · Deterministic Simulation Testing

Published Nov 17. Unmesh Joshi uses Java and a quorum key-value store to show how simulated time, network and storage make distributed failures reproducible. This complements the selected Reddit Kafka incident: a roll that intermittently breaks availability is exactly the kind of fault sequence a team should learn to reproduce. The article explains a technique; it does not claim to reproduce Reddit's incident. [Article](https://martinfowler.com/articles/deterministic-simulation-testing.html)

## Repo · Tickloom

The Java library used in the article. Its testkit drives simulated network and storage failures with seeded execution. The public GitHub repository was updated Nov 4 and the Nov 17 article made it a timely pick. Feature it as an experimental tool to inspect and try, not as a mature drop-in test suite for an existing Kafka cluster. [Repository](https://github.com/unmeshjoshi/tickloom), [README](https://github.com/unmeshjoshi/tickloom/blob/main/README.md)

Editorial overlap: article and repo form one practical pair. Keep their two blurbs short and distinct: article explains the testing method; repo provides the code to explore it.
