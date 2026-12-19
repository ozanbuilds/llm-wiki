---
title: {{title}}
date: {{date}}
tags:
  - type/entity
  - status/wip
  - client/<slug>
source: human
engagement_status: active
rung:
started:
---

<!--
CLIENT PAGE — the hub for one client engagement. See Workflow 8 in CLAUDE.md.

Frontmatter:
  engagement_status : active | paused | dormant | completed | prospect
  rung              : optional — the step of your engagement ladder, if you use one (e.g. audit · pilot · build)
  started           : YYYY-MM (when the engagement began)

Commercial rule: engagement STATE lives here; MONEY does not. No rates, retainer
values, or invoice figures — those stay in your accounting or task system.

VOLUNTEER VARIANT: swap the Overview row labels to **Project** / **Type**: Volunteering /
**Mission**, use a `volunteer/<slug>` tag, and reword the Engagement section around
budget constraints and low-maintenance hosting rather than billing.
-->

## Overview

| | |
|---|---|
| **Client** | |
| **Location** | |
| **Industry** | |
| **Website** | |
| **Tag** | `#client/<slug>` |
| **Project folder** | |

## Engagement

| | |
|---|---|
| **Status** | |
| **Rung** | *(optional: the step of your engagement ladder)* |
| **Started** | |
| **Billing model** | *(monthly / fixed-price / project — the shape, not the number)* |

**In scope**

*(what the engagement covers)*

**Explicitly out of scope**

*(the boundary — write this down before it is tested, not after)*

**Change policy**

*(how change requests are handled: what's included, what gets quoted first, turnaround)*

## Stack

| | |
|---|---|
| **Framework** | |
| **Database** | |
| **Auth** | |
| **Hosting** | |

## Testing

*(link the client-specific plan if one exists — a universal method page instantiated as `<Method> - <Client>`)*

## Key Decisions

Architectural and product calls made during the engagement.

| Date | Decision | Why | Link |
|---|---|---|---|
| | | | |

## Gotchas & Lessons

Things that went wrong, took longer than expected, or surprised you. Each entry names the concept page the general lesson was promoted into — the client-specific detail stays here, the reusable rule goes to `Atlas 🧠/`.

- *(e.g. **Short title.** What happened, specific to this client. → link the concept page the general lesson was promoted into)*

## Deliverables

Docs produced for this engagement live in `Outputs/Clients/<Client>/`.

- *(link each)*

## Contacts

*(key people on the client side — roles, and who decides what)*

## Active Work

For active tasks and timelines → your task system (e.g. Notion)

## My Take

> What has this client taught you? What would you do differently? What patterns from this project are worth capturing for future clients? Tag specific insights with `#client/<slug>`.
> **This section is always yours — the LLM never writes here.**
