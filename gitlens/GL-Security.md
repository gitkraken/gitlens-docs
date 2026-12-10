---
title: GitLens Security Information
description: "See what data GitLens collects, how it is encrypted and where it is stored, and how Business and Enterprise customers request the SOC 2 report."
post_date: "2023-11-07 15:55:05"
post_excerpt: "See what data GitLens collects, how it is encrypted and where it is stored, and how Business and Enterprise customers request the SOC 2 report."
product: GitLens
feature: Security
content_type: security
audience: developer
plan_required: [all]
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: cloud
status: GA
last_verified: 2025-08
llms_include: true
tags: [security, data-collection, encryption, storage, soc-2]
taxonomy:
    category: gitlens
last_updated: 2025-08

custom_fields:
    nav_category: "gl-security"
    nav_label: "Security"
    nav_order: 100
    nav_parent: ""
    page_type: "content"
    rank_math_description: "See what data GitLens collects, how it is encrypted and where it is stored, and how Business and Enterprise customers request the SOC 2 report."
---

<kbd>Last updated: August 2025</kbd>

## Data Collection and Storage

The table below outlines the types of data GitLens collects, how it is secured during transfer, where it is stored, and how it is protected at rest.

| Service         | Data Collected                                                                 | Secured in Transfer | Storage Location                        | Secured in Storage                                |
|-----------------|--------------------------------------------------------------------------------|---------------------|------------------------------------------|--------------------------------------------------|
| **Subscriptions** | Billing info: name, payment type (credit card, PayPal, ACH, etc.), last 4 digits of payment method, zip code, country, card type (Visa, Mastercard, etc.) | Encrypted with TLS  | MongoDB Atlas                            | Encrypted at rest (AES-256)                      |
| **Launchpad**     | URLs of issues and pull requests (for pin/snooze functionality only)          | Encrypted with TLS  | Postgres (RDS)                           | Encrypted at rest (AES-256)                      |
| **Cloud Patches** | Patch metadata (repo name/URL/provider/base branch, etc.) and patch content  | Encrypted with TLS  | Metadata in Postgres; patch content in AWS S3 | Metadata encrypted at rest (AES-256); patch content encrypted with SSE-S3 (AES-256) |
| **Cloud Workspaces** | Repository info: URL, provider, organization name, repository name         | Encrypted with TLS  | MongoDB Atlas                            | Encrypted at rest (AES-256)                      |

---

## SOC 2 Compliance

GitKraken and its tools, including GitLens, are **SOC 2 certified**.  
If you would like to request a copy of our SOC 2 report, please visit our [Trust Center](https://trust.gitkraken.com/) to begin the request process.  

Please note: an MNDA must be signed before we can provide a copy of the report.

> **Note:** SOC 2 reports are only available for **Business** and **Enterprise** customers.