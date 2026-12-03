<div align="center">

# StudyMind 🎓

**Study smarter, not harder.**

An all-in-one study web app: AI notes and flashcards, a Pomodoro timer and focus mode, webcam focus tracking that runs in your browser, voice commands, tasks, goals, a calendar and analytics.

[![Live demo](https://img.shields.io/badge/Live_demo-Open_StudyMind-7C6FCD?style=for-the-badge&logo=render&logoColor=white)](https://smart-study-assistant-0n49.onrender.com/pages/index.html)
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/YazdaniHussain/smart-study-assistant)

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express 5](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_(Aiven)-4479A1?logo=mysql&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-gpt--oss--120b-F55036)
![face-api.js](https://img.shields.io/badge/face--api.js-in--browser_ML-FF6F00)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

<img src="docs/screenshots/hero.png" alt="StudyMind on three phones: AI note summary, flashcard decks, flashcard study" width="900">

</div>

## 🔗 Links

| | |
|---|---|
| **Live demo** | **[smart-study-assistant-0n49.onrender.com/pages/index.html](https://smart-study-assistant-0n49.onrender.com/pages/index.html)**: hosted on Render's free plan. If nobody has used it for a while, the first load takes 20 to 50 seconds while the server wakes up. |
| **Download** | Nothing to download. It's a web app, and it can be installed as a PWA from Chrome or Edge ("Install app"). |
| **Source** | [github.com/YazdaniHussain/smart-study-assistant](https://github.com/YazdaniHussain/smart-study-assistant) |

**How to try it:** open the [live demo](https://smart-study-assistant-0n49.onrender.com/pages/index.html), click **Sign Up Free** (any username and password; no email check), then open **Smart Notes**, paste or upload a chapter and press **AI Summary** or **Generate Flashcards**.

## 💡 Why

**The problem.** A typical student studies with five tabs open: a notes app, a flashcard app, a Pomodoro timer, a to-do list and a calendar. None of them talk to each other. Turning a 20-page PDF into revision material takes hours, and you only notice you've been distracted after the hour is gone.

**The solution.** StudyMind puts those tools in one place behind one login, and adds AI where it saves the most time:

- Upload a PDF or Word file and get a bullet summary, keywords and a deck of flashcards in a few seconds.
- Study the deck with flip cards or a multiple-choice quiz built from the deck's own answers.
- Time the session with a Pomodoro timer or a full-screen focus mode, and optionally let the webcam tracker show you when your focus drops. The tracker runs entirely in the browser.
- Plan around it with tasks, goals and a calendar, and see the week in charts.

## 📸 Screenshots

The screenshots were taken on the live site with a demo account ("Priya", a computer-science student) with about five weeks of sessions, tasks, notes and decks. The demo data was supplied by intercepting the API calls in the browser, so no real account or database rows were created.

### Desktop (light)

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/01-landing.png" width="200"><br>Landing page | <img src="docs/screenshots/02-sign-in.png" width="200"><br>Sign in | <img src="docs/screenshots/03-dashboard.png" width="200"><br>Dashboard | <img src="docs/screenshots/04-notes-ai-summary.png" width="200"><br>Smart Notes: AI summary |
| <img src="docs/screenshots/05-flashcard-decks.png" width="200"><br>Flashcard decks | <img src="docs/screenshots/06-flashcard-study.png" width="200"><br>Study mode (flipped) | <img src="docs/screenshots/07-flashcard-quiz.png" width="200"><br>Quiz | <img src="docs/screenshots/08-tasks.png" width="200"><br>To-do list |
| <img src="docs/screenshots/09-goals.png" width="200"><br>Goals | <img src="docs/screenshots/10-calendar.png" width="200"><br>Calendar | <img src="docs/screenshots/11-analytics.png" width="200"><br>Analytics | <img src="docs/screenshots/12-timer.png" width="200"><br>Pomodoro timer |
| <img src="docs/screenshots/13-focus-mode.png" width="200"><br>Focus mode | <img src="docs/screenshots/14-theme-colors.png" width="200"><br>8 background colours | | |

### Dark theme

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/d1-landing-dark.png" width="200"><br>Landing | <img src="docs/screenshots/d2-dashboard-dark.png" width="200"><br>Dashboard | <img src="docs/screenshots/d3-notes-dark.png" width="200"><br>Smart Notes | <img src="docs/screenshots/d4-flashcards-dark.png" width="200"><br>Flashcard decks |
| <img src="docs/screenshots/d5-tasks-dark.png" width="200"><br>To-do list | <img src="docs/screenshots/d6-analytics-dark.png" width="200"><br>Analytics | <img src="docs/screenshots/d7-timer-dark.png" width="200"><br>Timer | |

### Phone

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/m1-dashboard-phone.png" width="200"><br>Dashboard with bottom tabs | <img src="docs/screenshots/m2-notes-phone.png" width="200"><br>AI summary | <img src="docs/screenshots/m3-flashcards-phone.png" width="200"><br>Decks | <img src="docs/screenshots/m4-flashcard-study-phone.png" width="200"><br>Study mode |
| <img src="docs/screenshots/m5-tasks-phone.png" width="200"><br>Tasks | <img src="docs/screenshots/m6-analytics-phone.png" width="200"><br>Analytics | | |

The webcam emotion tracker isn't pictured. It needs a live camera, and an idle screenshot shows nothing useful.

## ✨ Features

### Accounts
- Sign up and log in with a username and password. Passwords are hashed with bcrypt, and the server returns a JWT that lasts 7 days.
- Every API route except sign-up and login needs the token, and every query is filtered by the logged-in user's id, so users only see their own data.

### Smart Notes with AI
- Create, edit, search (title and text) and delete notes. Notes auto-save 1.5 seconds after you stop typing.
- **Upload a file** (PDF, Word `.docx` or `.txt`, up to 10 MB). The server extracts the text with `pdf-parse` or `mammoth`, appends it to the note and deletes the uploaded file straight away.
- **AI Summary:** a bullet-point summary whose length grows with the note: 4–6 bullets for a short note, up to 15–20 grouped bullets for a long chapter.
- **Keywords:** 8–10 key terms shown as tags.
- **Analyze document:** after an upload, one click runs summary, keywords and a flashcard preview in parallel.
- The summary and keywords are saved on the note.
- **Generate Flashcards:** creates 8 question-and-answer cards and saves them as a deck named after the note. The note needs a real title (not "New Note") and at least 100 characters, so decks don't merge by accident.
- All AI calls go through the backend, so the Groq API key never reaches the browser. The backend uses Groq's `openai/gpt-oss-120b` and falls back to `openai/gpt-oss-20b` if that call fails.

### Flashcards
- Decks are grouped by name and labelled **AI Generated** or **Manual**. You can also create manual decks and add or delete single cards.
- **Study mode:** flip cards, next and previous buttons, and a progress bar.
- **Quiz mode:** multiple choice with 4 options. The wrong options are answers from other cards in the same deck. You see your score as you go and a result message at the end.

### Planning
- **To-do list:** title, description, priority (high, medium or low) and due date. Filter by all, active, completed or priority. Overdue tasks are flagged, and "Clear Completed" removes finished ones.
- **Goals:** daily, weekly or monthly goals with a number target. Update progress with a number box; a goal is marked achieved when it reaches the target. Counters show total, completed and in-progress goals.
- **Calendar:** month view with a dot on days that have events. Click a day to add or delete its events.

### Focus tools
- **Pomodoro timer:** Pomodoro (25 + 5), short break (5), long break (15) and a custom length (45 + 10 by default). It has a progress ring and a beep at the end, and completed sessions are saved to your history.
- **Focus mode:** a full-screen dark page with a clock, a timer ring, your first unfinished task, and ambient sounds (rain, forest, café, lo-fi, waves). The sounds are generated in the browser with the Web Audio API, so there are no audio files. Press Esc to leave.
- **Emotion and focus tracker:** uses the webcam with [face-api.js](https://github.com/justadudewhohacks/face-api.js), and the models are served from this repo. Twice a second it reads your expression and maps it to a focus score: neutral = "Focused" 90%, happy = "Engaged" 95%, surprised = "Distracted" 40%, and so on. The page shows:
  - a focus ring
  - an emotion breakdown
  - a distraction counter (3 seconds of looking distracted)
  - stress alerts

  **Video frames never leave the browser.** Only the session summary (minutes, focus score, last emotion) is saved.

### Analytics
- Total study time and average focus score (from your last 50 sessions), tasks completed and goals achieved.
- A bar chart of minutes studied over the last 7 days, and a doughnut chart of tasks by priority (Chart.js).

### Everywhere in the app
- **Voice commands** (Web Speech API, works in Chrome and Edge): "start timer", "pause timer", "stop timer", "open notes / tasks / goals / calendar / timer / dashboard", "add task", "new note", "dark mode", "light mode", "help". A floating 🎤 button is on every page.
- **Reminders:** in-app toasts plus browser notifications if you allow them. You get a welcome once per session, a break reminder every 45 minutes, a hydration reminder every 30 minutes and a short motivational message every 20 minutes.
- **Themes:** light and dark mode, plus 8 background colours (lavender, peach, mint, sky, rose, amber, sage, coral). Your choice is remembered.
- **Installable PWA:** a web manifest, plus a service worker that caches pages and falls back to the cache when offline (API calls are never cached).
- **Phone layout:** a mobile stylesheet with a bottom tab bar on the dashboard.

## 🛠️ What I built, and why

1. **One Express server serves both the pages and the API.** *Problem:* separate frontend and backend hosts mean CORS headaches and two deploys. The same Node process serves `frontend/` as static files, the `/api/*` routes, the face-api.js models (`/models`) and the client libraries (`/faceapi`, `/socketio`) straight from `node_modules`. One URL, one deploy, no build step.
2. **AI calls go through the backend, with a model fallback.** *Problem:* an API key in front-end JavaScript can be copied by anyone, and hosted models get retired (the original `llama-3.3-70b-versatile` no longer exists on Groq). The browser sends the prompt with its JWT to `/api/ai/*`, and only the server knows `GROQ_API_KEY`. The server tries a list of models in order and returns the first answer, so one retired or overloaded model doesn't break the AI features.
3. **Summaries scale with the content.** *Problem:* "summarise in 5 bullets" loses most of a 20-page chapter, and pads a 3-line note. The prompt picks a bullet count from the text length (under 800, 2,500 and 6,000 characters) and asks for topic groups on long texts.
4. **Flashcards are stored as named decks.** *Problem:* AI cards from different notes piled into one list. Each generated set is saved with `deck_name` = the note's title, and the app refuses to generate from an untitled note so two notes can't merge into one deck.
5. **Quiz options come from the deck itself.** *Problem:* asking the AI for wrong answers costs another call and often gives silly options. The quiz uses answers from other cards in the same deck as distractors, which are plausible and instant.
6. **Emotion detection runs on the device.** *Problem:* sending webcam video to a server is a privacy risk and is slow. face-api.js's tiny models (a few hundred KB) run in the browser every 500 ms, and only a numeric summary is saved.
7. **Ambient sounds are synthesised.** *Problem:* shipping audio files makes the app heavy. Focus mode builds rain, waves and the rest from filtered noise and oscillators with the Web Audio API.
8. **The database moved to a managed cloud MySQL (Aiven).** *Problem:* a local MySQL only works on one laptop. The pool now connects over SSL to Aiven, and dates come back as plain strings (`dateStrings`) so the time zone doesn't shift due dates.
9. **Uploads are temporary.** *Problem:* storing student files on disk fills it up and is a privacy risk. Files are written to `backend/uploads/`, the text is extracted, and the file is deleted straight away, even when extraction fails.

### Timeline (from the git history)

| Date | Milestone |
|---|---|
| 23 May 2026 | First review checkpoint of the StudyMind project: auth, tasks, goals, calendar, notes, timer, focus mode, emotion tracker, voice, analytics, PWA |
| 4 Jul 2026 | Published to GitHub; `.gitignore` added and `node_modules` removed from tracking |
| 5 Jul 2026 | PDF parsing fixed (pdf-parse v2), database moved to Aiven cloud MySQL, bullet-point summaries, flashcards saved as named decks |
| 20 Aug 2026 | Deployed on Render: API calls made same-origin (`config.js`, emotion tracker, flashcards), AI switched to `gpt-oss` models with automatic fallback |
| 3 Dec 2026 | README and screenshots |

## 🏗️ Architecture

### System overview

```mermaid
flowchart LR
    subgraph Browser
      P["HTML pages + vanilla JS"]
      F["face-api.js (webcam, on device)"]
      V["Web Speech API (voice)"]
      LS[("localStorage: JWT, user, theme")]
    end
    subgraph Server["Node.js + Express 5"]
      S["Static files: /pages, /css, /js, /models"]
      A["/api/auth"]
      R["/api/tasks, goals, notes, calendar, flashcards, sessions"]
      U["/api/upload/extract (multer + pdf-parse + mammoth)"]
      AI["/api/ai/generate, /api/ai/flashcards"]
      IO["Socket.IO"]
    end
    DB[("Aiven MySQL")]
    G["Groq API (gpt-oss-120b, fallback gpt-oss-20b)"]

    P --> S
    P -- "JWT in Authorization header" --> R
    P --> A
    P --> U
    P --> AI
    P -.-> IO
    A --> DB
    R --> DB
    AI --> G
    F -. "session summary only" .-> R
```

### Sign-up, login and protected requests

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as Express
    participant D as MySQL
    B->>E: POST /api/auth/signup {username, email, password}
    E->>D: Check username/email not taken
    E->>E: bcrypt.hash(password, salt 10)
    E->>D: INSERT INTO users
    E-->>B: {token (JWT, 7 days), user}
    B->>B: Save token + user in localStorage
    B->>E: GET /api/notes (Authorization: Bearer token)
    E->>E: authMiddleware: jwt.verify
    E->>D: SELECT ... WHERE user_id = token.id
    E-->>B: Only this user's notes
```

### Core flow: from a PDF to a flashcard deck

```mermaid
flowchart TD
    A["Upload PDF / DOCX / TXT (max 10 MB)"] --> B["multer saves to backend/uploads/"]
    B --> C{"File type"}
    C -- ".pdf" --> D["pdf-parse"]
    C -- ".docx" --> E["mammoth"]
    C -- ".txt" --> F["read as UTF-8"]
    D --> G["Delete file, clean whitespace"]
    E --> G
    F --> G
    G --> H["Text appended to the note, auto-saved"]
    H --> I{"User action"}
    I -- "AI Summary" --> J["Prompt sized by length: 4-6 ... 15-20 bullets"]
    I -- "Generate Flashcards" --> K{"Real title and 100+ chars?"}
    K -- "No" --> L["Ask for a title"]
    K -- "Yes" --> M["POST /api/ai/flashcards: 8 cards as JSON"]
    M --> N["POST /api/flashcards/bulk with deck_name = note title"]
    N --> O["Study / Quiz on the Flashcards page"]
    J --> P["Summary saved on the note"]
```

### Build and deploy pipeline

```mermaid
flowchart LR
    A["git push to main"] --> B["Render web service (free plan)"]
    B --> C["npm install"]
    C --> D["npm start: node backend/server.js"]
    D --> E["Env vars set in the Render dashboard"]
    E --> F[("Aiven MySQL over SSL")]
    E --> G["Groq API"]
    D --> H["Live: smart-study-assistant-0n49.onrender.com"]
```

There's no build step: the frontend is plain HTML, CSS and JavaScript, served by the same Express process as the API.

### Data and storage

| Where | What |
|---|---|
| `users` | username (unique), email (unique), bcrypt password hash |
| `notes` | title, content, AI summary, AI keywords |
| `flashcards` | question, answer, `deck_name`, `source` (`ai` or `manual`), optional `note_id` |
| `tasks` | title, description, priority, due date, completed |
| `goals` | title, type (daily/weekly/monthly), target, progress, completed |
| `calendar_events` | title, description, event date |
| `study_sessions` | duration (minutes), focus score, emotion, start time |
| Browser `localStorage` | JWT, user name and email, light/dark theme, background colour |
| `backend/uploads/` | Uploaded files, only for the few seconds it takes to extract their text |

Every table has `user_id` with `ON DELETE CASCADE` to `users`.

### Project structure

| Path | What's in it |
|---|---|
| `backend/server.js` | Express app: static files, API routes, Socket.IO |
| `backend/config/db.js` | MySQL connection pool (SSL, Aiven) |
| `backend/config/schema.sql` | Table definitions (see the note about `flashcards` below) |
| `backend/middleware/authMiddleware.js` | JWT check for protected routes |
| `backend/routes/`, `backend/controllers/` | One route + controller pair per feature (auth, tasks, goals, notes, calendar, flashcards, sessions, upload); `aiRoutes.js` talks to Groq |
| `frontend/pages/` | 13 pages: landing, login, signup, dashboard, notes, flashcards, tasks, goals, calendar, timer, focus, emotion, analytics |
| `frontend/js/` | One script per page, plus shared `theme.js`, `voice.js`, `notifications.js`, `pwa.js`, `config.js` |
| `frontend/css/` | One stylesheet per page, plus `variables.css` (themes) and `mobile.css` |
| `frontend/assets/models/` | face-api.js model weights (tiny face detector, 68-point tiny landmarks, expressions) |
| `frontend/manifest.json`, `frontend/sw.js` | PWA manifest and service worker |
| `download-models.js` | Re-downloads the face-api.js models if they're missing |

## 🧰 Tech stack

| Area | Used |
|---|---|
| Frontend | HTML, CSS (custom properties for themes), vanilla JavaScript; no framework, no build step |
| Charts | Chart.js (CDN) |
| On-device ML | face-api.js 0.22 (TinyFaceDetector, FaceLandmark68TinyNet, FaceExpressionNet) |
| Browser APIs | Web Speech API, Web Audio API, MediaDevices (webcam), Notifications, Service Worker |
| Backend | Node.js, Express 5, Socket.IO 4, multer 2 |
| File parsing | pdf-parse 2, mammoth |
| Auth | bcryptjs, jsonwebtoken |
| Database | MySQL via mysql2 (promise pool), hosted on Aiven |
| AI | Groq Chat Completions API: `openai/gpt-oss-120b`, falling back to `openai/gpt-oss-20b` |
| Hosting | Render (free web service), database on Aiven |

## 🚀 Run it locally

You need Node.js 20.16+ or 22.3+ (required by pdf-parse 2) and a MySQL database (local MySQL, or a free Aiven MySQL service).

1. **Clone and install**
   ```bash
   git clone https://github.com/YazdaniHussain/smart-study-assistant.git
   cd smart-study-assistant
   npm install
   mkdir -p backend/uploads     # needed for file upload; it's git-ignored
   ```
2. **Create a `.env` file** in the project root with these names (values are yours):
   ```
   PORT=5000
   DB_HOST=
   DB_PORT=
   DB_USER=
   DB_PASSWORD=
   DB_NAME=
   JWT_SECRET=
   GROQ_API_KEY=
   ```
   Get a free Groq key at [console.groq.com](https://console.groq.com). Keep `PORT=5000` locally: on `localhost`, [`config.js`](frontend/js/config.js) sends API calls to port 5000.
3. **Create the tables.** Run [`backend/config/schema.sql`](backend/config/schema.sql), then add the `flashcards` table, which `schema.sql` doesn't include yet:
   ```sql
   CREATE TABLE IF NOT EXISTS flashcards (
     id         INT AUTO_INCREMENT PRIMARY KEY,
     user_id    INT NOT NULL,
     note_id    INT DEFAULT NULL,
     question   TEXT NOT NULL,
     answer     TEXT NOT NULL,
     source     VARCHAR(255) DEFAULT 'manual',
     deck_name  VARCHAR(255) DEFAULT 'General',
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
     FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
   );
   ```
4. **Start it**
   ```bash
   npm run dev     # with auto-restart (nodemon)
   npm start       # plain node
   ```
   Open **http://localhost:5000/pages/index.html**. (The root URL `/` returns a JSON health message.)

**Deploy (Render):** New → Web Service → connect this repo. Use build command `npm install && mkdir -p backend/uploads` and start command `npm start`, and add the env vars above except `PORT` (Render sets it). On any host other than `localhost`, the frontend calls the API on the same origin.

## ⚖️ Honest limits

- **Free hosting sleeps.** The Render free plan stops the server after about 15 idle minutes, so the first visit after that takes 20 to 50 seconds.
- **API URLs are patched, not rewritten.** Several pages still contain `http://localhost:5000/api/...`; [`config.js`](frontend/js/config.js) rewrites them at runtime (same-origin when deployed, port 5000 on `localhost`). Opening the pages from another local port (for example VS Code Live Server on 5500) works only if the backend is running on 5000.
- **Dashboard stat cards aren't wired up.** "Study Time Today", "Focus Score", "Tasks Completed" and "Day Streak" on the dashboard always show `0h 0m`, `--%`, `0/0` and `0`.
- **Study streak and activity heatmap stay empty.** The analytics code splits `started_at` on `"T"`, but the database returns `"YYYY-MM-DD HH:MM:SS"` (with a space), so no day ever matches.
- **"Subject Progress" on the analytics page is static sample data** (Mathematics 75 %, Physics 60 % …), not your data.
- **Analytics labels overstate precision.** "Total Study Time · This week" and "Avg Focus · Last 7 days" are calculated over your last 50 sessions, not strictly that period.
- **Real-time push isn't used yet.** The server accepts Socket.IO connections but never sends events, and the client still connects to `localhost:5000`, so on the live site it never connects. All reminders come from timers in the page, and they reset when you change page.
- **Timer focus score is fixed.** Timer sessions are saved with focus score 80. Focus mode saves its session as the page closes, which browsers don't always let finish.
- **The emotion-to-focus mapping is a heuristic.** A neutral face isn't proof of focus. Treat the score as a nudge, not a measurement.
- **The third fallback model, `qwen/qwen3.6-27b`, no longer exists on Groq** (it's now `qwen/qwen3.8-27b`). It's only used if both `gpt-oss` models fail.
- **`backend/uploads/` isn't in git,** and multer doesn't create it. A fresh install needs `mkdir -p backend/uploads`, or file upload fails.
- **`.doc` files pass the upload filter, but `mammoth` only reads `.docx`,** so old Word files will fail to extract.
- **Security basics only:** the JWT is kept in `localStorage`, CORS allows any origin, and there's no rate limit on the AI routes.
- **Voice commands need Chrome or Edge**, because Firefox and Safari don't support the Web Speech recognition API used here.
- On phones, the floating 🎤 button overlaps the last tab ("Goals") of the dashboard's bottom bar.

## 🗺️ Roadmap

- Replace the remaining `http://localhost:5000` URLs with relative ones, and connect Socket.IO with `io()`.
- Update the retired `qwen/qwen3.6-27b` fallback model.
- Wire the dashboard stat cards to `/api/sessions`, `/api/tasks` and `/api/goals`.
- Fix the streak and heatmap date parsing, and replace the static Subject Progress with progress per flashcard deck or note.
- Add `flashcards` to `schema.sql` and create `backend/uploads/` on start.
- Spaced repetition for flashcards (remember which cards you get wrong).
- Server-side reminders over Socket.IO (due tasks, upcoming calendar events).
- Rate limiting on AI routes and a stricter CORS origin.

## 👤 Author

**Yazdani Hussain**: [GitHub @YazdaniHussain](https://github.com/YazdaniHussain) · [Portfolio](https://yazdanihussain.github.io/)

MIT © 2026 Yazdani Hussain. See [LICENSE](LICENSE).
