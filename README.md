# Attendance ETL Platform

A batch pipeline that collects monthly attendance data from 16 offices in 10 countries, around 18,000 records a month, and turns it into one dataset for executive Power BI reports. In production since November 2026. It replaced about 50 hours a month of manual collection and analysis.

**What this shows:** how I analyzed a manual business process, designed the architecture that replaced it, and ran AI-assisted development with guardrails that hold in production.

> This is an overview repository. The code is private: it runs on company data and refers to real people. Every example here is generalized.

**Contents:** [Problem](#the-problem) · [Process](#the-process) · [File routing](#how-a-file-is-routed) · [Identity and location](#who-and-where) · [Architecture](#architecture) · [Problems solved](#problems-i-had-to-solve) · [My role](#my-role)

## The problem

Every office runs its own access-control system and sends attendance in its own format: different vendors, layouts, languages, date formats and ways of naming a person. Someone had to collect these files every month, chase the offices that were late, clean each file by hand and match every row to an employee before any report could be built.

## The process

```mermaid
flowchart TB
    subgraph OFF["Offices"]
        SEND["Send an export"]
    end
    subgraph SCH["Scheduler, every 15 minutes"]
        FETCH["Fetch: mailbox and web portal"]
        REMIND["Check who is due a message<br/>on their local clock"]
    end
    subgraph PIPE["Pipeline"]
        PROC["Normalize and resolve"]
        MASTER[("Master dataset")]
        BOARD["Status board"]
        PUB["Publish the closed month"]
    end
    subgraph BI["Power BI service"]
        REFRESH["Reports refresh automatically"]
    end
    subgraph OWN["Process owner"]
        REVIEW["Decide exceptions:<br/>new format, unknown person,<br/>unmapped office"]
    end

    SEND --> FETCH --> PROC --> MASTER --> PUB --> REFRESH
    PROC --> BOARD --> REVIEW
    REVIEW -. "contract, dictionary, registry" .-> PROC
    REMIND -- "request, chase" --> SEND
    REMIND -- "digest" --> REVIEW
```

The reminder cycle for one office:

```mermaid
flowchart LR
    CLOSE["Period closes"] --> REQ["Request<br/>23:59 local, last day"]
    REQ --> Q1{"Data received?"}
    Q1 -- yes --> DONE["Nothing more is sent"]
    Q1 -- no --> CHASE["Chase with escalation<br/>09:00 local, 2nd working day"]
    CHASE --> Q2{"Data received?"}
    Q2 -- yes --> DONE
    Q2 -- no --> DIG["Digest to the owner<br/>one working day later"]
```

This is the monthly rhythm. A weekly rhythm, with two chases, is also supported.

## How a file is routed

```mermaid
flowchart TD
    F["Incoming file"] --> SEEN{"Same content<br/>already processed?"}
    SEEN -- yes --> SKIP["Skip"]
    SEEN -- no --> PRE{"Layout readable<br/>by column anchors?"}
    PRE -- no --> PP["Format-specific preprocessor"] --> MATCH
    PRE -- yes --> MATCH{"All anchors of a<br/>contract match?"}
    MATCH -- no --> DRAFT["Draft a contract<br/>for human review"]
    MATCH -- yes --> S1["1. Parse"] --> S2["2. Contract rules"] --> S3["3. Resolve identity"] --> S4["4. Resolve dates"] --> S5["5. Staging output"] --> LOC{"Office located?"}
    LOC -- no --> HOLD["Hold the file back"]
    LOC -- yes --> S6["6. Merge into master"]
```

Each of the 21 formats is a JSON contract, so a new format is normally configuration, not code; for an unknown file the pipeline drafts a contract from its structure for review. A preprocessor is written only for layouts that anchors cannot read: metadata rows, a days-across-columns matrix, mixed statuses, unusual encodings, PDF.

## Who and where

**Identity.** Access systems record a badge name, a login or an ID, in Latin or Cyrillic. A seven-level resolver tries sources from most to least reliable and stops at the first match. Every row keeps the name of the layer that resolved it and a confidence score.

```mermaid
flowchart TD
    IN["Name or login from the file"] --> G{"Guest?"}
    G -- yes --> GU["Guest"]
    G -- no --> A{"In identity dictionary,<br/>login active in HR?"}
    A -- yes --> OK["Employee"]
    A -- no --> B{"Exact match in HR?"}
    B -- yes --> OK
    B -- no --> C{"Known to the dictionary,<br/>not active in HR?"}
    C -- yes --> EXT["External or departed"]
    C -- no --> D{"Unambiguous fuzzy<br/>match in HR?"}
    D -- yes --> OK
    D -- no --> T{"Cyrillic?"}
    T -- "yes: transliterate and retry once" --> A
    T -- no --> U["Flag as unresolved<br/>for a human"]
```

**Location.** HR knows where a person lives, not which office they walked into, so location comes from the delivery:

```mermaid
flowchart LR
    R["Country and city<br/>in the file's own rows"] -- "absent" --> REG["Office registry:<br/>folder or file name"] -- "no match" --> HR["HR majority vote<br/>for the whole file"] -- "no answer" --> H["Hold the file back"]
```

## Architecture

Hexagonal (ports and adapters). Dependencies point inward only, and a test enforces it. 1,315 automated tests run in CI.

```mermaid
flowchart LR
    subgraph IN["Inbound adapters"]
        M["Outlook / IMAP"]
        W["Web portal (Playwright)"]
        FM["File formats"]
    end
    CLI["CLI"] --> APP["Application:<br/>orchestration"] --> DOM["Domain:<br/>rules, no transport I/O"]
    IN --> APP
    APP --> OUT
    subgraph OUT["Outbound adapters"]
        CSV["Master dataset"]
        XL["Power BI source workbook"]
        ML["Reminder mail"]
        DB["Status board"]
    end
```

- **Degrades instead of failing.** An unreachable HR database falls back to the last snapshot, then to an Excel export, with a warning each time.
- **Rebuildable.** The master holds live deliveries only: a re-sent export replaces the one it supersedes.
- **Observable.** A read-only health check, a status command and a two-page HTML board for every run.
- **Personal data stays outside.** Reference data is not in the repository; tests run on synthetic fixtures, including an end-to-end run of the whole pipeline.

## Problems I had to solve

| What went wrong or could | Why it mattered | Decision |
|---|---|---|
| A file was accepted because one column matched, and got another country's column names | Wrong data for about a month while every run reported success | All anchors must match. "No contract matched" is better than a partial match |
| A run with nothing new "closed" an old month and published it | Finished figures overwritten in the business workbook | A run that delivered nothing closes nothing |
| Offices span UTC+6 to UTC−6 and have different weekends | A request could arrive at dawn and be chased before the office had a working day | Each office has its own time zone and weekend |
| A change in how sent messages were recorded re-sent a month's request | Mail cannot be undone | State is saved after every message, old records stay readable, only one sending pass can run at a time |
| A person with a double surname was read as an outsider | A real employee disappeared from the report | Match the known leading words of a name; two looser rules were rejected after replaying them on real names |
| The test suite wrote into the real archive | Tests must never touch production | Only entry points load credentials; an architecture test enforces it |

## My role

I am the business process owner for office attendance reporting. I first ran the process by hand, studying how it really works and where it breaks. Once automation was approved, around July 2026, I designed and built this platform; it went into production in November 2026. I also built the executive Power BI reports on top of its data. It was handed over to the CTO organization in November 2026; I still advise on it.

It is built with AI under rules I set: the requirements, the architecture and the checks are mine. Managing that meant turning judgement into rules the AI cannot quietly skip:

| Concern | Control |
|---|---|
| Architecture erodes over many sessions | A binding decision record, checked by tests |
| Changes go straight to the main branch | A hook refuses code commits on main; merge and push need my approval |
| Knowledge is lost between sessions | A short project brief, step-by-step skills for recurring tasks, a known-issues log with the reasoning |
| Plausible but wrong results | Verification by real runs; a skill ends with a command that can fail |
| Personal data leaks | Data directories outside git, synthetic fixtures |

What I decide myself: the process model, what counts as a fact and what is only an explanation, which errors are acceptable (a held-back file) and which are not (a silently wrong office).

## Stack

Python · pandas · Playwright · Outlook / IMAP · SQL (HR database) · Excel · Power BI · pytest · Windows Task Scheduler
