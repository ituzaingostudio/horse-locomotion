# Decisions

Dated entries, newest last. Each says what was asked, what was chosen and why. Entries
made mid-build by Claude are marked "decided by Claude, pending review".

## 2026-12-17: Project direction (chosen by the owner)

Settled while writing the brief (`docs/BRIEF.md`), over eight rounds of questions and two
research passes (`docs/refs/reports/`).

- **What it is.** Not a game: a reusable, plug-and-play library for realistic horse
  locomotion, with RDR2's horses as the bar. Why: the owner wants that work done once for
  any game. Caballus (the arcade horse game) stays separate and keeps its own gait code.
- **Name and repo:** `ituzaingostudio/horse-locomotion`.
- **Licence: MIT, public repo from day one.** Why: other developers must be able to drop
  it into any game, commercial or not.
- **Form: an engine-agnostic C core** (a small static/shared library, one public header,
  plain Makefile) **plus thin engine adapters.** Why: C binds from any engine language.
- **First adapter: Godot** (GDExtension). Unity and Unreal later. Why: free, open source,
  testable at $0.
- **Scope of v1: body and movement, riderless.** Walk, trot, canter, gallop, rein-back
  and transitions; turning, slopes, foot placement, momentum; natural idles (weight
  shifts, head, ear and tail movement, grazing, resting a hind leg); secondary motion
  (mane, tail, skin and muscle jiggle, breathing) inside the library. Tölt and pace,
  actions (rearing, jumping, lying down, rolling), a rider and behaviour come later.
- **Parametric builds from day one:** height, leg length and mass drive gait speeds and
  strides (Froude scaling), so a pony and a Thoroughbred move differently.
- **Any rig, through a bone mapping;** a reference horse rig ships as an example, built by
  a Blender Python script from real proportions (CC0).
- **API:** the game asks for a desired speed and heading, and the library picks gaits and
  transitions. Terrain comes through a ground-query callback (point in; height, normal and
  surface type out).
- **Budget:** at most 0.5 ms of CPU and 16 MB of RAM per horse on the development machine
  (ThinkCentre M710q, i5-7400T).
- **Platforms:** Linux only in v1; Windows and macOS later.
- **Demo viewer:** plain C + SDL3 + OpenGL, no engine; it shows each gait side by side with
  real footage.
- **Motion approach, after research:** a procedural core driven by published equine gait
  data (timing tables, Froude scaling, per-joint pose curves, IK for terrain only), with
  two optional later layers: physics tracking (stable PD, ragdoll fallback) and a slot for
  a studio's own mocap (motion matching). Why: no horse mocap can ship under MIT, and
  pure physics looks robotic (`docs/refs/reports/Realistic horse locomotion approaches.md`).
- **PFERD horse mocap: private accuracy checks only.** It is non-commercial and can't be
  redistributed: never committed, only numbers compared. Dataset owners are not asked for
  other terms for now.
- **Footage:** the repo ships only public-domain or CC0 material (Muybridge plates,
  frame-synced to the gait). CC BY or other video is used locally only, never committed.
  Why: almost no PD/CC0 horse video exists (`docs/refs/reports/Horse locomotion MVP gaps.md`).
- **Numbers without an open source are tuned by eye** against Muybridge and PFERD, and
  every constant is logged in a table as "sourced" (with its citation) or "tuned".
- **Checks:** gait-data tests in local CI (footfall order, duty factor and stride against
  speed against published tables, a foot-sliding check), plus a per-horse cost benchmark.
- **Progress page from day one,** refreshed after each merge: thorough, gallery-heavy
  (videos and photos of each gait beside Muybridge, release by release), the budget, the
  gait tests and the sourced/tuned constants. Theme: "field notebook", reworked to look
  less like a typical Claude-made page: ruled paper with a red margin rule, condensed
  grotesk headings (Barlow Condensed), Work Sans body, Courier Prime labels, hairline
  square frames; no cream-and-serif look (`docs/design/progress-page-theme.dc.html`).
  Hosted as a Cloudflare Worker of static files at
  https://horse-locomotion.ntfifwyb.workers.dev (the owner's rule: Cloudflare, never
  GitHub Pages).
- **Web demo later:** the viewer in WebAssembly on Cloudflare, after the MVP.

## 2026-12-17: Copyright holder in LICENSE (decided by Claude, pending review)

- **Question:** whose name goes in the MIT licence?
- **Choice:** "Ituzaingó Studio", the owning organization.
- **Why:** the repo belongs to that organization; change it if the owner prefers their own name.
