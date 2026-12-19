
# StudySprint — Smart Study Planner

StudySprint is a browser-based study planner web app. Students log study sessions, see where their time goes, find weaker subjects and track progress towards a weekly study-hours goal.

Live app: https://ramalaxmanbuddha-00.github.io/Studysprint/studysprint-v2%20(2).html

##**Explanation video**

Explanation video: https://drive.google.com/file/d/1IHjakOdt49Rfxb_sLhOxJKzfWIoH2l0t/view?usp=drivesdk

## Features
1. Add entry: date, subject, minutes, confidence (1-5) with validation. Blank fields, negative numbers, non-whole minutes and future dates are rejected.
2. Saved history: all records, newest first, kept in the browser after refresh.
3. Edit and delete: dashboard, chart, progress and alerts update immediately.
4. Filter and search: by subject, by date range, and a search box.
5. Goal and dashboard: weekly goal, total time in the last 7 days, study time per subject chart, weakest subject (lowest recorded confidence), progress bar and a circular progress ring.
6. Smart alerts: inactive-subject reminder (3+ days) and time short of the weekly goal.

## Bonus features
- Focus timer with a target time, start sound, victory sound, vibration and notification when the session completes. The session saves automatically.
- Exam countdown.
- Study streak and revision reminders.
- Study coach: tips from simple rules applied to the student's own dashboard data. It does not use an external AI service.

## Screenshots
**Overview**

![Overview](Screenshot_20261218_07035202.jpg)

**Sessions**

![Sessions](Screenshot_20261218_06370702.jpg)

**Goal**

![Goal](Screenshot_20261218_06593102.jpg)

**Study Timer**

![Study Timer](Screenshot_20261218_06472502.jpg)

## Tools used
- Claude (Anthropic AI) for building the app
- HTML, CSS and JavaScript (no libraries)
- Browser features: localStorage, Notifications, Vibration, Wake Lock and Audio
- GitHub and GitHub Pages for hosting

## Notes
- No login or sign-up. Data stays in the browser.
- Sample or fictional data only.
- "This week" means the last 7 days, including today.
