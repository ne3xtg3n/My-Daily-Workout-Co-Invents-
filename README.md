# SelectTech 20-Minute Program

A comprehensive, open-source 12-week training plan optimized for Bowflex SelectTech adjustable dumbbells (e.g., 552 or 1090 models). This program builds strength, improves conditioning, and enhances muscle definition through progressive overload, all in efficient 20-minute sessions. It's beginner-to-intermediate friendly, with built-in customizations for scalability.

Inspired by official Bowflex guides, popular dumbbell routines (e.g., from Muscle & Strength and Nourish Move Love), and user feedback from communities like Reddit. This repo turns a simple plan into an interactive "app" via GitHub Pages—a static website for browsing weeks/days, tracking progress, and viewing exercise demos. Navigation is now enhanced with clickable weeks and days in both the README and the web app.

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
2. **Enable GitHub Pages**: In repo settings, source from main branch (/docs not needed; root works).
3. **Access the App**: Visit `https://yourusername.github.io/selecttech-20min-program/`.
4. **Navigate Workouts**: Click a week in the calendar, then a day to load the workout (renders Markdown dynamically).
5. **Track Progress**: Use the built-in JS tracker or `/logs/` CSVs.
6. **Contribute**: Add gifs to `/assets/`, suggest variations, or fix bugs via issues/PRs.

> **Pro Tip**: For mobile, add to home screen as a PWA-like app. Import CSVs to Excel for offline tracking. Pair with nutrition apps for full results.

## Table of Contents (Clickable Navigation)
For quick access without the web app, use these links to jump to specific weeks and days. Each links directly to the relevant section in the `/program/` Markdown files.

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
├── program/                       # Weekly Markdown plans (cleaned for anchors)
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
- **Clickable Calendar**: Grid of weeks; click to expand days, then click a day to load and render the workout (using Markdown parser).
- **Progress Tracker**: Log weights/reps/RPE; saves locally.
- **Exercise Demos**: Embedded YouTube players.
- **Export Logs**: Download as CSV.

The app now dynamically fetches and renders Markdown files for seamless navigation without page reloads.

