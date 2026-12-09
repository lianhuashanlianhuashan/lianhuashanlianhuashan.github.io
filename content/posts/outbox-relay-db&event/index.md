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

```mermaid
flowchart LR
    subgraph Service ["Go Social Service (Single MySQL Transaction: tx)"]
        direction TB
        A[Outer Business Layer] -->|1. Write Business State| DB[(MySQL Business Table)]
        A -->|2. Pass tx Down Layers| B[Inner Event Publisher]
        B -->|3. Write Outbox Record| OB[(MySQL Outbox Table)]
    end
    DB & OB -->|Atomic Commit / Rollback| BL[MySQL Binlog / Outbox Relay]
    BL -->|Publishes Event| K[(Kafka Topic)]
```

---

## Situation & Task

* **Context & Goal:** In our Go social service, two distinct domain events—comment updates and user sentiment/reaction updates—were previously bundled together in the same emission path. Because the comment flow wrote business data to **DynamoDB** while the event outbox lived in **MySQL**, the two writes spanned different databases and could not share a single atomic transaction. Meanwhile, the sentiment-update flow wrote both its business state and its outbox event to **MySQL**, making it eligible for the **Transactional Outbox** pattern.
* **My Role:** Working from an engineering ticket on the social backend, my task was to decouple the two domain events and refactor the sentiment-update path so that both the business database write and the outbox event insert executed inside a single shared MySQL transaction.
* **Why It Mattered:** Without sharing a transaction, the service could commit the business change to MySQL and then fail while writing the outbox record (or vice versa), leaving downstream Kafka consumers out of sync with the database.

---

## Development Details & Outcome

1. **Auditing the Coupled Event Flow & Database Boundaries:**
   * I traced where the domain events were constructed and persisted, confirming how the outbox table worked: writing an event record to the MySQL outbox table allowed a downstream binlog relay (Change Data Capture) to pick up committed rows and publish them to **Kafka**.
   * I separated the comment event emission from the sentiment-update event emission so each could evolve independently according to its underlying database constraints.
2. **Propagating the Shared MySQL Transaction (`tx`) Across Layers:**
   * Inspecting the existing Go code, I found that the outer business logic opened a MySQL transaction (`tx`) to persist the sentiment state, while the inner event-publishing helper opened a **second, independent transaction** to write the outbox row—defeating atomicity.
   * I refactored the intermediate function signatures across several call layers to accept the caller's `tx` object as a parameter and pass it down to the outbox repository layer, removing the inner transaction creation so both writes committed or rolled back together.
3. **Verification:**
   * Updated unit tests to verify transaction propagation across the refactored layers.
   * After merging and deploying, I tested sentiment updates using my test account and verified that downstream notifications triggered normally with consistent state.
* **Outcome:** The two domain events are cleanly decoupled in production, and sentiment-change business writes and outbox event emissions now succeed or fail atomically within a single MySQL transaction.

---

## Reflection

* **What I Learned:** I gained a practical understanding of how the **Transactional Outbox** pattern solves dual-write consistency problems between a relational database and a message broker like Kafka—and why cross-database writes (such as DynamoDB + MySQL) cannot share a single ACID transaction. On the Go side, I reinforced how explicit `tx` propagation across layered architectures keeps transaction boundaries clear.
* **What I Would Do Differently Next Time:** Passing a `tx` parameter manually through multiple intermediate function signatures worked cleanly here, though in a larger codebase I would look into patterns like storing transaction handles in `context.Context` or using a unit-of-work wrapper to reduce boilerplate signature changes across middle layers.
* **Connection to Career Goals:** Working directly with transactional consistency, relational databases, and event-driven messaging gives me foundational backend engineering skills for building reliable data-intensive services.