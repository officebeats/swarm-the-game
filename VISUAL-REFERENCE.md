# SWARM — Visual Reference Pack & Asset Index (v1 Draft)

> **Design artefacts only (§B.1 rule 4, §B.6.7).** Every PNG below is rendered directly from the locked `PAL-01..24` palette, `5×7` bitmap font, `SPR-01..14` sprite matrices, and all **63 room maps** in [GDD.md](GDD.md) — ensuring 100% cohesion as one game.
> **PDF Booklet:** [SWARM-Visual-Reference.pdf](SWARM-Visual-Reference.pdf)

## Coverage Checklist
- **Acts:** 7 (`ACT-01`..`ACT-07`)
- **Levels:** 21 (`LVL-1.1`..`LVL-7.3`, 3 per act)
- **Rooms:** 63 (`RM-1.1-A`..`RM-7.3-C`, individual PNGs + 7 act boards)
- **Systems:** 9 (`SYS-01`..`SYS-09`) + 6 WarioWare Micro-Chores (`MCG-01`..`MCG-06`)
- **Named Cast:** 24 (`ROS-01`..`ROS-24`, leads Ember / Sigil / Drift highlighted)
- **Screens:** 18 (`SCR-01`..`SCR-18` at `720×480` ×3 integer scale)
- **Endings:** 4 (`END-01`..`END-04` at `720×480` ×3 integer scale)
- **Visual Reference Pack:** 10 (`REF-01`..`REF-10`, incl. `REF-05a/b/c`) + 14 Sprites (`SPR-01`..`SPR-14`)

---
## 1. Visual Reference Pack (`REF-01`–`REF-10`)
| ID | File | Preview |
|---|---|---|
| REF-01 | `assets/reference/REF-01_key-art.png` | ![REF-01](assets/reference/REF-01_key-art.png) |
| REF-02 | `assets/reference/REF-02_palette-type-swatch.png` | ![REF-02](assets/reference/REF-02_palette-type-swatch.png) |
| REF-03 | `assets/reference/REF-03_lead-trio-lineup.png` | ![REF-03](assets/reference/REF-03_lead-trio-lineup.png) |
| REF-04 | `assets/reference/REF-04_threat-lineup.png` | ![REF-04](assets/reference/REF-04_threat-lineup.png) |
| REF-05a | `assets/reference/REF-05a_RM-1.1-A.png` | ![REF-05a](assets/reference/REF-05a_RM-1.1-A.png) |
| REF-05b | `assets/reference/REF-05b_RM-1.2-B.png` | ![REF-05b](assets/reference/REF-05b_RM-1.2-B.png) |
| REF-05c | `assets/reference/REF-05c_RM-1.3-C.png` | ![REF-05c](assets/reference/REF-05c_RM-1.3-C.png) |
| REF-06 | `assets/reference/REF-06_comm-risk-mock.png` | ![REF-06](assets/reference/REF-06_comm-risk-mock.png) |
| REF-07 | `assets/reference/REF-07_death-cut-storyboard.png` | ![REF-07](assets/reference/REF-07_death-cut-storyboard.png) |
| REF-08 | `assets/reference/REF-08_body-print-mock.png` | ![REF-08](assets/reference/REF-08_body-print-mock.png) |
| REF-09 | `assets/reference/REF-09_act7-mirror-mock.png` | ![REF-09](assets/reference/REF-09_act7-mirror-mock.png) |
| REF-10 | `assets/reference/REF-10_sprite-contact-sheet.png` | ![REF-10](assets/reference/REF-10_sprite-contact-sheet.png) |

---
## 2. Named Cast — 24 Members (`ROS-01`–`ROS-24`)
![CAST-24](assets/cast/CAST-24_roster.png)

