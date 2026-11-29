# Workout Tracker PWA (`v10`)

A lightweight, single-file Progressive Web App (PWA) built to replicate and replace the core functionality of the **Strong** iOS workout tracking app with zero recurring subscription costs (`$0/month`).

---

## 1. Project Intentions & Design Philosophy

* **Zero-Cost Ownership:** Built on static hosting (GitHub Pages) and Firebase's Spark (free) tier, avoiding third-party SaaS fees or locked-in proprietary databases.
* **Single-File Architecture (`index.html`):** All HTML, CSS, and ES Module JavaScript live inside a single `index.html` file. There are no build tools, bundlers (Webpack/Vite), or `node_modules` required—any edit committed to GitHub deploys directly to the live web app.
* **Gym-Floor Ergonomics (Mobile-First):**
  * Uses the **Screen Wake Lock API** so the iPhone screen does not auto-lock between sets.
  * Uses a **timestamp-based rest timer** (`endTime - Date.now()`) rather than a naive `setInterval` decrement so the countdown stays accurate even when Safari is backgrounded or the phone locks.
  * Displays inline previous-session performance (`Last: 130×9, 130×9...`) and one-tap **Copy Last** auto-fill directly inside active workout cards.
* **Data Portability & Strong Migration:** Supports importing native Strong app `.csv` exports (preserving historical timestamps and set order) as well as exporting clean `.csv` backups via the iOS Share Sheet.

---

## 2. External Software & Cloud Infrastructure

| Service / Library | Role in Application | Version / Endpoint |
| :--- | :--- | :--- |
| **GitHub Pages** | Static file hosting and HTTPS delivery (required for PWA manifest, Wake Lock API, and Web Audio API). | Repository root (`index.html`, `manifest.json`) |
| **Firebase Authentication** | Email/Password user authentication gating access to cloud data. | Firebase JS SDK `v11.6.0` (CDN ES Modules) |
| **Cloud Firestore** | Real-time NoSQL cloud database storing workout logs, routine templates, and custom exercises. | Firebase JS SDK `v11.6.0` (`ruben-workout-tracker`) |
| **Chart.js** | Client-side `<canvas>` line charts for historical Estimated 1RM, Max Weight, and Session Volume. | `v4.4.7` UMD bundle via jsDelivr CDN (with graceful offline fallback) |
| **Browser Web APIs** | `navigator.wakeLock` (screen awake), `AudioContext` (rest timer chime), `navigator.share` (iOS CSV export). | Native iOS Safari / WebKit APIs |

---

## 3. Firestore Data Model & Collections

All Firestore reads and writes occur directly from the client using Firebase SDK v11 real-time listeners (`onSnapshot`) and batched writes (`writeBatch`).

### A. `workout_sets`
Stores individual completed working sets (both live-logged sets and sets imported from Strong).
```json
{
  "exercise": "Chest Press (Machine)",
  "setOrder": 1,
  "weight": 130,
  "reps": 9,
  "estimated1RM": 169,
  "createdAt": "Firestore Timestamp",
  "importedFrom": "Strong" // Optional; present on Strong CSV imports
}
```
* **Estimated 1RM Formula (Epley):** $\text{1RM} = \text{round}\left(\text{weight} \times \left(1 + \frac{\text{reps}}{30}\right)\right)$
* **Query Limit:** The app streams up to `5000` most recent documents ordered by `createdAt desc`.

### B. `routines`
Stores permanent workout templates created or edited in the **Routines** tab.
```json
{
  "name": "Push Day A",
  "exercises": [
    { "name": "Chest Press (Machine)", "sets": 3 },
    { "name": "Triceps Pushdown (Cable - Straight Bar)", "sets": 3 }
  ],
  "createdAt": "Firestore Timestamp"
}
```

### C. `custom_exercises`
Stores user-created exercise names that do not exist in `BUILT_IN_STRONG_EXERCISES`.
```json
{
  "name": "Custom Cable Movement",
  "createdAt": "Firestore Timestamp"
}
```

---

## 4. Core Application Components (`index.html`)

### 1. Authentication & Wake Lock Header (`#auth-section`, `.status-bar`)
* Authenticates the user via `signInWithEmailAndPassword` and listens to session state via `onAuthStateChanged`.
* Automatically requests a screen wake lock (`navigator.wakeLock.request("screen")`) on login and re-acquires it on `visibilitychange` whenever the user returns to Safari.

