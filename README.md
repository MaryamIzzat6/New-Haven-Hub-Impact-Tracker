# New Haven Hub Impact Tracker

How do you keep track of multiple community projects, volunteer contributions, and individual responsibilities when everyone is working on different initiatives?

**[View Interactive Dashboard](https://maryamizzat6.github.io/New-Haven-Hub-Impact-Tracker/)**

As Impact Officer at the New Haven Hub of the World Economic Forum's Global Shapers Community, I built an interactive dashboard to help our 30+ members manage projects, track volunteer hours, and document our collective impact.

## Why I Built It

I wanted to create a central place where members could see what was happening across the Hub, keep track of their responsibilities, and record their contributions.

I also wanted to make it easier for our leadership team to review progress and prepare impact reports without having to gather information separately from each project.

## Key Features

- **Project Dashboard** — Monitor project progress, task completion, and volunteer contributions.
- **Task Management** — Assign responsibilities, set priorities, and track deadlines.
- **Volunteer Hour Tracking** — Record hours by member, project, and activity type.
- **Member Management** — Organize project teams and individual responsibilities.
- **Impact Reporting** — Document project updates, monthly summaries, and community impact.
- **Backup and Recovery** — Export and restore project records to protect against data loss.
- **Annual Archives** — Preserve historical records across leadership transitions.

## Projects and Initiatives

- Shred the Debt
- Narcan Community Training
- The Warmth Project
- Youth Political Advocacy
- Oral Health Initiative
- Empowering Afghan Girls
- Miscellaneous Activities
- Leadership Tasks

## Technical Challenges

During development, I encountered a data-loss issue that led me to revisit how project records were stored in Firestore. With assistance from Claude and Codex, I restructured the database and implemented backup and recovery functionality to safeguard project records.

## Tools and Technologies

- **Frontend:** React, JavaScript, HTML, CSS
- **Database:** Firebase Firestore
- **Deployment:** Netlify
- **AI-Assisted Development:** Claude and Codex

## Project Files

- [Dashboard Source Code](index.html)

## About the Demo

The public demo retains the original project names while using fictional member information, task assignments, and volunteer records to protect member privacy.

The demo uses browser-based local storage and operates independently of the Hub's live Firestore database.

## Project Context

**Organization:** New Haven Hub, Global Shapers Community  
**Role:** Impact Officer  
**Year:** 2026
