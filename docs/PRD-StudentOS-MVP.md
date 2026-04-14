# PRD — StudentOS (working title) — MVP v1

> **Step 2 of the Vibe-Coding Workflow**
> **Date:** 2026-04-14 | **Tech level:** Vibe-coder | **Timeline:** 2–4 weeks
> **Prior doc:** `docs/research-StudentProductivityApp.md`

---

## 1. Product Overview

**Name:** `StudentOS` *(placeholder — will be renamed before public launch; candidates: Kairos, Klass, Cadence, Chapter)*

**One-line description:** The AI coach that turns your Canvas into a clear plan — for class, clubs, and career.

**Tagline (landing-page ready):** *"Know exactly what to do — for class, clubs, and career."*

**What it is:** A web app that syncs a student's Canvas account, uses AI to surface every assignment (including *implicit* ones buried in announcements and syllabi), unifies those with their extracurricular commitments into one to-do feed, and lets them ask questions against their course materials.

**Launch goal (v1):** Ship a working web MVP in 4 weeks. Get 3–5 classmates actively using it daily. Expand to 20–30 campus beta by end of month 2.

**Why now:** 78% of US college students already use AI study tools. The raw AI layer is commoditized. The value is in the **workflow wrapper** — and no one is building a Canvas-native + life-wide accountability system.

---

## 2. Target Users

### Primary Persona — "Overwhelmed Sophomore"
| Attribute | Detail |
|---|---|
| **Name** | Maya, 20, Junior Business major |
| **School** | Mid-size US university using Canvas |
| **Workload** | 5 courses, 1 consulting club, 1 internship application cycle |
| **Current tools** | Canvas (web + mobile) + Google Calendar + Notes app + ChatGPT + a paper to-do list |
| **Pain points** | Missed an assignment because it was only mentioned in a Canvas announcement, not the Assignments tab. Forgets club deadlines. Writes the same to-do item in 3 places. Has 14 tabs open at once. |
| **Tech literacy** | High — uses Notion/ChatGPT daily, comfortable pasting an API key once |
| **Willingness to pay** | $5–10/month post-beta, if it demonstrably saves her hours/week |

### Secondary Persona — "STEM Researcher"
| Attribute | Detail |
|---|---|
| **Name** | Jordan, 21, Junior Biology major + undergrad research |
| **Workload** | 4 courses (2 with labs), weekly PI meetings, grad school apps |
| **Pain** | Research deliverables exist outside Canvas entirely. Needs a unified system. |

### Not our user (v1)
- High school students (Canvas penetration is different; parents are gatekeepers)
- Graduate students (different workflow; thesis-centric)
- K–12 teachers or admins (different product entirely)

---

## 3. Problem Statement

College students lose hours every week to three compounding problems:

1. **Fragmentation** — school info lives in Canvas; life info lives in Notion/Apple Notes/Google Cal/Discord; the "source of truth" for what to do this week doesn't exist.
2. **Implicit assignments** — professors mention 40% of prep work (readings, viewings, light homework) in announcements and syllabus paragraphs, not the Assignments tab. Canvas doesn't surface these. Students miss them.
3. **Context-switching** — when studying, asking "what does my professor mean by X" requires opening Canvas, finding the file, uploading to ChatGPT. The friction kills study sessions.

**The user's current workaround** is a patchwork of Canvas + Google Cal + a Notion page they set up once in August and haven't touched since + ChatGPT in a separate tab. They know it's broken. They don't have the time to build something better themselves. **That's the opening.**

---

## 4. User Journey

### Discovery → Activation (first 10 minutes)
1. **Discovers via friend.** Maya's classmate DMs her a link after raving about how it caught an assignment she'd missed.
2. **Lands on the landing page.** Sees a 20-second demo GIF of a Canvas announcement being parsed into a to-do item. Gets it immediately.
3. **Signs up** with Google in 10 seconds (Supabase magic link as fallback).
4. **Onboarding flow (3 screens):**
   - Screen 1: "Connect your Canvas" → pastes Personal Access Token (with a 30-second screencast showing how to generate it) OR pastes ICS calendar feed URL as fallback.
   - Screen 2: "Anything else on your plate?" → prompts for 1–3 extracurricular items (club, job, application).
   - Screen 3: "Here's your week." → shows the unified to-do list populated with real data. **This is the magic moment.**

