# StudyOS

**A full-featured student productivity app built for Technion Computer Engineering students.**  
Tracks homework, exams, and grades across all courses — with an AI tutor, Pomodoro timer, and automatic Outlook email scanning for new assignments.

> Built from scratch in my first year at the Technion, as a real tool I use daily.

---

## Features

### 📋 Homework Tracker
- Add assignments manually or paste any text (Moodle, WhatsApp, email) and let AI auto-extract the title, course, and deadline
- Filter by status, course, or urgency
- Mark submissions done, link directly to Moodle pages

### 📚 Course Hubs
Each of your 5 courses gets a dedicated hub with 6 tabs:
- **Overview** — name, code, Zoom link, instructor, schedule
- **Notes** — auto-saving notepad
- **Resources** — save any links (Moodle, Piazza, past exams)
- **Materials** — paste lecture content for the AI tutor to use as context
- **Assignments** — per-course view
- **Exams** — per-course exam tracker

### 🤖 AI Tutor
- Chat with Claude AI about your course materials
- Upload PDF files directly (lecture slides, textbook chapters, past exams)
- AI answers questions, explains concepts, generates practice problems, and builds study plans
- Math renders with LaTeX via KaTeX

### ✉️ Outlook Integration
- Sign in with your Microsoft account (@campus.technion.ac.il)
- Automatically scans your inbox for homework emails containing "תרגיל בית"
- AI extracts course, HW number, and deadline from each email
- Review and import with one click

### ⏱️ Focus Timer
- Pomodoro technique with customizable work/break/session lengths
- Visual ring progress, session dots, audio alert
- Runs in background while navigating between pages

### 📊 Grades Tracker
- Log scores with optional weights per course
- Auto-calculates weighted average per course and overall GPA
- Color-coded: green ≥ 85, orange ≥ 70, red below

### 🗓️ Exam Countdown
- Day-by-day countdown to every upcoming test
- Hero countdown for your next exam on the dashboard
- "Study with AI" button pre-loads exam prep prompt
- Stores type (midterm/final/quiz), time, room, and notes

### 🔐 Per-User Accounts
- Login screen with Microsoft OAuth or Guest mode
- Each student's data stored separately in browser localStorage
- No server, no database — fully private and local

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML/CSS/JavaScript — zero dependencies, zero build step |
| AI features | [Anthropic API](https://www.anthropic.com) (Claude Sonnet for tutor, Claude Haiku for extraction) |
| Math rendering | [KaTeX](https://katex.org) |
| Microsoft auth | [MSAL.js](https://github.com/AzureAD/microsoft-authentication-library-for-js) |
| Email scanning | Microsoft Graph API (`Mail.Read`) |
| Storage | Browser `localStorage` — all data stays on your device |
| Hosting | [Netlify](https://netlify.com) (static, free tier) |

---

## Setup & Usage

### Quick Start (no accounts needed)
1. Download `StudyOS-Technion.html`
2. Open it in any modern browser
3. Click **"Use as Guest"**
4. Rename your 5 courses in the Courses section

That's it — homework tracker, grades, exams, timer all work immediately.

### Enable AI Features (Anthropic API)
1. Get a free API key at [console.anthropic.com](https://console.anthropic.com)
2. Go to **Settings → API Key** and paste it
3. AI Tutor and AI Extract are now active

Usage costs fractions of a cent per session — $5 credit lasts months for typical student use.

### Enable Outlook Scanning (Microsoft)
> Requires the app to be served from a URL (e.g. Netlify), not opened as a local file.

1. Go to [portal.azure.com](https://portal.azure.com) → **App registrations → New registration**
2. Name it `StudyOS`, set Redirect URI type to **Single-page application** and paste your Netlify URL
3. Under **API permissions → Add → Microsoft Graph → Delegated**, add `Mail.Read` and `User.Read`
4. Copy the **Application (client) ID** from the Overview page
5. In the app, go to **Settings → Outlook Integration** and paste the Client ID
6. Re-open the app and click **Continue with Microsoft**

---

## Project Structure

```
StudyOS-Technion.html   ← entire app in one file
README.md
LICENSE
```

This is intentionally a single-file app — no npm, no webpack, no framework. Open and run.

---

## Why I Built This

As a first-year Computer Engineering student at the Technion, I was juggling 5 courses with homework posted across Moodle, WhatsApp groups, and email, with no unified place to track deadlines. I built StudyOS to solve that problem for myself — and kept adding features as I found more gaps: an AI tutor that knows my actual lecture notes, automatic email scanning for new assignments, and exam countdowns that connect directly to AI-powered study sessions.

---

## License

MIT — see [LICENSE](LICENSE)
