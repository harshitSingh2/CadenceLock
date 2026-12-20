<img width="1891" height="961" alt="Screenshot 2026-12-20 125417" src="https://github.com/user-attachments/assets/a5446381-a68a-44b7-8998-46937b067fa4" />


# CadenceLock (Lite): Script Wars 2026

Keystroke rhythm authenticator built in pure vanilla HTML, CSS, and JavaScript using `performance.now()` and `localStorage`.

## Features
- **Enrollment (3 reps):** Locks the passphrase on the first repetition, checks character/length consistency across repetitions, and saves the averaged profile in `localStorage`.
- **Verification:** Compares live typing rhythm against the enrolled profile with a configurable tolerance slider (`10%–80%`), Strict MS vs. Normalized Rhythm modes, expected vs. actual cadence bars, and a 5-attempt history log.
- **Input hygiene:** Blocks paste/drop, ignores `event.repeat` and modifier keys, and handles `Backspace` / selection resets.

## Run Locally
Open `index.html` in any modern browser (no build step or dependencies).

### 1. Timestamp sync with Backspace and Shift
`handleKeyDown()` skips `event.repeat` and keys in `IGNORED_KEYS` (`Shift`, `Control`, `Alt`, `Meta`, `CapsLock`, arrows, etc.), so holding `Shift` never adds a timestamp. On `Backspace`, it pops the last entry (or clears `timestamps` if a range was selected), and only single printable characters (`e.key.length === 1`) push `performance.now()`.

### 2. Scoring on a 200ms vs. 300ms gap
In Strict Millisecond Mode, `|300 - 200| / 200 = 0.50` (50% drift). At the default **40%** tolerance, `1 - (0.50 / 0.40)` clamps to **0%** for that interval. Raising the tolerance slider widens the allowed window (for example, at **80%**, `1 - (0.50 / 0.80) = 0.375`, rounding to **38%**); lowering it makes scoring stricter.
