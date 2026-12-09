---
title: "Ensuring Event Consistency with the Transactional Outbox Pattern in Go"
date: 2026-12-09
description: "Work Sample & Reflection: Separating coupled domain events and propagating a shared MySQL transaction (tx) across service layers."
aliases:
  - /posts/lazyload/
  - /posts/engineering/migrate-go-php/
categories: ["Backend"]
tags: ["Go", "MySQL", "Kafka", "Distributed Systems"]
series: ["Wattpad Software Engineering Intern"]
series_weight: 30

---

## Architecture Overview

Previously, two unrelated domain events were coupled together, and the outbox insert created its own separate transaction instead of sharing the outer business transaction. Separating the flows allowed the MySQL-backed event to commit atomically inside a single transaction (`tx`) before the binlog relay published it to Kafka:

{{< mermaid align="center" >}}
flowchart LR
    subgraph Service ["Go Social Service (Single MySQL Transaction: tx)"]
        direction TB
        A[Outer Business Layer] -->|1. Write Business State| DB[(MySQL Business Table)]
        A -->|2. Pass tx Down Layers| B[Inner Event Publisher]
        B -->|3. Write Outbox Record| OB[(MySQL Outbox Table)]
    end
    DB & OB -->|Atomic Commit / Rollback| BL[MySQL Binlog / Outbox Relay]
    BL -->|Publishes Event| K[(Kafka Topic)]
{{< /mermaid >}}

---

## Situation & Task

* **Context & Goal:** In our Go social service, two different domain events—comment updates & user sentiment updates—were previously mixed together in the same emission path. 
* **My Role:** Working on the social backend, my task was to decouple the two events and refactor the sentiment-update path so that both the business write and the outbox event insert are done inside one shared MySQL transaction.
* **Why It Mattered:** Without sharing a transaction, the service could commit the business change to MySQL and then fail while writing the outbox record (or vice versa), leaving downstream Kafka consumers out of sync with the database.

---

## Development Details & Outcome

1. **Investigating & Database Boundaries:**
   * I traced where the domain events were emitted, confirming how the outbox table worked: writing an event record to the MySQL outbox table allowed a downstream binlog relay (Change Data Capture) to pick up committed rows and publish them to **Kafka**.
   * I verified that the comment flow wrote business logic to **DynamoDB** while the event outbox lived in **MySQL**, the two used different databases and couldn't share a single atomic transaction. The sentiment-update flow wrote both its business state and its outbox event to MySQL, making it eligible for the **Transactional Outbox** pattern.
   * I separated the comment event emission from the sentiment-update event emission.
2. **Propagating the Shared MySQL Transaction (`tx`) Across Layers:**
   * I found that the outer business logic opened a MySQL transaction (`tx`) to record the sentiment state, while the inner event-publishing helper opened a **second, separate transaction** to write the outbox row.
   * I refactored the intermediate function signatures across several call layers to accept the caller's `tx` object as a parameter and pass it down to the outbox layer, removing the separate transaction creation so both writes committed or rolled back together.

```go {title="transactional-outbox-demo.go"}

func handleSentimentChange(ctx context.Context, db *sql.DB, event SentimentEvent) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	// Rolls back automatically on any early error return; no-op after Commit().
	defer tx.Rollback()

	// 1. Write business state change inside tx
	if _, err := tx.ExecContext(ctx, "UPDATE sentiment_state SET ... WHERE id = ?", event.ID); err != nil {
		return err
	}

	// 2. Pass the same tx down to write the outbox record atomically
	if err := produceOutboxEvent(ctx, tx, event); err != nil {
		return err
	}

	// 3. Commit both writes together (picked up asynchronously via MySQL binlog relay)
	return tx.Commit()
}

func produceOutboxEvent(ctx context.Context, tx *sql.Tx, event SentimentEvent) error {
	_, err := tx.ExecContext(ctx, "INSERT INTO outbox_events (topic, payload) VALUES (?, ?)", event.Topic, event.Payload)
	return err
}
```
3. **Verification:**
   * Updated unit tests and mocks.
   * After merging and deploying, I tested sentiment updates using my test account and verified that downstream notifications triggered normally.
* **Outcome:** The two domain events are cleanly decoupled in production, and sentiment-change business writes and outbox event emissions now succeed or fail atomically within a single MySQL transaction.

---

## Reflection

* **What I Learned:** I gained a practical understanding of how the **Transactional Outbox** pattern solves dual-write consistency problems between MySQL and Kafka—and why cross-database writes cannot share a single SQL transaction.
<!-- * **What I Would Do Differently Next Time:** Passing a `tx` parameter manually through multiple intermediate function signatures worked cleanly here, though in a larger codebase I would look into patterns like storing transaction handles in `context.Context` or using a unit-of-work wrapper to reduce boilerplate signature changes across middle layers. -->
* **Connection to Career Goals:** Strengthened core backend skills in relational database transactions, outbox reliability, and layered Go service design.