# Student Placement Management System — CampusPlace

A working, deliberately simple academic prototype based on the [original project design](https://github.com/Md-Kaif-coder/2026-27_IT-B_202401100600112). Built with HTML, CSS and vanilla JavaScript; no installations, backend, or API keys needed.

## Run or deploy

- Open `index.html` in a browser, or serve this directory with `python -m http.server 8000` and visit http://localhost:8000.
- GitHub Pages: repository **Settings → Pages → Deploy from a branch → main → / (root) → Save**.
- Expected site URL: https://riteshyadav-345.github.io/Student-Placement-Management-System/

## Features

- **Placement officer:** add, edit and remove unlinked students, recruiters and drives; monitor the application pipeline and export reports.
- **Student:** choose a sample profile, update academic information and resume link, check eligibility and skill overlap, apply to drives, track interviews and accept/decline offers.
- **Recruiter:** select a company, manage its drives, shortlist eligible applicants, schedule interviews, issue offers.
- **Administrator:** manage records, view activity and restore sample data.
- Persistent browser-local state, responsive UI, validation, search, filters and downloadable CSV.

## Practical demonstration

1. Start in Placement Officer. Browse or create a drive.
2. Select Student → Aarav Sharma → Drives → Apply now on Software Engineer Trainee.
3. Switch to Recruiter → Northstar Technologies → Applications. Shortlist the new application, schedule a future interview, select the candidate and issue an offer.
4. Switch back to Student → Offers → Accept offer.
5. View the confirmed placement in the officer dashboard and export the report.
6. Administrator → Settings → Reset demo data restores the sample records.

## Architecture and scope

```
index.html + style.css (UI)
             ↓
app.js (views and event handling)
             ↓
model.js (eligibility, workflow and statistics)
             ↓
localStorage (local demo data)
```

GitHub Pages serves static files only. These demo roles are not authenticated accounts and localStorage is not a shared, secure database. Changes persist in the same browser and origin but do not sync across devices. Use fictional records only. Resume links are supported instead of file uploads; skill matching uses keyword overlap, not an AI model. The Spring Boot, Next.js, PostgreSQL, JWT, Kafka, Redis, cloud and AI architecture in the original design remains future scope.

## Tests

Run `node tests/model.test.js` to verify eligibility, duplicate application prevention, allowed status transitions, and placement analytics.

## Academic documentation

The original project proposal and all Lab Experiments 2–15 are preserved unmodified under [docs/original](docs/original/). They describe the proposed full-stack architecture, not the implemented prototype. See [original README](docs/original/README.md).
