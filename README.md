# Requirements Tracker

A lightweight requirements tracker for business analysts: capture, prioritize, and track requirements through delivery and UAT. No build step and no dependencies — the whole app is a single `index.html` file, built with assistance from GitHub Copilot.

## Features

- Add a requirement with a title, stakeholder, MoSCoW priority (Must / Should / Could / Won't), and status (Draft, In Review, Approved, In UAT, Done)
- Automatic requirement IDs (`BR-001`, `BR-002`, ...)
- Filter the list by status
- Delete requirements
- Data persists in the browser via `localStorage`

## How to use

1. Open `index.html` in any modern browser (double-click the file, or serve the folder with any static server).
2. Fill in the form and choose **Add requirement**.
3. Use the status filter to focus on, for example, everything **In UAT**.

> Note: data is stored locally in your browser only. Clearing site data will remove it, so export anything important before doing so.

## Business analysis templates

Reusable documents for day-to-day BA work:

- [Business Requirements Document (BRD) template](docs/brd-template.md)
- [User Acceptance Testing (UAT) checklist](docs/uat-checklist.md)

## About the author

**Haitham AlMalki** — IT Business Analyst | ITSM & Digital Transformation

- LinkedIn: https://www.linkedin.com/in/haithamalmalki/
