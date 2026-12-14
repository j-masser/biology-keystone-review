# Keystone Biology Review

A review site for high school Keystone Biology students. It is organized around
**transfer tasks**, with **spaced repetition** and game rewards for reviewing
older concepts.

No build step and no server are required. Open `index.html` in a browser, or host
the folder on GitHub Pages, Netlify, a school web server, or Google Sites (embed).

## How it works for students

1. **Sign in** with name and class period.
2. **Transfer tasks**: pick a task and get **10 questions at a time** from that task's bank.
   - Default rule (`completionMode: 'perfect-round'`): the student must get **10/10 in one round**.
     Questions missed in a round come back first in the next round, and the rest of the
     round is filled with unseen questions, then the ones seen longest ago.
   - Other rule (`'cumulative'`): finish after 10 *different* questions have been answered correctly, over any number of rounds.
3. **Bonus ★ review questions** from *other* (older) tasks are mixed into rounds when they're due.
   They **never count toward the 10/10**. They are marked in gold and shown as ★ in the progress dots.
4. **⚡ Review Lab**: a review-only mode with every due card.

### Spaced repetition
Every question a student answers becomes a card (Leitner boxes, `js/srs.js`).
Correct moves the card up a box. Wrong drops it to box 1. Intervals: 1, 3, 7, 14, 30, 60 days (`config.srsIntervalsDays`).

### Game incentives (all tied to review)
| Reward | How it's earned |
|---|---|
| **XP** | 15 per correct review (only 5 per assignment question), 2 for trying |
| **Combo multiplier** | +0.5× for every 3 correct reviews in a row, up to ×3 |
| **🧪 Enzyme power-ups** | 1 for every 3 correct reviews. It removes a wrong choice on an assignment question, so reviewing directly helps with the 10/10. Uses are logged (`used_powerup`) so data stays honest. Turn off with `powerupsInAssignments: false`. |
| **Levels** | Molecule → Organelle → Cell → Tissue → … → Biosphere |
| **Streaks and badges** | Daily review streak, combo badges, and 🏅 *Mastered: concept* when every question in a concept reaches box 4 |

## Teacher dashboard (`#teacher`)
Local mode uses PIN `1234`. Firebase mode allows only Google accounts listed in the `teachers` collection.

Filters: period, task, assignment vs. review questions, and first attempt only. Reports open on the last 14 days. Longer ranges (30/90 days, school year, all time) are in the Dates menu.
- **Where students need help**: the 3 weakest concepts
- **By concept / By STEELS standard (with framework topic and NGSS crosswalk) / By Keystone anchor**: % correct and which students are struggling (below 70%)
- **Student × concept heatmap**
- **Student progress**: each task's status, level, reviews due and streak
- **Item analysis**: per-question % correct and the most common wrong answer
- **Data & tools**: CSV export (one row per answer, all tags included), JSON backup/import to combine devices, a **simulated clock (+1 / +7 days)** for testing spaced repetition, and reset

## Files
```
index.html            page shell, script load order
css/styles.css        all styling
js/config.js          ← course rules, backend switch ('local' | 'firebase'), school domain, periods
js/firebase-config.js ← paste your Firebase web config here
data/questions.js     ← transfer tasks + question bank (edit this to add content)
data/standards.js     ← PA STEELS 9-12 Life Science (from PDE framework, Aug 2026) + NGSS crosswalk, Keystone anchors
js/store.js           in-memory data + persistence (localStorage, or hands off to Firebase)
js/backend-firebase.js Google sign-in + Firestore reads/writes (loaded only in Firebase mode)
firestore.rules       database security rules
firebase.json         Firebase CLI config (rules deploy)
js/srs.js           spaced-repetition scheduling
js/game.js          XP, levels, combos, power-ups, badges
js/session.js       builds rounds, mixes in reviews, scores, renders questions
js/app.js           routing, login, student dashboard
js/teacher.js       teacher reports and tools
```

## Adding questions
```js
{ id: 'TT4-001', task: 'TT4', concept: 'Natural selection',
  standards: ['3.1.9-12.W'], keystone: 'BIO.B.3.1', dok: 2,
  stem: '…', choices: ['correct', 'wrong', 'wrong', 'wrong'], answer: 0,
  explanation: 'Shown after the student answers.' }
```
- Keep `id`s unique and never reuse them. Data is keyed by id.
- Choices are shuffled on screen, so `answer: 0` is fine and avoid "all of the above".
- A task unlocks as soon as it has questions. Give each task **at least 10, ideally 20–30**
  so rounds don't repeat too quickly.