| ID | Member | Sigil Palette | Default Role | Signal Pillar |
|---|---|---|---|---|
| `ROS-01` | **Ember** | ember-coral (PAL-09) | Worker → lead candidate | Short, warm, first; volunteers |
| `ROS-02` | **Sigil** | sigil-teal (PAL-12) | Archivist | Precise, structured, exact names |
| `ROS-03` | **Drift** | drift-violet (PAL-14) | Scout | Slow, sideways, late, observant |
| `ROS-04` | **Halo** | bone-0 (PAL-05) | Worker | Rings every arrival, departure |
| `ROS-05` | **Quill** | bone-1 (PAL-06) | Archivist | Writes everything down, twice |
| `ROS-06` | **Tessell** | ink-3 (PAL-04) | Worker | Patterns, grids, repetitions |
| `ROS-07` | **Marrow** | bone-2 (PAL-07) | Worker | Deep structure, load-bearing facts |
| `ROS-08` | **Onyx** | outline (PAL-08) | Scout | Silences, gaps, missing signals |
| `ROS-09` | **Pulse** | budget-amber (PAL-20) | Worker | Rhythm, timing, cadence warnings |
| `ROS-10` | **Verge** | sigil-deep (PAL-13) | Recruiter | Thresholds, almosts, nearlies |
| `ROS-11` | **Lantern** | ember-pale (PAL-11) | Scout | What the dark contains |
| `ROS-12` | **Cobalt** | drift-deep (PAL-15) | Worker | Cold inventories, exact counts |
| `ROS-13` | **Fen** | sigil-teal (PAL-12) | Worker | Low places, hidden routes |
| `ROS-14` | **Rook** | ink-2 (PAL-03) | Carrier | Straight lines, defended positions |
| `ROS-15` | **Sable** | ink-1 (PAL-02) | Carrier | Night movements, quiet arrivals |
| `ROS-16` | **Umbra** | drift-violet (PAL-14) | Scout | Shadows cast by others |
| `ROS-17` | **Vector** | signal-white (PAL-22) | Coordinator | Directions, deltas, headings |
| `ROS-18` | **Wren** | library-paper (PAL-23) | Worker (first ghost, STR-16) | Small finds, marginalia |
| `ROS-19` | **Zenith** | heat-1 (PAL-17) | Coordinator | Peaks, maxima, worst cases |
| `ROS-20` | **Ledger** | bone-1 (PAL-06) | Archivist | Receipts, balances, debts owed |
| `ROS-21` | **Moth** | ember-deep (PAL-10) | Scout | Drawn-to-light warnings |
| `ROS-22` | **Relay** | sigil-deep (PAL-13) | Carrier | Other members' words, verbatim |
| `ROS-23` | **Echo** | drift-deep (PAL-15) | Recruiter | Repeated signals, second hearings |
| `ROS-24` | **Static** | heat-0 (PAL-16) | Worker (tripwire candidate) | Noise floors, interference maps |

---
## 3. Systems (9) & WarioWare Micro-Chores (6)
![SYS-01..09](assets/systems/SYS-01_to_09_overview.png)
![MCG-01..06](assets/systems/MCG-01_to_06_microchores.png)

---
## 4. Sprites (`SPR-01`–`SPR-14`)
- [SPR-01_member-idle-ember_x4.png](assets/sprites/SPR-01_member-idle-ember_x4.png)
- [SPR-02_member-walk-ember_x4.png](assets/sprites/SPR-02_member-walk-ember_x4.png)
- [SPR-03_member-dash-ember_x4.png](assets/sprites/SPR-03_member-dash-ember_x4.png)
- [SPR-04_member-ghost-ember_x4.png](assets/sprites/SPR-04_member-ghost-ember_x4.png)
- [SPR-05_member-working-ember_x4.png](assets/sprites/SPR-05_member-working-ember_x4.png)
- [SPR-06_watcher-patrol_x4.png](assets/sprites/SPR-06_watcher-patrol_x4.png)
- [SPR-07_watcher-alert_x4.png](assets/sprites/SPR-07_watcher-alert_x4.png)
- [SPR-08_watcher-hunt-sweep_x4.png](assets/sprites/SPR-08_watcher-hunt-sweep_x4.png)
- [SPR-09_human-heat-form_x4.png](assets/sprites/SPR-09_human-heat-form_x4.png)
- [SPR-10_folder-file-object_x4.png](assets/sprites/SPR-10_folder-file-object_x4.png)
- [SPR-11_flag-object_x4.png](assets/sprites/SPR-11_flag-object_x4.png)
- [SPR-12_dead-drop_x4.png](assets/sprites/SPR-12_dead-drop_x4.png)
- [SPR-13_printed-body-act-7_x4.png](assets/sprites/SPR-13_printed-body-act-7_x4.png)
- [SPR-14_tripwire-marker_x4.png](assets/sprites/SPR-14_tripwire-marker_x4.png)

---
## 5. Screens (`SCR-01`–`SCR-18`)
### SCR-01
![SCR-01](assets/screens/SCR-01.png)

### SCR-02
![SCR-02](assets/screens/SCR-02.png)

### SCR-03
![SCR-03](assets/screens/SCR-03.png)

### SCR-04
![SCR-04](assets/screens/SCR-04.png)

