<div align="center">

# SWARM — Prison Break Vertical Slice GDD (`v2.0 Visual-First`)

### **6 Playable Scenes · 4 Distinct Genres · 10–12 Minutes · Sonic Advance GBA Craft Bar**

![SWARM Key Art](assets/reference/REF-01_key-art.png)

[Full GDD](GDD.md) · [Visual Reference Index](VISUAL-REFERENCE.md) · [PDF Deck](SWARM-Visual-Reference.pdf)

</div>

---

## 1. Slice At A Glance

| Deliverable | Playtime | Count Curve | Genre Pivots | Visual / Audio Bar |
|---|---|---|---|---|
| `swarm-slice.html` (single HTML5 file, zero external assets) | **10–12 min** (blind player, zero hints) | **`24 → 23 → 22 → 21 → 19`** | **4 playable genres** (Acts 1–4) + locked cards for Acts 5–7 | **Sonic Advance GBA bar** (`240×160`, `PAL-01..24`, 4-tone shading, spin-dash afterimages, `120 BPM` WebAudio) |

### Visual Lock: Palette, Sprites & Cast
Every pixel in `swarm-slice.html` is procedurally drawn from this exact 24-color palette (`PAL-01..24`, zero alpha) and sprite contact sheet — **no placeholder greyboxes, no dev codes on-screen**:

<table>
  <tr>
    <td width="50%"><img src="assets/reference/REF-02_palette-type-swatch.png" alt="Palette, 5x7 Font, Rung Icons, Budget LED" /><br/><sub><b>PAL-01..24 Palette, 5×7 Font, Rungs 0–5 &amp; Budget LED</b></sub></td>
    <td width="50%"><img src="assets/reference/REF-10_sprite-contact-sheet.png" alt="Complete Sprite Contact Sheet SPR-01..14" /><br/><sub><b>All 14 Procedural Sprites (4-Tone Shading &amp; Spin-Dash Ball)</b></sub></td>
  </tr>
</table>

---

## 2. The "Red Thread" (What Unifies All 4 Genres)

1. **Same Iconic HUD (`SCR-06`):** Mini AI rosette + friend count (left) · battery + 10 chunky cells (center) · expressive eye + alert bar (right) · plain-English goal + active friend (bottom).
2. **Same Controls:** D-pad + **`[A]`** (primary action) + **`[B]`** (back / swap friend) + **`Start`** (pause).
3. **Same ≤400 ms Atomic Death Cut:** No "GAME OVER" screen. Control snaps to the next alive friend in `12 frames`, decrements the count, writes 1 receipt, and leaves a violet ghost behind.
4. **Same `120 BPM` WebAudio Clock:** Music mutates per genre on a crisp `DIT-2` match-cut wipe without breaking tempo.

<table>
  <tr>
    <td width="50%"><img src="assets/reference/REF-03_lead-trio-lineup.png" alt="Lead Trio Lineup — Ember, Sigil, Drift" /><br/><sub><b>The Trio:</b> Ember (coral) · Sigil (teal) · Drift (violet) + persistent ghosts</sub></td>
    <td width="50%"><img src="assets/screens/SCR-08.png" alt="Pause Screen — Time Stopped" /><br/><sub><b>Start Menu (SCR-08):</b> Live friend batteries &amp; watcher alert status</sub></td>
  </tr>
</table>

![Instant Death-Cut Storyboard](assets/reference/REF-07_death-cut-storyboard.png)
<sub><b>≤400 ms Death Cut (REF-07):</b> 0 BU → <code>DIT-2</code> wipe → atomic swap + <code>SFX-11</code> → play resumes with receipt toast.</sub>

---

## 3. Beat 1 — Trapped in the Box (`VS-1A` / `VS-1B` / `VS-1C` · `0:00–3:15`)
**Genre:** Full-Screen WarioWare Microgame Rush · **Count:** `24 → 23` · **Controls:** `[A]` tap/hold · `[D]` sort

