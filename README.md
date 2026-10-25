# Attendance ETL Platform

A batch pipeline that turns office access-control exports from 18 offices in 11 countries into one consolidated dataset for executive Power BI reports. In production since 2025. It replaced a manual monthly process: reporting time went from about 6 hours to 15 minutes.

> **This is an overview repository.** The code is private: it runs on company data and holds references to real people. This page describes what the system does and how it is built.

## The problem

Every office runs its own access-control system and sends attendance in its own format: different vendors, layouts, languages, date formats and ways of naming a person. Someone had to collect these files every month, chase the offices that were late, clean each file by hand and match every row to an employee before any report could be built.

## What it does

- **Collects the files on its own.** It picks up attachments from a mailbox and downloads reports from a web-based time-attendance portal that has no API, driving a real browser with Playwright. Both run every 15 minutes on a schedule. A file it has already seen, by content hash, is skipped.
- **Reads any format through contracts, not code.** Each source format is described in a JSON contract. A new office means a new contract file, not a code change. When a file matches no contract, the pipeline drafts one automatically for review.
- **Resolves identities.** Rows from access systems carry badge names, logins or IDs in different forms. A resolver matches them against live HR data, falls back to a snapshot when the HR database is unreachable, and learns from proven matches.
- **Chases missing data.** On the day a period closes it sends a request to every office, then reminders to those still missing (counted in business days, never on a weekend), with escalation in copy, then a digest to the owner. Weekly and monthly rhythms are both supported.
- **Publishes a clean master.** The consolidated dataset is rebuilt from live deliveries only: a re-sent export replaces the one it supersedes. A closed month is published into the workbook the Power BI reports read.
- **Tells you its state.** `--health` checks whether the installation can do its job right now, `--status` shows what arrived, what is missing and whom to chase, and every run writes a local two-page HTML board with a filterable run log.

## How it is built

- **Python, hexagonal architecture.** Dependencies point inward: domain rules with no I/O, an application layer for orchestration, adapters for mail, browser, HR, file formats and outputs.
- **Six fixed steps per file:** Parse, Middleware, Login Resolver, Date Resolver, Output, Master. No branching per office.
- **Degrades instead of failing.** An unreachable HR database falls back to the last snapshot, then to an Excel export, with a warning each time.
- **Runs unattended** through Windows Task Scheduler: fetching every 15 minutes, reminders once a day.
- **No personal data in git.** Reference data lives outside the repository. Tests run on synthetic fixtures only, including an end-to-end run of the whole pipeline.
- **Documented for the next owner:** an operator runbook, a configuration guide, a guide for onboarding new formats, and a log of known issues with the reasons behind each decision.

## Stack

Python · pandas · Playwright · Outlook / IMAP · SQL (HR database) · Excel · Power BI · pytest · Windows Task Scheduler

## My role

I designed and built it, and I own it as the business process owner for office attendance reporting. I wrote the specifications and built the executive Power BI reports on top of this data. The platform is being handed over to the CTO organization for ongoing support. Built AI-assisted: I set the requirements and the architecture, AI writes most of the code.
