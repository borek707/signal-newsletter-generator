# Architecture Debate candidates · SIGNAL #9

## 1. How fresh must an agent's data be before it acts? [preferred]

**November event:** Kai Waehner published a Kafka/database architecture analysis on Nov 13 and compared converged databases with replicated lakehouse platforms on Nov 27. Databricks announced expanded Genie access to lakehouse data, documents and tools on Nov 11. `NEW_THIS_MONTH` for the published debate. Some underlying products predate November.

**Side A:** transactional database is authoritative for operations such as a refund or booking. Kafka distributes committed changes to views and agents. This preserves existing service boundaries, at the cost of CDC, replication lag and more moving parts. [Kai on Kafka and database](https://www.kai-waehner.de/blog/2026/11/13/kafka-and-database-truth-for-ai-agents/)

**Side B:** a converged operational engine can keep rows, vectors and analytical representations in one transaction for reads that must match the latest write. A lakehouse platform can simplify synchronization for reads that tolerate lag, though that still involves two engines. [Kai's comparison](https://www.kai-waehner.de/blog/2026/11/27/converged-database-versus-lakehouse-platform-ai-agents/), [Databricks product position](https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work)

**Scalac reader decision:** inventory each agent read by maximum acceptable age. Keep financial state-changing actions behind the system of record. Document which projections and vector indexes may lag and how the agent checks freshness.

**Verification gap:** find a public benchmark or incident quantifying the effect of stale data on an agent action. The vendor positions and architecture argument alone are not production proof.

## 2. Durable service calls with or without a workflow? [reserve]

Temporal's Standalone Nexus Operations entered public preview Nov 1. An existing Java backend can call a durable service without creating a caller workflow. A workflow remains relevant when the full sequence and compensation require durable state. The public preview is a real platform change, but this needs an independent implementation or incident to sustain a full debate. [Temporal announcement](https://temporal.io/blog/standalone-nexus-operations)
