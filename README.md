CadenceLock (Lite): Script Wars 2026
A vanilla HTML, CSS, and JavaScript keystroke-rhythm authenticator built for Task #01 of Script Wars 2026 (GeekHaven × OpenCode). Uses performance.now() for flight-time capture, persists the enrolled profile in localStorage, blocks paste/drop, and compares attempts against a configurable tolerance slider.

Demo & Setup
Single-file app: open index.html directly or serve it from any static host (Vercel, Netlify, GitHub Pages, CodeSandbox).

No build step or external dependencies.

Features
3-Rep Enrollment: Locks the passphrase on attempt 1, validates matching characters/length on reps 2 and 3, and saves averaged intervals under cadencelock_profile_v1.

Unlock & Scoring: Supports Strict Millisecond Mode and Normalized Rhythm Mode with a 10%–80% tolerance slider.

Input Hygiene: Ignores event.repeat and modifier keys, blocks paste/drop, handles Backspace and text selections, and announces status via aria-live.

Visuals & History: Side-by-side expected vs. actual cadence bars, last 5 attempt log, and a collapsible inspector showing live timing arrays.
