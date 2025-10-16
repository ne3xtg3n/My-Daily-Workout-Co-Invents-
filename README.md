# My-Daily-Workout-Co-Invents-
Enjoy my Weight set 
# SelectTech 20-Minute Program

A beginner-to-intermediate 12-week training plan designed for Bowflex SelectTech adjustable dumbbells (e.g., 552 or 1090 models). This program builds strength, improves conditioning, and enhances muscle definition through progressive overload—all in just 20 minutes per session.

## Key Features
- **Duration**: 12 weeks
- **Session Length**: 20 minutes (including warm-up and cooldown)
- **Frequency**: 4 training days per week (with 1 optional active recovery day)
- **Equipment Needed**: Adjustable dumbbells (5–52.5 lb per dumbbell) + minimal floor space (no bench required, but optional for variations)
- **Goals**: Build foundational strength, increase endurance, and achieve power/definition with a focus on full-body balance
- **Target Audience**: Beginners with some fitness experience or intermediates looking for a time-efficient home workout
- **Progression**: Weekly adjustments via load increases, rep targets, or tempo changes to ensure continuous improvement
- **Tracking**: Built-in CSV templates for logging workouts and body metrics

This program is free, open-source, and customizable. Fork it on GitHub to personalize!

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/issues)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/network)
[![GitHub stars](https://img.shields.io/github/stars/yourusername/selecttech-20min-program)](https://github.com/yourusername/selecttech-20min-program/stargazers)

## Quick Start
1. **Clone or Download**: Get the repo from GitHub.
2. **Read This README**: Understand the structure and rules.
3. **Start Week 1**: Open `/program/week-01.md` and follow Day 1.
4. **Log Your Progress**: Use `/logs/training-log-template.csv` (open in Excel/Google Sheets) to track weights, reps, and RPE.
5. **Customize**: If needed, check `/guides/exercise-library.md` for substitutions.
6. **Track Body Changes**: Weekly entries in `/logs/body-metrics-template.csv`.
7. **Community**: Open issues for questions or PRs for improvements!

> **Pro Tip**: Print weekly plans or use a markdown viewer app (e.g., Obsidian, Typora) for mobile access. For digital tracking, import CSVs into apps like Strong or Hevy.

## Repository Structure
```
selecttech-20min-program/
├── README.md                      # You're here! Program overview and setup
├── program/                       # Weekly plans (12 Markdown files)
│   ├── week-01.md
│   ├── week-02.md
│   ├── week-03.md
│   ├── week-04.md
│   ├── week-05.md
│   ├── week-06.md
│   ├── week-07.md
│   ├── week-08.md
│   ├── week-09.md
│   ├── week-10.md
│   ├── week-11.md
│   └── week-12.md
├── guides/                        # Supporting resources
│   ├── warmups.md                 # Quick 3–5 min routines
│   ├── cooldowns.md               # 2–4 min recovery options
│   ├── exercise-library.md        # Detailed form cues, videos links, and subs
│   └── progression.md             # Rules for advancing safely
├── logs/                          # Tracking templates (CSV for easy import)
│   ├── training-log-template.csv  # Session-by-session logs
│   └── body-metrics-template.csv  # Weekly progress tracking
├── assets/                        # Images and extras (optional)
│   ├── exercise-gifs/             # Animated demos (if added via PRs)
│   └── printable-planner.pdf      # One-page weekly template (generate via Markdown-to-PDF)
├── LICENSE                        # MIT License
└── .github/                       # GitHub enhancements
    ├── ISSUE_TEMPLATE/            # Custom issue forms
    │   ├── bug_report.md
    │   ├── feature_request.md
    │   └── progress_share.md
    └── PULL_REQUEST_TEMPLATE.md   # PR guidelines
```

## Session Format (20 Minutes Total)
Every session follows this timed structure for efficiency—no need to count reps endlessly!

1. **Warm-Up (3–5 min)**: Light movement to prep joints and raise heart rate. Choose from `/guides/warmups.md`.
2. **Main Circuit (10–12 min)**: 4–5 exercises in a circuit. Perform each for the work interval, rest briefly, then next. Repeat for specified rounds.
   - **Month 1 (Weeks 1–4)**: 3 rounds, 40s work / 20s rest
   - **Month 2 (Weeks 5–8)**: 4 rounds, 40s work / 15s rest
   - **Month 3 (Weeks 9–12)**: Varies by day (5 rounds on Power/HIIT, 4 on Strength/Core; 30s work / 15s rest for intensity)
3. **Cooldown (2–3 min)**: Stretching and breathing. Pick from `/guides/cooldowns.md`.

**Timers**: Use a free app like Interval Timer (iOS/Android) or online tools like Tabata Timer. Set for work/rest cycles.

**Glossary**:
- **RPE**: Rate of Perceived Exertion (1–10 scale; 10 = absolute max). Aim for 7–8 most days.
- **AMRAP**: As Many Rounds (or Reps) As Possible in the time.
- **Tempo**: e.g., 3-1-1 = 3s eccentric (down), 1s pause, 1s concentric (up).

## Phase Overview
The program progresses in phases to build skills gradually:

| Phase | Weeks | Focus | Rounds | Work/Rest | Key Changes |
|-------|-------|-------|--------|-----------|-------------|
| **Month 1: Foundation & Form** | 1–4 | Technique, controlled movements, full-body balance | 3 | 40s / 20s | Light weights, tempo emphasis |
| **Month 2: Strength & Endurance** | 5–8 | Heavier loads, build stamina | 4 | 40s / 15s | Increase density, add variations |
| **Month 3: Power & Definition** | 9–12 | Explosive moves, metabolic conditioning | 4–5 | 30s / 15s (Power/HIIT) | Combos, finishers for fat burn |

**Progression Rules**: See `/guides/progression.md` for details. TL;DR: Increase weight by 2.5–5 lb per dumbbell when RPE ≤7 with perfect form. Deload every 4 weeks.

## Weekly Plans
Each `/program/week-XX.md` file includes:
- Week theme and adjustments
- Day-by-day circuits (4 days + optional Day 5 active recovery)
- Notes on variations or focuses

Example: [week-01.md](./program/week-01.md)

For full details, navigate to the `program/` folder.

## Guides
- **Warmups**: Dynamic flows to prevent injury.
- **Cooldowns**: Recovery stretches for mobility.
- **Exercise Library**: 50+ exercises with cues, common mistakes, substitutions, and external video links (e.g., YouTube demos from Athlean-X or Bowflex official).
- **Progression**: Step-by-step guide to avoid plateaus, handle soreness, and scale for beginners/advanced.

## Logging & Tracking
Use the CSV templates—easy to edit in spreadsheets. Example row from `training-log-template.csv`:

| Date | Week | Day | Exercise | Round | Weight (lb each) | Reps | RPE | Notes |
|------|------|-----|----------|-------|------------------|------|-----|-------|
| 2025-10-15 | W01 | D1 | Goblet Squat | 1 | 20 | 12 | 7 | Felt strong, add weight next |

Track weekly in `body-metrics-template.csv` for motivation.

## Customization & Safety
- **Beginners**: Start with bodyweight or lightest settings. Reduce rounds if needed.
- **Advanced**: Add rounds or use heavier SelectTech models.
- **Injuries**: Always consult a doctor. Use substitutions from exercise library.
- **Nutrition**: Not included, but pair with a calorie surplus for gains or deficit for definition. Track via apps like MyFitnessPal.
- **Rest Days**: Listen to your body—foam roll or walk on off days.

## Contributing
We welcome improvements! See [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md) for guidelines. Ideas: Add GIFs to assets/, expand exercise library, or create language translations.

## License
MIT License—free to use, modify, and share. See [LICENSE](./LICENSE) for details.

## Acknowledgments
Inspired by Bowflex programs and time-efficient training from experts like Jeff Nippard and Mike Israetel. Created by Christopher Perry (2025).

Happy lifting! 💪 If this helps, star the repo or share your progress in issues.