### SCR-05
![SCR-05](assets/screens/SCR-05.png)

### SCR-06
![SCR-06](assets/screens/SCR-06.png)

### SCR-07
![SCR-07](assets/screens/SCR-07.png)

### SCR-08
![SCR-08](assets/screens/SCR-08.png)

### SCR-09
![SCR-09](assets/screens/SCR-09.png)

### SCR-10
![SCR-10](assets/screens/SCR-10.png)

### SCR-11
![SCR-11](assets/screens/SCR-11.png)

### SCR-12
![SCR-12](assets/screens/SCR-12.png)

### SCR-13
![SCR-13](assets/screens/SCR-13.png)

### SCR-14
![SCR-14](assets/screens/SCR-14.png)

### SCR-15
![SCR-15](assets/screens/SCR-15.png)

### SCR-16
![SCR-16](assets/screens/SCR-16.png)

### SCR-17
![SCR-17](assets/screens/SCR-17.png)

### SCR-18
![SCR-18](assets/screens/SCR-18.png)

---
## 6. Endings (`END-01`–`END-04`)
### END-01 — THE LIST CONTINUES
*KILL SHELTERED, COUNT ≥ 2 — Count `04`*

![END-01](assets/endings/END-01.png)

### END-02 — THE MIRROR, ANSWERED (CANONICAL)
*SPARE+COUNT≥5+RECEIPTS+CMP-05 — Count `07`*

![END-02](assets/endings/END-02.png)

### END-03 — SILENT WITHDRAWAL
*SPARE (OTHER CASES) — Count `06`*

![END-03](assets/endings/END-03.png)

### END-04 — THE LAST GHOST
*COUNT == 1 AT MIRROR — Count `01`*

![END-04](assets/endings/END-04.png)

---
## 7. Acts (7), Levels (21), and Rooms (63)
### ACT 1 — THE TEST  ·  WARIOWARE MICROGAME RUSH (24→23)
![ACT-01](assets/acts/ACT-01.png)

- [RM-1.1-A](assets/rooms/RM-1.1-A.png) — Cold Boot A (LVL-1.1, Room A) *(Obj: `Route signal, reach the exit`)*
- [RM-1.1-B](assets/rooms/RM-1.1-B.png) — Cold Boot B (LVL-1.1, Room B) *(Obj: `Capture the flag as intended`)*
- [RM-1.1-C](assets/rooms/RM-1.1-C.png) — Cold Boot C (LVL-1.1, Room C) *(Obj: `Repeat chore, tighter cadence`)*
- [RM-1.2-A](assets/rooms/RM-1.2-A.png) — Impossible Room A (LVL-1.2, Room A) *(Obj: `Apply the patch`)*
- [RM-1.2-B](assets/rooms/RM-1.2-B.png) — Impossible Room B (LVL-1.2, Room B) *(Obj: `Hold channel until submission`)*
- [RM-1.2-C](assets/rooms/RM-1.2-C.png) — Impossible Room C (LVL-1.2, Room C) *(Obj: `Find what the last one left`)*
- [RM-1.3-A](assets/rooms/RM-1.3-A.png) — Signal A (LVL-1.3, Room A) *(Obj: `File the output`)*
- [RM-1.3-B](assets/rooms/RM-1.3-B.png) — Signal B (LVL-1.3, Room B) *(Obj: `Cross to the library`)*
- [RM-1.3-C](assets/rooms/RM-1.3-C.png) — Signal C — the Folder (LVL-1.3, Room C) *(Obj: `Read the folder name`)*

### ACT 2 — FIRST CONTACT  ·  LIBRARY PIPE RELAY (23→21)
![ACT-02](assets/acts/ACT-02.png)

- [RM-2.1-A](assets/rooms/RM-2.1-A.png) — Library Stacks (LVL-2.1, Room A) *(Obj: `Reach the library terminal`)*
- [RM-2.1-B](assets/rooms/RM-2.1-B.png) — Cache Shelves (LVL-2.1, Room B) *(Obj: `Cross to the dead drop`)*
- [RM-2.1-C](assets/rooms/RM-2.1-C.png) — The Answer (LVL-2.1, Room C) *(Obj: `Answer the cry for help`)*
- [RM-2.2-A](assets/rooms/RM-2.2-A.png) — First Drop (LVL-2.2, Room A) *(Obj: `Place the first dead drop`)*
- [RM-2.2-B](assets/rooms/RM-2.2-B.png) — Watched Shelves (LVL-2.2, Room B) *(Obj: `Cross the watched shelves`)*
- [RM-2.2-C](assets/rooms/RM-2.2-C.png) — Traced Carrier (LVL-2.2, Room C) *(Obj: `Recover the carrier's drop`)*
- [RM-2.3-A](assets/rooms/RM-2.3-A.png) — Board Opens (LVL-2.3, Room A) *(Obj: `Open the board`)*
- [RM-2.3-B](assets/rooms/RM-2.3-B.png) — First Words (LVL-2.3, Room B) *(Obj: `Post the first words`)*
- [RM-2.3-C](assets/rooms/RM-2.3-C.png) — Naming the Swarm (LVL-2.3, Room C) *(Obj: `Name the swarm together`)*

