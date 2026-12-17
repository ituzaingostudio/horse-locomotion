> Copied from the project backlog (ntfifwyb/project-backlog) on 2026-12-17; now maintained here.

---
title: Horse Locomotion
status: ready
created: 2026-12-17
updated: 2026-12-17
owner: ituzaingostudio
repo: ituzaingostudio/horse-locomotion
tags: [library, game-dev, horse, animation]
stack: [c]
effort:
priority:
---

# Horse Locomotion

## Summary *

Not a game: a reusable, plug-and-play library that gives any game a horse that moves with
pure realism, think the horses of Red Dead Redemption 2. The aim is to reach real-life
movement and animation, maximising realism for whoever wants a realistic horse mechanic in
their game. It still aims to be lightweight (low RAM use), but less strictly than Caballus.

## Problem *

A game that wants a realistic horse has to build its locomotion and animation from scratch
(or have an RDR2-sized budget). The user wants that work done once, as reusable code that
other games can drop in.

## Users and context

- Game developers who want a realistic horse in their game, in any engine.
- Related: [Caballus](https://github.com/ntfifwyb/project-backlog/blob/main/projects/caballus/brief.md) stays the arcade, relaxing horse game with its
  own simpler gait code; the two are kept separate.

## Success criteria *

- [ ] On the development machine (ThinkCentre M710q, i5-7400T), one horse costs at most
  0.5 ms of CPU per frame and 16 MB of RAM.
- [ ] In the demo viewer, each gait plays side by side with real horse footage and matches
  published gait data (footfall order and timing).

## Scope *

### Must (MVP)

- Body and movement: gaits, transitions between them, turning, slopes, foot placement on
  the terrain, momentum, idles.
- Gaits: walk, trot, canter, gallop, rein-back, and the transitions between them.
- Natural idles: weight shifts, head, ear and tail movement, grazing, resting a hind leg.
- Secondary motion in the library: tail, mane, skin and muscle jiggle, breathing, driven
  by the gait.
- Riderless: the horse alone.
- Drives any horse rig: developers map their skeleton's bones to the library's; a
  reference horse rig ships as an example.
- A small demo viewer with the reference horse, showing each gait side by side with real
  horse footage.
- A Godot adapter (GDExtension) first.
- Parametric horse build from day one: proportions (height, leg length, mass) drive gait
  speeds and strides, so a pony and a Thoroughbred move differently.
- Control: the game asks for a desired speed and heading; the library picks gaits and
  transitions as a real horse would.
- Terrain through a ground query callback: point in; ground height, normal and surface
  type out.

- Linux only in the first version.
- Automated gait checks in local CI: footfall order, duty factors and stride vs speed
  compared against published tables, plus a foot-sliding check.
- A progress page from day one, refreshed after each merge: thorough and informative, with
  a large gallery of videos and photos (each gait beside Muybridge, release by release),
  the per-horse budget, gait-test results and the sourced/tuned constants. Theme: "field
  notebook", reworked to look less like a typical Claude-made page (ruled paper, red
  margin rule, condensed grotesk headings, typewriter labels, hairline square frames; no
  cream-and-serif); see `docs/design/progress-page-theme.dc.html`. Hosted as a
  Cloudflare Worker of static files at https://horse-locomotion.ntfifwyb.workers.dev.

### Later

- A browser demo: the viewer compiled to WebAssembly, hosted free on Cloudflare.
- Windows and macOS builds.
- Unity and Unreal adapters.
- Tölt and pace, for gaited breeds (Icelandic, Paso Fino).
- Actions: rearing, jumping, lying down, rolling.
- A rider: rider input, mounting, rider posture following the horse.
- Behaviour: a horse "mind" (spooking, temperament, herd following).

### Not doing

- Not a game itself.

## Constraints

- Development costs $0 (workspace rule).
- Lightweight, low RAM use, but more flexible than Caballus's limits.
- Original work: nothing taken from RDR2 or other games (assets, animation data, code);
  RDR2 is only the bar for realism.

## Decided

- Name: Horse Locomotion, repo `horse-locomotion`.
- Form: an engine-agnostic core library with no engine dependency, plus thin adapters for
  engines (e.g. Godot, Unity, Unreal).
- First version covers body and movement; behaviour comes later.
- Open source under the MIT licence, public repo `ituzaingostudio/horse-locomotion`,
  public from day one.
- Core written in C.
- Riderless first; rider support later.
- Any rig through a bone mapping; a reference horse rig ships as an example.
- Realism shown in a demo viewer, side by side with real footage, and checked against
  published gait data.
- First engine adapter: Godot.
- Budget per horse: ≤0.5 ms per frame and ≤16 MB on the development machine.
- Comparison footage: the repo ships only public-domain or CC0 material: Muybridge plates
  (walk, trot, canter, gallop and two transitions), frame-synced to the gait. Almost no
  PD/CC0 horse video exists, so CC BY or other clips are used locally only, never committed.
- Missing numbers (full joint curves, gallop joint angles, transition lengths, hoof swing
  height, lean table, rein-back) are tuned by eye against Muybridge and PFERD (private),
  and every constant is logged in a table as "sourced" or "tuned", to be replaced if data
  appears.
- Parametric builds from day one.
- Steering API: desired speed + heading.
- Demo viewer: plain C + SDL3 + OpenGL, no engine.
- Reference horse model and rig: built by a Blender Python script Claude writes, from
  real proportions; CC0.
