---
title: "Auditing Push & Feed Notification Templates via gRPC"
date: 2026-10-13
description: "Document per-event notification templates, topics, substitution logic, and rendering source code."
categories:
  - "Backend"
series:
  - "Wattpad Software Engineering Internship"
tags: ["Go", "gRPC", "audit"]
---

## Situation & Task

* **Context & Goal:** Early in my internship, product and engineering needed a complete documentation of all push and in-app feed notification types across the platform (over 10 distinct notification flows) to plan a migration from legacy event-specific templates toward unified generic templates.
* **My Role:** Trace each notification type, verify live delivery behavior, and compile two structured audit spreadsheets (one for push, one for feed) for product planning.

---

## Development Details & Outcome

* **Codebase Tracing:** Mapped every push and feed notification type to its template ID, substitution variable format, and rendering code path, documenting direct links to the source code for each flow.
* **Live gRPC Verification:** Used local Go **gRPC** helper scripts (`push.go` and `feed.go`) along with dual test accounts to trigger notifications directly and verify which flows rendered properly versus which required multi-account interaction states.
* **Outcome:** Delivered two comprehensive push/feed template audit spreadsheets that gave product and engineering clear visibility into legacy vs. generic template usage for migration planning.

---

## Reflection

* **Takeaway:** Auditing every notification path upfront built a complete mental map of the notification platform, template manager, and gRPC test tooling—which directly accelerated all my later backend migration tickets.
* **Next Time:** Automate repetitive payload checks in a small test runner rather than manually triggering every notification variant one by one through local CLI scripts.
* **Career Relevance:** Strengthened my ability to navigate large, multi-service codebases quickly and translate implementation details into clear technical documentation for cross-functional teams.