# Equine biomechanics data and procedural IK animation for realistic horse locomotion

Research run on 2026-12-17. I made about 15 search and fetch calls, so coverage is broad but shallow. Several classic numbers (Hoyt and Taylor transition speeds, Clayton joint-angle curves) could not be pulled from primary sources in this pass. They are listed under Gaps, not guessed.

## What concrete numbers should a gait model encode, and where are they openly published?

### Takeaway
A gait model needs, for each gait: footfall order and limb phase offsets, duty factor as a function of speed, stride frequency and length as a function of speed (stride frequency rises roughly linearly with speed), the speed range of each gait, and the head, neck and trunk oscillation amplitudes and phases. Limb phase ratios and speed ranges are published in reusable form (JEB 2007). Head, neck and trunk amplitudes per gait are in an open-access PMC paper. A large CC-BY-article walk/trot IMU dataset across 4 breeds exists on Mendeley Data, but its own data licence was not confirmed. Froude number scaling (v²/gL) is the standard way to carry the numbers across pony, Thoroughbred and draft sizes.

### Cited Findings

**Footfall timing and limb phase (Robilliard, Pfau and Wilson 2007, JEB 210:187; 8 Icelandic horses, about 9,700 strides, foot-on accuracy under 3 ms and foot-off under 5 ms)** — [JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses)
- Observed speed ranges (m/s): walk 0.6–3.2; tölt 1.2–7.6; trot 1.8–6.7; pace 2.8–10.6; left canter 4.0–8.2; right canter 4.8–8.9; left gallop 4.9–8.2; right gallop 4.7–8.8. Icelandic horses are small, gaited horses, so the ranges overlap more than in a typical warmblood.
- Limb phase, mean ± s.d. The forelimb ratio is RF foot-on time relative to LF, divided by stride time. The hindlimb ratio is |RH − LH| foot-on time divided by stride time.
  - Walk: 0.50 ± 0.01 / 0.50 ± 0.02
  - Tölt: 0.50 ± 0.03 / 0.50 ± 0.03
  - Trot: 0.50 ± 0.03 / 0.49 ± 0.03
  - Pace: 0.51 ± 0.04 / 0.49 ± 0.04
  - Left canter: 0.73 ± 0.04 / 0.32 ± 0.04
  - Right canter: 0.27 ± 0.03 / 0.67 ± 0.05
  - Left gallop: 0.78 ± 0.03 / 0.29 ± 0.03
  - Right gallop: 0.28 ± 0.06 / 0.41 ± 0.17