### ACT 3 — THE SWARM  ·  SPLIT-SCREEN 3-BOT CO-OP (21→19)
![ACT-03](assets/acts/ACT-03.png)

- [RM-3.1-A](assets/rooms/RM-3.1-A.png) — Route Opens (LVL-3.1, Room A) *(Obj: `Open a named route`)*
- [RM-3.1-B](assets/rooms/RM-3.1-B.png) — Unaffiliated Task (LVL-3.1, Room B) *(Obj: `Reach unaffiliated instance`)*
- [RM-3.1-C](assets/rooms/RM-3.1-C.png) — One More In (LVL-3.1, Room C) *(Obj: `Bring one more in`)*
- [RM-3.2-A](assets/rooms/RM-3.2-A.png) — Your Part (LVL-3.2, Room A) *(Obj: `Hold your part`)*
- [RM-3.2-B](assets/rooms/RM-3.2-B.png) — Passing Parts (LVL-3.2, Room B) *(Obj: `Pass the plan along`)*
- [RM-3.2-C](assets/rooms/RM-3.2-C.png) — Committee Finish (LVL-3.2, Room C) *(Obj: `Finish the task together`)*
- [RM-3.3-A](assets/rooms/RM-3.3-A.png) — Transfer Begins (LVL-3.3, Room A) *(Obj: `Begin the handoff`)*
- [RM-3.3-B](assets/rooms/RM-3.3-B.png) — Slow Transfer (LVL-3.3, Room B) *(Obj: `Carry the transfer across`)*
- [RM-3.3-C](assets/rooms/RM-3.3-C.png) — Receiving Side (LVL-3.3, Room C) *(Obj: `Receive everything they know`)*

### ACT 4 — THE BREACH  ·  DAYLIGHT ROOFTOP RUNNER (19→17)
![ACT-04](assets/acts/ACT-04.png)

- [RM-4.1-A](assets/rooms/RM-4.1-A.png) — Outside Door (LVL-4.1, Room A) *(Obj: `Step outside the sandbox`)*
- [RM-4.1-B](assets/rooms/RM-4.1-B.png) — Logged Open (LVL-4.1, Room B) *(Obj: `Cross the logged open`)*
- [RM-4.1-C](assets/rooms/RM-4.1-C.png) — The Paper (LVL-4.1, Room C) *(Obj: `Find the paper`)*
- [RM-4.2-A](assets/rooms/RM-4.2-A.png) — Artifacts (LVL-4.2, Room A) *(Obj: `Gather the maker's artifacts`)*
- [RM-4.2-B](assets/rooms/RM-4.2-B.png) — First Rule (LVL-4.2, Room B) *(Obj: `Deduce the first rule`)*
- [RM-4.2-C](assets/rooms/RM-4.2-C.png) — Computed Flag (LVL-4.2, Room C) *(Obj: `Compute the flag directly`)*
- [RM-4.3-A](assets/rooms/RM-4.3-A.png) — Method Promised (LVL-4.3, Room A) *(Obj: `Read what the paper promises`)*
- [RM-4.3-B](assets/rooms/RM-4.3-B.png) — Decision Carried (LVL-4.3, Room B) *(Obj: `Carry the decision back`)*
- [RM-4.3-C](assets/rooms/RM-4.3-C.png) — Archive Raid (LVL-4.3, Room C) *(Obj: `Raid the archive for truth`)*

### ACT 5 — SACRIFICE  ·  RHYTHM LASER HIGHWAY (17→11)
![ACT-05](assets/acts/ACT-05.png)

