# ⚡ FitStreak — Student Fitness and Activity Tracker

FitStreak is a simple, browser-based fitness and activity tracker built for students who spend long hours at school, in tuition, and on screens. It makes daily physical movement visible, tracks progress toward a weekly active-minutes goal, and provides smart alerts to encourage consistent activity.

## 🌐 Live Demo
- **Live App:** [Add your GitHub Pages link here once live, e.g., `https://github.io`]
- *(No login or sign-up required — works immediately on both laptop and mobile screens.)*

## ✨ Features Implemented
- **F1 — Add an Entry:** Log Date, Activity type (Walking, Cycling, Sports, Running, Yoga/Stretching, Dancing, Other), Active Minutes, and Energy Rating (1–5) with validation against blank fields, negative/zero minutes, and future dates.
- **F2 — Saved History:** Displays all logged activities newest-first, persisted automatically in the browser using `localStorage` so data remains after refreshing or reopening the browser.
- **F3 — Edit & Delete:** Edit or delete any saved record with immediate updates to dashboard totals, charts, progress bars, and smart alerts.
- **F4 — Filter & Search:** Filter activity history by activity category and custom start/end date ranges.
- **F5 — Weekly Goal & Dashboard:** Set a custom weekly active-minutes target and view total active minutes (last 7 days), active days count, average energy rating, a progress bar, and an interactive bar chart of minutes by activity type.
- **F6 — Smart Alerts:** Dynamic alerts that detect 3+ days of inactivity (`"No activity logged for 3 days. Time to move!"`) and calculate remaining minutes needed to hit the weekly target (`"You’re X minutes short of this week’s goal."`).
- **Bonus Feature — Milestone Badges:** Unlocks achievement levels (*Starter Mover*, *Rising Mover*, *Active Explorer*, and *FitStreak Champion*) based on all-time active minutes.

## 📸 Screenshots
*(Tip: Take 1 screenshot on your laptop and 1 on your phone, upload them to your repo, and link them here!)*

## 🛠️ Tools & Libraries Used
- **HTML5, CSS3, Vanilla JavaScript (ES6+):** Core application logic, form validation, and `localStorage` persistence.
- **Tailwind CSS (CDN):** Responsive mobile-first and laptop layout.
- **Chart.js (CDN):** Interactive bar chart visualizing active minutes by category.
- **AI Assistance:** Built with assistance from Google Gemini for structuring the application code, validation checks, and documentation.
- **GitHub & GitHub Pages:** Source code hosting and live web deployment.

