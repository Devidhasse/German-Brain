# German Brain

**An AI-tutored German course that remembers what each learner gets wrong.**

A personal project I designed and built for two learners: me (B1) and my wife Agnieszka (B2).
It covers a 261-topic curriculum from A0 to C2. The teacher is an LLM: Claude, with OpenAI Codex as a fallback.
It writes the exercises, grades every answer, explains the mistake and answers free questions.

> The source code is in a private repository. This repo is a showcase: what the app does, how it is built, and how I built it.

<p align="center">
  <img src="media/demo.gif" width="320" alt="A learner answers 'ihn', and the AI teacher corrects it to 'ihm' and explains why">
</p>
<p align="center"><sub>Real recording, real AI teacher (Claude). The learner writes «ihn», and the teacher corrects it to «ihm» and explains the dative. The wait for the AI's reply is cut short. <a href="media/demo.mp4">MP4 version</a></sub></p>

## What it does

- **Lessons per topic** in three steps: placement check → exercises → final test. If you get the placement check fully right, you skip the exercises.
- **Corrections that teach.** Each answer gets a verdict, the correct sentence, a letter-level diff (`dem → den`), the reason and the rule. Small typos count as «almost», and `ss` is accepted for `ß`.
- **Ask the teacher** anything mid-lesson, in plain German.
- **Spaced repetition.** Topics come back after 1, 7 and 30 days, then at doubling intervals. A failed topic comes back the next day, and every mistake goes to a personal review list.
- **Vocabulary.** Tap any German word to save it. Three high-frequency verbs of the day: the ones you know never come back.
- **Daily mission, streaks, progress dashboard, writing tasks and an exam simulation.**
- **The interface is in German** for both learners. Translations on demand go into each learner's own language: Spanish for me, Polish for Agnieszka.
- Mobile-first, and used from our phones over the home Wi‑Fi.

| Who's learning today? | A lesson | A correction | Ask the teacher |
|:-:|:-:|:-:|:-:|
| <img src="media/login.png" width="190"> | <img src="media/lesson.png" width="190"> | <img src="media/correction.png" width="190"> | <img src="media/ask-teacher.png" width="190"> |

## Architecture

```
 Phone / laptop (home Wi-Fi)
          │
          ▼
 ┌──────────────────────────────┐        ┌──────────────────────────┐
 │  Next.js 16 app (React 19)   │        │  Tutor engine (fallback) │
 │  server actions + services   │──────▶ │  1. Claude Code CLI      │
 │  lesson · learner · vocab    │  JSON  │  2. OpenAI Codex CLI     │
 │  scheduler · auth · i18n     │ ◀──────│  (fake engine for tests) │
 └──────────────┬───────────────┘ schema └──────────────────────────┘
                │ Drizzle ORM
                ▼
        SQLite (one file) ──▶ automatic + manual backups
                ▲
   Curriculum: 261-topic A0–C2 guide (Markdown), parsed at start
```

- **One machine, no cloud.** It runs on a home PC, with a single SQLite file and automatic backups.
- **Layered services.** The UI calls server actions. Server actions call plain TypeScript services: lesson, learner, vocab and scheduler. Only the services touch the database or the tutor.
- **The scheduler is a pure module.** The review intervals live in one place and are unit-tested in isolation.
- **Auth:** profile login with an optional 4-digit PIN (scrypt hash, lock-out after 5 failures) and HMAC-signed session cookies.

**Stack:** Next.js 16 · React 19 · TypeScript · SQLite (better-sqlite3) + Drizzle ORM · Zod · Vitest · Playwright + axe-core.

## How it uses Claude and Codex

The app does not call a paid API. It runs the **Claude Code** and **Codex** command-line tools in headless mode with our existing subscriptions, so there are no API keys and no extra cost.

- **Every call has a contract.** Each tutor operation (explain, generate exercises, grade, translate, write a reading text, dictation…) has a Zod schema. The schema is also sent to the model as a JSON Schema (`--json-schema` for Claude, `--output-schema` for Codex). A reply that doesn't match it is rejected and never reaches the learner.
- **Fallback chain.** Claude goes first. If it hits a usage limit or fails, the same request goes to Codex. The order is set in one environment variable.
- **Right model for the job.** Short, frequent calls (grading, vocabulary, translation) use a fast model, Haiku. Explanations and content use Sonnet.
- **Locked down.** Both CLIs run in an empty working folder, with no saved session. Claude also runs with no tools and in safe mode.
- **Prepared ahead.** While the learner looks at the home screen, the next topics are generated in the background, so lessons open instantly.
- **A fake tutor** gives fixed, predictable answers for tests and demos, so the test suite never spends subscription quota.

## Spec-driven development with AI agents

I built the app with AI coding agents (Claude Code and Codex), under a **spec-driven** workflow rather than ad-hoc prompting:

1. **Constitution:** the project's non-negotiable rules, written so they can be tested. For example: never call the real tutor in tests, every AI output is validated, accessibility floor.
2. **Spec:** what and why, with numbered acceptance criteria (AC1…AC53).
3. **Clarify → Plan → Tasks:** open questions get resolved, then the work becomes a technical plan and ordered tasks.
4. **Implement** with tests first, then a **review** of each task, scaled by risk.
5. **Verify:** a dated verification record per feature, with evidence before anything is called done.

All of these documents live in the repo next to the code, so every feature can be traced from its acceptance criterion to its test.

## Tests

- **353 unit and integration tests** (Vitest): scheduler, grading rules, the typo / «almost» logic, auth, the tutor fallback and its schemas, the database repositories.
- **End-to-end tests** (Playwright) that walk a full learner journey on a 360 px mobile screen, with the fake tutor and a fresh database.
- **Automated accessibility checks** (axe-core) on every key screen.
- `npm run verify` runs lint, type checking and tests. `npm run smoke:tutor` runs a short live check against the real Claude and Codex.

## Numbers

| | |
|---|---|
| Curriculum | 261 topics, A0 → C2 |
| Built in | ~3 weeks (Oct–Nov 2026), 80 commits |
| Tests | 353 unit/integration + end-to-end + accessibility |
| Users | 2 (personal project) |

---

*Built by David. The source is private. Happy to walk through it in a call.*
