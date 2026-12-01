# SIGNAL #9 · November 2026

Standard monthly issue. Coverage window 1–30 November. Target publication in early December, exact date open.

## Editorial focus

Production distributed systems relevant to Scalac's backend engineering readers: event-driven services, Kafka and Akka, JVM operation, state, retries, reliability, and data streaming. An AI story earns space when it changes one of these engineering decisions. The implementation language need not be Scala.

## Lead candidates to research

- Reddit Engineering's November investigation of Kafka availability during rolling restarts on Kubernetes.
- The freshness of data an AI agent acts on: transactional database, Kafka projections, vector index and lakehouse replication.
- Akka workflow recovery and late results after a restart, provided the release notes or patches support a concrete failure account.

## Architecture debate candidates

- Which reads in an agent decision require current transactional state, and which tolerate a lagging projection?
- Can an existing backend call a durable service directly, or does the entire interaction need a workflow?

## From the Trenches candidates

- Reddit Engineering's Kafka rolling-restart investigation with measured availability and a documented mitigation.
- Investigate Akka's November persistence and workflow fixes. Establish whether the patch history supports a production story.

## Signals to look for

Check November release notes and engineering reports for Akka upgrade compatibility, LLM4S 1.0, JVM exposure in Kafka deployments, Kafka consumer recovery, and durable workflow replay. Each candidate needs a dated source and a concrete consequence for operators.

## Editorial constraints

The Akka webinar script describes a proposal. Confirm event status and a public link before including a listing. Check leads against issue #8 before selection.