### Core Loop (daily)
1. Opens StudentOS at the start of study session or before bed.
2. Sees her unified to-do list: Canvas assignments + AI-inferred reading tasks + her club deadline + her internship app — all in one feed, sorted by due date with course color-coding.
3. Checks off items, adds a quick extracurricular ("Prep slides for case comp Thursday").
4. When stuck on homework, clicks "Ask about CHEM 201" and chats with an AI grounded in her actual course PDFs.

### Success State (week 2)
> *"I don't miss things anymore. I open one app. I know what I owe today, what's coming up, and I can ask questions about my classes without uploading files. I'd be pissed if this got taken away."*

---

## 5. MVP Features (MUST-HAVE — v1)

### Feature 1 — Canvas Sync + Auto-TDL (the wedge)

**Description:** The app connects to a student's Canvas account, pulls all assignments from all active courses, AND uses Claude Sonnet to scan announcements + syllabus files for *implicit* deadlines (e.g., "Reading for Thursday: Ch. 4–5"). All of this populates a unified to-do feed with course color-coding, due dates, and priority.

**User story:** *As a student, I want my Canvas assignments AND the readings my professors only mentioned in announcements to appear automatically in my to-do list, so I never miss prep work again.*

**Acceptance criteria:**
- [ ] User can paste a Canvas Personal Access Token OR ICS feed URL, stored encrypted at rest
- [ ] System syncs all active courses within 60 seconds of connection
- [ ] Explicit assignments from Canvas Assignments API appear with title, course, due date, points
- [ ] AI scans last 30 days of announcements per course and extracts implicit tasks; surfaces as "AI-suggested" with a source link to the announcement
- [ ] User can one-click confirm or reject each AI-suggested task (never auto-added)
- [ ] Background sync runs every 30 minutes via Vercel Cron
- [ ] Each task shows: title, course name, course color, due date/time, source (Canvas/AI/manual), and a link back to the Canvas source
- [ ] Completed tasks are hidden by default but recoverable via a toggle

**Why it's essential:** This is the single feature that differentiates you from every other student productivity tool. Without it, you're a worse Todoist.

---

### Feature 2 — Study Assistant Q&A

**Description:** A chat interface that lets students ask questions about their course materials. The app ingests Canvas course files (PDFs, Pages, slides) into a vector DB (Supabase pgvector), and retrieval-augments a Claude Sonnet chat scoped per-course or across all courses.

**User story:** *As a student, I want to ask "what does my professor mean by X?" and get an answer grounded in my actual course materials, without uploading anything myself.*

**Acceptance criteria:**
- [ ] Course files ingested automatically on first sync and refreshed when new files appear in Canvas
- [ ] Ingestion handles at minimum: PDF, Canvas Pages (HTML), DOCX
- [ ] Chat UI with a course selector dropdown ("CHEM 201" or "All courses")
- [ ] Answers cite the source file and page number; user can click to open the file in Canvas
- [ ] Chat history persists per-course
- [ ] Sonnet refuses gracefully when the answer isn't in the materials ("I don't see that in your CHEM 201 files — here's what I found instead…")
- [ ] Rate-limit protection: max 50 Q&A messages per user per day in beta

**Why it's essential:** This is the feature that drives daily engagement. Tasks are checked weekly; studying happens daily.

---

### Feature 3 — Extracurricular Tracker

**Description:** Students can manually add non-Canvas commitments (club meetings, internship deadlines, research lab tasks, personal goals) into the same unified to-do feed. AI-assisted entry via "paste a link or email thread" — Claude extracts the action items.

**User story:** *As a student juggling clubs and an internship search, I want my extracurricular deadlines to live in the same place as my homework, so I have one list instead of five.*

