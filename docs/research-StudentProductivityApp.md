# Research: AI Student Productivity App (working title — TBD)

> **Working codename:** `StudentOS` / `ClassOS` / `Kairos` — user to choose.
> **Author:** Vibe-coding workflow, Step 1 (Research)
> **Date:** 2026-04-14
> **Tech level:** Vibe-coder | **Timeline:** 2–4 weeks to v1 | **Budget:** Free-tier first
> **Platform:** Web MVP → mobile follow-up

---

## 1. Executive Summary

**The idea in one line:** A Canvas-aware AI accountability system for college students that auto-parses assignments + implicit deadlines from announcements/syllabus, unifies them with extracurricular commitments, and lets students ask questions against their course materials.

**Verdict: GREEN LIGHT.** The market is massive and rising fast, the differentiation is real, and a lean v1 is achievable in 2–4 weeks IF scope is tightly held.

**Why this wins:**
- **78% of US college students now use AI study tools** (up from 23% in 2023) — adoption is no longer the barrier.
- Existing tools are either *generic* (Notion, Todoist, ChatGPT) or *single-purpose* (StudyFetch, Quizlet AI). **None are Canvas-native + life-aware.**
- The "implicit assignment" angle (readings mentioned in announcements, syllabus line-items that aren't formal assignments) is a concrete pain nobody else is solving.
- Extracurricular tracking in the same system turns this from a "study app" into an "accountability OS" — bigger moat, more sticky.

**Biggest risk:** Canvas OAuth institutional approval — SOLVED via personal access tokens for v1 (see §4).

---

## 2. Market Analysis

### Market size & momentum
- ~19M US college students; **~15M already use AI study tools** (78% adoption per 2025 NCES study).
- Students report **10–15 hrs/week saved** with AI study tools — a concrete, measurable wedge.
- Jan 2026 Brookings meta-review of 50 studies: AI tutoring matches human-tutor effectiveness in learning gains.

### Willingness to pay
- StudyFetch Base $7.99/mo, Premium $11.99/mo — students ARE paying.
- Quizlet Plus $7.99/mo. Perplexity Education Pro $10/mo (50% off standard).
- Google + Gemini, and Claude for Students, are giving away Pro tiers to students — meaning *raw AI access* is commoditized. The value is in the **workflow wrapper**, not the model.

### Your target wedge: the "Canvas + Life Consolidator"
You are NOT competing with StudyFetch on "best AI study chat." You are competing with the student's current chaos: 3 browser tabs (Canvas, Google Cal, Notion) + a paper to-do list + ChatGPT in a separate tab.

---

## 3. Competitive Landscape

| Competitor | Strength | Where they lose to you |
|---|---|---|
| **Notion** | Infinitely flexible, students love it | Requires hours of setup; doesn't know about your Canvas courses |
| **Todoist** | Natural-language task entry, reliable | Pure tasks — no notes, no study, no Canvas integration |
| **StudyFetch** | AI chat over uploaded lecture files | You must manually upload — no Canvas sync; no task mgmt |
| **Quizlet + AI** | Flashcards + AI explain | Study-only; zero task/deadline awareness |
| **ChatGPT Plus / Claude** | General-purpose AI | Doesn't know your classes, deadlines, or life |
| **YouLearn** | AI tutor on uploaded materials | Same gap as StudyFetch |
| **Motion** | AI auto-scheduling of tasks | Built for professionals, no Canvas, $34/mo |
| **Canvas Student app** | Official, free | Just a viewer — no AI, no task intelligence, no extracurriculars |

### The "jobs to be done" your app owns
1. *"Tell me everything I actually need to do this week — including the stuff my professor only mentioned once in an announcement."*
2. *"Let me ask questions about my classes without uploading anything."*
3. *"Hold me accountable for my internship application and my club deadline, not just homework."*

Nobody on the above list does all three.

---

## 4. Technical Recommendations (Vibe-Coder Friendly)

### Canvas Integration — the KEY decision
Canvas offers three access patterns. Here's the realistic path for each phase:

| Approach | How it works | Good for | Downsides |
|---|---|---|---|
| **Personal Access Token (PAT)** | Student generates a token in Canvas Settings, pastes into your app | **MVP / v1** — no institutional approval needed, scope = everything the student can see via web UI | Students must manually paste; some institutions disable this feature |
| **ICS calendar feed URL** | User pastes their per-user iCal URL | Simple deadline sync, zero-auth | Read-only, calendar events only, no assignment bodies/announcements |
| **Full OAuth2 Developer Key** | You register an app with each school's Canvas admin | Scale / v2 / institutional sales | Each school must approve; slow process; blocks v1 |

**Recommendation for MVP:** Support **PAT + ICS as fallback**. Ship that in week 1. OAuth comes later when you're selling to schools.

### Recommended MVP Stack (free-tier first)
| Layer | Pick | Why |
|---|---|---|
| Frontend | **Next.js 15 (App Router) on Vercel** | Free tier, SSR, great for vibe-coders with AI copilots |
| Auth | **Supabase Auth (magic link + Google)** | Free, 5-min setup, works with Next.js |
| Database | **Supabase Postgres + pgvector** | Free tier (500MB); pgvector lets you do RAG for Study Q&A in one DB |
| AI model | **Claude Sonnet (primary) + Haiku (cheap tasks)** | Sonnet for assignment parsing + Study Q&A; Haiku for classification/extraction. Anthropic has student credits. |
| Cron / jobs | **Vercel Cron (free)** or **Supabase Edge Functions** | Periodic Canvas sync |
| Canvas client | Custom TypeScript wrapper around Canvas REST API | No good off-the-shelf npm lib — but API is well-documented |
| Notifications (v1) | Email via **Resend** free tier | Free 3k/mo; mobile push comes with mobile app |

### What you DO NOT need for v1
- No Kubernetes, Docker, AWS, backend framework, GraphQL, microservices
- No mobile app yet
- No live transcription (you deferred this — smart call; real-time audio = 2-week project alone)
- No payment processing (v1 is free for beta testers)

---

## 5. MVP Feature Prioritization

You picked the right three. Here's how they sequence:

### v1 (Weeks 1–4) — the 3 features you chose
1. **Canvas Sync + Auto-TDL (Week 1–2)**
   - Accept Canvas PAT or ICS URL
   - Poll assignments endpoint every 30 min
   - Use Claude to scan announcements + syllabus files for *implicit* deadlines ("Complete reading before class Thursday")
   - Unified to-do list with course color-coding, due dates, priority
2. **Study Assistant Q&A (Week 2–3)**
   - Ingest Canvas course files (PDFs, slides, pages) into pgvector
   - Chat UI with per-course scope toggle
   - "Ask about CHEM 201" vs "Ask across everything"
3. **Extracurricular Tracker (Week 3–4)**
   - Manual-add items (club meeting, internship app deadline, research meeting)
   - Same to-do list as Canvas items — one unified feed
   - Optional: paste a Gmail thread or Notion link and have AI extract action items

### v2 (post-MVP, order of punch)
4. Mobile app (React Native / Expo — reuses the same Next.js API)
5. AI class note-taker (live audio → notes)
6. Calendar view + time-blocking suggestions
7. Study plan generator ("You have a chem exam in 8 days — here's a daily plan")
8. Accountability streaks + friend/roommate check-ins
9. Grade prediction + "what do I need on the final"
10. Multi-LMS (Blackboard, Brightspace) expansion

---

## 6. Risk Assessment & Mitigation

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Student's school disables personal access tokens | Low-Med | High | Fall back to ICS feed; document manual import path; add "contact your IT" flow |
| Canvas API rate limits (3000 req/hr per token) | Low | Med | Cache aggressively; sync incrementally; debounce |
| AI hallucinates a "fake assignment" from an announcement | Med | Med | Always show source sentence + link to Canvas item; never auto-commit without user confirmation for AI-inferred tasks |
| FERPA / student data privacy | Med | High | Store only what's needed; encrypt course content at rest; add a public privacy policy; offer a "delete everything" button |
| Scope creep kills 4-week timeline | **HIGH** | HIGH | Use AGENTS.md (step 4) to lock scope; cut note-taker & mobile ruthlessly |
| AI API cost spikes with real users | Low (beta = tiny users) | Low in v1 | Use Haiku for extraction, Sonnet only for Q&A; cache embeddings |
| Students won't paste their token (trust) | Med | Med | Open-source the repo or the Canvas client lib; show "we store this encrypted and never log it"; provide a 30-sec screencast |

---

## 7. Cost Estimates

### Build phase (0–5 users, 2–4 weeks)
| Item | Cost |
|---|---|
| Vercel (Hobby) | $0 |
| Supabase (Free tier) | $0 |
| Anthropic API (dev usage) | ~$5–20 (one-time, you burn this figuring out prompts) |
| Domain (optional) | $12/yr |
| **Total build cost** | **< $25** |

### Running phase (5–50 beta users)
| Item | Cost |
|---|---|
| Vercel | $0 (unless you exceed 100GB bandwidth) |
| Supabase | $0 (unless you exceed 500MB DB or 5GB bandwidth) |
| Anthropic API | ~$10–40/mo (50 users × moderate usage) |
| Resend email | $0 (3k emails/mo free) |
| **Total monthly** | **$10–40/mo** |

### Scale phase (500+ paying users)
| Item | Cost |
|---|---|
| Supabase Pro | $25/mo |
| Vercel Pro | $20/mo |
| Anthropic API | $200–800/mo (depends on engagement) |
| Revenue @ $7.99/mo × 500 | $3,995/mo |
| **Net margin estimate** | **~75%** |

At $7.99/mo pricing matching StudyFetch, you hit ramen-profitable around 50 paid users. Scale economics are strong.

---

## 8. Key Strategic Decisions to Lock in PRD (Step 2)

1. **Positioning statement.** Pick one: *"The Canvas-native student OS"* vs *"Your AI accountability coach for school + life"* vs *"The last productivity app you'll ever need in college"*.
2. **First-user persona.** Stay college-specific (not high school, not grad school) for v1. Business + STEM are fine co-targets since the app is discipline-agnostic.
3. **Monetization path.** Free forever during beta; $5.99/mo student tier post-beta (undercut StudyFetch); $0 on-campus referral program.
4. **Launch audience.** Your own campus's Reddit/Discord + 3 classmates. Don't run a Product Hunt launch for v1.
5. **Naming.** Still TBD — suggest something short, pronounceable, not generic. See Appendix A for options.

---

## 9. Next Steps

Your research is saved to `docs/research-StudentProductivityApp.md`.

**Workflow Progress:**
- [x] Step 1: Research ← DONE
- [ ] Step 2: PRD ← NEXT
- [ ] Step 3: Tech Design
- [ ] Step 4: Agent Config
- [ ] Step 5: Build MVP

**Next step:** Run Step 2 (PRD) to turn these findings into a crisp product requirements doc. This is where we lock: feature scope, user stories, success metrics, and non-goals.

---

## Appendix A — Naming options (pick or propose)

| Name | Vibe | Domain likely? |
|---|---|---|
| **Kairos** | Greek "the right moment" — elegant, productivity-coded | .ai / .app may be taken |
| **Syllabus** | On-the-nose; memorable | Taken as a product already |
| **Cadence** | Rhythm, accountability | Common word |
| **Stride** | Momentum | Common |
| **Klass** | Short, student-y | Likely available |
| **Lumen** | Light/clarity | Used by other apps |
| **Brio** | Energy/verve | Available variants |
| **Outline** | Clear, study-coded | Common |
| **Nudge** | Accountability angle | Common |
| **Chapter** | Academic feel | Common |

Pick one that's short (≤8 chars), easy to say on a phone call, and where `.app` or `.ai` domain is findable. You can rename later — but it gets harder after you have users.

---

## Sources

- [Canvas LMS OAuth2 Developer Keys](https://developerdocs.instructure.com/services/canvas/oauth2/file.developer_keys)
- [Canvas OAuth2 Overview](https://developerdocs.instructure.com/services/canvas/oauth2/file.oauth)
- [Canvas Calendar Events API (incl. ICS feeds)](https://canvas.instructure.com/doc/api/calendar_events.html)
- [Canvas Users API](https://www.canvas.instructure.com/doc/api/users.html)
- [Best AI Study Apps for Students 2026 (LectureScribe)](https://lecturescribe.io/blog/best-ai-study-apps-students-2026)
- [Best AI Tutor Apps for College Students 2026 (YouLearn)](https://www.youlearn.ai/blogs/best-ai-tutor-apps-college-students-2026)
- [Notion vs Todoist for Students 2026 (Nuclino)](https://www.nuclino.com/solutions/notion-vs-todoist)
- [Todoist Ramble (voice-to-tasks, Jan 2026)](https://www.usemotion.com/blog/notion-vs-todoist)
- [Canvas LMS Alternatives 2026 (G2)](https://www.g2.com/products/canvas-lms/competitors/alternatives)
