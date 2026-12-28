# SuperTeacher Certificate Tool

A standalone web dashboard for **SuperTeacher EduReforms** that automates educator certificate generation (HTML template → A4 landscape PDF) and email delivery from Google Sheets feedback responses. Built with a decoupled **Vercel static frontend** and a **Google Apps Script JSON API backend** so it can be shared directly or embedded into an LMS.

- **Live Web App:** https://superteacher-certificates-db.vercel.app
- **Repository:** https://github.com/Althaf-Kharim/superteacher-certificates-db
- **Connected Feedback Sheet:** https://docs.google.com/spreadsheets/d/10asvhd8nCt_2_FG3P7FfnNWV1sAyVLoFyHspsejAuuE/edit?usp=sharing

---

## Architecture Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend** | Standalone HTML / CSS / JS hosted on **Vercel** | Responsive dashboard UI with `fetch()` calls, iOS-inspired motion, sliding segmented tabs, and native toggle controls |
| **Backend API** | **Google Apps Script** (`Code.gs`, `Categories.gs`) | Receives `POST` JSON requests (`doPost`), enforces `API_TOKEN` auth, reads Sheets, converts HTML templates to PDF, and sends Gmail attachments |
| **Database & Storage** | **Google Sheets** + **Google Drive** | Stores feedback responses (`Master Responses`), processing logs (`Certificate Automation Log`), HTML certificate templates, and generated PDF certificates |

---

## What Has Been Built & Updated

### 1. Decoupled Vercel + Apps Script API
- Updated `Code.gs` with `doPost(e)` and `API_TOKEN` validation in `guard_()` while preserving `Categories.gs` untouched.
- Switched the frontend (`index.html`) from `google.script.run` to standard `fetch()` `POST` calls (`text/plain;charset=utf-8` to avoid CORS preflight issues).
- Deployed the backend Web App as **Execute as: Me** / **Who has access: Anyone** (protected by `API_TOKEN` stored in **Project Settings → Script Properties**).
- Connected the GitHub repository (`Althaf-Kharim/superteacher-certificates-db`) to **Vercel** for automatic redeployment on every `git push`.

### 2. Dashboard Features
- **Overview:** Live counts for total **Responses**, **Pending**, **Emails sent**, and **Failed**, plus a per-category breakdown table with clickable counts and template status badges (`Ready`, `Missing`, `Off`).
- **Open Full Sheet Redirect:** Added a direct **Open full sheet ↗** button (and clickable connected spreadsheet link in the header) to open the full Google Sheet in a new tab.
- **Bulk & Individual Actions:** Run **Send pending**, **Preview (no email)**, **Retry failed**, or send selected records from the **Activity** tab with duplicate-send protection (`Sending – Verify Status` marker written before Gmail dispatch).
- **Templates & Emails Manager:** Drag-and-drop upload for standalone `.html` certificate templates (up to 8 MB, validated for `teacherName`, `schoolName`, `certificateDate`, `certificateId`), customizable email subjects/bodies, and live PDF previews.
- **Auto-Send Scheduler:** Toggle switch controlling a 10-minute Apps Script time-based trigger (`processCategoriesAuto`).
- **Settings:** Configure the connected feedback spreadsheet URL/ID and per-category Google Drive output folders directly from the web UI.
- **Public Certificate Verification:** Built-in `doGet(?verify=CERT_ID)` endpoint on Apps Script for verifying issued certificates.

### 3. UI & Branding Upgrades
- **Official Logo:** Replaced the placeholder emblem with the official **SuperTeacher – Creating Creators** logo (`superteacher.png`, loaded via relative path so Vercel serves it cleanly).
- **iOS-Fluid Navigation:** Replaced static tab buttons with a sliding segmented pill indicator using spring-physics transitions (`cubic-bezier(0.22, 1, 0.36, 1)`).
- **Fixed Auto-Send Toggle Switch:** Replaced the plain checkbox with a properly aligned horizontal green pill toggle switch.
- **Micro-Interactions & Status:** Added a pulsing green **Connected** dot, tactile hover/press states on stat cards and buttons, smooth section transitions, and frosted-glass pill toasts.
- **Bug Fixes:** Removed the stray JS closing brace and duplicate `<input id="auto">` markup, and fixed the `* { box-sizing: border-box; }` CSS selector typo.

---

## Project Structure

```text
superteacher-certificates_DB/
├── index.html          # Standalone Vercel frontend (UI + API fetch handler)
├── superteacher.png    # Official SuperTeacher logo (relative path)
└── README.md           # Project documentation