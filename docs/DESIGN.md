# SuperLearningProMax — Design Document

> Working name: **SuperLearningProMax** (repo: `ugh-i-hate-studying-for-exams`)
> Status: **Phase 1, ideas and goals.** No app code yet.
> Last updated: 2026-12-19

This is the living design doc for the app. It records what has been decided, what is still open, and why. It is updated as decisions are made in the project chat. The [Decision log](#12-decision-log) at the bottom has the dated history.

---

## Contents

1. [Vision](#1-vision)
2. [Who it's for](#2-who-its-for)
3. [Project rules](#3-project-rules)
4. [The core loop](#4-the-core-loop)
5. [Courses, files and exams](#5-courses-files-and-exams)
6. [Getting material in (uploads and Canvas)](#6-getting-material-in-uploads-and-canvas)
7. [The master checklist](#7-the-master-checklist)
8. [Practice: question types](#8-practice-question-types)
9. [Answering with Apple Pencil](#9-answering-with-apple-pencil)
10. [Grading, self-correction and teaching mode](#10-grading-self-correction-and-teaching-mode)
11. [Mastery and spaced repetition](#11-mastery-and-spaced-repetition)
12. [Decision log](#12-decision-log)
13. [Open questions](#13-open-questions)
14. [Risks and honest pushback](#14-risks-and-honest-pushback)
15. [Glossary](#15-glossary)

---

## 1. Vision

An all-in-one **tablet study app** for anyone who has to study hard for a test. Everything revolves around a **master checklist**: a complete list of every concept the student needs to know for a class, built automatically by AI from the student's own course materials. The app then drills the student with **AI-generated practice** on each checklist item, again and again, until the student has truly mastered it.

### Where the idea comes from

Nathan already ran this loop by hand for finals, and it worked:

1. Downloaded all slides, homework, tests and resources from a Canvas class.
2. Gave them to a Claude project.
3. Had Claude build a "checklist" of every little thing to know.
4. Had Claude generate practice tests as PDFs, repeating problems on a topic until he showed he knew it.
5. Answered the PDFs by hand in GoodNotes on an iPad.
6. Gave the marked-up pages back to Claude for grading.

The app turns that manual workflow into one simple, polished product.

### Goals

- **Learning first.** The point is understanding, not just a score. Wrong answers lead to self-correction with hints, not just a red X.
- **Simple for the user.** Upload, pick what's on the exam, practice. No setup maze.
- **Handwriting feels natural.** Answering should feel like writing in GoodNotes.
- **Nothing gets missed.** The master checklist covers every concept in the materials.
- **Know when you know it.** Clear mastery status per checklist item, backed by spaced repetition.

### Non-goals (for now)

- A general note-taking app (we only need writing for answering questions).
- A full GoodNotes replacement (see [section 9](#9-answering-with-apple-pencil)).
- Social features, shared decks, tutoring marketplaces.

---

## 2. Who it's for

**Anyone who needs to study a lot for a test.** Examples:

- College students preparing for midterms and finals.
- High school students preparing for unit tests, finals, AP exams.
- Law school applicants preparing for the LSAT, and similar standardized tests.

Design consequences:

- The app cannot assume college-only material. It must handle anything from a course's slide deck to a standardized test's prep book.
- Canvas matters most for college and many high schools; standardized-test users will rely on file uploads.
- Language and UI must work for a 15-year-old and a 25-year-old alike.

---

## 3. Project rules

Standing rules Nathan set for this project. They apply to design and code.

- If confused, ask. Don't assume.
- Present multiple versions of features and designs so Nathan can pick.
- Write safe code, always.
- The app has to be simple for the user.
- Challenge ideas and give honest feedback.

---

## 4. The core loop

```
 Upload materials ──► AI builds master checklist ──► Student picks exam focus
        ▲                                                    │
        │                                                    ▼
 New files added                                   AI generates practice
 over the year                                     (many question types)
                                                             │
                                                             ▼
                                              Student answers (Apple Pencil)
                                                             │
                                                             ▼
                                              AI grades the handwritten page
                                                             │
                                  ┌──────────────────────────┴──────────────┐
                                  ▼                                         ▼
                              Correct                                    Wrong
                                  │                                         │
                                  ▼                                         ▼
                     Mastery progress up,                 Student self-corrects with
                     item scheduled for later             hints; after 3-4 fails the
                     review (spaced repetition)           app switches to teaching mode
                                  │                                         │
                                  └──────────► Checklist updates ◄──────────┘
```

---

## 5. Courses, files and exams

**Decided (2026-12-19):**

- The student creates a **course** for each class (e.g. "Organic Chemistry II").
- Files are added to the course **over the whole term/year** as the class goes on. Each new file can add or refine checklist items.
- Each course has its own **master checklist**.
- For each **exam** in a course, the student **selects which checklist items to focus on** (e.g. "Midterm 2 covers chapters 5 to 8"). Practice for that exam only draws from those items.

### Data shape (conceptual, not final)

```
Student
 └── Course            (one per class)
      ├── Files        (slides, HW, tests, photos; added over time)
      ├── Master checklist
      │    └── Checklist item  (a concept; has mastery status + review schedule)
      └── Exam         (name, date, selected checklist items)
           └── Practice sessions
                └── Questions + handwritten answers + grades
```

### Still to decide

- Does an exam have a **date** that the app uses to pace the review schedule toward it? (Proposed by Claude, not yet confirmed.)
- Can one checklist item belong to several exams (e.g. a final that covers everything)? Likely yes.

---

## 6. Getting material in (uploads and Canvas)

**Decided:** multiple ways in. Canvas integration is a **must-have**.

### 6.1 Canvas

- **v1: personal access token.** The student generates a token in their Canvas account settings and pastes it into the app. The app then lists their courses and pulls files (slides, assignments, past tests, pages).
- **Later: "Sign in with Canvas" (OAuth).** One-tap sign-in requires each school to approve the app as a developer key. That is a partnership/sales process, so it comes after the prototype.
- Accepted by Nathan on 2026-12-19: v1 being token-based is fine.

Safety notes for when we build it:

- The token gives broad access to the student's Canvas account. Store it only in the iOS Keychain (on-device) or encrypted server-side, never in logs or plain files.
- Request only what we need (read files/courses). Let the student revoke/disconnect easily.
- Explain in plain words what the token is and what the app does with it.
- Some schools disable student-generated tokens. The app must fall back gracefully to manual upload.

### 6.2 File and photo uploads

- PDFs, slides (PowerPoint/Keynote/Google Slides exports), images, photos taken with the camera (e.g. a handout), and "anything else" where practical.
- Uploaded into a specific course.

### Still to decide

- Exact supported file types for v1.
- Whether to also allow "just type a topic" when there are no files (offered as an option, not chosen yet).

---

## 7. The master checklist

**Decided (2026-12-19):**

- **Fully automatic.** AI builds the checklist from the course files.
- **AI keeps it updated** as files are added and as the student makes progress (mastery status per item).
- **Student can edit** it if they want (rename, add, remove, merge items), but they never have to.

### What a checklist item likely holds

- The concept, in plain words (e.g. "Calculate pH of a buffer with Henderson–Hasselbalch").
- Which source files it came from (so the student can trust it and look back).
- Mastery status (see [section 11](#11-mastery-and-spaced-repetition)).
- Next review date.
- Which exams it's selected for.

### Still to decide

- How granular items should be ("every little thing" vs. grouped topics with sub-items). Probably a two-level list: **Topic → items**.
- How the app shows that the AI changed the checklist, so edits never feel like they vanished.

---

## 8. Practice: question types

Nathan wants practice to be **diverse and engaging**, not only written problems.

**Chosen (2026-12-19):**

| | Type | What it is | Notes |
|---|---|---|---|
| A | **Free response** | Work the problem on the canvas by hand | The core type, closest to the original workflow |
| B | **Multiple choice + explain why** | Pick an answer; if wrong, explain why your pick was wrong | Explaining stops guessing |
| C | **Draw / label** | Label a diagram, draw a graph, sketch a structure | Great fit for Apple Pencil |
| F | **Teach it back** ⭐ | Explain a concept in your own words; AI checks for gaps and misconceptions | **Nathan's favorite** |
| G | **Ordering / matching** | Put steps in order, match terms to definitions | Quick, good for vocab and processes |
| H | **Timed exam simulation** | A mixed mock exam under real time limits | Best right before the exam |

**Considered and not chosen:**

- D) Spot the mistake (worked solution with an error to find).
- E) Fill in the steps (partly solved problem to finish).

These can be revisited later.

### Still to decide

- How the AI picks a question type for a given item (by subject? by mastery level? student choice?).
- Whether "teach it back" is handwritten, typed, or spoken.
- Whether timed exam sims count toward mastery or are only a readiness check.

---

## 9. Answering with Apple Pencil

**Decided:**

- The student answers **in the app itself** with Apple Pencil.
- It should **feel like GoodNotes**.
- The app sends **images of the answer page** to the AI for reading and grading.

### v1 tool set (proposed by Claude, agreed in spirit)

"All of GoodNotes' gestures and shortcuts" is years of work, so v1 ships a **core set** and grows:

- Pen (a few colors and widths)
- Highlighter
- Eraser
- Lasso select (move/resize)
- Undo / redo, including two-finger tap to undo
- Pinch zoom and scroll
- Palm rejection (comes with Apple's pencil framework)

Likely built on Apple's **PencilKit**, which gives low-latency ink and many of these behaviors for free.

### Still to decide

- Exact v1 tool list (confirm the core set above).
- Page layout: question at top with space below, or question in a side panel with a blank page.
- Whether typed answers are ever allowed (e.g. for teach-it-back or accessibility).

---

## 10. Grading, self-correction and teaching mode

**Decided:**

- When the student gets something **wrong**, the app does **not** just show the answer. It **prompts the student to correct their own work**, giving **hints and help as needed**. The focus is on learning.
- After **3 to 4 failed attempts** on an item in a session, the app switches to **teaching mode** (explanations, hints, demos), then moves on and brings the item back later.

### Hint ladder (proposal)

1. "Something's off in step 2." (Locate the error.)
2. A nudge on the concept involved.
3. A worked partial step.
4. Full worked solution + teaching mode.

### AI side panel with demos (Nathan's idea)

- A **side window** where the AI can show **HTML-based demonstrations**: animations, interactive diagrams, step-by-step visuals.
- Used mainly in teaching mode and hints.
- Safety: AI-generated HTML must run in a **sandboxed web view** with no network access, no access to the student's data, and no ability to navigate away. Treat it as untrusted content.

### Still to decide

- Whether a self-corrected answer counts as "correct" for mastery (probably counts less than a first-try correct).
- How the AI marks up the student's page (circles, comments in the margin, or a separate feedback card).

---

## 11. Mastery and spaced repetition

**Decided (2026-12-19), Nathan agreed to this starting point:**

- An item counts as **learned** after **2 to 3 correct answers in a row**.
- It then comes back for review at **growing gaps** (e.g. 1 day → 3 days → 1 week → …).
- If the student fails an item **3 to 4 times in a session**, the app switches to **teaching mode** and moves on, returning to the item later.
- There is a **cap** so the app moves on for the student instead of drilling one item forever.

### Possible mastery states (proposal)

`Not started` → `Learning` → `Learned` → `Mastered` (survived spaced reviews)
with `Needs help` for items stuck in teaching mode.

### Still to decide

- Exact numbers (2 vs 3 in a row; exact gap schedule). Tune with real use.
- Whether to compress the schedule when an exam date is close.
- Whether to use a known algorithm (e.g. SM-2 or FSRS, used by Anki) or a simple custom schedule for v1.

---

## 12. Decision log

| Date | Decision |
|---|---|
| 2026-12-18 | Phase 1 started: basic ideas and goals before any code. |
| 2026-12-19 | Audience: anyone studying heavily for a test (college, high school, LSAT and similar). |
| 2026-12-19 | Uploads: Canvas integration is a must-have, plus PDFs, photos and other files. |
| 2026-12-19 | Answering: Apple Pencil in the app, GoodNotes-like feel; page images sent to AI for grading. |
| 2026-12-19 | Mastery: spaced repetition with a cap before the app moves on. |
| 2026-12-19 | Wrong answers: student self-corrects with hints; learning is the focus. |
| 2026-12-19 | Idea logged: AI side panel showing HTML demos/animations. |
| 2026-12-19 | v1 is a **basic prototype**. |
| 2026-12-19 | Canvas in v1 via **personal access token**; OAuth/school partnerships later. |
| 2026-12-19 | **iPad first, native.** Android later. |
| 2026-12-19 | Spaced repetition starting rule: 2-3 correct in a row, growing gaps, teaching mode after 3-4 fails. |
| 2026-12-19 | Students create **courses** per class; files added over the year; per exam, student picks checklist items to focus on. |
| 2026-12-19 | Checklist is **fully automatic**, AI-updated with progress; student may edit. |
| 2026-12-19 | Question types chosen: free response, MC + explain why, draw/label, **teach it back (favorite)**, ordering/matching, timed exam sim. |
| 2026-12-19 | Design doc kept in this repo as `docs/DESIGN.md`. |

---

## 13. Open questions

Nothing here is decided. Each will get options to pick from.

### Product
- **Pricing / business model:** free with limits + subscription, one-time purchase, or something else? (Undecided.) AI costs per student are real, so this affects design.
- **App name.** "SuperLearningProMax" is the working name.
- Exam dates and pacing (see [section 5](#5-courses-files-and-exams)).
- "Just type a topic" mode with no files?

### Technical
- **AI provider(s)** for checklist building, question generation, handwriting reading and grading. Needs strong vision (handwriting, diagrams, math).
- **Backend:** hosted service vs. mostly on-device; database; file storage.
- **Accounts:** sign in with Apple / Google / email; under-13 and under-18 rules (high schoolers are in the audience).
- **Payments:** Apple In-App Purchase rules apply on iPad for digital subscriptions.
- **Sync:** iPad only at first, or also web/phone for reviewing the checklist?
- **Offline:** can a student practice without internet? (Grading needs the AI, so probably limited.)

### Privacy and safety
- Student materials may include copyrighted slides and personal info. Where are files stored, for how long, and who can see them?
- Minors' data (COPPA in the US for under-13; FERPA considerations with school data).
- Canvas token storage (see [section 6.1](#61-canvas)).
- Sandboxing AI-generated HTML demos (see [section 10](#10-grading-self-correction-and-teaching-mode)).

---

## 14. Risks and honest pushback

Recorded so they don't get lost:

- **Handwriting is the magic and the hardest part.** Reading messy handwriting, math notation and diagrams reliably is hard. The prototype should test AI grading on real handwritten pages early.
- **"All GoodNotes gestures" is years of work.** Start with the core set in [section 9](#9-answering-with-apple-pencil).
- **Canvas access is controlled by schools.** Token-based works for many students but not all. Uploads must always work as a fallback.
- **Android pencil support is weaker.** That's why iPad goes first.
- **AI cost per student** could be high (vision grading on every page). Pricing must cover it.
- **AI mistakes.** A wrong checklist item or wrong grading can teach the wrong thing. The app should show sources and let students flag "this grade is wrong".
- **Scope.** The full vision is big. v1 must be a thin, working prototype of the core loop.

---

## 15. Glossary

- **Course:** one class (or one standardized test) the student studies for.
- **Master checklist:** every concept for a course, built and maintained by AI.
- **Checklist item:** one concept on the checklist, with its own mastery status.
- **Exam:** a test within a course; the student selects which checklist items it covers.
- **Teaching mode:** what the app switches to after repeated fails: explanations, hints, demos.
- **Spaced repetition:** reviewing items at growing time gaps so they stick long-term.
- **Personal access token:** a key a student generates in Canvas so an app can read their account.