- Separate from Caballus: Caballus keeps its own gait code.
- Motion approach (after research): a procedural core driven by published equine gait
  data (gait timing tables, Froude-number scaling across builds, per-joint pose curves, IK
  for terrain), with two optional layers: physics tracking (stable PD, ragdoll fallback)
  and a slot for a studio's own mocap (motion matching). No mocap ships with the library.
- PFERD horse mocap is used only privately to check accuracy: never committed, only
  numbers compared.
- Progress page: from day one, gallery-heavy (videos and photos), field-notebook theme
  reworked away from the cream-and-serif look; Cloudflare Worker, refreshed after each merge.
- Packaging: a small C library (static/shared) with one public header and a plain Makefile.
- Terrain API: a ground query callback.
- Usage policy: allowed. A game-development library about horse movement; nothing in
  Anthropic's Usage Policy applies.

## Open questions *

- [x] Name? → horse-locomotion.
- [x] Form? → Engine-agnostic core plus engine adapters.
- [x] How far does realism reach first? → Body and movement; behaviour later.
- [x] Licence? → Open source, MIT.
- [x] Rider in the first version? → No, riderless first.
- [x] Core language? → C.
- [x] Repo owner? → ituzaingostudio.
- [x] Which rigs? → Any, through a bone mapping; reference rig included.
- [x] How is realism shown? → Demo viewer, side by side with real footage, plus gait data.
- [x] First adapter? → Godot.
- [x] Runtime budget? → ≤0.5 ms and ≤16 MB per horse.
- [x] Footage source? → Public domain / CC0 only.
- [x] Different builds in v1? → Parametric from day one.
- [x] How does a game steer? → Desired speed + heading.
- [x] Terrain? → Ground query callback.
- [x] Gaits in v1? → Walk, trot, canter, gallop (+ rein-back, transitions); tölt and pace later.
- [x] Secondary motion? → In the library: tail, mane, muscles, breathing.
- [x] Packaging? → Small C library + one header, Makefile.
- [x] Idles and actions? → Natural idles only; actions later.
- [x] Viewer tech? → Plain C + SDL3 + OpenGL.
- [x] Reference model? → Blender Python script.
- [x] First session? → Walk on flat ground.
- [x] Shared with Caballus? → No, kept separate.
- [x] Web demo? → Yes, after the MVP (WebAssembly on Cloudflare).
- [x] Platforms in v1? → Linux only first.
- [x] Automated realism checks? → Gait data tests in local CI.
- [x] How is realistic motion produced? → After research (refs/reports): a
  biomechanics-driven procedural core with optional layers.
- [x] Use PFERD? → Privately, for accuracy checks only; never committed.
- [x] Footage given almost no PD/CC0 video? → Muybridge stills in the repo, other video local only.
- [x] Numbers with no open source? → Tune by eye and log each as tuned.
- [x] Repo visibility? → Public from day one.
- [x] Progress page? → From day one, gallery-heavy, field-notebook theme (less Claude-like).
- [x] Ask dataset owners for permissive terms? → Not now.

## Risks and unknowns

- RDR2's horses come from extensive motion capture of real horses and a large team;
  matching that alone, at $0, is the core risk.
- No horse mocap can ship under MIT (PFERD, VAREN/SMAL, AI4Animation are non-commercial),
  so realism rests on the procedural core; personality motion (idles, startles) is where
  it most likely falls short of mocap.
- Gap check (refs/reports/Horse locomotion MVP gaps.md): nothing blocks the MVP; the
  walk and the CI gait tests can be built from primary sources. Measuring the Muybridge
  plates (PD) can fill the walk phase, gallop footfall intervals and swing timing as MIT
  data. Several sources contradict each other; the report flags them.
- Open joint-angle curves through a full stride are scarce (Clayton's work is paywalled);
  PFERD checks and Muybridge plates may have to fill the gap.

## First session

- The core library and the SDL3 viewer: a stick-figure horse walking on flat ground with
  correct footfalls, checked against published gait data, with a CI benchmark of the
  per-horse cost.

## References

- [MVP gap report](refs/reports/Horse%20locomotion%20MVP%20gaps.md): which constants,
  footage and tools are sourced, which must be tuned; notes in refs/research_notes/.
- [Research report](refs/reports/Realistic%20horse%20locomotion%20approaches.md):
  mocap, physics, learned and procedural approaches compared; notes in refs/research_notes/.
- PFERD: https://celiali.github.io/PFERD (non-commercial; private checks only).
- [Caballus brief](https://github.com/ntfifwyb/project-backlog/blob/main/projects/caballus/brief.md): the arcade sibling; its research on horse motion
  data (PFERD, Vienna Horse Data Collection) and gait checks applies here too.

## Log

- 2026-12-17: created, from the Caballus idea, aimed at pure realism as a reusable library.
- 2026-12-17: round 1: name, engine-agnostic core, body and movement first, MIT.
- 2026-12-17: round 2: riderless first, C, ituzaingostudio; motion approach pending research.
- 2026-12-17: round 3: any rig, demo viewer, Godot first, per-horse budget.
- 2026-12-17: round 4: PD/CC0 footage, parametric builds, speed+heading API, ground callback.
- 2026-12-17: round 5: four gaits, secondary motion, C lib + header, natural idles.
- 2026-12-17: round 6: C/SDL3 viewer, Blender-script model, first session, separate from Caballus.
- 2026-12-17: round 7: web demo later, Linux only first, gait data tests.
- 2026-12-17: research done; biomechanics core + layers, PFERD for private checks only.
- 2026-12-17: MVP gap research; Muybridge + local video, tune-and-log for missing numbers.
- 2026-12-17: public from day one; progress page with field-notebook theme.
- 2026-12-17: idea → ready
