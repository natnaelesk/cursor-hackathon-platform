# Cursor Hackathon Platform

**Event platform for Cursor hackathons: applications, reviewer decisions, QR entry cards, project submission, judging, and results.**

[Website](https://hackthon.cursorethiopia.com/) · [Portfolio](https://natnaelesk.com)

The platform ran the online side of Cursor AI Hackathon Ethiopia: checking application decisions, publishing teams, issuing QR entrance cards, collecting project submissions, judging, and showing results.

## Contents

- [1. Overview & System Architecture](#1-overview--system-architecture)
- [2. Event Landing Page](#2-event-landing-page)
- [3. Application Status Lookup](#3-application-status-lookup)
- [4. Teams Directory](#4-teams-directory)
- [5. Project Submission Portal](#5-project-submission-portal)
- [6. Social Cards](#6-social-cards)
- [Note](#note)

---

## 1. Overview & System Architecture

A large hackathon needs one place to move people from application to entrance, team, submission, judging, and results. This platform connects those stages for organizers, participants, door staff, and judges.

**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS · Supabase (Postgres and auth) · Resend and Brevo email · QR codes · Cursor SDK · Upstash rate limiting · Cloudinary

```mermaid
flowchart LR
    Visitor["Public pages<br/>landing, teams, faces, results"]
    Participant["Participants<br/>status, ticket, submit, cards"]
    Staff["Organizers, door staff, judges<br/>admin, scanner, judging"]
    Next["Next.js 16<br/>pages + API routes"]
    DB[("Supabase Postgres")]
    Auth["Supabase Auth"]
    Mail["Email<br/>Brevo / Resend quota routing"]
    AI["Cursor SDK<br/>screening + team formation"]
    Media["Cloudinary<br/>images"]
    Limit["Upstash rate limiting"]

    Visitor --> Next
    Participant --> Next
    Staff --> Next
    Next --> DB
    Next --> Auth
    Next --> Mail
    Next --> AI
    Next --> Media
    Next --> Limit
```

- **Application pipeline.** Applications can be imported from Luma, screened with AI-assisted analysis and rubrics, and formed into teams with smart team formation.
- **Event day.** Accepted participants get QR entrance cards; door staff scan them with a phone scanner that records check-ins.
- **Judging.** Judges score submissions against a weighted rubric, with judge clusters and room rankings feeding the results.
- **Email.** A quota-aware sender routes mail across providers and records deliveries.

---

## 2. Event Landing Page

<img src="assets/01-landing.png" alt="Cursor Hackathon Ethiopia landing page with hero, venue photo, and navigation to application status, teams, faces, results, and submission" width="100%" />

**What it does.** The landing page presents the event, venue, speakers, panelists, and partners, and links to application status, teams, faces, results, social cards, support, and project submission.

**How it's built & integrated**
- Built with the Next.js App Router; pages are React Server Components styled with Tailwind CSS.
- Event content such as speakers, organizers, and partners is kept in structured content modules.
- Motion effects use Framer Motion.
- The navigation reflects the event stages participants move through.

---

## 3. Application Status Lookup

<img src="assets/02-application-status.png" alt="Application status lookup page where applicants enter their application email to see their result, team, and gate card" width="100%" />

**What it does.** Applicants enter the email they applied with to see their decision, their team, and their gate card.

**How it's built & integrated**
- The lookup matches the application email to the participant record and its admission status.
- Accepted participants can reach their QR entrance card from the result.
- Lookups are protected by rate limiting to slow down automated attempts.
- Decision emails are sent through the platform's email service and tracked as deliveries.

---

## 4. Teams Directory

<img src="assets/03-teams.png" alt="Meet the teams page with a search box and team cards listing members and locations" width="100%" />

**What it does.** The teams page lists the hackathon teams and their members, with search by builder or team name.

**How it's built & integrated**
- Teams and members are stored in Postgres and rendered as team cards.
- Client-side search filters by builder or team name.
- Team formation uses smart matching with a fallback method when the AI service is unavailable.
- Team admission status controls which teams appear as admitted.

---

## 5. Project Submission Portal

<img src="assets/04-project-submission-portal.png" alt="Project submission page with sign-in form for registered team members" width="100%" />

**What it does.** Teams hand in their repository, slides, and demo video. Only registered team members can submit, so the page asks them to sign in first.

**How it's built & integrated**
- Team members sign in with their email and a password, which is their phone number, to enter the team portal.
- Any member of a team can submit or update the project until the deadline.
- Submissions store links and an optional deck, and organizers review them in the admin submissions view.
- Judges grade submissions in judge rooms using the weighted rubric.

---

## 6. Social Cards

<img src="assets/05-social-card.png" alt="Participant social card builder with name and photo inputs and a LinkedIn square preview" width="100%" />

**What it does.** Participants add their name and photo to create a personalized "I'm building at Adwa" card for LinkedIn. No account is needed, and the photo stays on the device.

**How it's built & integrated**
- The card is composed and rendered in the browser, so the photo is not uploaded.
- The preview updates live and exports a LinkedIn square image for download.
- A separate VIP card builder offers role-based cards for mentors, judges, and jury members.
- Client-side export uses canvas-based image rendering.

---

## Note

The production source code for the Cursor Hackathon Platform is private. This repository is the public product and architecture showcase.

Built by [Natnael Eskinder](https://natnaelesk.com) · [GitHub](https://github.com/natnaelesk)
