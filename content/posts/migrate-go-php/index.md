---
title: "Migrate notification delivery to Go from legacy PHP code"
date: 2026-11-15T15:00:00+06:00
description: "Implemented domain events handler for Kafka events in Go, cleanup PHP grpc calls, used Datadog metrics to monitor deployment."
aliases:
  - /posts/lazyload/
  - /posts/engineering/migrate-go-php/
categories: ["Backend"]
tags: ["Go", "PHP", "Kafka", "Datadog"]
series: ["Wattpad industry experience"]
series_weight: 30
---

## Visual Architecture Overview

To decouple notification dispatch from the legacy PHP monolith without disrupting active users, I implemented an asynchronous Go consumer and executed a phased, user-gated cutover monitored through Datadog:

{{< mermaid align="center" >}}
flowchart LR
    subgraph Before ["Legacy Flow (Removed)"]
        direction LR
        P1[PHP Monolith] -->|Synchronous gRPC Call| N1[Go Notification Service]
    end
    subgraph After ["New Event-Driven Flow"]
        direction LR
        P2[PHP Monolith] -->|Publishes Domain Event| K[(Kafka Topic)]
        K -->|Consumes Event| N2[Go Notification Service]
        N2 -->|Auth & Template Rendering| D[User Feed]
        N2 -->|Emits Metrics| M[Datadog]
    end
{{< /mermaid >}}

---

## Situation & Task (Context and Role)

* **Context & Goal:** As part of a broader backend modernization effort during my Software Engineering Internship at Wattpad, core product workflows were transitioning from a legacy PHP monolith to dedicated Go services. While another team had previously introduced domain event publishing for user list/collection updates, the actual notification dispatch still ran synchronously inside background jobs in the PHP codebase.
* **Timeline & Role:** Working independently on a sprint ticket with code reviews from senior engineers, my task was to migrate this notification flow into our Go notification service, verify parity with legacy business rules, and decommission the old PHP execution path with zero user-facing disruption.
* **Key Constraints:** The migration needed to preserve exact template substitution formatting, enforce existing authorization and self-notification rules, and roll out safely in production without sending duplicate alerts to millions of users.

---

## Action & Development Details

1. **Tracing the Legacy PHP Workflow & Business Rules:**
   * I traced the full flow across multiple repositories and languages—from reading list creation in PHP, to how the background job published the domain event and called the notification service over **gRPC**, to how the feed body was rendered using our template substitution format.
   * While auditing the legacy code, I found an authorization check and an older rate-limiting check. After confirming with my team that the rate limit was no longer needed, I dropped it instead of carrying over dead logic.
2. **Schema Mapping & Go Kafka Consumer Implementation:**
   * I inspected the domain event's **Protobuf** definitions (`.proto` and generated `.pb.go` files) to extract the list owner, the stories in the list, and each story's author.
   * Following the existing pattern in the Go repository, I implemented a new Kafka topic handler and registered it in `main.go` using **`uber/fx`** annotations.
   * Inside the handler, I added logic to loop through target authors, skip self-notifications (when the list owner is the story's author), call the authorization client with the existing rule, and format the template substitution variables to match the legacy PHP output.
3. **Unit Testing, Observability & Safe Production Cutover:**
   * I wrote interface-driven unit tests in Go using **`mockgen`** to mock downstream service and authorization clients.
   * I added **Datadog** metrics inside the handler to track consumed events, and merged the rollout across several small PRs—checking Datadog dashboards after every change to verify nothing broke.
   * First, I deployed the consumer behind a **test-user gate**. Once Datadog and my test account confirmed that both the new Go consumer and old PHP gRPC path fired as expected for my test user, I removed the gate and deleted the legacy PHP gRPC dispatch code.

---

## Outcome & Impact

* **Completed & Deployed:** The Go service now processes reading-list notifications asynchronously from Kafka in production, and the redundant synchronous gRPC call in the PHP monolith has been removed with zero user-facing issues.

---

## Reflection & Career Connection

* **What I Learned:** This ticket taught me how to trace an entire feature end-to-end across separate repositories, languages, and services (PHP, Protobuf schemas, Kafka, and Go) before writing code, so I could capture every small business rule accurately. I also learned how to safely retire legacy production code through incremental PRs and continuous **Datadog** metric checks after each deploy.
* **What I Would Do Differently Next Time:**
  Instead of relying only on a single test-user gate before opening traffic to 100% of users, I would look into using a **canary rollout** to gradually shift production traffic and catch edge cases at small percentages first.
* **Connection to Career Goals:** Being able to navigate multi-repo backend architectures, work with Protobuf/Kafka contracts, and verify production changes with observability tools like Datadog gives me practical experience directly relevant to backend software engineering roles.