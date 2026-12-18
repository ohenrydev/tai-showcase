# Tai 体

**Strength training on your phone, built for karate practitioners and for anyone who wants to get stronger, healthier or leaner.**

Tai is a mobile-only Progressive Web App. You answer a few questions about your goal, experience, health and where you train (gym, home or park, even with no equipment). It builds a plan for you, then guides each workout step by step: warm-up, sets, rest, effort and progression. You log everything with taps. No typing during a workout, no account, no server. Your data stays on your phone.

**Try it:** [taitraining.vercel.app](https://taitraining.vercel.app) (open it on a phone; the interface is in Brazilian Portuguese).

> **About this repository.** The source code of Tai is private. This repo tells the story of the project and documents how it was built. It is also the public place to **request features and report bugs** through [Issues](../../issues).

---

## Screenshots

| Today | Onboarding | Plan |
|---|---|---|
| ![Today screen](docs/screenshots/home.png) | ![Onboarding](docs/screenshots/onboarding.png) | ![Weekly plan](docs/screenshots/plan.png) |

| Workout | Rest timer | Library |
|---|---|---|
| ![Guided workout](docs/screenshots/workout.png) | ![Rest timer](docs/screenshots/rest-timer.png) | ![Exercise library](docs/screenshots/library.png) |

---

## Features

- **Personal plan in minutes.** Goal, experience, age range, a short health check, place and equipment. The simplest equipment comes first.
- **Train anywhere.** Gym, home or park. Every exercise has alternative names, a movement pattern and safe substitutes.
- **Guided workout.** Warm-up with a short prep before each step, one-tap set logging, rest timer, effort check and automatic progression.
- **Training methods built in.** Double progression, test sets, rest-pause, alternating sets (supersets) and "Ponto Zero", a controlled pause in the lowering phase.
- **Goals that change the plan.** Aesthetics, aesthetics plus karate, karate performance, high kicks, health and quality of life, fat loss, and a metabolic track.
- **Gentle start.** A 4-week adaptation period for people who are new, coming back after a break, 60+ or under 18.
- **High-kick routine** with a wall test to measure your range over time.
- **Extras:** core, wrists and mobility.
- **Heart rate over Bluetooth.** Connect a chest strap, see the curve with your sets marked on it, and get plain-language comments.
- **Progress and history** for every session.
- **Your data, your phone.** Export a backup file and restore it on another device.
- **Light, dark or automatic theme.** Larger text option. Screen stays awake during workouts.

---

## Why it exists

Most training apps are built for the gym and for people who already know what they are doing. Karate practitioners have different needs. They train in the dojo several times a week, they need strength that helps kata and kumite, and they want high kicks without getting hurt. Many also have friends and family who want to start exercising but feel lost in a gym app.

Tai started as a strength app for karate. Over time it grew to cover beginners, older adults and people who want to lose fat, because those were the people asking for it. I practice karate, and I test every release on myself first, in my own training and at the dojo. Feedback from other users drives most of the rest.

The app suggests. It does not diagnose. There is no calorie burning talk, no BMI labels and no medical promises.

---

## How it was built

### Stack

- **Vite 8, React 19, TypeScript in strict mode.** Unused imports break the build on purpose.
- **Zustand** for state, persisted on the device.
- **vite-plugin-pwa (Workbox)** for install and offline support.
- **Vitest** for tests.
- **lucide-react** icons, Inter and Barlow Condensed fonts, self-hosted.
- Hosted on **Vercel** as a static site.

### Architecture

A single-page app with hash routing and no backend. The code splits into three layers:

- **Domain logic, pure TypeScript.** Plan generation, adaptation phases, progression rules, superset pairing, heart rate analysis and the workout flow live in plain modules with no UI. This is where most of the tests point.
- **Data.** A catalog of about 210 exercises split by context (gym, anywhere, kicks, health), plus guided warm-up and cool-down, extras, a glossary, training principles and curated video searches.
- **Screens and components.** Each screen keeps its logic in a separate pure file when it gets complex (onboarding is one example), so it can be tested without rendering.

A few ideas carry the design:

- **Bodyweight ladders.** Each bodyweight exercise points to an easier and a harder step. Beginners only get level 1. The generator steps down for people who are new or inactive.
- **Stored plan vs. what you see.** The saved plan is the "full" version. A single function adjusts sets, rest and intensity for the current phase. Every screen that shows a workout uses that same function, so the numbers never drift between screens.
- **A context object decides what is allowed.** Equipment, health restrictions, no jumping, no max tests, no karate vocabulary. Exercise swaps pass through it too.
- **People who do not practice karate never see karate terms.** Labels switch based on the profile.

### Data on the device

- No account and no server. Everything is in the browser's local storage.
- The persisted store is versioned, with a migration function for every format change. Backups use the same format, so old exports still restore.
- Health answers never leave the phone.
- The app works offline after the first visit. App files are precached, and exercise illustrations are cached on first use.
- Heart rate uses **Web Bluetooth** with the standard Heart Rate service. It works in Chrome on Android. Safari on iPhone does not support it, and the app says so.

### Testing and CI

- **18 test files** covering plan generation, goals, adaptation phases, progression, ladders, warm-up content, extras, heart rate analysis, sensors, the workout flow, store migrations, onboarding logic and theme.
- **Content tests, not only code tests.** One test checks that every exercise illustration matches a manual visual review. Another checks that the color palette in code matches the CSS and passes WCAG contrast.
- **GitHub Actions** runs type check, the full test suite and a production build on every push and pull request.
- **Deploy checklist.** Types, tests and build must pass. After deploy, the bundle hash in production is compared with the local build.
- **Phone-sized checks.** Every screen is checked at 375×812 and 375×667, in light and dark mode.

### Research first

Changes to the **training method** are not made on instinct. Each one starts with a written research review. Every claim has a source link and a strength-of-evidence label, plus a section on popular myths and what the app should and should not say. Seventeen reviews are documented so far:

- Alternating sets
- Fat loss, plus an update covering GLP-1 medication
- Metabolic conditions
- Flexibility and strength for high kicks (two reviews)
- Warm-up and cool-down
- Age, recovery and adaptation period
- Pre-exercise health screening
- Health and quality of life from 50 to 75+
- Bodyweight progression ladders
- A proposal with the owner's decisions recorded and dated
- A detailed spec for the third major release
- Free and paid exercise media (licenses and prices, two reviews)
- YouTube videos inside the app
- Heart rate during strength training

When the evidence does not support a rule, the docs say so. For example, the 4-week adaptation period is marked as an inference from the studies, not a tested protocol. Age does not cap progression, because the evidence does not support that. It only adds caution at the two ends of the age range.

UX work is documented the same way: a layperson audit, two navigation walkthroughs, a review of every exercise figure, a workout flow design, and a light theme and brand review.

### AI-assisted development

Tai is built with **Claude Code** as a pair. The repo is set up so an agent can work safely on its own:

- **Agent instructions** (CLAUDE.md and AGENTS.md) hold the product rules, architecture map, non-obvious concepts and a list of traps already hit.
- **Project skills** turn repeated work into checklists:
  - **deploy**: types, tests, build, push, deploy, then verify the live bundle.
  - **add-exercise**: required fields, ladder links, figure and video rules, which tests protect what.
  - **method-change**: research with sources, independent verification of each source, proposal, decision questions, and only then implementation.
  - **ui-walkthrough**: use the app as a beginner in a phone-sized browser and report what confuses, what overlaps and what breaks.
- **Clear lines between agent work and human decisions.** Bugs, UX, copy and deploys go ahead without asking. Changes to the training method need a decision from the owner first.
- **Research by agents, verified by agents.** One agent researches a topic, another opens each URL and marks each claim as confirmed, partial, not found or wrong.

---

## Design decisions and trade-offs

- **Mobile only, taps only.** No desktop version. Logging a set takes one tap, and touch targets are at least 44 px for one-handed use. You type only to search or to enter a load the first time. This keeps the workout screen simple but rules out power-user layouts.
- **No backend.** No accounts, no sync, no data to protect on a server. The cost: users must export a backup to move devices. The app has a guided export and restore flow for that.
- **Right figure or no figure.** If there is no trustworthy illustration for an exercise, the app shows step-by-step text instead. Stick figures were removed from all user screens. Fewer pictures, but none that teach the wrong movement.
- **License-safe media only.** Illustrations come from CC BY-SA and CC BY sources with clear terms. Libraries with unclear photo rights were rejected after a licensing review, even though they had more coverage.
- **Evidence over trends.** No fat-burning zones, no calorie counts, no age limits the research does not support. Heart rate is shown as a curve and compared only with your own past sessions.
- **Health screening that guides, not blocks.** Six yes/no questions. A "yes" to a warning sign shows a "talk to your doctor" card and offers only the gentle mode until the user confirms. The app never locks anyone out.
- **Brand-neutral look.** The visual identity was reviewed and reworked so the app reads as a clean sports product for any dojo, while keeping the karate vocabulary for those who want it.
- **Strict types and versioned state.** Slower to change the data format, but no silent data loss for people who have months of history on their phone.

---

## Status

Tai is live and in active use. Development has been steady since October 2026, shipped in stages.

Known next steps from the project docs:

- Record videos for the exercises that still have no approved figure.
- Keep working through feedback from users and new walkthrough findings.

---

## Request a feature or report a bug

Open an [Issue](../../issues). Short and concrete works best:

- **Bug:** what you did, what you expected, what happened. Add your phone model and browser, and a screenshot if you can.
- **Feature:** what you want to do in the app and why. Training method requests are welcome. They go through the research step before anything ships.

Please do not include personal health details in Issues. Issues are public.

---

## Credits

Exercise illustrations: Everkinetic and Bryl Lim (Workout Guide), CC BY-SA 4.0. Karate drawings: Judcosta (Wikimedia Commons), CC BY 3.0.

## License

Copyright © 2026 Henrique Martins. All rights reserved.

This repository contains documentation only. Tai is not open source. The text and images here may not be reused without permission. The illustration credits above keep their own licenses.

---

Built by **Henrique Martins** ([@ohenrydev](https://github.com/ohenrydev)), Tech Lead and Platform Engineer, Curitiba, Brazil.