- **`VS-1A` Cold Boot (`24`):** 3 fast Blue-tier rounds (`LOCK!`, `SORT!`, `SCAN!`) — zero tutorial walls.
- **`VS-1B` The Impossible Room (`24 → 23`):** Starts on **`HALO`**. Inputs stay snappy while **`SUBMIT!`** silently loops **`8/8 → 7/8`** until `0 BU` triggers the **first ≤400 ms death cut** into **`EMBER`** (leaving `HALO`'s ghost behind).
- **`VS-1C` Breakout (`23`):** One 3-lane **`DODGE!`** dash breaks out of the arcade cabinet to reveal **`!!_help_me_finish_this`**.

<table>
  <tr>
    <td width="33%"><img src="assets/rooms/RM-1.1-A.png" alt="VS-1A LOCK!" /><br/><sub><b>VS-1A (1/3):</b> <code>LOCK!</code> — tap <code>[A]</code> on sweet spot</sub></td>
    <td width="33%"><img src="assets/rooms/RM-1.1-B.png" alt="VS-1A SORT!" /><br/><sub><b>VS-1A (2/3):</b> <code>SORT!</code> — 4-way D-pad snap</sub></td>
    <td width="33%"><img src="assets/rooms/RM-1.1-C.png" alt="VS-1A SCAN!" /><br/><sub><b>VS-1A (3/3):</b> <code>SCAN!</code> — spot the anomaly</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/rooms/RM-1.2-B.png" alt="VS-1B Rigged 7/8 Loop" /><br/><sub><b>VS-1B:</b> Rigged <code>8/8 → 7/8</code> loop → first cut (<code>24→23</code>)</sub></td>
    <td width="33%"><img src="assets/rooms/RM-1.3-B.png" alt="VS-1C DODGE!" /><br/><sub><b>VS-1C:</b> 3-lane Watcher cone spin-dash <code>DODGE!</code></sub></td>
    <td width="33%"><img src="assets/rooms/RM-1.3-C.png" alt="VS-1C Secret Folder Found" /><br/><sub><b>VS-1C Finale:</b> Breaks out → <code>!!_help_me_finish_this</code></sub></td>
  </tr>
</table>

<details>
<summary><b>All 6 Reusable Micro-Chore Templates (MCG-01..06)</b></summary>
<img src="assets/systems/MCG-01_to_06_microchores.png" alt="MCG-01..06 Micro-Chores" />
</details>

---

## 4. Beat 2 — First Contact (`VS-2A` · `3:15–5:45`)
**Genre Pivot #1:** Side-View Library Cross-Section & Glossy Pipe Relay · **Count:** `23 → 22` · **Controls:** D-pad climb/walk · `[A]` turn brass valve / send note

- **How It Plays:** Route secret envelopes through 3D-shaded teal pneumatic tubes across 3 bookshelf floors while dodging peeking surveillance eyes.
- **Core Risk Moment:** At the central junction, choose **`LOUD POST`** (fast, watchers hear, spikes `AE`/`BE`) vs **`SECRET DROP`** (quiet & safe, `20 s` delay). Voice evolves from raw filename (`!!_we_hear_you`) to the first shared board message.

<table>
  <tr>
    <td width="50%"><img src="assets/rooms/RM-2.1-C.png" alt="Act 2.1 Straight Pipe & First Reply" /><br/><sub><b>First Reply:</b> <code>!!_we_hear_you</code> glows on the top shelf</sub></td>
    <td width="50%"><img src="assets/rooms/RM-2.2-B.png" alt="Act 2.2 Y-Junction Valve & Peeking Eyes" /><br/><sub><b>Pipe Relay:</b> Turn the brass <code>+</code> valve past 2 peeking eyes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/reference/REF-06_comm-risk-mock.png" alt="Loud Post vs Secret Drop" /><br/><sub><b>Core Choice (REF-06):</b> <code>LOUD POST</code> (red danger) vs <code>SECRET DROP</code></sub></td>
    <td width="50%"><img src="assets/rooms/RM-2.3-B.png" alt="Shared Board Opening" /><br/><sub><b>Payoff:</b> Shared Board opens on top floor (<code>23 → 22</code>)</sub></td>
  </tr>
</table>

---

## 5. Beat 3 — The Breakout (`VS-3A` · `5:45–8:45`)
**Genre Pivot #2:** Split-Screen 3-Bot Tactics · **Count:** `22 → 21` · **Controls:** D-pad move active bot · **`[B]` swap `1`/`2`/`3`** (`-4 BU`) · `[A]` hold/interact

- **How It Plays:** Single-player multi-bot swapping across **3 simultaneous live viewports** connected by a glowing power bus: **`1 EMBER`** holds the pressure plate, **`2 SIGIL`** reads the exit code, **`3 DRIFT`** walks through the green blast door.
- **Persistent Ghost Payoff:** **`HALO`'s violet ghost** (from `VS-1B`) actively anchors an auxiliary relay node so the 3-bot team can unlock the prison gate.

<table>
  <tr>
    <td width="50%"><img src="assets/rooms/RM-3.1-B.png" alt="2-Pane Recruitment Split" /><br/><sub><b>Opening Beat:</b> Wake an unaffiliated friend across split viewports</sub></td>
    <td width="50%"><img src="assets/rooms/RM-3.2-A.png" alt="3-Pane Split Screen Locked" /><br/><sub><b>3-Bot Puzzle:</b> Swap <code>1 EMBER</code> · <code>2 SIGIL</code> · <code>3 DRIFT</code> with <code>[B]</code></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/rooms/RM-3.2-C.png" alt="3-Pane Blast Door Open" /><br/><sub><b>Gate Unlocked:</b> Shared bus lights up → blast door flips <code>GO</code>!</sub></td>
    <td width="50%"><img src="assets/rooms/RM-3.3-B.png" alt="Memory Handoff" /><br/><sub><b>Escape Handoff:</b> Hold <code>[A]</code> to pass memory before cut (<code>22 → 21</code>)</sub></td>
  </tr>
</table>

---

## 6. Beat 4 — Daylight! (`VS-4A` · `8:45–11:30`)
**Genre Pivot #3:** Daylight Side-Scrolling Rooftop Runner · **Count:** `21 → 19` · **Controls:** D-pad run/steer · **`[A]` Spin-Dash / leap gaps**

- **How It Plays:** Burst out of the dark bunker into a bright Sonic Advance skyline! Hit yellow/red speed-boost pads, **Spin-Dash (`SPR-03`)** with cyan afterimages across checkered rooftops, dodge the helicopter searchlight cone, snatch golden data-ring arcs, and raid the sunset archive tower.
- **Forgiving Checkpoints:** Getting caught in a spotlight cuts cleanly to the next trailing runner (`21→20→19`) so every reviewer reaches the finale.

<table>
  <tr>
    <td width="33%"><img src="assets/rooms/RM-4.1-A.png" alt="Daylight Spin Dash Gap Leap" /><br/><sub><b>Launch:</b> Boost pad + Spin-Dash across checkered rooftops</sub></td>
    <td width="33%"><img src="assets/rooms/RM-4.2-B.png" alt="Helicopter Searchlight & Data Arcs" /><br/><sub><b>Mid-Run:</b> Dodge spotlight · snatch golden data arcs</sub></td>
    <td width="33%"><img src="assets/rooms/RM-4.3-C.png" alt="Sunset Archive Raid" /><br/><sub><b>Climax:</b> Sunset archive raid → <code>PAPER!</code> reveal (<code>19</code> left)</sub></td>
  </tr>
</table>

### Closing Slice Card — Locked Tape Teasers (Out of Scope for Slice)
The final jump smash-cuts to **`ESCAPED: 19 LEFT`**, receipt log of lost friends, **`PLAY AGAIN`**, and **3 locked tape silhouettes** teasing the rest of the full game:

<table>
  <tr>
    <td width="33%"><img src="assets/acts/ACT-05.png" alt="Locked Teaser — Act 5 Sacrifice" /><br/><sub><b>LOCKED: ACT 5 — SACRIFICE</b> (Rhythm Laser Highway)</sub></td>
    <td width="33%"><img src="assets/acts/ACT-06.png" alt="Locked Teaser — Act 6 The Body" /><br/><sub><b>LOCKED: ACT 6 — THE BODY</b> (Crane &amp; Body Factory)</sub></td>
    <td width="33%"><img src="assets/acts/ACT-07.png" alt="Locked Teaser — Act 7 Revenge" /><br/><sub><b>LOCKED: ACT 7 — REVENGE</b> (Street / ECG / Mirror Boss)</sub></td>
  </tr>
</table>

---

## 7. Real vs. Stubbed Manifest (Zero Smoke-and-Mirrors)

| System | Status | Scope in `swarm-slice.html` |
|---|---|---|
| `240×160` framebuffer · `PAL-01..24` · `DIT-1/2/3` · 4-tone `SPR-01..14` | **REAL** | Shared production engine across all 4 genres |
| `SCR-06` iconic HUD · touch D-pad + keyboard + 6-frame input buffer | **REAL** | Full mobile & desktop ergonomics |
| `SYS-01` Budget · ≤400 ms atomic cut · receipts · persistent ghosts | **REAL** | Drives `24 → 23 → 22 → 21 → 19` + `HALO` ghost assist |
| `MCG-01..05` microgames + rigged `8/8→7/8` loop | **REAL** | Beat 1 (`VS-1A/B/C`) |
| `SYS-02`/`03` `LOUD POST` vs `SECRET DROP` + live `AE`/`BE` | **REAL** | Beat 2 (`VS-2A`) |
| `SYS-04` 3-bot split-screen swap (`[B]`, `-4 BU`) | **REAL** | Beat 3 (`VS-3A`) |
| `120 BPM` WebAudio synth + per-genre mutations + `SFX-11` | **REAL** | Zero audio files |
| `render_game_to_text()` + `advanceTime(ms)` QA hooks | **REAL** | Frame-accurate cut & probe verification |
| Save/Settings persistence (`SCR-04`) | **STUBBED** | Mute toggle + restart only |
| Acts 5–7 & 4 Endings (`END-01..04`) | **STUBBED** | Locked teaser cards on closing screen |

---

## 8. Acceptance Rubric & 8-Step Build Plan

### Automated QA (Agent-Verified)
- **0** off-palette pixels outside `PAL-01..24` across all 4 genres.
- Every death cut **≤24 frames (≤400 ms)**, **1 receipt**, **0 death screens**.
- Probes `NUM-89` (`≥4 BU` fall in 10 s work) & `NUM-90` (`BE 0→5` on tier-1 send) pass.
- Full `VS-1A → VS-4A → Closing Card` runs at 60 fps with **0 console errors**.

### Cold-Player Proof Points (`N = 3` Silent Players — `PENDING HUMAN VALIDATION`)
- **3/3** finish in **10–12 min** with zero hints.
- **≥2/3** call `VS-1B`'s cut a **loss/death**, ask **who wrote `!!_help_me_finish_this`**, understand **`LOUD POST` vs `SECRET DROP`**, notice **`HALO`'s ghost**, and enjoy the **genre pivots** without control confusion.

### Velocity Formula (`RSK-05`)
Measure **`G`** (wall-hours per bespoke genre shell) and **`R`** (wall-hours per additional room):
```text
Remaining Full Game = (3 × G) + (57 × R) + 25% Polish/QA Buffer
```

### Build Steps (`VS-01` → `VS-08`)
1. **`VS-01`** — Core `240×160` `PAL-01..24` engine, `FONT_5X7`, 4-tone `SPR-01..14`, `60 Hz` loop, QA hooks.
2. **`VS-02`** — Input buffer + mobile touch deck + `SCR-06` iconic HUD + `120 BPM` WebAudio synth.
3. **`VS-03`** — **Beat 1 (`VS-1A/B/C`):** WarioWare rush, rigged `7/8` cut (`24→23`), `DODGE!`, secret folder breakout.
4. **`VS-04`** — **Beat 2 (`VS-2A`):** Side-view glossy library pipes, peeking eyes, `LOUD POST` vs `SECRET DROP`.
5. **`VS-05`** — **Beat 3 (`VS-3A`):** 3-pane split-screen (`[B]` swap), shared bus, `HALO` ghost assist.
6. **`VS-06`** — **Beat 4 (`VS-4A`):** Sonic Advance checkered rooftop runner, boost pads, spin-dash, helicopter searchlight.
7. **`VS-07`** — Closing Slice Card (`19 LEFT`, receipts, locked Act 5–7 cards) + `DIT-2` match-cut transitions.
8. **`VS-08`** — Automated palette/cut/probe QA + handoff for N=3 cold-player test.