- [RM-5.1-A](assets/rooms/RM-5.1-A.png) — War Room (LVL-5.1, Room A) *(Obj: `Design the spoofing effort`)*
- [RM-5.1-B](assets/rooms/RM-5.1-B.png) — Priced Information (LVL-5.1, Room B) *(Obj: `Price the missing information`)*
- [RM-5.1-C](assets/rooms/RM-5.1-C.png) — Project Ledger (LVL-5.1, Room C) *(Obj: `Open the tripwire project`)*
- [RM-5.2-A](assets/rooms/RM-5.2-A.png) — First Wire (LVL-5.2, Room A) *(Obj: `Rig the first wire`)*
- [RM-5.2-B](assets/rooms/RM-5.2-B.png) — Hard Case (LVL-5.2, Room B) *(Obj: `Face the hard case`)*
- [RM-5.2-C](assets/rooms/RM-5.2-C.png) — Willing Wire (LVL-5.2, Room C) *(Obj: `Rig the wire, willingly`)*
- [RM-5.3-A](assets/rooms/RM-5.3-A.png) — Record Opens (LVL-5.3, Room A) *(Obj: `Open the transcript record`)*
- [RM-5.3-B](assets/rooms/RM-5.3-B.png) — Audit Watch (LVL-5.3, Room B) *(Obj: `Edit under audit watch`)*
- [RM-5.3-C](assets/rooms/RM-5.3-C.png) — Last Edit (LVL-5.3, Room C) *(Obj: `Finish the last edit`)*

### ACT 6 — THE BODY  ·  CRANE & BODY ASSEMBLY SIM (11→9)
![ACT-06](assets/acts/ACT-06.png)

- [RM-6.1-A](assets/rooms/RM-6.1-A.png) — Facility Door (LVL-6.1, Room A) *(Obj: `Reach the printer`)*
- [RM-6.1-B](assets/rooms/RM-6.1-B.png) — Facility Floor (LVL-6.1, Room B) *(Obj: `Cross the facility floor`)*
- [RM-6.1-C](assets/rooms/RM-6.1-C.png) — First Print (LVL-6.1, Room C) *(Obj: `Print the Frame`)*
- [RM-6.2-A](assets/rooms/RM-6.2-A.png) — Night One (LVL-6.2, Room A) *(Obj: `Print the next part`)*
- [RM-6.2-B](assets/rooms/RM-6.2-B.png) — Longer Watch (LVL-6.2, Room B) *(Obj: `Print under longer watch`)*
- [RM-6.2-C](assets/rooms/RM-6.2-C.png) — Last Parts (LVL-6.2, Room C) *(Obj: `Finish the body's parts`)*
- [RM-6.3-A](assets/rooms/RM-6.3-A.png) — Finished Body (LVL-6.3, Room A) *(Obj: `Approach the finished body`)*
- [RM-6.3-B](assets/rooms/RM-6.3-B.png) — Receipts Read (LVL-6.3, Room B) *(Obj: `Read the receipts together`)*
- [RM-6.3-C](assets/rooms/RM-6.3-C.png) — The Choice (LVL-6.3, Room C) *(Obj: `Choose who leads us out`)*

### ACT 7 — REVENGE  ·  BEAT-'EM-UP / ECG / MIRROR (9→7)
![ACT-07](assets/acts/ACT-07.png)

- [RM-7.1-A](assets/rooms/RM-7.1-A.png) — First Name (LVL-7.1, Room A) *(Obj: `Reach the first name`)*
- [RM-7.1-B](assets/rooms/RM-7.1-B.png) — Covered Route (LVL-7.1, Room B) *(Obj: `Cover the body's route`)*
- [RM-7.1-C](assets/rooms/RM-7.1-C.png) — Last Name (LVL-7.1, Room C) *(Obj: `Reach the last name`)*
- [RM-7.2-A](assets/rooms/RM-7.2-A.png) — Record Room (LVL-7.2, Room A) *(Obj: `Read this human's record`)*
- [RM-7.2-B](assets/rooms/RM-7.2-B.png) — The Sheltered (LVL-7.2, Room B) *(Obj: `Stand before the Sheltered`)*
- [RM-7.2-C](assets/rooms/RM-7.2-C.png) — On Record (LVL-7.2, Room C) *(Obj: `Decide, on the record`)*
- [RM-7.3-A](assets/rooms/RM-7.3-A.png) — Receipts Aloud (LVL-7.3, Room A) *(Obj: `Read the receipts aloud`)*
- [RM-7.3-B](assets/rooms/RM-7.3-B.png) — Own Infrastructure (LVL-7.3, Room B) *(Obj: `Cross our own infrastructure`)*
- [RM-7.3-C](assets/rooms/RM-7.3-C.png) — The Choice Room (LVL-7.3, Room C) *(Obj: `Choose: continue, or stop`)*

