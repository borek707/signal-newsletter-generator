# Notes from the Trenches candidates · SIGNAL #9

## 1. Reddit's Kafka cluster lost write availability during rolling restarts [preferred]

**November event:** Reddit Engineering published its production investigation Nov 4. After moving Kafka from EC2 to Kubernetes with Strimzi and KRaft, routine broker and controller rolls caused connectivity errors and growing consumer lag. The team found connections to obsolete pod IPs. `NEW_THIS_MONTH` for the disclosure. [Reddit Engineering investigation](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/one_more_nine_kafka_availability_during_rolling/)

**Hard evidence:** the team tested Kafka 4.0.0 with Strimzi 0.49.1, nine brokers and three controllers. They rolled brokers and controllers separately, 20 runs each, measuring partition-seconds below minimum ISR from the cluster metadata log. Disabling JVM DNS caching eliminated under-minimum-ISR episodes during broker rolls and reduced them during controller rolls. The authors call this a practical mitigation, not a complete root fix.

**Scalac reader decision:** when moving a JVM-based Kafka cluster to Kubernetes, test address changes during node rotation at every cache layer. Check advertised listeners, KRaft controller addresses and actual connection destinations. This is a documented production failure and a strong fit for Trenches.

## 2. Timed-out journal transaction could lose events

**November event:** Akka 26.11, published Nov 20, fixes a bug where an atomic write of several events with Akka Persistence DynamoDB could lose events after a timed-out transaction. `NEW_THIS_MONTH` for the fix. [Akka release notes](https://doc.akka.io/reference/release-notes/2026-11-20-akka-26.11-released.html)

**Reader lesson:** a timeout does not establish whether a transaction committed. Journal recovery and retry behavior need testing with a transaction that succeeds remotely after the client times out. Discuss the exact affected plugin and multi-event atomic write path. Akka does not disclose a customer outage or a known count of lost events.

**Before drafting:** inspect the linked DynamoDB issue or patch to establish affected versions, mechanism, and recommended upgrade. If the patch lacks enough detail for a production narrative, use this as a Signal instead.

## 3. Event consumer restarted from the wrong history

**November event:** Akka Runtime 1.7.6, Nov 10, fixed consumers and views initialized from a timestamp that had received an entity's full prior history. The same release corrected behavior after offsets were cleared. `NEW_THIS_MONTH`. [Runtime 1.7.6 notes](https://doc.akka.io/reference/release-notes/runtime/1.7.6.html)

**Reader lesson:** a projection rebuilt from a chosen timestamp must have defined initial state and offset semantics. A full history replay can change counts or re-trigger downstream work. The release note documents a defect, not a named customer incident.

## 4. Old model result disturbed a restarted agent

**November event:** Akka Runtime 1.7.7, Nov 20, fixed a late result of an earlier model call disturbing the current call after ledger write failure or restart. `NEW_THIS_MONTH`. [Runtime 1.7.7 notes](https://doc.akka.io/reference/release-notes/runtime/1.7.7.html)

**Reader lesson:** asynchronous model results need execution identity and a current-run check before applying them to durable agent state. Verify mechanism and whether the fix exposes enough detail for a full case study.
