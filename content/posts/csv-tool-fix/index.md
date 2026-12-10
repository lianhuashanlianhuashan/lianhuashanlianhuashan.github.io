---
title: "Fixing Error Handling & Dynamic File Limits in an Internal CSV Upload Tool"
date: 2026-12-09
description: "Debugging an HTTP 200 status-code regression, deduplicating S3 upload error checks, and replacing a hardcoded file-size limit with ini_get() in PHP."
categories:
  - "Backend"
series:
  - "Wattpad Software Engineering Internship"
tags: ["PHP", "AWS S3"]
---

## Code Fix Overview

Restoring the `200` success guard and reading `upload_max_filesize` dynamically from `php.ini` instead of hardcoding a stale limit:

```php
function validateResponseCode(int $code, string $caller): ?string {
    switch ($code) {
        case 200:
            return;
        case 400:
            throw new Exception("$caller : $code bad request");
        case 403:
            throw new Exception("$caller : $code no permission");
        default:
            throw new Exception("$caller : $code something unexpected happened");

    }
}

// Replaced hardcoded "1.2 MB" message with the actual php.ini limit (2M)
if (\$_FILES['csv']['error'] === UPLOAD_ERR_INI_SIZE) {
    $errorMsg = "File exceeds the maximum allowed size of {\$maxSize}." . ini_get('upload_max_filesize');
}
```

---

## Situation & Task

* **Context & Goal:** An internal PHP self-serve tool allowed the marketing team to upload analyst audience CSVs to **AWS S3** and generate a target audience **UUID** for campaign scheduling. A previous PR adding descriptive HTTP error messages had broken the tool and been reverted.
* **My Role:** As an early onboarding ticket, my task was to find why the reverted PR broke uploads, re-implement clear error messages safely, and verify the fix in production.

---

## Development Details & Outcome

* **Root-Cause Debugging:** Diffing the reverted PR showed the author had accidentally deleted the `statusCode !== 200` check—causing every successful `200` response to fall into the error path.
* **Refactoring & Dynamic Config:** Because the tool performed two sequential **AWS S3** operations (uploading the CSV and retrieving its URL), I extracted a shared helper function to validate HTTP status codes across both steps. I also noticed a hardcoded `"1.2 MB"` error string on PHP's `UPLOAD_ERR_INI_SIZE` check even though a 1.6 MB test file succeeded; I replaced it with `ini_get('upload_max_filesize')` so the message dynamically reflected the actual `2M` server config.
* **Verification & Outcome:** Tested safely behind a user-ID gate before opening it to all internal users. The tool has run reliably in production since—including when I later used it myself to generate the audience UUID for the November Writeathon email campaign.

---

## Reflection

* **Takeaway:** Learned to always inspect diffs of reverted PRs for missing happy-path guards (`200 OK`) and avoid trusting hardcoded magic numbers over runtime configuration (`ini_get`).
* **Next Time:** Add automated unit tests around status-code boundary cases (`200` vs. `4xx`/`5xx`) in legacy PHP scripts so regressions are caught before merge.
* **Career Relevance:** Reinforced practical debugging habits and reading/refactoring mixed PHP/HTML legacy codebases safely.