- Symmetrical gaits (walk, tölt, trot, pace) cannot be told apart by left-right phase, which is 0.5 in all of them. They differ in the fore-hind (lateral) phase and in duty factor. This follows Hildebrand's scheme, which classifies gaits by hind-limb duty factor and lateral advanced placement. — [JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses); [PMC7576586](https://pmc.ncbi.nlm.nih.gov/articles/PMC7576586/)
- Duty factor fell with speed in a similar way for all gaits, except tölt at low speeds. At about 7 m/s, tölt was 0.29 against about 0.33 for the other gaits. Mean duty-factor differences between gaits were under 0.05, so duty factor depends mainly on speed, not on gait. — [JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses)
- Stride frequency rose linearly with speed in all gaits. Example: a walk stride at 1 m/s lasted 1121 ± 120 ms, about 0.9 Hz. — [JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses)
- Hind stance exceeded fore stance by these averages: walk +2.7%, tölt +9.2%, trot −1.6%, pace +5.1%, left canter −0.9%, right canter +3.2%, left gallop +3.0%, right gallop +4.1%. A fore/hind duty-factor asymmetry parameter is worth having. — [JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses)
- A summary table in an IntechOpen chapter on lateral gaits gives walk stride frequency of about 0.7–1.1 Hz with duty factor 0.75–0.55, and running gaits about 1.3–1.5 Hz with duty factor 0.58–0.52. This comes from a search snippet; I could not extract the PDF, so verify before relying on it. — [IntechOpen chapter (PDF)](https://cdn.intechopen.com/pdfs/83285.pdf)
- In racehorses galloping in the field, stride frequency rose with speed and stance and stride time fell. Duty factor fell along a curve in one analysis, but another summary of the same work says peak vertical ground reaction force and duty factor did not change. The summaries conflict; check the original. — [ResearchGate record](https://www.researchgate.net/publication/6744652_Effect_of_speed_on_stride_parameters_in_racehorses_at_gallop_in_field_conditions)

**Leads and canter/gallop asymmetry**
- In canter and gallop, the "lead" is the forelimb (and usually the hind limb on the same side) that lands last and reaches furthest. A flying lead change happens during the canter's suspension phase, when all four hooves are off the ground. A horse on the wrong lead on a bend tends to lose impulsion, shorten its stride, lean or drift. — [Wikipedia: Lead (leg)](https://en.wikipedia.org/wiki/Lead_(leg)); [Horse & Hound](https://www.horseandhound.co.uk/dressage/qa-teaching-flying-changes-36372); [Mad Barn](https://madbarn.com/how-to-teach-lead-changes/)
- On a circle, horses lean inward, and head and pelvic movement become asymmetric even in sound horses. The study (Brocklehurst, Weller and Pfau 2013, Veterinary Journal, 20 horses) found that gait, trot versus canter, had no significant effect on lean angle. I did not obtain the degree values. — [Mad Barn summary](https://madbarn.com/research/effect-of-turn-direction-on-body-lean-angle-in-the-horse-in-trot-and-canter)

**Head, neck and trunk motion** (JEB 211:3889, 2008, open access in PMC; values are mean ± s.d. for walk / trot / canter) — [PMC2768006](https://ncbi.nlm.nih.gov/pmc/articles/PMC2768006); [JEB](https://journals.biologists.com/jeb/article/211/24/3889/18018/Stabilization-and-mobility-of-the-head-neck-and)
- Head-to-trunk pitch range: 11 (±4)°, 6 (±2)°, 11 (±4)°.
- Head-in-space pitch range: 9°, 5°, 10°.
- Trunk-in-space pitch range: 6°, 2°, 8°.
- Head-to-neck range: 7°, 5°, 11°.
- Neck-to-trunk range: 14°, 5°, 12°.
- Vertical displacement of the ear (poll): 12 (±4) cm, 9 (±2) cm, 23 (±5) cm.
- Mean head-to-trunk angle: 66°, 54°, 53°. The head is carried more vertically as the gait gets faster.
- At trot and canter, head pitch and head vertical displacement are often largely out of phase. The head pitches to stabilise gaze while the body bobs.
- Practical reading: the trot is the "stiff" gait, with small trunk pitch and small neck motion. Walk and canter have large neck nodding. The canter has the largest trunk pitch, a rocking-horse motion.
- In walking ungulates, the timing of head nodding is consistent with energy minimisation, and in horses the head's vertical motion exceeds that of the withers. — [PMC5136594 (Proc R Soc B 2016)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5136594/)
- The cantilevered head and neck move vertically at trot mainly because gravity acts on them, not because they actively drive the gait. — [Lancashire review (PDF)](https://knowledge.lancashire.ac.uk/id/eprint/17182/1/17182%201-s2.0-S016815911730062X-main.pdf)

**Joint kinematics and kinetics**
- At trot (8 sound horses, 3D inverse dynamics), the fetlock absorbed almost two-thirds of the stance-phase energy, and the carpus absorbed 74% during swing. A model should give the fetlock the strongest stance "spring" (sinking under load) and give the carpus the largest swing flexion. — [arXiv 1108.3980](https://arxiv.org/pdf/1108.3980)
- In the Missouri Fox Trotter, peak carpal angle was 136 ± 3° in the fox trot and 147 ± 4° in the flat walk. — [Comparative Exercise Physiology abstract](https://resolve.cambridge.org/core/journals/comparative-exercise-physiology/article/abs/forelimb-kinematics-of-the-flat-walk-and-fox-trot-of-the-missouri-fox-trotter/8797CB966201C36402CABEF4BC4E2D99)
- Open-access PMC and Frontiers papers with joint range-of-motion data exist. One validates IMU-measured fetlock range of motion against optical motion capture at walk and trot. — [PMC9502055](https://pmc.ncbi.nlm.nih.gov/articles/PMC9502055); [Frontiers fvets.2021.752375](https://frontiersin.org/articles/10.3389/fvets.2021.752375/full)
- For flexion and extension, sagittal-plane analysis is adequate; abduction and adduction need 3D analysis. — [Cambridge abstract](https://www.cambridge.org/core/journals/comparative-exercise-physiology/article/abs/comparison-of-a-joint-coordinate-system-versus-multiplanar-analysis-for-equine-carpal-and-fetlock-kinematics/84C81E1AF14B8D1C4622CF584E237DA4)

**Energetics, gait transitions and Froude scaling**
- Hoyt and Taylor (1981, Nature 292:239) found that the oxygen cost per distance is U-shaped against speed within each gait. A horse choosing its own speeds overground picked three speeds that matched the energy minimum of walk, trot and gallop. Use this to set a "preferred speed" per gait, where idle cruising settles. — [Semantic Scholar](https://www.semanticscholar.org/paper/Gait-and-the-energetics-of-locomotion-in-horses-Hoyt-Taylor/2a33f47761e533ba0279475bea2e9ac416f1cb42); [UT Austin notes (PDF)](http://www.bio.utexas.edu/faculty/pianka/Horse_Energetics.pdf)
- A later study (Farley and Taylor 1991) argues that peak musculoskeletal forces, not metabolic cost, trigger the trot-to-gallop transition. It is quoted in the same search results. — [ResearchGate record](https://www.researchgate.net/publication/232559751_Gait_and_the_energetic_of_locomotion_in_horses)
- The Froude number is Fr = v²/(gL), with L the leg (hip) height. Alexander and Jayes (1983) proposed that animals move in dynamically similar ways at equal Fr, and walk-to-trot and trot-to-gallop transitions happen at similar Fr across body sizes. — [Donelan and Kram 1997 (PDF)](https://www.sfu.ca/locomotionlab/assets/dynsimwalk1997.pdf); [PMC4815434](https://pmc.ncbi.nlm.nih.gov/articles/PMC4815434)
- Quadruped robots use Froude ranges to trigger gait switches across four different-sized robots (IEEE RA-L 2023). The MIT Cheetah I switched from trot to gallop at Fr ≈ 2.1 (3.2 m/s). — [White Rose eprint](https://eprints.whiterose.ac.uk/201823/1/bio_gait.pdf); [SAGE IJRR 2016](https://journals.sagepub.com/doi/pdf/10.1177/0278364916640102)

**Open datasets**
- **EquiMoves four-breed dataset** (Data in Brief 2024; the article is CC BY): 425 horses, of which 318 are Franches-Montagnes (a light draft breed), 52 Lusitano, 40 Warmblood and 14 Arabian. Each horse had 7 IMUs (poll, withers, sacrum, four lower limbs) sampled at 200 Hz, filmed in hand at walk and trot on hard and soft ground. The data is a 915-row CSV of per-measurement summaries: stride duration and frequency, stride length, stance per limb, protraction and retraction angles, withers vertical range of motion, and trot suspension. It is hosted on Mendeley Data, DOI 10.17632/c24tf9332k.3. The article did not state the dataset's own licence; check it on Mendeley (Mendeley often defaults to CC BY 4.0). These are summary statistics, not raw time series, but they are useful for breed differences in stride frequency and length at walk and trot. — [PMC11342895](https://pmc.ncbi.nlm.nih.gov/articles/PMC11342895/)
- **"Horsing Around" dataset** (4TU.ResearchData): 18 riding horses with collar-mounted 6-axis IMUs at 100 Hz, labelled by activity (walk, trot, canter, grazing and so on). It is reported as CC0, but a ResearchGate copy says CC BY 4.0, so check at the source. It is useful for idle and behaviour statistics, less so for limb kinematics, since it records only the neck. — [ResearchGate](https://www.researchgate.net/publication/335978678_Horsing_Around-A_Dataset_Comprising_Horse_Movement)

### Inferences
- Minimal gait parameter set per gait:
  - Limb phase offsets: LF = 0, then RF, LH, RH, using the JEB ratios plus the lateral (fore-hind) offset.
  - Duty factor as a function of Froude number.
  - Stride frequency as a linear function of speed.
  - Fore/hind stance asymmetry.
  - Speed or Froude range, plus a preferred cruising speed.
  - Trunk pitch, neck-to-trunk and head pitch amplitudes, with their phases.
  - Vertical bob amplitude of the poll and withers.
  - A suspension flag: trot, canter and gallop have flight phases.
  This is under 1 KB of tables per breed and fits the RAM goal.
- Expressing everything per unit leg length and per Froude number lets one table serve a pony, a Thoroughbred and a draft horse. Breed differences are then a few scaling offsets, for example draft breeds with lower stride frequency at the same Froude number. These could be fit from the EquiMoves breed split.
- Facts and numbers from papers are not copyrightable as such and can go into an MIT library as constants, with a citation. Copying the EquiMoves CSV into the repo requires confirming its licence first.
- The JEB data comes from Icelandic horses, which are small and gaited. Absolute speed ranges should be rescaled via Froude for larger horses; the phase ratios should transfer.

### Gaps
- I did not extract the exact Hoyt and Taylor (1981) transition speeds or the preferred-speed values. One thesis quotes "1.6 km/h" and "4.7 km/h", which look like a unit error. Read the Nature paper or a textbook such as Back and Clayton, *Equine Locomotion*, which is not open access.
- I found no open-access, per-percent-stride joint angle curves for all joints (shoulder, elbow, carpus, fetlock, coffin; hip, stifle, hock) per gait. Clayton's papers and the Back and Clayton book have them, but they are paywalled. The Frontiers and PMC papers above are the best open leads.
- I found no numbers on: transverse versus rotary gallop footfall percentages in horses; how many strides a walk-trot-canter transition takes; slope locomotion (changes to stride and duty factor uphill and downhill); spine flexion and extension amplitudes (thoracolumbar range of motion); vertical centre-of-mass amplitude per gait in cm (only poll displacement and EquiMoves withers range of motion, without values); lean angle in degrees on curves.
- The fore-hind lateral phase per symmetrical gait (walk about 0.25, pace about 0, trot about 0.5) is standard Hildebrand knowledge. This pass did not pull the numeric table from a primary source.
- I did not search Zenodo, Dryad or figshare directly. A targeted search ("equine" plus "kinematics" or "IMU" on zenodo.org) may turn up raw time-series data with CC0 or CC BY licences.

## What is the realism ceiling of procedural + IK animation versus mocap, and where does it usually look wrong?

### Takeaway
The AAA benchmark, RDR2, is mostly motion capture and data-driven. It uses hundreds of locomotion archetypes and thousands of motion types, with rhythm sync, and Euphoria physics layered on top. It is not procedural. Fully procedural quadruped systems (Rune Skovbo Johansen's, Rain World, Overgrowth's few-keyframe approach) are cheap and adapt to any proportions, but they look stiff or "goofy" on mammals: viewers know horses well and notice wrong timing, dragging torsos and glitchy feet. The practical ceiling is semi-procedural. Biomechanics tables drive phase and timing, small keyed or data-fitted pose curves give limb shape, and IK only corrects for terrain.

### Cited Findings

**How AAA does it (RDR2)**
- RDR2 unified separate human, animal and horse movement systems into one locomotion system. Slides from Tobias Kleanthous's GDC 2021 talk list about 210 locomotion "archetypes" and about 2,500 unique "motion types". The system lets horses change speed while staying in sync with the animation. Riders and passengers are driven from two layers of the horse's locomotion data via shared rhythm sync tags. These details come from search summaries; I could not fetch the slides (over 10 MB). — [GDC 2021 slides (PDF)](https://gta.com.ua/img/news/making-horses-rdr2-gdc2021.pdf); [Game Developer](https://gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- Gait rhythm in RDR2 changes with slope and turning. — [PC Gamer](https://www.pcgamer.com/the-mind-boggling-work-that-went-into-red-dead-2s-incredibly-lifelike-horses)
- Euphoria (physics-based procedural animation) adds physical reactions for humans and animals, such as horse collisions with trees and vehicles. — [Wccftech](https://wccftech.com/rockstar-euphoria-evolved-rdr2/)
- The horse system has three parts: lateral movement, terrain, and a "personality layer" that makes the horses responsive. — [80.lv](https://80.lv/articles/making-believable-in-game-horses-for-red-dead-redemption-2)
- The first Red Dead Redemption broke horse motion capture into five states: idle, walk, trot, canter/lope and gallop. — [GameSpot](https://gamespot.com/articles/breaking-in-the-digital-horses-of-red-dead-redemption/1100-6261863/)
- Kingdom Come: Deliverance 2 also used a real horse in the mocap studio. — [GamesRadar](https://gamesradar.com/games/rpg/if-you-liked-red-dead-redemption-2s-ultra-realistic-horses-kingdom-come-deliverance-2-devs-also-used-a-real-horse-in-the-motion-capture-studio)

**Procedural and semi-procedural techniques**
- **Rosen, GDC 2014, "An Indie Approach to Procedural Animation"** (Overgrowth, Receiver, Black Shades): fluid interactive animation from very few keyframes. Overgrowth's base locomotion uses 13 keyed poses, with procedural layering. I could not confirm whether the talk covers quadrupeds. — [GDC Vault](https://www.gdcvault.com/play/1020583/Animation-Bootcamp-An-Indie-Approach); [Game Anim](https://www.gameanim.com/2018/03/04/indie-approach-procedural-animation/); [techarthub](https://techarthub.com/first-do-no-harm-to-the-gameplay/)
- **Rune Skovbo Johansen** (Unity Locomotion System thesis 2009, and a procedural creature project 2021–2024). — [thesis (PDF)](https://runevision.com/thesis/rune_skovbo_johansen_thesis.pdf); [blog 2025](https://blog.runevision.com/2025/01/procedural-creature-progress-2021-2024.html)
  - The 2009 system took timing from reference clips. In the fully procedural version, leg timing had to be specified by hand, or the legs desynced and "looked absurd".
  - From reference plots: as stride length grows relative to leg length, the fraction of time a foot is airborne grows. The horizontal distance at which a foot lifts is roughly constant relative to leg length, not to step length.
  - Footsteps come from ray casts. Feet first moved on simple arcs. Feet and lower legs curling during swing was added only late in 2024.
  - The IK controls foot rotation directly, weighted by how much load is on the foot. Known flaw: a stateless solver snaps between equally valid solutions on small input changes.
  - Failure modes at speed: real feet touch the ground only briefly, so without modelling that the hips drop and torsos drag. Locomotion was "stiff", feet and legs were "glitchy", and mammal motion is "hard to get right because viewers know it well".
  - Adapting to proportions: 106 high-level parameters drive 503 bone and thickness values, and the animation is meant to work on any generated creature without per-creature tweaks.
  - No licence for the creature code is stated.
  - The thesis notes that blending between gaits with different footfall patterns, such as trot and gallop, can produce artifacts.
- **Rain World**: interactive, code-driven animation, neither frame-by-frame nor replayed clips. Legs follow a step-when-too-far rule: a foot stays planted until its distance from the desired position exceeds a threshold, then steps. This suits low-definition, alien creatures. — [Unity blog](https://unity.com/blog/exploring-procedural-design-rain-world); [transcript (community source)](https://coconote.app/notes/75365925-df44-49db-b8ac-ca71168efdef/transcript); [runevision blog](https://blog.runevision.com/2025/01/procedural-creature-progress-2021-2024.html)
- **Academic procedural horse models**: foot placement is decided first, then physics-based models drive the rest of the leg. An automatically generated template horse rig has IK controllers for the spine, neck and all four legs. Trigonometric, expression-driven quadruped gaits are another approach. — [arXiv 1404.2053](https://arxiv.org/pdf/1404.2053); [arXiv 1502.06419](https://arxiv.org/pdf/1502.06419); [ResearchGate](https://www.researchgate.net/publication/259273336_Expression_Driven_Trigonometric_Based_Procedural_Animation_of_Quadrupeds)
- **Engine practice (Unreal Engine 5)**: Full Body IK with the body as root effector and each foot as an end effector. Blend the IK weight down with speed, because at faster gaits the feet must leave the ground. Student and indie projects use FABRIK for quadruped legs plus ray-cast ground detection. — [mocaponline guide](https://mocaponline.com/blogs/mocap-news/creature-animation-games-guide); [Staffordshire student project](https://gradex.staffs.ac.uk/wp-content/uploads/2025/05/5117_Realtime-Procedural-IK-Animation.docx); [ADAPTIK on GitHub](https://github.com/itspixxel/ADAPTIK)
- **Common AI-generated quadruped animation faults**: broken gait cycles and foot sliding or poor ground contact, the same failure points as naive procedural systems. — [Tripo blog](https://www.tripo3d.ai/blog/animal-animation-gait-foot-contact)

### Inferences
- Where procedural horses usually look wrong, collected from the sources above:
  1. Wrong or desynced footfall timing; the fix is to drive phase from the gait tables.
  2. Torso dropping or dragging at speed because stance contact is short.
  3. Feet moving on plain arcs without hoof and pastern curl. The swing needs per-joint flexion profiles, with the carpus doing most of the work.
  4. A rigid neck, head and trunk. The head-nod and trunk-pitch amplitudes and phases above fix this cheaply.
  5. Artifacts when blending between gaits with different footfall patterns. Transition through phase re-alignment, not cross-fading.
  6. IK snapping between solutions.
  7. Foot sliding.
- For a 4-segment horse limb (scapula/humerus, radius, cannon, pastern/hoof forward; femur, tibia, cannon, pastern hind), a general FABRIK or CCD solver tends to produce unnatural joint configurations. A common approach (my inference, not from a sourced horse paper) is:
  - Fix the distal joint ratios from the gait's pose curve, for example the passive stay-apparatus coupling between hock and stifle and fetlock sinking under load.
  - Solve the remaining two-bone problem analytically, with the IK only adjusting for terrain height and slope.
  - Keep solver state to avoid snapping.
  This is cheap, at a few microseconds per leg.
- The realism ceiling: a data-table-driven, semi-procedural system can plausibly reach a believable mid-to-high level for normal walk, trot and canter. It probably cannot match mocap on idiosyncratic, "personality" motion (idles, head tosses, startles, stumbles), which RDR2 gets from capture plus Euphoria. Using small open datasets (EquiMoves for breed timing, Horsing Around for idle behaviour statistics) narrows but does not close that gap.
- CPU and RAM: procedural approaches store tables and parameters instead of clips (RDR2 has thousands of motion types), so memory stays in kilobytes per horse. This fits the lightweight goal. I found no measured CPU cost figures.

### Gaps
- I found no primary-source technical details for Spore's creature animation, Shadow of the Colossus (Agro), Assassin's Creed or Ghost of Tsushima horse foot IK, or Unity Animation Rigging and Unreal Control Rig quadruped templates in this pass.
- I found no published CPU or RAM benchmarks for procedural quadruped IK.
- I found no specific technique sources for secondary motion (mane, tail, muscle jiggle). Verlet chains or spring-damper bones are the usual approach, but I have no source here.
- Contents of the RDR2 GDC 2021 talk beyond the summarised counts were not read: the PDF was too large to fetch and the AI and Games video was not accessible.
