# Physics- and biomechanics-driven quadruped (horse) locomotion controllers for games

Scope: simulated-skeleton, muscle and physics controllers that need no motion capture, plus physics-over-kinematic hybrids, judged for a one-developer, $0, MIT, engine-agnostic C library for a riderless horse. Researched December 2026. 25 tool calls; several primary PDFs read in full text (Coros 2011, van Bijlert 2024, DReCon 2019); others from abstracts/project pages only, as marked.

## Can a pure physics controller look RDR2-level natural for a horse, or does it look robotic?

### Takeaway
No published pure-physics controller (hand-designed, optimized or muscle-driven) reaches mocap-level naturalness for a quadruped; the best one (Coros 2011, a dog) is recognisably dog-like but its own authors list measurable mismatches (stiff head, too-slow gaits, wrong shoulder motion), and the only horse-specific muscle-driven simulation is 2D-planar, offline, and fails to produce gallop transitions or correct stride lengths. Pure physics will read as "plausible but robotic" without kinematic/style data on top.

### Cited Findings

**Coros, Karpathy, Jones, Reveret, van de Panne 2011, "Locomotion Skills for Simulated Quadrupeds" (SIGGRAPH)** — the closest prior art to this project.
- Repertoire: walk, trot, pace, canter, transverse gallop, rotary gallop, leaps, sit, lie down, stand up, get up from a fall, all physics-simulated in real time. — [Project page](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/index.html); [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Method: gait graphs (footfall timing per leg as a function of gait phase), a "dual leg frame" model (shoulders and hips each control their own pair of legs), an abstract flexible spine, and internal virtual forces mapped to joint torques via the Jacobian transpose; all other joints have PD controllers with fixed (not gait-dependent) gains; leg targets come from IK, head/neck/tail from predefined trajectories. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Balance: SIMBICON-style velocity-based foot placement, P = P_LF + (v − v_d)·s_fp; gravity compensation via virtual forces on swing legs, neck, head and spine. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Model: German-shepherd-sized dog, 47 cm shoulder height, 34 kg, 30 links, 67 internal DoF (7 per leg, 15 spine, 12 neck-and-head, 12 tail). — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Data needed: no mocap to drive it; optimization tunes 144 parameters for asymmetric gaits (canter, gallop) and about half that for walk/trot, to match video-tracked dog markers (17 markers from Abourachid et al. 2007); optimization took 2–10 hours single-threaded. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Realism gaps stated by the authors: "there remain significant differences between the simulated motion and the captured motion"; simulated head and shoulder move less than the real dog; knee and elbow move more; in gallop the pelvis moves more and the head is higher and "less dynamic than the data"; max trot 3 m/s (looks less appealing above 2.4 m/s) vs real dog 3.3 m/s; max gallop 5.7 m/s vs real dog 6.5 m/s; scapula approximated; head and tail not modelled in detail; no self-collision. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Flexible spine matters: a rigid-spine variant canter showed "considerably more oscillation in the pitch of the body" and a lower body position. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Transitions are constrained: canter only reachable via trot, transverse gallop only via canter; sit/lie/get-up controllers were designed by hand. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Code: project page offers only a Windows binary ("binary.zip", v2) and supplemental PDF; no source and no licence stated. — [Project page](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/index.html)

**van Bijlert, Geijtenbeek, Smit, Schulp, Bates 2024, "Muscle-Driven Predictive Physics Simulations of Quadrupedal Locomotion in the Horse" (Integrative and Comparative Biology)** — the only horse-specific predictive simulation found.
- Claimed as the first fully muscle-driven predictive simulation of equine locomotion; no kinematic or mocap input for most runs. — [Naturalis record](https://repository.naturalis.nl/pub/800669/); [PMC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11428545/)
- Model: 21 joints but mostly locked; simulated version is 3D constrained to planar (2D) motion, 17 DoF (19 with MTP joints unlocked), 50 Hill-type muscles (≈75 anatomical muscles merged into 25 functional groups per side); some muscle parameters borrowed from reindeer data. — [Paper PDF](https://repository.naturalis.nl/pub/800669/Bijlert-Muscle-driven-predictive-physics-A.pdf)
- Software: OpenSim Moco 4.4 (direct collocation) and SCONE + Hyfydy (reflex/feedback control, CMA-ES optimization); Geijtenbeek is the proprietor of Hyfydy (commercial). — [Paper PDF](https://repository.naturalis.nl/pub/800669/Bijlert-Muscle-driven-predictive-physics-A.pdf)
- Results: walk, pace, trot, tölt and collected gallop produced; footfalls and ground reaction forces "followed empirical patterns"; walk-to-run transition emerged near the empirical speed; but stride lengths were too short unless prescribed and spontaneous transitions to gallop did not appear; no anticipatory muscle firing; authors blame anatomical simplification and massless Hill actuators. — [Naturalis record](https://repository.naturalis.nl/pub/800669/)
- Data: model, outputs and example scripts on SimTK project "SHADOWFAX" (https://simtk.org/projects/shadowfax); article CC-BY 4.0. — [Paper PDF](https://repository.naturalis.nl/pub/800669/Bijlert-Muscle-driven-predictive-physics-A.pdf)
- Related: EquiSim is an open-source statistical shape model of the equine distal limb (shape, not dynamics). — [PMC7982960](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7982960/)

**Geijtenbeek, van de Panne, van der Stappen 2013, "Flexible Muscle-Based Locomotion for Bipedal Creatures"** — bipeds only; optimizes muscle routing and control for arbitrary creatures. — [Project page](https://www.cs.ubc.ca/~van/papers/2013-TOG-MuscleBasedBipeds/index.html). Successor tooling SCONE is GPL (JOSS paper: "freely available ... under the terms of the GNU Public License"; GitHub API reports GPL-3.0 for opensim-org/scone) — [JOSS](https://joss.theoj.org/papers/10.21105/joss.01421.pdf). GPL is incompatible with shipping inside an MIT library.

**SIMBICON (Yin, Loken, van de Panne 2007) and Generalized Biped Walking Control (Coros, Beaudoin, van de Panne 2010)**
- SIMBICON: a "simple linear feedback strategy for foot placement" plus PD-tracked pose state machine; Java code (JSimbicon.zip) on the project page, licence not stated. — [SIMBICON page](https://www.cs.ubc.ca/~van/papers/Simbicon.htm)
- GBWC: real-time walking; code was released as "cartwheel-3d" on Google Code (now shut down), GitHub mirror exists; no licence found (GitHub API reports none for the mirror); a forum user notes many video samples aren't in the released scripts. — [GBWC page](https://www.cs.ubc.ca/~van/papers/2010-TOG-gbwc); [Mirror](https://github.com/MontyThibault/cartwheel-3d-Research-Modifications); [UE forum](https://forums.unrealengine.com/t/cartwheel-generalized-biped-walking-control-test-with-source-code/62555)
- These are the conceptual ancestors of Coros 2011 (foot-placement feedback + PD + virtual forces); they are bipeds.

**Robotics: SLIP, Raibert, MIT Cheetah MPC, CPGs**
- SLIP = point mass at hip on a massless linear spring; KOLT, Scout II, BigDog, StarlETH and MIT Cheetah were developed from SLIP; massless leg ignores leg inertia, and a mass-mass-spring variant is proposed so the trunk can bend in gallop. — [Sci. Rep. 2022](https://www.nature.com/articles/s41598-022-18536-7)
- Gallop's asymmetry means standard SLIP does not fully apply; a double-leg SLIP (D-SLIP) is used for rotary gallop. — [PMC11154250](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11154250/)
- MIT Cheetah 2 bounding: sagittal two-leg model, duty cycle controlled by scaling vertical impulse rather than leg stiffness. — [Kim, MIT](https://dspace.mit.edu/bitstream/handle/1721.1/90290/Kim_Quadruped%20Bounding.pdf?sequence=1)
- MIT Cheetah 3 convex MPC paper (Di Carlo et al.) — [DSpace](https://dspace.mit.edu/handle/1721.1/138000). The mit-biomimetics/Cheetah-Software repo is MIT-licensed (C++, Eigen, Qt sim, LCM; optional Ipopt). — [GitHub](https://github.com/mit-biomimetics/Cheetah-Software)
- CPGs: Righetti & Ijspeert 2008 coupled-oscillator network generates walk, trot, bound and pace with sensory feedback — [EPFL](https://infoscience.epfl.ch/record/130740/files/righetti08.pdf?version=1); CPG review — [PubMed 18555958](https://pubmed.ncbi.nlm.nih.gov/18555958/); four-oscillator CPG model shows walk-trot hysteresis — [PMC3627097](https://pmc.ncbi.nlm.nih.gov/articles/PMC3627097); CPG robot went walk→trot→gallop with only local load sensing — [PMC5428244](https://pmc.ncbi.nlm.nih.gov/articles/PMC5428244); oscillator phase-difference adjustment for smooth walk-trot — [Wu et al.](https://journals.sagepub.com/doi/10.5772/56490)
- Shafiee, Bellegarda & Ijspeert 2024 (Nat. Commun.): deep RL + CPG; viability (not falling) is the main driver of gait transitions, energy efficiency secondary; walk-trot transitions emerge. — [Nature Comms](https://www.nature.com/articles/s41467-024-47443-w.pdf); [arXiv](https://arxiv.org/html/2306.07419v2)
- Peng et al. 2020 (RSS best paper): Laikago robot imitates real dog mocap via retargeting + RL; pace, trot, spin, hops. Shows naturalness came from mocap, not from the controller alone. — [Project](https://xbpeng.github.io/projects/Robotic_Imitation)

### Inferences
- Robotics controllers (MPC, Raibert, SLIP) optimise for stability and efficiency, not appearance; robot gaits look robotic because nothing in the objective rewards horse style. They are useful as *balance layers*, not as motion sources.
- Naturalness in every "natural-looking" physics result found (Coros, Peng, DReCon) came from fitting to recorded animal/human motion (video markers or mocap). Pure physics with no reference data is the weakest route to RDR2-like realism.
- A horse differs from Coros's dog in ways that matter: much larger mass (~500 kg vs 34 kg), stiff thoracolumbar spine compared to a dog, passive stay apparatus and elastic distal limbs. Coros's flexible-spine abstraction would need re-tuning; the horse's comparatively rigid back may actually simplify the spine model (inference, not tested in a source).
- The horse literature does supply targets (footfall timings, GRFs, stride parameters, transition speeds) that a controller can be tuned against without mocap; van Bijlert confirms GRF/footfall patterns are reproducible but stride length and gallop selection are not, even with 50 muscles.

### Gaps
- No source found that compares a physics-controlled horse against RDR2 or any shipped game horse; "RDR2-level" judgement here is inference.
- Couldn't read Coros 2011 supplemental parameter list or video; no independent re-implementation of Coros 2011 for a horse was found.
- No horse-specific deep-RL physics controller paper was found in search.

## What is the realistic best case for a game (stability, cost per horse per frame)?

### Takeaway
The realistic best case is a Coros-2011-class controller: ~30 bodies, PD + virtual-force + foot-placement control, simulated at high rate, robust to moderate pushes and small steps, but needing hours of offline optimisation per gait and a physics engine with articulated rigid bodies. Published numbers suggest roughly a third of a CPU core per animal in 2011 (simulation at 1000 Hz, 3× real time); RL-tracking hybrids (DReCon) run at 60 Hz with a tiny network and claim "minimal runtime cost".

### Cited Findings
- Coros 2011 cost: ODE forward dynamics at 1000 Hz, iterative solver, "3× faster than real time" on a 2011 PC; i.e. about 1/3 of one core for one dog (no per-frame ms figure given). — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Coros 2011 robustness (Table 1, torque limits 100 Nm): walk at 1.0 m/s recovers from 80 N for 0.3 s or 230 N for 0.1 s; trot 2.2 m/s 100 N/0.35 s or 200 N/0.1 s; canter 3.0 m/s 120 N/0.35 s or 400 N/0.1 s; transverse gallop 5.0 m/s 100 N/0.35 s or 400 N/0.1 s. Walk is least robust; shoulders withstand ~2× the coronal push of hips. Traverses low steps with no planning (the swing leg queries ground height at swing start). — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Coros 2011 fragility notes: ODE joint limits on hips/shoulders caused instability so they were removed; leaps need 2–3 steady steps first or may "look unnatural" or trip and fall. — [Paper PDF](https://www.cs.ubc.ca/~van/papers/2011-TOG-quadruped/paper.pdf)
- Stable PD (Tan, Liu, Turk 2011) allows very high PD gains at large time steps, stable even with simple Euler integration — the standard fix for running PD-tracked characters at game time steps (60 Hz) instead of 1000 Hz. — [Paper PDF](https://www.cc.gatech.edu/%7Eturk/my_papers/stable_pd.pdf)
- DReCon (Bergamin, Clavet, Holden, Forbes 2019, Ubisoft La Forge): physics character in Bullet at 60 Hz with 32 solver iterations, PD motors via velocity constraints clamped to 200 Nm; policy is 2 hidden layers × 128 units queried at 30 Hz (vs 1024/512 units and 1200 Hz simulation for DeepMimic); "minimal runtime cost, easily enabling integration in current generation interactive applications"; training ~30 hours (3×10^8 steps, 8 CPU workers). No per-character ms figure published. — [DReCon PDF](https://theorangeduck.com/media/uploads/other_stuff/DReCon.pdf); [Ubisoft La Forge](https://www.ubisoft.com/en-us/studio/laforge/news/VjEIwquaIyEZZSw5RZI0V/drecon-datadriven-responsive-control-of-physicsbased-characters)
- Muscle-driven horse simulation is offline research tooling (CMA-ES or direct collocation over whole gait cycles), 2D-constrained; not a runtime controller. — [Paper PDF](https://repository.naturalis.nl/pub/800669/Bijlert-Muscle-driven-predictive-physics-A.pdf)
- Active ragdolls require both animation and physics processing, "making it even slower than a traditional ragdoll alone" (Wikipedia, secondary). — [Wikipedia](https://www.wikipedia.org/wiki/Ragdoll_physics)

### Inferences
- Rough budget estimate (inference, unmeasured): a 25–30-body horse with a Featherstone/articulated solver at 120–240 Hz with stable PD is plausibly well under 1 ms per horse per frame on a modern core, and controller logic (virtual forces, Jacobian-transpose, foot placement) is negligible next to the solver. Needs benchmarking.
- Memory is small: tens of bodies, a few hundred tuned parameters per gait; RAM is not the constraint, tuning effort is.
- For an engine-agnostic C library, the hard dependency is the physics solver: the library would either ship its own small articulated-body solver (more work, deterministic, engine-agnostic) or ask the host engine's ragdoll joints to do it (engine-specific behaviour, solver iteration differences break tuning).
- Falls: even the best hand/optimised controller falls under large pushes, near-limit leaps, or terrain outside its tuning. A game must ship a fallback (blend to ragdoll, get-up controller — Coros has one — or teleport-to-kinematic).
- Breed/proportion adaptation: Coros's abstractions (leg frames, abstract spine, virtual forces) are designed to be "largely independent" of link geometry and count, so changing proportions should mostly need re-optimisation rather than redesign; but optimised gait parameters (step lengths, timing, gains) would need re-tuning per body plan. Froude-number / dynamic-similarity scaling (Alexander & Jayes 1983, cited in van Bijlert) is the usual biomechanics way to scale gait timing with leg length (inference; scaling law not verified here).

### Gaps
- No measured per-frame cost for any quadruped controller on current hardware was found.
- DReCon has no published ms/character number; Ubisoft only says it is low.
- No data on how Coros-type controllers transfer to a 500 kg horse body plan.

## What hybrid (physics layer over kinematic animation) is practical?

### Takeaway
The practical, shipped pattern is kinematic (procedural or authored) target motion, tracked by a PD-driven physics skeleton with a balance/correction layer, falling back to ragdoll when it fails. Rockstar uses Euphoria for RDR2 horse reactions (falls, collisions), not for base locomotion. For this library: procedural kinematic gait generator as the source of truth, plus optional physics-tracking layer (stable PD + foot-placement/virtual-force corrections from Coros/SIMBICON) for reactions, slopes and pushes.

### Cited Findings
- RDR2: Rockstar says Euphoria is used "specifically to enhance the physics-based reactions of both humans and animals", e.g. a shot horse leading to riders rolling off, being dragged, or trapped under the horse, and horse collisions with vehicles, trees, buildings. — [Wccftech quoting VG247](https://wccftech.com/rockstar-euphoria-evolved-rdr2/); [GamingBolt](https://gamingbolt.com/red-dead-redemption-2s-euphoria-engine-is-radically-overhauled-says-rockstar)
- Euphoria is NaturalMotion middleware based on "Dynamic Motion Synthesis"; NaturalMotion ended licensing in 2017. — [Wikipedia](https://en.wikipedia.org/wiki/Euphoria_(software))
- A GTA wiki claims "Animals do not use Euphoria physics" — contradicted by Rockstar's RDR2 statement (likely refers to earlier titles). — [gta.wiki](https://gta.wiki/w/Euphoria)
- DReCon: a kinematic Motion Matching controller produces target motion; an RL policy outputs corrective offsets to PD targets for a subset of joints so the physical character follows without falling. — [DReCon PDF](https://theorangeduck.com/media/uploads/other_stuff/DReCon.pdf)
- Dynamo (Wrotek et al. 2006): world-space servo torques plus a weak root spring give stable balance without explicit centre-of-mass control. — [Brown thesis](https://cs.brown.edu/research/pubs/theses/masters/2006/pwrotek.pdf)
- Active ragdoll definition: a ragdoll whose joints target an animation's rotations. Open-source example: — [sergioabreu-g/active-ragdolls](https://github.com/sergioabreu-g/active-ragdolls) (licence not checked)
- Overgrowth (David Rosen, GDC 2014 "An Indie Approach to Procedural Animation"): very few keyframes (forum report: ~13) with procedural interpolation and physics layered on top; secondary sources only. — [GDC Vault](https://gdcvault.com/play/1020049/contactUs); [Game Developer](https://gamedeveloper.com/design/video-an-indie-approach-to-procedural-animation)
- Rain World (Jakobsson & Therrien, GDC 2016 Animation Bootcamp): creatures are physics chunks (e.g. slugcat = two spheres at fixed distance) with limbs and visuals driven procedurally by code; animation informed by AI state. — [Game Developer](https://gamedeveloper.com/art/video-animating-i-rain-world-i-and-its-many-squishy-stretchy-creatures); [Unity blog](https://unity.com/blog/exploring-procedural-design-rain-world)
- Exanima: no primary or reliable source on its method was found.

### Inferences
- Three practical tiers for the library, in cost order:
  1. **Kinematic procedural core** (gait graph from Coros 2011 / CPG phase oscillators for timing and transitions, IK foot placement on terrain, SLIP-like / inverted-pendulum body motion for momentum, Froude scaling for breeds). Cheap, deterministic, never falls; realism limited by the quality of the procedural curves.
  2. **Physics tracking layer** (optional): ~20–30 rigid bodies, stable PD tracking the kinematic pose, virtual-force height/pitch correction and velocity-based foot placement from Coros/SIMBICON for pushes and slopes; ragdoll fallback. This is what Euphoria-style systems add.
  3. **Learned correction** (DReCon-style RL policy): best published robustness/naturalness, but needs a training pipeline (Python/PyTorch, ~30 h CPU per DReCon) and reference motion; conflicts with "no mocap" and with a pure-C, $0 workflow unless the trained net is exported as plain weights (a 2×128 MLP is trivial to evaluate in C).
- The hybrid also solves the biggest pure-physics weakness: naturalness comes from the kinematic layer (which can later accept real horse data), stability from the physics layer.
- Licence implications: MIT-compatible references are mit-biomimetics/Cheetah-Software (MIT) and papers (re-implement from text); SCONE is GPL (cannot copy); Coros 2011, SIMBICON and Cartwheel code have no stated licence (treat as not reusable, re-implement from the papers).
- Implementation difficulty in C (inference): kinematic tier is moderate (IK, splines, phase logic); physics tier is hard mainly because of the articulated solver and tuning; Jacobian-transpose virtual forces and PD are a few hundred lines; parameter optimisation (CMA-ES) is an offline tool, can be a separate small C or Python program.

### Gaps
- Exanima's and Overgrowth's exact methods weren't verified from primary sources (talk video/slides not accessed).
- Whether RDR2 horse *locomotion* (not reactions) has any physics layer is not stated by Rockstar in the sources found.
- No shipped game with a fully physics-simulated quadruped locomotion controller was found.
