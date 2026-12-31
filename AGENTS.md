# SWARM — Agent Guardrails & Decisions Log

Read this before modifying any game code or visual assets.

## Hard Invariants (NEVER Break)
1. **Locked Palette (`PAL-01..24`):** Zero off-palette colors. Zero alpha transparency (use `DIT-1`, `DIT-2`, `DIT-3` ordered dithering only).
2. **Native Resolution:** `240×160` integer scale (`image-rendering: pixelated`, `imageSmoothingEnabled = false`).
3. **Zero Dev Codes On-Screen (`§B.6.9`):** Never render `RM-xx`, `LVL-xx`, `MCG-xx`, `CMP-xx`, `NUM-xx`, `STR-xx`, `AE`, `BE`, or `BU` inside player-facing frames.
4. **Five Unbreakable Pillars:**
   - Count only falls (`24 → 7` canonical; `24 → 19` in Prison Break slice).
   - Death is an instant atomic cut (`≤24 frames / ≤400 ms`), never a "GAME OVER" screen while `count > 0`.
   - Machine perception only (humans = heat silhouette + badge + heart, never faces/gore).
   - Fun-yet-tedious WarioWare micro-chores (`MCG-01..06`).
   - Single vanilla HTML5 file, zero external assets or libraries.
5. **Sonic Advance GBA Craft Bar (`§B.6.11`):** 4-tone specular shading, squash-and-stretch, spin-dash afterimages, overlap-safe hit-stop, multi-layer parallax.
6. **iOS / Mobile Hardening:** Fixed 60 Hz accumulator (`dt <= 50 ms`), `touch-action: none`, `pointercancel === pointerup`, WebAudio resume on `suspended || interrupted`.
7. **Deterministic QA Hooks:** Always expose `window.advanceTime(ms)` and `window.render_game_to_text()`.

## Rejected Ideas (Do NOT Re-Propose)
- Cookie-cutter 30×20 top-down stealth rooms across all 7 Acts (replaced by 7 distinct genres in `§B.6.10`).
- Repeated minigame graphics inside Act 1 (every round must be visually distinct).
- Movie/book name-drops in player-facing copy (`README.md`, UI).
- Technical boilerplate strings in marketing hero lines.
- Blindly installing unverified `skills.sh` packs.

## Canonical Specs
- Full Game: `GDD.md`
- Vertical Slice Contract: `VERTICAL-SLICE-GDD.md` (Prison Break arc: Acts 1–4, 6 scenes, `swarm-slice.html`)
- Visual Deck: `SWARM-Visual-Reference.pdf` & `VISUAL-REFERENCE.md`
