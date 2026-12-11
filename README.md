# Triage Ward

A browser hospital-management game. Name your hospital, open with a free Emergency Room, Pharmacy, Laboratory and Radiology, and grow into 24 departments.

## Play

| Game | On Claude | On GitHub Pages |
|---|---|---|
| **Triage Ward** (the original) | [Play Triage Ward](https://claude.ai/artifact/LhG1WfC9J9ozYTyVUERCsa) | https://annabxclu.github.io/Triage-Ward/ |
| **Hospital Authority** (build the hospital on a map) | [Play Hospital Authority](https://claude.ai/artifact/HtMo85FTrXVkkmzSeGTLxp) | https://annabxclu.github.io/Triage-Ward/hospital-authority/ |

The GitHub Pages links work once Pages is turned on for this repo (Settings → Pages → Deploy from branch `main`, folder `/`). Each game has its own save. Play in a normal browser tab, not a private one, or sign in with Google so your hospital is kept.

## How a case flows
1. Walk-ins arrive at random, about 100 per game day to start (more as you accept insurance plans), straight into the open ward for their condition (or another ward that treats it, or the ER). Name color is triage: red (1 real hour), yellow (2 hours), green (3 hours).
2. In every ward, assign a **triage room** and a named **nurse** for the first tests (vitals, ECG, swabs, urine and glucose checks), then move them to the **waiting room** or a **diagnostic room** where you assign a **doctor** to examine, diagnose and treat.
3. Run tests to uncover hidden findings. The chart's **Examinations** section lists the basic work-up plus only the tests that could help with the current likely diagnoses, grouped as bedside, Laboratory and Radiology. Tap the ones you want: the doctor runs the bedside exams, then the patient goes to the Lab and/or Radiology automatically, a tech runs the ordered tests, and the patient comes back to a diagnostic room with the results. Lab and Radiology only run what a doctor ordered.
4. Pick the diagnosis from 600 real conditions. You need evidence first: at least half the patient's findings, at least one from an exam or test, and a lab or imaging result if the case has one. The chart shows a likelihood percentage for the top candidates, updated as each finding comes in. A wrong guess sends the patient home without paying.
5. Treat in a department that handles the condition, or transfer to another hospital. Bigger cases (surgery, heart attacks, strokes, sepsis, labor…) then recover in that department's recovery beds; discharge them when the stay ends to collect room charges.
6. With a Pharmacy open, choose the right OTC and prescription meds.

Every confirmed case goes into the **Casebook** with its findings, tests, treatment and standard prescription. Starting a new game clears it.

Insurance plans and patient names are fictional. Medical content is simplified for gameplay and is not medical advice.

## Running locally
It's a single file. Open `index.html` in any modern browser. Progress saves in the browser's local storage. The game runs on game time: 1 game minute is 15 real seconds at 1× (a 10-minute CT head takes 2½ real minutes), with a Speed button for 2× and 4×. It pauses while the page is closed.

## Hospital map
Open **Hospital map** under Administration to see a top-down map of your hospital and build it the way you build in Prison Authority. The map has its own full screen, separate from the regular hospital screens; **← Back to hospital** (or Esc) returns you to where you were, and the game keeps running while you build. On phones you can look around and tap rooms; building works on a computer or iPad.

**Build tools** (bottom bar): Look, Plan, Ready-made, Building (floor with walls around it), Walls, Floors, Doors, Objects, Rooms and Demolish, plus Undo. Building is instant and costs money; Sandbox mode makes it free.

- **Plan** sketches for free, like in Prison Authority: wall lines, fence lines, doors, coloured areas and notes. **Build plan** (tap twice) builds the walls, doors and floors in one go; **Hide plan** and **Clear all** do what they say.
- **Ready-made** drops in a finished room: walls, floor, door, equipment and room type in one tap. The Door button turns which side the door faces, and the For chips pick the department.
- **Rooms** marks the floor inside a walled space as a room type for a department. A room works once it has walls all round, a door and its equipment, for example a triage room needs an exam table, a sink and a supply cabinet. Orange labels show what a room still needs.
- Working rooms set each department's triage rooms, doctor's offices, observation rooms, ward beds (one per hospital bed), trauma bays (one per trauma bed), operating rooms and ICU beds.
- Lab tests need a working laboratory. Scans need a room of their kind (X-ray, Ultrasound, CT, MRI), and doctors can only order scans you have a room for. Dispensing needs a pharmacy and autopsies need an autopsy room.
- **Demolish** removes one layer at a time (equipment, then walls and doors, then floor) and gives half the money back. Anything a patient is using can't be removed until they're done.
- Tap a room with Look to see what it needs, or switch a clinic room to another department. Tap equipment to turn, move or remove it.
- New hospitals start with a ready-made ER, Pharmacy, Laboratory, X-ray room and Ultrasound room. Older saves get a layout built automatically that matches everything already bought. In Sandbox mode, Unlock all adds ready-made rooms for every department.

## Settings and Sandbox mode
Open **Settings** in the top bar to change the top bar color, turn the arrival sound on or off, start a **New game**, or switch on **Sandbox mode**, which adds tools to the sidebar: add money, unlock and staff every department, skip time, finish all running timers, clear reception, or add a patient with a specific condition. Click it again to hide the tools.

## Insurance

Patients arrive at random through the day. How many come is set by the insurance plans you accept: you start with five (Uninsured, Unity Health, Harbor Mutual, Cygnet Care, Bluepoint Shield) for about 100 patients per game day. The **Insurance** page lists all 19 plans. Each locked plan has a challenge, such as treating 30 patients in the ER for StateCare; finish it and the plan unlocks for free, adding its patients per day. Each accepted plan has an on/off switch, so you can pause plans to control how busy the day is. The top bar's **Treated today** shows patients treated this game day against the day's expected total (for example 3/100). A new patient's insurance is drawn from your accepted plans in proportion to the patients each one sends.

## Ambulances, trauma bays and hospitalization

A few times a game day an **ambulance** brings a critical patient (heart attack, gunshot wound, stroke and so on) straight to the ER's **trauma bays** (2 to start, $6,000 each up to 6). They arrive collapsing with about 20 game minutes to live; a free ER doctor stabilizes them automatically, then works them up like a diagnostic room. If every bay is full, the ambulance is diverted. Turning intake off also diverts ambulances.

Departments now have **hospital beds** instead of recovery beds. Besides recovery after treatment or surgery, a doctor can **Hospitalize for tests** from a diagnostic room: the patient moves to a bed, their clock stops, and the ward doctor keeps running tests at the bedside (blood goes to the Lab, imaging is portable), diagnoses and treats there. Some treatments **require hospitalization first**: every non-surgical case with a stay (about 190, like pneumonia, meningitis or a heart failure flare) must be hospitalized before the doctor can treat it, then recovers in the same bed. Each ward needs **1 nurse per 4 occupied beds**; when it's short, hospitalized patients can collapse and need a doctor to stabilize them.

## Pathology autopsy requests

With **Pathology** open, about 3 times a game day a coroner, family, the police, a medical examiner or an insurer sends a body for an autopsy. A pathologist performs it (30 game minutes) for a **$1,500 fee**, and the cause of death goes into your Casebook. Requests expire after one game day. Patients who die in your own hospital still come to the morgue too ($600 county fee).

## Surgery

About 100 diagnoses are real operating-room surgeries (appendectomy, C-section, craniotomy, fracture fixation and so on). Once a doctor confirms one, the chart shows **Admit for surgery** instead of Start treatment. Admitting moves the patient to a recovery bed in that department. When an **operating room** ($10,000, up to 4 per department; the Emergency Room does not do surgery), a **surgeon** ($2,500 to hire), an **anesthesiologist** ($2,000 to hire) and a nurse are all free, the team operates automatically, then the patient recovers in the bed and is discharged as usual. Red patients stay critical until surgery starts.

## ICU and collapses
Urgent patients left waiting can **collapse**: a red alert bar names the patient and where they are, the department gets a ⚠ badge, and they have 15 minutes. The **ICU** has no queue or rooms, just beds (10 to start, more for $5,000 each). A patient in an ICU bed is stable, so their clock stops (the only place it does) while ICU nurses and doctors work them up, and ICU-treated conditions recover in the same bed.

Every collapsed patient must be **stabilized** before tests or treatment continue. A free doctor or nurse in their department (or ICU) does it automatically, about 8 game minutes with a countdown; any running test pauses and resumes afterward. Departments with no clinical staff (Lab, Radiology, Pharmacy) can't stabilize, so rush those patients to the ICU.

## Account and cloud save

Open **Settings → Sign in with Google** on the GitHub site to save your hospital and Casebook to your account (Firebase Auth + Firestore, project `triage-ward`). The game saves to your account every 30 seconds while you play and when you leave the page. Signing in on another device loads whichever save is newest. Each person can only read and write their own save.

## Sound

A soft chime plays whenever a new patient arrives; red patients get a quicker three-note alert. A different, softer falling tone plays when a patient becomes **idle** (a test or stay finished and they're waiting for you); it has its own switch in Settings. The speaker button next to the hospital name turns it off or on, and the choice is remembered.

## Saving and pausing
The game saves itself to your browser every few seconds. Switching tabs, minimizing, locking your screen or closing the page pauses the hospital; it resumes when you come back. Saves live in each browser separately, so the Claude version and the GitHub version keep separate hospitals.

## Random events
One event happens each day you play, at a random moment 20 minutes to 2 hours into that day's session: a **bus fire**, **highway pile-up**, **ice storm**, **heat wave**, **flu season surge**, **food poisoning outbreak**, **pollen storm**, **music festival** or **chemical plant leak** sends extra patients with matching conditions; **ambulance diversion** brings 60% more of everyone; a **VIP patient** pays triple but waits only half as long; **medical students** make doctors 25% faster for a shift; or a **quiet holiday** slows arrivals. An amber banner shows what's happening and how long it lasts.

## Outpatient Clinic
Unlock the **Outpatient Clinic** ($8,000) for scheduled appointments: a random 1–4 booked patients per real hour (every 4 game hours) arrive on time, on top of the every-8-real-minutes walk-ins. Nurses do intake (interview, blood pressure, pulse oximetry, weight/BMI, immunization review); doctors do the annual physical, ear exam and skin check and can order labs. Visits include annual physicals, blood pressure and diabetes follow-ups, cholesterol, earwax, mole checks, warts, vitamin D, weight management, well-child visits and flu shots.

## Hospital Authority (separate game)
A second game lives in [`hospital-authority/`](hospital-authority/), at the `/hospital-authority/` path of this site. It plays like Triage Ward (you order tests, diagnose and treat), but the hospital map is home: you build the hospital Prison Authority-style and watch patients and staff walk around it. **☰ Departments** opens the regular screens; the **Map** button returns. It has its own save, and signing in stores it in separate `ha_` fields on your account, so the two games never overwrite each other. The file is built from Triage Ward's code, so fixes reach both games.

## Patients and staff on the map
Both games show people on the hospital map. Patients walk in from the road and go wherever the game has them: the corridor or waiting chairs, a triage room, a doctor's office, the Lab, a scan room, a bed, the operating room, the pharmacy counter, and back out to the road. Staff stand beside the patient they're with and otherwise move around their department's rooms. Violet ! = needs you, red ! = collapsed, a bar = a test or treatment in progress. Tap a patient to open their chart; **N need you →** jumps to the next one. People stop when the game is paused.

**Waiting rooms**: a room type (and a Ready-made one) with rows of waiting chairs, shared by every department. Waiting patients walk to the nearest one and sit, three to a row; if it's full they stand inside. New hospitals get one next to the ER. Patients arrive on the stretch of road closest to your hospital.
