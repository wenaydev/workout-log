# Workout log

A phone app for a four-day upper/lower strength routine, with an optional fifth day. It includes step-by-step warm-ups and cool-downs, rest timers, suggested weights, and a substitute for every exercise.

Everything you log stays in your browser on your device. Nothing is uploaded. Use **History > Save a backup** to keep a copy.

## Install on Android

1. Open the site in Chrome.
2. Open the menu and tap **Add to Home screen**, then **Install**.

It works offline after the first visit.

## Making changes

It is plain HTML with no build step. When you change any file, also raise `VERSION` in `sw.js`. An installed app downloads the update the next time it is opened online and shows it the time after that.

Fonts: Barlow and Barlow Condensed, under the SIL Open Font License (see `fonts/`).
