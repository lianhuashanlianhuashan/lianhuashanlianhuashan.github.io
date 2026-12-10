---
title: "Building & Scheduling Writeathon Email Campaign via gRPC and AWS S3"
date: 2026-11-06
description: "Work Sample & Reflection: Partnering with Product Managers to build a responsive HTML email template and schedule a targeted campaign via gRPC and Kubernetes."
aliases:
  - /posts/lazyload/
  - /posts/engineering/migrate-go-php/
hero: images/writeathon_email1.PNG
heroAlt: "writeathon email screenshot"
categories: ["Backend"]
tags: ["Go", "gRPC", "AWS S3", "Kubernetes", "HTML"]
series: ["Wattpad Software Engineering Internship"]
series_weight: 30
---

<!-- ## Campaign Preview (Visual Artifact)

![November Writeathon Scheduled Email Preview](/images/posts/writeathon-email.png)

--- -->

## Situation & Task

* **Context & Goal:** Ahead of Wattpad's November Writeathon event, Product Managers needed a scheduled promotional email sent to a targeted creator audience in November.
* **Constraints & Role:** Working within a tight **two-week deadline** before launch, I collaborated directly with Product Managers over Slack to build the HTML email template, construct the Protobuf-defined **gRPC** notification request (delivery schedule, audience segment, and template ID), and schedule the campaign in production.

---

## Development Details & Outcome

1. **Iterative Email Templating & Figma Alignment:**
    * Initially, PMs explored reusing a legacy email layout with updated copy, so I built a prototype and sent test emails to their inboxes for review. After seeing the live email, the team pivoted to a custom **Figma** design.
    * I uploaded the Writeathon graphics to an **AWS S3** bucket and embedded the hosted S3 URLs—along with call-to-action `<a>` links—into the generated HTML template.
    * There was an issue that the header&footer's background color was inconsistent with the email body. I traced how our template engine renders emails and found that a shared wrapper injected a global header and footer around each template body. I debugged the inline HTML styling to unify the background and verified via test emails before getting final PM sign-off.
2. **Audience Resolution, gRPC Payload & Kubernetes Execution:**
   * Processed the data analysts' target user CSV through our internal audience tool (backed by **AWS S3**) to obtain an audience **UUID**.
   * Populated the Protobuf-generated Go structs (email template identifier, `Audience`, delivery schedule timestamp) in a Go client script (`email.go`).
   * Connected to the production cluster via AWS authentication and **`kubectl port-forward`** to tunnel directly to the Notification API pod, executing the **gRPC** call from my local machine to schedule the campaign and retrieve the confirmation notification ID.
* **Outcome:** The Writeathon email campaign was scheduled on time with PM-approved styling and delivered as planned.

---

## Reflection

* **Takeaway:** Learned how cross-functional product work actually runs—PMs validate live inbox renders rather than browser screenshots or code, and requirements often shift after the first prototype. Also gained hands-on experience inspecting template composition and running operational **gRPC** tasks via **`kubectl port-forward`**.
* **Next Time:** Clarify whether a custom Figma layout is planned *before* spending time adapting a legacy template, and inspect shared header/footer wrapper styles upfront to avoid CSS background mismatches.
* **Career Relevance:** Strengthened both technical execution (**Go**, **gRPC/Protobuf**, **AWS S3**, **Kubernetes**) and cross-functional communication under tight production deadlines.