- `standards` uses PA STEELS codes (`3.1.9-12.A` … `3.1.9-12.X`). NGSS codes (`HS-LS4-4`) also work and are translated automatically.
- Concept names are free text. Use them **consistently**, because reports and mastery badges group on the exact string.

## Publishing on GitHub Pages
1. Create a GitHub repository and push this folder to it.
2. Repository **Settings → Pages → Build and deployment**: Source *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<your-user>.github.io/<repo>/`. No build step is needed.

## Connecting Firebase (Google sign-in + database)
1. In the [Firebase console](https://console.firebase.google.com), create a project (Google Analytics is not needed).
2. **Build → Authentication → Get started → Sign-in method → Google → Enable.**
   Under **Settings → Authorized domains**, add `<your-user>.github.io`.
3. **Build → Firestore Database → Create database** (production mode, a US region).
4. **Project settings → General → Your apps → Web (</>)**. Register an app and copy the config object into `js/firebase-config.js`.
   These values are not secret and are safe to commit.
5. **Rules and index:** run `firebase deploy --only firestore` to upload `firestore.rules` and `firestore.indexes.json`.
   Or do it in the console: paste the rules into *Firestore → Rules → Publish*, then open the teacher dashboard once. The first load shows an
   error with a link that creates the required index (attempts: `period` + `ts`). It takes a few minutes to build.
   Put your school's email domain in `schoolDomain()` there, and in `allowedEmailDomain` in `js/config.js`.
6. **Teachers:** in *Firestore → Data*, create the collection `teachers` and add one document per teacher. The document ID is the
   teacher's email in lowercase, and it needs no fields.
7. In `js/config.js` set `backend: 'firebase'`, commit and push.

Firestore layout: `students/{uid}` holds each student's progress, spaced-repetition cards and game stats.
`attempts/{id}` holds one write-once document per answer, used for all reports. `teachers/{email}` is the teacher allowlist.
Offline answers are queued in the browser and sync when the connection returns.

To test locally in Firebase mode, serve the folder over HTTP (e.g. `python3 -m http.server`) and add `localhost` to the authorized domains
(it usually is by default). Module scripts and Google sign-in don't work from a `file://` page.

### Things to know about Firebase mode
- **Cost:** a student signing in costs **1 read**, because the "My concepts" chart uses running totals kept on their own record. Each answer costs 1 write to the answer log, and the student's record is saved about once per answer, in batches.
  The teacher dashboard **opens on one period with only the last 14 days of answers** (`dashboardDays` in `js/config.js`).
  The **Period** menu also has *All periods*, and the **Dates** menu has 30 days, 90 days, this school year and all time
  (`dashboardRanges`). These download only when you pick them and cost more reads. If what you pick is already in memory,
  such as going back from 90 days to 14, or one period after loading All periods, nothing is downloaded. The dashboard never
  opens on *All periods* or a longer range by itself. The note under the filters shows how many reads the current download took.
  A load costs 1 read per student in that period plus 1 per answer they gave in those 14 days. For example, 30 students × 100
  recent answers is about 3,000 reads. Switching periods loads that class, and the last period you picked is remembered on that computer.
  Student progress, levels and reviews due come from the student records, so they're always current. The free Spark plan
  allows 50,000 document reads a day.
  Older answers stay in the database. To see a longer stretch, raise `dashboardDays` (more reads), or use the Firebase
  console's export for a one-off full download.
- **Progress is stored on the student's own record.** The rules stop students from reading or changing anyone else's data and make
  answers write-once. A technically savvy student could still edit their *own* progress record, for example to mark a task complete.
  The answer log (`attempts`) can't be changed, so the per-question data the reports use stays trustworthy. If grades depend on
  completion, have a Cloud Function compute completion from `attempts`.
- **Student privacy:** you'll be storing student names, emails and answers in a Google Cloud project. Check your district's
  approval process for new ed-tech and data agreements before going live.
- The simulated-clock testing tool affects only the browser you click it in.

## Before using with a class
1. Review all sample questions for accuracy and alignment with your curriculum. The STEELS tags were assigned by content and are worth a second look.
2. Local mode is fine for trying things out. For a real class, switch to Firebase so you see every student in one dashboard.
3. In local mode, the PIN only hides the dashboard. It is not security.

## Ideas for next steps
- Cloud Function for trusted completion and pre-computed report totals
- Teacher-assigned due dates and per-period task unlocking
- More question types (CER short answer, data tables/graphs, drag-and-drop, multi-select) for true transfer-task items
- Leaderboards (opt-in, per period) or class-wide "ecosystem" goals
- Spreadsheet import for the question bank
