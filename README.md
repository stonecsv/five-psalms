# The Daily Psalter

A simple installable web app for listening through five Psalms each day.

## Current features
- Daily Psalm cycle: day of month, then +30, +60, +90, +120 (the 31st repeats day 1).
- BSB reading links.
- Completion checkboxes and local progress.
- YouVersion BSB audio queue with sequential chapter playback.
- Browser-local App Key storage; no key is committed to this repository.

## Setup
1. Open the app in Safari.
2. Open **Connect YouVersion audio**.
3. Paste your YouVersion Platform App Key and tap **Connect**.
4. Tap **Play** to play the five Psalms in order.
5. On iPhone, add the site to the Home Screen for an app-like experience.

The app requests audio metadata from the YouVersion Platform API. Audio chapter URLs are then played directly by the browser. Background playback and lock-screen controls depend on iOS/Safari support and should be tested on the target device.

## Hosting
This repository is published with GitHub Pages.