### 2. Background-Resilient Rest Timer (`startTimer`, `updateTimerUI`)
* Stores target completion as a Unix epoch timestamp (`endTime = Date.now() + seconds * 1000`).
* Polls every `250ms` to render `MM:SS`, supports `1:00`, `1:30`, `2:00`, `3:00` presets plus `-15s`/`+15s` adjustments, auto-starts whenever a set is checked off (`✓`), and synthesizes an `880Hz` sine-wave chime via Web Audio API upon completion.

### 3. Deduplicated Exercise Library & Autocomplete (`rebuildExerciseCatalog`, `attachExerciseAutocomplete`)
* Merges four sources into a single case-insensitive (`trim().replace(/\s+/g, " ").toLowerCase()`) catalog:
  1. `BUILT_IN_STRONG_EXERCISES` (66 preloaded movements including exact Strong naming conventions).
  2. `custom_exercises` Firestore collection.
  3. Exercises referenced in saved `routines`.
  4. Exercises present in `workout_sets` history (flagged `hasHistory: true` and sorted to the top of the picker).
* Typing a non-matching name surfaces a **`+ Save & use "..."`** option that writes the exercise to `custom_exercises` automatically.

### 4. Routines Manager & Active Workout Session (`#view-routines`, `#active-workout`)
* **Template Builder:** Supports creating, editing (`updateDoc`), and deleting (`deleteDoc`) unlimited routines with per-exercise target set counts.
* **Active Session:**
  * Groups historical sets within a 6-hour window of the most recent session per exercise (`buildPreviousLookup`) to populate `Last:` banners and per-set input placeholders.
  * Checking off a set (`✓`) immediately writes to `workout_sets` and turns the button into an undo trigger (`↺`) that deletes that specific Firestore document if tapped.
  * Supports mid-workout **Swap** (via inline searchable picker), adding/removing sets, and adding temporary exercises. On **Finish**, if the session diverged from the saved template, the user is prompted whether to permanently overwrite the routine template in Firestore.

### 5. Interactive Progress Charts (`#view-progress`, `renderProgressChart`)
* Groups `workout_sets` by calendar date (`YYYY-MM-DD`) for the selected exercise.
* Computes all-time PR cards (**Best Est. 1RM**, **Max Weight**, **Best Volume**) and renders a responsive Chart.js line graph switchable between **Est. 1RM**, **Max Weight**, and **Session Volume**.

### 6. History, Strong CSV Importer & Backup Export (`#view-history`)
* **Strong CSV Importer:**
  * Auto-detects comma (`,`) vs. semicolon (`;`) delimiters and handles quoted CSV fields (`parseCsvLines`).
  * Ignores `Rest Timer` rows, optionally strips trailing equipment parentheses (e.g., `(Barbell)`), and converts `kg` weights to `lbs` (`× 2.20462`) if detected.
  * Prevents duplicate imports using a composite signature: `YYYY-MM-DDTHH:MM | normalizedExerciseName | setOrder | weight | reps`.
  * Commits new records in Firestore `writeBatch` chunks of `400` documents (staying under Firestore's 500-operation batch ceiling).
* **History Management & Export:** Supports live text filtering, inline set editing (`weight`/`reps` with automatic `estimated1RM` recalculation), deletion, and UTF-8 BOM CSV export via `navigator.share` or browser download.

---

## 5. Guide for Future AI / Developer Modifications

1. **Maintain Single-File Structure:** Keep all CSS and JS inside `index.html` unless introducing a build pipeline. Bump the visible version badge (`Workout Mode v10`) whenever deploying updates to verify GitHub Pages cache invalidation on iOS Safari.
2. **Firestore Security Rules:** Ensure Firestore rules restrict `workout_sets`, `routines`, and `custom_exercises` to `request.auth != null` (or your specific `request.auth.uid`) so your database remains private while keeping the public Firebase client config safe in GitHub.
3. **Preserve Duplicate Signatures:** If modifying the Strong CSV importer or `workout_sets` schema, preserve the `setOrder` field so multiple sets of identical weight and reps within the same workout session remain uniquely identifiable.