**Acceptance criteria:**
- [ ] "+ Add task" button opens a modal with: title, category (Class/Club/Career/Personal), due date, notes
- [ ] Optional field: "Paste a link, email, or note" — Claude Haiku extracts structured task data and pre-fills the form (user confirms before saving)
- [ ] Extracurricular tasks appear in the same feed as Canvas tasks, visually tagged by category color
- [ ] User can create persistent categories (e.g., "Beta Gamma Sigma," "McKinsey application")
- [ ] Recurring tasks supported via simple presets (weekly, biweekly, monthly)

**Why it's essential:** Without it, this is "Canvas with AI." WITH it, this is "the accountability OS for college life." The extracurricular tracker is what makes this genuinely differentiated and sticky.

---

## 6. Success Metrics

### Primary (the north star)
**Weekly Task Completion Rate** = `completed tasks / tasks with due dates this week`
- Target by end of month 1: >60% among active users
- Target by end of month 2: >70%

### Activation
- Token paste → first task visible: **<60 seconds**
- % of signups who complete onboarding: **>80%**

### Engagement (week 1+)
- Day-1 retention (return next day): **>40%**
- Day-7 retention: **>25%**
- Weekly active users / signups: **>50%**

### Qualitative
- **Sean Ellis score:** ask beta users "How would you feel if you could no longer use StudentOS?" — target **>40% say "very disappointed"** (the benchmark for product-market fit).
- At least **3 unprompted testimonials** from the 3–5 classmate alpha group by week 4.

