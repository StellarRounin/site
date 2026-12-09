---
title: "News Publishing Automation"
date: 2026-12-08T17:00:00-06:00
description: "An n8n-based pipeline connecting content processing, SEO validation, WordPress publishing and social media integrations."
tags:
  - n8n
  - PostgreSQL
  - Automation
  - REST APIs
  - WordPress
  - OAuth
  - AI
status: "Active"
---

# News Publishing Automation

## Overview

This project automates parts of a news publishing workflow using n8n. Instead of manually moving content between tools, the pipeline collects articles, extracts and normalizes their content, validates the generated publishing payload and sends it to WordPress. Separate workflows handle distribution to social platforms.

A key part of the project is making the automation observable and recoverable when something goes wrong. The workflow is not just a chain of AI prompts: it also includes validation, database queries, HTTP requests and error handling.

## Why I built it

Publishing content involves many repetitive steps: retrieving articles, preparing metadata and images, checking formatting, uploading content and distributing it. I wanted to reduce that manual work while keeping enough control to identify bad outputs and failed publishing attempts.

## Architecture

![News automation logical flow](news-automation-architecture.svg)

The workflow is divided into stages:

| Stage | Responsibility |
| --- | --- |
| Ingestion | Retrieve source articles and normalize incoming data. |
| Extraction | Extract article text and candidate images. |
| Processing | Use AI-assisted editing to prepare structured article content, with the original source as context. |
| Validation | Check required fields, SEO rules and focus keyword reuse; route correctable issues through a repair step. |
| Publishing | Upload media and create posts using the WordPress REST API. |
| Distribution | Send prepared payloads to separate social publishing workflows. |
| Persistence | Use PostgreSQL to store configuration, account mappings and publishing records. |

The integrations use authenticated webhooks and client-specific configuration rather than embedding one client's credentials throughout the pipeline. Instagram and Threads publishing have been tested; other social integrations are being developed or validated separately.

I use AI for processing and editing, not as the source of truth. The original article remains the reference, and validation rules are intended to catch structural and SEO issues without inventing facts. Automated validation is not a substitute for editorial judgment.

## What I learned

- A workflow needs explicit contracts between nodes; a missing field can break steps far downstream.
- OAuth token lifecycles and platform-specific APIs make social integrations more complex than sending a single HTTP request.
- Separating publishing logic from client configuration makes integrations easier to reuse.
- AI output needs deterministic checks, bounded repair attempts and clear handling of failure cases.
- Keeping an audit trail helps distinguish source extraction errors, validation failures and API errors.
