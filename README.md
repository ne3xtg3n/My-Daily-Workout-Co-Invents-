# SelectTech 20-Minute Program

A comprehensive, open-source 12-week training plan optimized for Bowflex SelectTech adjustable dumbbells (e.g., 552 or 1090 models). This program builds strength, improves conditioning, and enhances muscle definition through progressive overload, all in efficient 20-minute sessions. It's beginner-to-intermediate friendly, with built-in customizations for scalability.

Inspired by official Bowflex guides, popular dumbbell routines (e.g., from Muscle & Strength and Nourish Move Love), and user feedback from communities like Reddit. This repo turns a simple plan into an interactive "app" via GitHub Pages—a static website for browsing weeks/days, tracking progress, and viewing exercise demos. Navigation is fully internal: clicking a week/day loads the content from repo files via JS fetch, rendering it on the page without external redirects.

All workouts are now fully detailed in each `/program/week-XX.md` file—no summaries or "same as" references; every day is explicitly listed with exercises, notes, and progression cues. Anchors ensure direct jumps to days.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/issues)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/network)
[![GitHub stars](https://img.shields.io/github/stars/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/stargazers)

## Key Features
- **Duration & Frequency**: 12 weeks, 4 days/week (plus optional active recovery), 20 minutes/session.
- **Equipment**: SelectTech dumbbells + floor space (optional bench for variations).
- **Goals**: Progressive strength building, endurance, power, and definition.
- **Interactivity**: GitHub Pages site with clickable calendar for weeks and days, progress tracker (via local storage JS), and embedded YouTube demos.
- **Tracking**: CSV templates importable to apps like Google Sheets or Strong; web-based logger.
- **Customizations**: Substitutions for injuries, beginner/advanced scaling, and RPE-based progression.
- **Enhancements**: Exercise library with form cues from official Bowflex manuals, video links, and gifs (contribute via PRs).

## Quick Start
1. **Fork/Clone the Repo**: Customize for yourself.
2. **Enable GitHub Pages**: In repo settings, source from main branch (root).
3. **Access the App**: Visit `https://yourusername.github.io/selecttech-20min-program/`.
4. **Navigate Workouts**: Click a week in the calendar to expand days, then click a day to load and scroll to it from the repo's Markdown file (internal fetch).
5. **Track Progress**: Use the built-in JS tracker or `/logs/` CSVs.
6. **Contribute**: Add gifs to `/assets/`, suggest variations, or fix bugs via issues/PRs.

> **Pro Tip**: For mobile, add to home screen as a PWA-like app. Import CSVs to Excel for offline tracking. Pair with nutrition apps for full results.

## Table of Contents (Clickable Navigation)
For quick access in the repo, use these links to view files on GitHub. In the web app, navigation is dynamic and internal.

- **[Week 1: Foundation](program/week-01.md)**
  - [Day 1: Full Body](program/week-01.md#day-1--full-body)
  - [Day 2: Core + Lower](program/week-01.md#day-2--core--lower)
  - [Day 3: Upper Body](program/week-01.md#day-3--upper-body)
  - [Day 4: Active Recovery](program/week-01.md#day-4--active-recovery-optional)
- **[Week 2: Foundation](program/week-02.md)**
  - [Day 1: Full Body](program/week-02.md#day-1--full-body)
  - [Day 2: Core + Lower](program/week-02.md#day-2--core--lower)
  - [Day 3: Upper Body](program/week-02.md#day-3--upper-body)
  - [Day 4: Active Recovery](program/week-02.md#day-4--active-recovery)
- **[Week 3: Foundation](program/week-03.md)**
  - [Day 1: Full Body](program/week-03.md#day-1--full-body)
  - [Day 2: Core + Lower](program/week-03.md#day-2--core--lower)
  - [Day 3: Upper Body](program/week-03.md#day-3--upper-body)
  - [Day 4: Active Recovery](program/week-03.md#day-4--active-recovery)
- **[Week 4: Foundation (Deload/Micro-Test)](program/week-04.md)**
  - [Day 1: Full Body](program/week-04.md#day-1--full-body)
  - [Day 2: Core + Lower](program/week-04.md#day-2--core--lower)
  - [Day 3: Upper Body](program/week-04.md#day-3--upper-body)
  - [Day 4: Active Recovery](program/week-04.md#day-4--active-recovery)
- **[Week 5: Strength & Endurance](program/week-05.md)**
  - [Day 1: PUSH](program/week-05.md#day-1--push)
  - [Day 2: PULL + LEGS](program/week-05.md#day-2--pull--legs)
  - [Day 3: CORE & STABILITY](program/week-05.md#day-3--core--stability)
  - [Day 4: Active HIIT](program/week-05.md#day-4--active-hiit-no-weights)
- **[Week 6: Strength & Endurance](program/week-06.md)**
  - [Day 1: PUSH](program/week-06.md#day-1--push)
  - [Day 2: PULL + LEGS](program/week-06.md#day-2--pull--legs)
  - [Day 3: CORE & STABILITY](program/week-06.md#day-3--core--stability)
  - [Day 4: Active HIIT](program/week-06.md#day-4--active-hiit)
- **[Week 7: Strength & Endurance](program/week-07.md)**
  - [Day 1: PUSH](program/week-07.md#day-1--push)
  - [Day 2: PULL + LEGS](program/week-07.md#day-2--pull--legs)
  - [Day 3: CORE & STABILITY](program/week-07.md#day-3--core--stability)
  - [Day 4: Active HIIT](program/week-07.md#day-4--active-hiit)
- **[Week 8: Strength & Endurance (Test Week)](program/week-08.md)**
  - [Day 1: PUSH](program/week-08.md#day-1--push)
  - [Day 2: PULL + LEGS](program/week-08.md#day-2--pull--legs)
  - [Day 3: CORE & STABILITY](program/week-08.md#day-3--core--stability)
  - [Day 4: Active HIIT](program/week-08.md#day-4--active-hiit)
- **[Week 9: Power & Definition](program/week-09.md)**
  - [Day 1: POWER](program/week-09.md#day-1--power)
  - [Day 2: CORE](program/week-09.md#day-2--core)
  - [Day 3: STRENGTH](program/week-09.md#day-3--strength)
  - [Day 4: HIIT BURN](program/week-09.md#day-4--hiit-burn)
- **[Week 10: Power & Definition](program/week-10.md)**
  - [Day 1: POWER](program/week-10.md#day-1--power)
  - [Day 2: CORE](program/week-10.md#day-2--core)
  - [Day 3: STRENGTH](program/week-10.md#day-3--strength)
  - [Day 4: HIIT BURN](program/week-10.md#day-4--hiit-burn)
- **[Week 11: Power & Definition](program/week-11.md)**
  - [Day 1: POWER](program/week-11.md#day-1--power)
  - [Day 2: CORE](program/week-11.md#day-2--core)
  - [Day 3: STRENGTH](program/week-11.md#day-3--strength)
  - [Day 4: HIIT BURN](program/week-11.md#day-4--hiit-burn)
- **[Week 12: Peak Week](program/week-12.md)**
  - [Day 1: POWER](program/week-12.md#day-1--power)
  - [Day 2: CORE](program/week-12.md#day-2--core)
  - [Day 3: STRENGTH](program/week-12.md#day-3--strength)
  - [Day 4: HIIT BURN](program/week-12.md#day-4--hiit-burn)

- [Guides](#guides)
- [Logs](#logs)
- [Web App Code](#web-app-code)
- [Customization & Safety](#customization--safety)

## Repository Structure
```
selecttech-20min-program/
├── README.md                      # Program overview and TOC
├── index.html                     # GitHub Pages entry point (interactive app)
├── styles.css                     # CSS for the web app
├── script.js                      # JS for navigation, loading MD, and tracking
├── program/                       # Weekly Markdown plans (full details per day)
│   ├── week-01.md
│   ├── week-02.md
│   ├── ... (up to week-12.md)
├── guides/
│   ├── warmups.md
│   ├── cooldowns.md
│   ├── exercise-library.md        # Expanded with cues & videos
│   └── progression.md
├── logs/
│   ├── training-log-template.csv
│   └── body-metrics-template.csv
├── assets/
│   ├── exercise-gifs/             # Placeholders for gifs (e.g., goblet-squat.gif)
│   └── icons/                     # App icons (e.g., dumbbell.svg)
├── LICENSE
└── .github/
    ├── ISSUE_TEMPLATE/            # Forms for bugs, features, progress shares
    │   ├── bug_report.md
    │   ├── feature_request.md
    │   └── progress_share.md
    └── PULL_REQUEST_TEMPLATE.md
```

## Session Format (20 Minutes)
1. **Warm-Up (3–5 min)**: From `/guides/warmups.md`.
2. **Main Circuit (10–12 min)**: Circuit-style; timed intervals with progressive rounds/work-rest.
3. **Cooldown (2–3 min)**: From `/guides/cooldowns.md`.

**Phases**:
- **Weeks 1–4 (Foundation)**: 3 rounds, 40s work/20s rest. Focus: Form.
- **Weeks 5–8 (Strength & Endurance)**: 4 rounds, 40s/15s. Focus: Load.
- **Weeks 9–12 (Power & Definition)**: 4–5 rounds, 30s/15s (varies by day). Focus: Intensity.

**Glossary**: RPE (1-10 effort), AMRAP (as many as possible), Tempo (e.g., 3-1-1 = 3s down, 1s pause, 1s up).

## Web App Features (via index.html)
- **Clickable Calendar**: Grid of weeks; click to expand days, then click a day to fetch and render the full workout from `/program/week-XX.md`, scrolling to the day anchor.
- **Progress Tracker**: Log weights/reps/RPE; saves locally.
- **Exercise Demos**: Embedded YouTube players (links internal to the rendered MD).
- **Export Logs**: Download as CSV.

Navigation is 100% internal—no external links for core content; everything loads from repo files.

## Full Workout Plans
Each `/program/week-XX.md` is a self-contained file with full details for every day. Below is an example of what `week-01.md` looks like (all files follow this format, with explicit exercises—no "repeat" shortcuts). Other weeks have their unique variations fully listed.

### Example: /program/week-01.md
```
# Week 1 — Foundation

**Rounds**: 3 • **Work/Rest**: 40s / 20s • **Warm-Up**: 5 min • **Cooldown**: 3 min

> Start light (10–20 lb/dumbbell). Focus on form. See exercise-library.md for cues.

## Day 1 — Full Body

1. Goblet Squat  
2. One-Arm Dumbbell Row (alternate L/R each round)  
3. Floor Chest Press  
4. Biceps Curl  
5. Standing Overhead Press  

## Day 2 — Core + Lower

1. Romanian Deadlift (RDL)  
2. Split Squat (alternate L/R)  
3. Russian Twist (light dumbbell)  
4. Dumbbell Hip Hinge Swing (kettlebell-style)  
5. Standing Calf Raise (hold dumbbells)  

## Day 3 — Upper Body

1. Bent-Over Row  
2. Arnold Press  
3. Floor Chest Fly (soft elbows)  
4. Triceps Kickback (alternate L/R)  
5. Hammer Curl  

## Day 4 — Active Recovery (Optional)

20 min brisk walk, easy bike, or jump rope. No weights.
```

### /program/week-02.md
```
# Week 2 — Foundation

**Rounds**: 3 • **Work/Rest**: 40s / 20s

> Add +2.5 lb if RPE ≤7 from Week 1. Aim for 1–2 extra reps/exercise. Focus on smooth reps.

## Day 1 — Full Body

1. Goblet Squat  
2. One-Arm Dumbbell Row (L/R)  
3. Floor Chest Press  
4. Biceps Curl  
5. Standing Overhead Press  

## Day 2 — Core + Lower

1. Romanian Deadlift (RDL)  
2. Split Squat (L/R)  
3. Dead Bug Hold (with DB tap)  
4. Dumbbell Hip Hinge Swing  
5. Standing Calf Raise  

## Day 3 — Upper Body

1. Bent-Over Row  
2. Arnold Press  
3. Floor Chest Fly  
4. Overhead Triceps Extension (two-hand)  
5. Hammer Curl  

## Day 4 — Active Recovery

Mobility walk or light yoga (20 min).
```

### /program/week-03.md
```
# Week 3 — Foundation

**Rounds**: 3 • **Work/Rest**: 40s / 20s

> Tempo focus: 3-1-1 on squats, presses, rows (3s down, 1s pause, 1s up).

## Day 1 — Full Body

1. Goblet Squat (tempo)  
2. One-Arm Dumbbell Row (L/R, tempo)  
3. Floor Chest Press (tempo)  
4. Biceps Curl  
5. Standing Overhead Press (tempo)  

## Day 2 — Core + Lower

1. Romanian Deadlift (RDL)  
2. Reverse Lunge (alternate L/R)  
3. Russian Twist  
4. Dumbbell Hip Hinge Swing  
5. Standing Calf Raise  

## Day 3 — Upper Body

1. Bent-Over Row (tempo)  
2. Arnold Press  
3. Close-Grip Floor Press  
4. Triceps Kickback (L/R)  
5. Hammer Curl  

## Day 4 — Active Recovery

Aim for 10k steps.
```

### /program/week-04.md
```
# Week 4 — Foundation (Deload/Micro-Test)

**Rounds**: 3 • **Work/Rest**: 40s / 20s

> Option A: Use 80% of Week 3 loads. Option B: Reduce rest to 15s. Focus on recovery or testing form.

## Day 1 — Full Body

1. Goblet Squat  
2. One-Arm Dumbbell Row (L/R)  
3. Floor Chest Press  
4. Biceps Curl  
5. Standing Overhead Press  

## Day 2 — Core + Lower

1. Romanian Deadlift (RDL)  
2. Split Squat (L/R)  
3. Russian Twist  
4. Dumbbell Hip Hinge Swing  
5. Standing Calf Raise  

## Day 3 — Upper Body

1. Bent-Over Row  
2. Arnold Press  
3. Floor Chest Fly  
4. Triceps Kickback (L/R)  
5. Hammer Curl  

## Day 4 — Active Recovery

20 min light activity.
```

### /program/week-05.md
```
# Week 5 — Strength & Endurance

**Rounds**: 4 • **Work/Rest**: 40s / 15s

> Build on foundation; increase density with more rounds and less rest.

## Day 1 — PUSH

1. Floor/Incline Chest Press  
2. Standing Shoulder Press  
3. Overhead Triceps Extension  
4. Push-Up to Row (alt. sides)  

## Day 2 — PULL + LEGS

1. Conventional Dumbbell Deadlift  
2. Reverse Lunge (alt.)  
3. Single-Arm Row (L/R)  
4. Upright Row  

## Day 3 — CORE & STABILITY

1. Side Plank Row (alt. L/R)  
2. Weighted Sit-Up  
3. DB Side Bend (L/R)  
4. Farmer’s Carry (30s lap)  

## Day 4 — Active HIIT (No Weights)

8–10 rounds: 20s hard / 40s easy (jumping jacks, high knees, mountain climbers).
```

### /program/week-06.md
```
# Week 6 — Strength & Endurance

**Rounds**: 4 • **Work/Rest**: 40s / 15s

> Add +2.5 lb on Press/Row/Deadlift if form solid from Week 5.

## Day 1 — PUSH

1. Floor/Incline Chest Press (+load if ready)  
2. Standing Shoulder Press (+load)  
3. Overhead Triceps Extension  
4. Push-Up to Row  

## Day 2 — PULL + LEGS

1. Conventional Dumbbell Deadlift (+load)  
2. Reverse Lunge  
3. Single-Arm Row (L/R, +load)  
4. Upright Row  

## Day 3 — CORE & STABILITY

1. Side Plank Row  
2. Weighted Sit-Up  
3. DB Side Bend  
4. Farmer’s Carry  

## Day 4 — Active HIIT

8–10 rounds: 20s hard / 40s easy (jumping jacks, high knees, mountain climbers).
```

### /program/week-07.md
```
# Week 7 — Strength & Endurance

**Rounds**: 4 • **Work/Rest**: 40s / 15s

> Introduce variations for density; swap for progression.

## Day 1 — PUSH

1. Arnold Press  
2. Standing Shoulder Press  
3. Close-Grip Floor Press (finisher last round)  
4. Push-Up to Row  

## Day 2 — PULL + LEGS

1. Conventional Dumbbell Deadlift  
2. Front-Foot Elevated Split Squat  
3. Single-Arm Row  
4. Upright Row  

## Day 3 — CORE & STABILITY

1. Side Plank Row  
2. Weighted Sit-Up  
3. Pallof Press Hold (kneeling, round 4)  
4. Farmer’s Carry  

## Day 4 — Active HIIT

10-min AMRAP: 12 BW Squats, 10 Push-Ups, 8 Burpees.
```

### /program/week-08.md
```
# Week 8 — Strength & Endurance (Test Week)

**Rounds**: 4 • **Work/Rest**: 40s / 15s

> Push one lift/day to RPE 8–9 in final round. Log bests.

## Day 1 — PUSH

1. Floor/Incline Chest Press (test)  
2. Standing Shoulder Press  
3. Overhead Triceps Extension  
4. Push-Up to Row  

## Day 2 — PULL + LEGS

1. Conventional Dumbbell Deadlift (test)  
2. Reverse Lunge  
3. Single-Arm Row  
4. Upright Row  

## Day 3 — CORE & STABILITY

1. Side Plank Row (test)  
2. Weighted Sit-Up  
3. DB Side Bend  
4. Farmer’s Carry  

## Day 4 — Active HIIT

8–10 rounds: 20s hard / 40s easy (jumping jacks, high knees, mountain climbers).
```

### /program/week-09.md
```
# Week 9 — Power & Definition

**Power/HIIT Days**: 5 rounds, 30s / 15s  
**Strength/Core Days**: 4 rounds, 40s / 15s

> Shift to power with shorter work, more intensity.

## Day 1 — POWER

1. Squat to Press (Thruster)  
2. Renegade Row (wide feet)  
3. Jump Squat (light DB or BW)  
4. Curl to Press  
5. Plank Row (alt. L/R)  

## Day 2 — CORE

1. Weighted Crunch  
2. Side Twist  
3. Leg Raise  
4. Farmer’s Carry (heavy, 30–40s)  
5. Dumbbell Deadbug  

## Day 3 — STRENGTH

1. Split Squat (L/R)  
2. One-Arm Row (L/R)  
3. Floor Chest Press  
4. Lateral Raise  
5. Hammer Curl  

## Day 4 — HIIT BURN

8-min AMRAP: 10 Thrusters + 10 Bent-Over Rows + 10 Burpees. Then cooldown.
```

### /program/week-10.md
```
# Week 10 — Power & Definition

**Power/HIIT Days**: 5 rounds, 30s / 15s  
**Strength/Core Days**: 4 rounds, 40s / 15s

> Add +2.5 lb where possible. Extra Farmer’s Carry on Core day.

## Day 1 — POWER

1. Squat to Press (Thruster, +load)  
2. Renegade Row (wide feet)  
3. Jump Squat (light DB or BW)  
4. Curl to Press (+load)  
5. Plank Row (alt. L/R)  

## Day 2 — CORE

1. Weighted Crunch  
2. Side Twist  
3. Leg Raise  
4. Farmer’s Carry (heavy, 30–40s, extra lap)  
5. Dumbbell Deadbug  

## Day 3 — STRENGTH

1. Split Squat (L/R, +load)  
2. One-Arm Row (L/R, +load)  
3. Floor Chest Press (+load)  
4. Lateral Raise  
5. Hammer Curl (+load)  

## Day 4 — HIIT BURN

8-min AMRAP: 10 Thrusters + 10 Bent-Over Rows + 10 Burpees. Then cooldown.
```

### /program/week-11.md
```
# Week 11 — Power & Definition

**Power/HIIT Days**: 5 rounds, 30s / 15s  
**Strength/Core Days**: 4 rounds, 40s / 15s

> Volume spike: Bonus light round after Power Day 5. Tempo 2-0-2 on Strength Day rows/press.

## Day 1 — POWER

1. Squat to Press (Thruster)  
2. Renegade Row (wide feet)  
3. Jump Squat (light DB or BW)  
4. Curl to Press  
5. Plank Row (alt. L/R) (bonus light round)  

## Day 2 — CORE

1. Weighted Crunch  
2. Side Twist  
3. Leg Raise  
4. Farmer’s Carry (heavy, 30–40s)  
5. Dumbbell Deadbug  

## Day 3 — STRENGTH

1. Split Squat (L/R)  
2. One-Arm Row (L/R, tempo 2-0-2)  
3. Floor Chest Press (tempo 2-0-2)  
4. Lateral Raise  
5. Hammer Curl  

## Day 4 — HIIT BURN

8-min AMRAP: 10 Thrusters + 10 Bent-Over Rows + 10 Burpees. Then cooldown.
```

### /program/week-12.md
```
# Week 12 — Peak Week

**Power/HIIT Days**: 5 rounds, 30s / 15s  
**Strength/Core Days**: 4 rounds, 40s / 15s

> Set 12-rep PR on one lift/day with perfect form. Optional photos/measurements.

## Day 1 — POWER

1. Squat to Press (Thruster, PR)  
2. Renegade Row (wide feet)  
3. Jump Squat (light DB or BW)  
4. Curl to Press  
5. Plank Row (alt. L/R)  

## Day 2 — CORE

1. Weighted Crunch (PR)  
2. Side Twist  
3. Leg Raise  
4. Farmer’s Carry (heavy, 30–40s)  
5. Dumbbell Deadbug  

## Day 3 — STRENGTH

1. Split Squat (L/R, PR)  
2. One-Arm Row (L/R)  
3. Floor Chest Press  
4. Lateral Raise  
5. Hammer Curl  

## Day 4 — HIIT BURN

8-min AMRAP: 10 Thrusters + 10 Bent-Over Rows + 10 Burpees. Then cooldown.
```

## Guides
### /guides/exercise-library.md
**Goblet Squat**: Heels down, knees over toes, chest tall. Sub: Sit-to-Stand. [Demo](https://www.youtube.com/watch?v=6b_2ciR2FHc)

(Full list of all exercises with cues, subs, and links.)

Other guides unchanged.

## Logs
Unchanged CSV templates.

## Web App Code
Unchanged from previous—JS fetches repo MD files internally, renders with markdown-it, and scrolls to anchors.

## Customization & Safety
- **Scaling**: Beginners reduce rounds; advanced add weights.
- **Sources**: Bowflex-inspired.
- **Next Steps**: Repeat or advance.

Fork and star! 💪