### What we're NOT optimizing for in v1
- Signup volume (you don't want more than 30 users in month 1)
- Revenue (free during beta)
- Marketing conversion rates

---

## 7. Design Direction

### Vibe
**Clean. Calm. Reassuring. Anti-chaos.**

The emotional promise is "you're on top of things." Every screen should feel less like Notion (infinite possibility, infinite setup) and more like a focused dashboard that tells you exactly what matters next.

### Visual style
- **Color:** neutral base (warm white / off-black text), with course color-coding as the accent system. No loud brand color everywhere.
- **Typography:** a humanist sans-serif (Inter or Geist), generous line-height, comfortable reading sizes
- **Spacing:** generous. Whitespace > cramming.
- **Density:** medium — show the week at a glance but don't overload the first view
- **Motion:** subtle. Fades and slides, not bounces or springs. Nothing that gets in the way.

### Key screens (v1)
1. **Onboarding (3 steps)** — Connect Canvas → Add extracurriculars → See your week
2. **Today view (default home)** — top: "what's due today" / middle: "this week" / right sidebar or bottom drawer: quick-add input
3. **Course detail** — list of that course's tasks + the Study Q&A chat anchored to that course
4. **All tasks view** — sortable/filterable list (by course, category, due date, source)
5. **Settings** — Canvas connection, data export, delete everything

### Accessibility (v1 minimums)
- Keyboard-navigable task list
- Semantic HTML; screen-reader-friendly labels on dynamic elements
- Color-blind-safe course palette (don't rely on color alone — also show course name)
- Works at 200% browser zoom without layout break

### Mobile (v1)
- Fully responsive (no separate mobile app) — assume 40% of traffic is on phones
- Touch-friendly tap targets (44px minimum)
- Offline-viewable today's task list (bonus, not required)

---

## 8. Technical Considerations

*(Full architecture in Step 3 — this section covers the PRD-level requirements only.)*

- **Platform:** Web-first. Mobile native app deferred to v2 (React Native / Expo).
- **Browsers:** Modern evergreen (Chrome, Safari, Edge, Firefox, latest 2 versions)
- **Auth:** Email magic link + Google OAuth via Supabase Auth
- **Data freshness:** Canvas sync every 30 minutes + on-demand "Refresh now" button
- **Performance targets:**
  - Initial page load: <2s on 4G
  - Task list interactions: <100ms perceived latency
  - Study Q&A first token: <3s
- **Security / privacy:**
  - Canvas tokens encrypted at rest (AES-GCM via Supabase column encryption)
  - Never logged or exposed to the frontend after entry
  - Course content (PDFs, embeddings) scoped per-user; no cross-user data access
  - Public privacy policy before beta invites go out
  - One-click "delete everything" in Settings
  - FERPA awareness: we never share student data with third parties; AI calls are Anthropic's API (no training on our data per their commercial terms)
- **Scalability:** v1 targets <50 concurrent users; no special infra needed.

---

## 9. Constraints

| Constraint | Detail |
|---|---|
| **Timeline** | 4 weeks to working v1; week 1–2 = Canvas sync, week 2–3 = Study Q&A, week 3–4 = Extracurricular + polish |
| **Budget** | Free-tier first; acceptable to spend <$50 during build phase on API usage |
| **Team** | Solo builder (vibe-coder) with AI coding tools (Claude Code / Cursor) |
| **Scope** | HARD lock on v1 features. Anything not listed in §5 goes to v2 — no exceptions |
| **Launch gate** | Will not ship publicly until privacy policy + data-deletion + token-encryption are in place |

### Explicit NON-GOALS for v1 (what we will NOT build)
- Live audio transcription / AI note-taker
- Native mobile app
- Calendar view / time-blocking (to-do list only)
- Grade predictions
- Friend/social features (streaks, leaderboards, accountability partners)
- Payment processing (free during beta)
- Non-Canvas LMS support (no Blackboard, no Brightspace)
- Admin dashboard / institutional sales
- Email/Gmail parsing beyond the manual "paste a link" feature

Every "should we add…" request during the build gets one answer: **"yes, in v2."**

---

## 10. Definition of Done (Launch Checklist for v1)

Before the first 3 classmates get invited:

**Functionality**
- [ ] Canvas PAT connect + ICS fallback both work
- [ ] Explicit Canvas assignments sync correctly for at least 2 test accounts
- [ ] AI-suggested implicit tasks appear with sources and can be accepted/rejected
- [ ] Study Q&A chat works for at least one course with 3+ files
- [ ] Extracurricular manual add works + AI link-parse works
- [ ] Background sync job runs reliably every 30 min for 48 straight hours in staging

**Quality**
- [ ] 0 critical bugs in the core loop (sync → view → check-off)
- [ ] Mobile responsive verified on iPhone SE (smallest) and iPad (largest)
- [ ] Passes Lighthouse a11y score >90
- [ ] Error states handled: expired token, Canvas downtime, API rate limit, no internet

**Trust & Safety**
- [ ] Privacy policy page published
- [ ] Terms of service page published
- [ ] Data deletion flow works end-to-end
- [ ] Tokens encrypted at rest; never appear in logs
- [ ] Rate-limiting on Study Q&A

**Ops**
- [ ] Deployed to production domain (temporary `.vercel.app` OK for alpha)
- [ ] Error monitoring set up (Sentry free tier)
- [ ] Basic analytics (PostHog or Plausible free tier)
- [ ] README with setup instructions
- [ ] Feedback channel: Discord / Google Form / Tally linked from the app

---

## 11. Open Questions & Assumptions Flagged for User Review

I made these calls based on research + your earlier answers — push back on any of them:

1. **Vibe:** I locked "Clean, calm, reassuring, anti-chaos." If you want a more playful/energetic vibe, say so.
2. **Primary persona:** I named her Maya (Junior Business). Happy to adjust to your actual target.
3. **Pricing intent post-beta:** I assumed $5–10/month student tier. You could also try a freemium model (free tier caps AI Q&A at 20/month).
4. **Onboarding fallback:** I assumed ICS feed as the fallback when PATs are disabled. Alternative: manual "import from Canvas export" (more work).
5. **Sean Ellis score target:** 40%. Some argue 50%. 40% is the original Ellis benchmark.
6. **"AI-suggested task" UX:** I specified user must confirm each one. Alternative: auto-add but flag as "AI-inferred" with easy reject. Confirmation is safer (avoids a fake assignment making her panic); auto-add is lower-friction.

---

## Workflow Progress

- [x] Step 1: Research — `docs/research-StudentProductivityApp.md`
- [x] Step 2: PRD — `docs/PRD-StudentOS-MVP.md` ← YOU ARE HERE
- [ ] Step 3: Tech Design — NEXT
- [ ] Step 4: Agent Config (AGENTS.md)
- [ ] Step 5: Build MVP

**Next step:** Run **Step 3 — Tech Design** (`/vibe-techdesign`) to translate this PRD into a concrete architecture: database schema, API routes, component structure, and a build sequence your AI coding agent can follow.
