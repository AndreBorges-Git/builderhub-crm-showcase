# Builder Hub CRM

![Status](https://img.shields.io/badge/status-pilot-yellow) ![Stack](https://img.shields.io/badge/stack-React%20%C2%B7%20TypeScript%20%C2%B7%20Postgres-blue) ![Channels](https://img.shields.io/badge/channels-WhatsApp%20%C2%B7%20email%20%C2%B7%20SMS-25D366) ![Code](https://img.shields.io/badge/source-private-lightgrey)

A mobile-first CRM for clinics and small service businesses. It keeps every customer, appointment and conversation in one place and brings customers back with automatic journeys on WhatsApp, email and SMS.

![CRM landing page](screenshots/crm-landing.jpg)

> This is a public showcase: product, architecture and decisions. The source code is private and available on request.

## Contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [Screens](#screens)
- [Architecture](#architecture)
- [Agents and automations](#agents-and-automations)
- [Key decisions](#key-decisions)
- [Stack](#stack)

## The problem

Small clinics and service businesses lose customers quietly: nobody reminds them of the next visit, nobody notices who stopped coming, and WhatsApp conversations live on one person's phone. Big CRMs are built for sales teams, not for a reception desk on a phone.

## What it does

| Area | Features |
| --- | --- |
| Today | What needs attention now: appointments, replies waiting, customers to call |
| Customers | Profile, history, tags, segments and consent |
| Calendar | Appointments with status and reminders |
| Inbox | WhatsApp conversations shared by the team, with alerts when a customer is waiting |
| Journeys | Visual automations triggered by events: new customer, appointment, birthday, time to come back, inactive customer |
| Ready-made automations | Welcome, reminder, thank-you with NPS, time to come back, inactive customer, birthday |
| Campaigns | Audience by segment, approved message templates, cost estimate before sending |
| Sales panel | Revenue, retention and AI suggestions built from aggregated numbers |
| Team | Admin and collaborator roles, invites |
| Privacy | Consent and opt-out respected in every send |

## Screens

Sample data only.

| Today | Inbox |
| --- | --- |
| ![Today](screenshots/crm-today.jpg) | ![Inbox](screenshots/crm-inbox.jpg) |
| **Campaign audience** | **Sales dashboard** |
| ![Campaign audience](screenshots/crm-campaign-audience.jpg) | ![Sales dashboard](screenshots/crm-sales-dashboard.jpg) |
| **New appointment** | **On the phone** |
| ![New appointment](screenshots/crm-new-appointment.jpg) | ![Mobile](screenshots/crm-mobile.jpg) |

## Architecture

```mermaid
flowchart LR
  U[Team on phone or desktop] --> S[Server functions]
  S --> DB[(Postgres<br/>row-level security)]
  SCH[Database scheduler] --> J[Journey engine]
  J --> DB
  J --> Q[Message queue]
  Q --> N[Automation layer<br/>n8n]
  N --> WA[WhatsApp Business API]
  N --> MAIL[Email]
  WA -- replies and statuses --> N --> S
  S --> AI[AI relay<br/>aggregated numbers only]
```

- **Every company is a tenant.** Row-level security on every table, by company membership.
- **Sending goes through a queue.** The CRM decides what to send and writes it to a queue; the automation layer delivers it and reports back. A failure never sends twice.
- **Simulated mode by default.** A company without a real connection sees messages simulated, never sent by mistake.

## Agents and automations

| Agent or routine | What it does |
| --- | --- |
| Journey engine | Enrolls customers on events and moves them through each step of a journey |
| Ready-made automations | Six common journeys that share one protection layer (consent, quiet hours, frequency) |
| Inactive-customer sweep | Once a day, finds who stopped coming and starts the right journey |
| Retention routines | Daily routines for returns, birthdays and follow-ups |
| WhatsApp queue worker | Delivers queued messages through the official API and records the result |
| Inbound processor | Stores replies and statuses, and holds what needs a person |
| New-message alert | Emails the team when a customer is waiting for an answer |
| Event lead intake | Turns event sign-ups into leads and starts a journey |
| Sales suggestions (AI) | Reads only aggregated numbers and suggests actions for the period |

## Key decisions

| # | Decision | Why |
| --- | --- | --- |
| 1 | Real WhatsApp sends go through a database queue delivered by n8n | Retries are safe and every message is traceable |
| 2 | Real sending depends only on the company's own connection | No company can send through another one's number |
| 3 | Consent and opt-out checked at every layer, and only the customer can give consent | Compliance with LGPD and Meta rules |
| 4 | Tenancy by company membership with row-level security | Data isolation that does not depend on the screens |
| 5 | Roles enforced in the database, invites stored as hashes | A leaked invite link is useless |
| 6 | Journey engine in the database scheduler | Fast, close to the data, no extra service |
| 7 | One protection function for all ready-made automations | Same rules everywhere |
| 8 | Connectors fall back to simulated mode | A missing setup never becomes a wrong send |
| 9 | AI sees only aggregated numbers | No customer data goes to a model |
| 10 | Team alerts by email only | Internal alerts never compete with customer messages |

## Stack

React, TypeScript, TanStack Start, Tailwind, Postgres (Supabase) with row-level security, database scheduler, n8n, WhatsApp Business Cloud API, Claude models. Built with Lovable and Claude.

---

Part of [Builder Hub](https://github.com/AndreBorges-Git/builder-hub) · All rights reserved
