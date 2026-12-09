---
title: "Manufacturing Intelligence"
description: "Exploring manufacturing analytics, process automation and generative AI with Power BI and Power Automate."
date: 2026-12-08
draft: false
tags:
  - Power BI
  - Power Automate
  - Data Analytics
  - Artificial Intelligence
  - Microsoft Power Platform
demo: "https://app.powerbi.com/view?r=eyJrIjoiNjYzYjAxNzQtZjRiNS00YTEwLTk4NDEtYjg0MGZmZjVkNzMyIiwidCI6IjJmMjYyODllLTMyZjctNDM5My05ZDUwLTNiYTY1YjczZTc2YyJ9"
status: "Done"

---

## Overview

**Manufacturing Intelligence** is a small portfolio project I built to explore how data analytics and process automation can be used together in a manufacturing environment.

The project simulates a manufacturing plant with three production lines, using 90 days of synthetic data, 540 production records and 878 downtime events.

The idea is simple: monitor production performance, identify quality issues and give analysts a way to escalate incidents without leaving the report.

**[Explore the live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiNjYzYjAxNzQtZjRiNS00YTEwLTk4NDEtYjg0MGZmZjVkNzMyIiwidCI6IjJmMjYyODllLTMyZjctNDM5My05ZDUwLTNiYTY1YjczZTc2YyJ9)**

![Manufacturing Intelligence dashboard](public-dashboard.png)

## Why I built it

Most of my background is in software development. I've worked with applications, APIs and automation workflows, but business intelligence was an area I hadn't explored in much depth.

I wanted to get some hands-on experience with Power BI and the Microsoft Power Platform rather than just going through tutorials.

Manufacturing seemed like an interesting use case because the data has a clear purpose. A high defect rate or an unexpected increase in downtime isn't just another number on a dashboard. It's something that a team needs to investigate and act on.

I also wanted to explore how generative AI could support that process without replacing human judgment.

## Architecture

The project is divided into three main parts: data analytics, incident automation and AI-assisted investigation.

![Solution architecture](architecture.png)

### Tech stack

| Technology | Purpose |
|---|---|
| Power Query | Data extraction and transformation |
| Power BI | Data visualization and reporting |
| DAX | Business metrics and calculations |
| Power Automate | Incident escalation |
| SharePoint (Microsoft Lists) | Incident tracking |
| Gemini API | AI-assisted analysis |
| Outlook | Email notifications |

## Data analytics

I started by importing the datasets into Power Query, checking data types, validating column quality and preparing the tables for analysis.

From there, I built a relational data model using production records, downtime events, alerts and shared dimensions.

![Power BI data model](data-model.png)

I created DAX measures for several manufacturing KPIs, including:

- Total production
- Defect rate
- Defective units
- Overall Equipment Effectiveness (OEE)
- Downtime hours
- Estimated scrap costs

One thing I found particularly interesting was how easily an incorrect relationship can affect an entire report. At one point, all the production alerts appeared under an empty category because of an incorrect relationship.

### Key findings

When looking at the final 14 days of the dataset, one production line stood out.

| Metric | Result |
|---|---:|
| Total production | 80,322 units |
| Overall defect rate | 2.84% |
| Line A defect rate | 1.59% |
| Line B defect rate | 5.71% |
| Line C defect rate | 1.59% |
| Overall OEE | 73.71% |
| Total downtime | 65.73 hours |
| Detected alerts | 28 |

Line B had a defect rate more than three times higher than the other lines, exceeding the simulated quality threshold of 3%.

Interestingly, the overall defect rate remained below that threshold. Looking only at the global KPI would have hidden the problem.

This was a good example of why aggregate metrics don't always tell the whole story.

## From insights to action

I didn't want the project to end with a dashboard.

I added a second report page where an analyst can select a production alert and escalate it through Power Automate.

![Alert investigation](alert-investigation.png)

The workflow validates that exactly one incident has been selected, processes its information, creates a SharePoint record and sends an email notification.

![Power Automate workflow](power-automate.png)

This connects the analytical side of the project with an actual business process. Instead of manually copying information from a report into an email or incident management system, the analyst can trigger the workflow directly from Power BI.

## Adding generative AI

I originally planned to use Microsoft's AI Builder, but ran into licensing and capacity limitations.

Rather than dropping the feature, I integrated the Gemini API directly into Power Automate using an HTTP request.

The model receives the selected production incident and generates:

- A short incident summary.
- An explanation of its potential operational impact.
- Possible causes to investigate.
- Recommended investigation steps.

I initially received Markdown responses from the model, which looked pretty terrible inside HTML emails.

![Markdown in email](email-bad-formatting.png)

To fix this, I switched to structured JSON outputs and handled the HTML formatting separately in Power Automate.

![AI-assisted incident notification](outlook-notification.png)

The AI doesn't determine the root cause or make operational decisions. Its purpose is to help the person responsible for investigating the incident decide where to start.

## What I learned

The biggest takeaway from this project was that building a dashboard is only one part of solving a business problem.

I also gained practical experience with:

- Dimensional data modeling and relationship management.
- DAX measures and filter context.
- Manufacturing KPIs and their interpretation.
- Event-driven automation with Power Automate.
- Integrating external REST APIs into low-code workflows.
- Structured outputs from language models.
- Separating AI-generated content from presentation logic.

Coming from a software development background, I found quite a few familiar concepts in the Power Platform. The tools are different, but many of the underlying engineering principles remain the same.

## What's next

I'm keeping this project relatively small since its main purpose was learning.

If I were to develop it further, I would explore:

- Automatic incident escalation based on quality thresholds.
- Better error handling and fallback mechanisms for the AI service.
- Integration with enterprise databases and data platforms.
- Predictive maintenance using historical equipment data.
- More comprehensive automated testing.

For now, I'm happy with how the different components work together, especially considering that this was my first hands-on project combining Power BI and Power Automate.