## Full Workout Plans
All workouts remain in separate `/program/week-XX.md` files for modularity. Each file starts with the week header (e.g., # Week 1 — Foundation) and uses consistent day headings (e.g., ## Day 1 — Full Body) for anchors. Contents are unchanged from previous, but anchors are standardized (e.g., #day-1--full-body).

For brevity, not repeating full text here—use the TOC links above or the web app.

## Guides
### /guides/exercise-library.md
Expanded with cues from Bowflex manuals and YouTube links.

**Example: Goblet Squat**: Heels down, knees over toes, chest tall. Sub: Sit-to-Stand. [Demo](https://www.youtube.com/watch?v=6b_2ciR2FHc)

(All exercises listed similarly.)

## Logs
Unchanged CSV templates.

## Web App Code
### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>SelectTech 20-Min Workout App</title>
    <link rel="stylesheet" href="styles.css">
    <script src="https://cdn.jsdelivr.net/npm/markdown-it@13.0.1/dist/markdown-it.min.js"></script>
</head>
<body>
    <h1>SelectTech 20-Min Program</h1>
    <div id="calendar"></div> <!-- Clickable week/day grid -->
    <div id="workout-view"></div> <!-- Rendered workout -->
    <div id="tracker">
        <input type="date" id="log-date" value="2025-10-15">
        <input type="text" id="log-notes" placeholder="Weights/Reps/RPE">
        <button onclick="logSession()">Log</button>
        <button onclick="exportLogs()">Export CSV</button>
    </div>
    <script src="script.js"></script>
</body>
</html>
```

### styles.css
```css
body { font-family: Arial; margin: 20px; }
#calendar { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
.week { cursor: pointer; background: #f0f0f0; padding: 10px; border-radius: 5px; }
.day { display: none; cursor: pointer; padding: 5px; }
#workout-view { margin-top: 20px; border: 1px solid #ddd; padding: 15px; }
#tracker { margin-top: 20px; }
```

### script.js
```javascript
const md = window.markdownit();

// Generate clickable calendar
function generateCalendar() {
    const calendar = document.getElementById('calendar');
    for (let week = 1; week <= 12; week++) {
        const weekDiv = document.createElement('div');
        weekDiv.className = 'week';
        weekDiv.innerHTML = `Week ${week} <span class="toggle">+</span>`;
        weekDiv.onclick = (e) => {
            if (e.target.className === 'toggle') toggleDays(weekDiv);
        };

        const daysList = document.createElement('div');
        daysList.className = 'days';
        ['Day 1', 'Day 2', 'Day 3', 'Day 4'].forEach((day, idx) => {
            const dayDiv = document.createElement('div');
            dayDiv.className = 'day';
            dayDiv.textContent = day;
            dayDiv.onclick = () => loadDay(week, idx + 1);
            daysList.appendChild(dayDiv);
        });
        weekDiv.appendChild(daysList);
        calendar.appendChild(weekDiv);
    }
}
generateCalendar();

function toggleDays(weekDiv) {
    const days = weekDiv.querySelector('.days');
    const toggle = weekDiv.querySelector('.toggle');
    days.style.display = days.style.display === 'block' ? 'none' : 'block';
    toggle.textContent = days.style.display === 'block' ? '-' : '+';
}

// Load and render specific day (fetches whole week MD, renders, scrolls to day anchor)
function loadDay(week, day) {
    const paddedWeek = week.toString().padStart(2, '0');
    const filePath = `program/week-${paddedWeek}.md`;
    fetch(filePath)
        .then(res => {
            if (!res.ok) throw new Error('File not found');
            return res.text();
        })
        .then(text => {
            const html = md.render(text);
            const view = document.getElementById('workout-view');
            view.innerHTML = html;
            // Scroll to day anchor
            const anchor = `#day-${day}--${getDayTheme(week, day).toLowerCase().replace(/ /g, '-')}`;
            const element = view.querySelector(anchor);
            if (element) element.scrollIntoView({ behavior: 'smooth' });
        })
        .catch(err => console.error(err));
}

// Helper: Get day theme for anchor (hardcoded based on program; customize as needed)
function getDayTheme(week, day) {
    if (week <= 4) {
        if (day === 1) return 'Full Body';
        if (day === 2) return 'Core + Lower';
        if (day === 3) return 'Upper Body';
        if (day === 4) return 'Active Recovery';
    } else if (week <= 8) {
        if (day === 1) return 'PUSH';
        if (day === 2) return 'PULL + LEGS';
        if (day === 3) return 'CORE & STABILITY';
        if (day === 4) return 'Active HIIT';
    } else {
        if (day === 1) return 'POWER';
        if (day === 2) return 'CORE';
        if (day === 3) return 'STRENGTH';
        if (day === 4) return 'HIIT BURN';
    }
    return '';
}

// Tracker: Local storage
function logSession() {
    const date = document.getElementById('log-date').value;
    const notes = document.getElementById('log-notes').value;
    localStorage.setItem(`log-${date}`, notes);
    alert('Session logged!');
}

function exportLogs() {
    let csv = 'Date,Notes\n';
    for (let i = 0; i < localStorage.length; i++) {
        const key = localStorage.key(i);
        if (key.startsWith('log-')) {
            csv += `${key.slice(4)},${localStorage.getItem(key)}\n`;
        }
    }
    const blob = new Blob([csv], { type: 'text/csv' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'workout-logs.csv';
    a.click();
}
```

## Customization & Safety
- **Scaling**: Beginners reduce rounds; advanced add weights.
- **Sources**: Integrated from Bowflex manuals, Justin Miller's plan, and top dumbbell routines.
- **Next Steps**: After 12 weeks, repeat or advance to variations.

Fork and star to make this the top GitHub workout repo! 💪
