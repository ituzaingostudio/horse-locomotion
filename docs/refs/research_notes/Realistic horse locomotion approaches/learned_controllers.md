# Learned (neural network / reinforcement learning) controllers for quadruped character animation

Scope: options for a one-developer, $0, MIT, engine-agnostic C library for realistic riderless horse locomotion. Researched 2026-12-17. Several numbers (network sizes, ms per frame) could not be verified from primary sources because the PDFs were too large to fetch; those are listed under Gaps, not stated as fact.

## Is there a realistic path to a learned horse controller without a big permissive horse mocap set?

### Takeaway
No ready-made path exists: the main quadruped learned-animation line (PFNN, MANN, DeepPhase, all from AI4Animation) is research/education-only code with CC BY-NC mocap, and it is dog data, not horse. The workable $0 routes are (a) train a small network on data produced by our own procedural/physics generator (distillation, which gives compression and smoothing but no more realism than the generator), or (b) build a physics/biomechanics generator first, since horse-specific work shows walk, trot, pace, tölt and collected gallop can be simulated without mocap, then optionally distill it. Learning from video (Ponymation-style) is research-grade and not at game quality.

### Cited Findings

**AI4Animation family (Starke et al.: PFNN 2017, MANN 2018, NSM 2019, Local Motion Phases 2020, DeepPhase 2022, Codebook Matching 2024)**
- The repo lists PFNN, MANN (quadruped, with linked "Mocap Data"), NSM, Local Motion Phases, DeepPhase (PAE code in PyTorch, animation code in Unity) and Codebook Matching — [AI4Animation](https://github.com/sebastianstarke/AI4Animation)
- Code licence: the repo has no LICENSE file; it states "This project is only for research or education purposes, and not freely available for commercial use or redistribution." — [AI4Animation](https://github.com/sebastianstarke/AI4Animation)
- Data licence: "The motion capture data is available only under the terms of" CC BY-NC 4.0 (non-commercial); the page does not say explicitly which datasets this covers, but it is the only data licence stated — [AI4Animation](https://github.com/sebastianstarke/AI4Animation)
- Demos and runtime code are Unity (C#), weights downloaded separately — [AI4Animation](https://github.com/sebastianstarke/AI4Animation)
- The MANN dog mocap is the "public dataset" reused by later quadruped work: Peng et al. 2020 cite Zhang, Starke, Komura, Saito 2018 (MANN) as the source of their dog clips — [Peng et al. 2020 (ar5iv)](https://ar5iv.labs.arxiv.org/html/2004.00784)

**Physics-based RL imitating animals**
- Peng et al. 2020, "Learning Agile Robotic Locomotion Skills by Imitating Animals": dog clips from the MANN dataset retargeted with IK (feet and hip keypoints); trained with PPO on "about 200 million samples in simulation"; policy MLP 512-256 hidden units, value net 512-256, encoder 256-128; policy queried at 30 Hz; simulator PyBullet; training time and hardware not reported — [ar5iv 2004.00784](https://ar5iv.labs.arxiv.org/html/2004.00784)
- Its code (motion_imitation) is Apache-2.0; the repo does not state a licence for the bundled dog reference clips in `motion_imitation/data/motions/` — [motion_imitation](https://github.com/erwincoumans/motion_imitation)
- CARL (Luo et al., SIGGRAPH 2020): reference clips were not new mocap but generated from "a readily available kinematic controller" (MANN), "one minute worth of reference motion clip" per control objective; gaits pace, trot, canter; Bullet at 1200 Hz sim, 30 Hz policy — [ar5iv 2005.03288](https://ar5iv.labs.arxiv.org/html/2005.03288)
- CARL training cost on one PC (AMD R9 3900X, 12 cores, no GPU mentioned): "approximately 250 hours for each policy network" for imitation, GAN control adapter ~1 hour, DRL fine-tuning ~25 h (speed) and ~40 h (heading) — [ar5iv 2005.03288](https://ar5iv.labs.arxiv.org/html/2005.03288)
- CARL is direct precedent for distillation: a physics policy trained on data produced by another (kinematic) controller rather than mocap — [ar5iv 2005.03288](https://ar5iv.labs.arxiv.org/html/2005.03288)

**Horse-specific simulation without mocap**
- van Bijlert et al. 2024 (Integrative and Comparative Biology), "Muscle-Driven Predictive Physics Simulations of Quadrupedal Locomotion in the Horse": a musculoskeletal horse model that, without motion capture input, simulated walk, pace, trot, tölt and collected gallop; it did not reproduce spontaneous transitions to asymmetric gaits; mostly feedforward control (trajectory optimisation, not RL); code and models are linked from the project page — [PMC11428545](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11428545/), [Utrecht portal](https://research-portal.uu.nl/en/publications/muscle-driven-predictive-physics-simulations-of-quadrupedal-locom/)
- RL without demonstrations has produced natural walking in high-dimensional human musculoskeletal models (4 models, 2 engines) — [Schumacher et al. 2309.02976](https://ar5iv.labs.arxiv.org/html/2309.02976); no equivalent horse RL paper was found.

**Learning from video and generative animal motion**
- Ponymation (Sun, Litvak, Zhang, Li, Wu, Wu; ECCV 2024): learns a generative model of articulated 3D animal motion plus a category-specific 3D reconstruction from raw unlabeled online videos, no keypoints or templates; spatio-temporal transformer VAE over pose sequences; trained with 2D reconstruction, DINO features and masks; builds on MagicPony, which was shown on horses — [arXiv 2312.13604](https://arxiv.org/abs/2312.13604v3), [ECCV paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00029.pdf)
- Two2Four (Zargarbashi, Qiu, Agrawal, Coros, Sumner, Guay, Buhmann; arXiv July 2026): two-stage diffusion model that turns human motion into quadruped motion (walk, run, jump, sit, lie, head and per-limb puppeteering), trained purely on quadruped data; dataset not named on the abstract page, no horses mentioned, no code link — [arXiv 2607.26108](https://arxiv.org/abs/2607.26108)
- Uni-Mo (Liu et al., arXiv 2026): LLM prompts -> video diffusion renders quadruped behaviours -> 3D reference trajectories -> tracking policies on a Unitree Go2; Quad-Imaginarium dataset of 7,488 generated motions (18.5 h), released open source; robot-only, no horses; explicit goal of removing animals from data collection — [arXiv 2606.28237](https://arxiv.org/abs/2606.28237)
- A 2025 equine study uses a neural network on multi-camera video to locate anatomical landmarks and compute 3D joint angles and stride data on a horse at three gaits (motion capture/analysis, not generation) — surfaced via search; [Semantic Scholar PDF](https://pdfs.semanticscholar.org/18a5/3d3fcf591248d40bc8bd13f5e6b2bfcfe85e.pdf) (not opened)
- A generic search for horse motion generation with neural networks (2025-2026) found no dedicated horse generator — [search result set incl. Two2Four, MotionBricks](https://arxiv.org/pdf/2604.24833)

**Learned Motion Matching (Holden et al. 2020)**
- The reference implementation (orangeduck/Motion-Matching) is MIT and C/C++ (`controller.cpp` with raylib, Python training scripts), but the LAFAN1 data it uses is CC BY-NC-ND 4.0, and it is human, not quadruped — [Motion-Matching](https://github.com/orangeduck/Motion-Matching)

### Inferences
- Every public quadruped animation dataset found traces back to the MANN dog set (CC BY-NC per the AI4Animation repo). None of it can ship in an MIT library, and dog gait timing differs from the horse (no horse canter/gallop data). AI4Animation code is not reusable either; the papers' ideas (phase, gating/mixture of experts) can be reimplemented from the papers.
- The realistic learned route is generator-first: write a procedural/biomechanical horse generator (gait timing from equine literature, see the other research notes), use it to produce unlimited MIT-clean training data, then optionally train a small MANN- or PAE-style network or a CARL-style physics policy on it. CARL shows a physics policy can be trained from one minute per objective of synthetic kinematic-controller output. The learned layer gives smoothness, compression and physics robustness, not realism the generator lacks.
- Physics RL at CARL's scale (~250 CPU-hours per policy plus ~65 h of fine-tuning on a 12-core desktop) is within a $0 budget on a consumer machine, but slow for one developer. GPU-parallel simulators (Isaac Gym-style) would cut this, but they were not checked here.
- A physics-RL controller drags a physics engine into the runtime (Bullet at 1200 Hz in CARL). That conflicts with "engine-agnostic, light" unless the library ships its own small articulated-body simulator, or runs the policy only offline to bake data.
- Video-to-motion (Ponymation, Uni-Mo-style video diffusion) is the only route to horse-specific "real" motion without mocap. Output quality is research-level (coarse shape, jitter), and the models need GPU training, so it does not fit a $0 v1. Possible later use: extract statistics such as stride timing, not runtime animation.
- van Bijlert's horse model is the most promising realism anchor: it produced the horse's symmetric gaits from physics alone. Check its licence before reuse.

### Gaps
- MANN dataset specifics (minutes of dog mocap, gaits covered) and its exact licence file could not be confirmed: the paper PDF (>10 MB) and dataset page were not fetchable. The repo's CC BY-NC statement is the best primary evidence.
- Licences for DeepMimic, AMP and ASE code (xbpeng repos, Isaac Gym envs) were not verified in this session.
- The van Bijlert 2024 model/code licence was not checked.
- Ponymation code licence and per-sequence inference time were not checked.
- No source found for any RL or neural controller trained on horse motion specifically.

## Can inference run in plain C in a game budget (sub-millisecond, few MB)?

### Takeaway
Yes for the network sizes these methods use: the only verified size, Peng 2020's 512-256 MLP policy at 30 Hz, is roughly 0.2-0.5 M weights (about 1-2 MB as float32), a matrix-vector workload well under a millisecond on a CPU in plain C. The cost risk is not the network but the physics simulation a physics-RL controller needs, and any diffusion/transformer generator, which is far too heavy per frame.

### Cited Findings
- Peng 2020 policy: two hidden layers of 512 and 256 units, queried at 30 Hz — [ar5iv 2004.00784](https://ar5iv.labs.arxiv.org/html/2004.00784)
- CARL: policy at 30 Hz with an MCP architecture of k = 8 primitives; simulation at 1200 Hz in Bullet (C++); no per-step latency reported — [ar5iv 2005.03288](https://ar5iv.labs.arxiv.org/html/2005.03288)
- Learned Motion Matching has an MIT C/C++ runtime (raylib), showing small animation networks run in plain C++ without a framework; the page gives no size or timing numbers — [Motion-Matching](https://github.com/orangeduck/Motion-Matching)
- Ponymation generates 4D animations "within seconds" by sampling its latent space, an offline cost, not per frame — [arXiv 2312.13604](https://arxiv.org/abs/2312.13604v3)

### Inferences
- A 512-256 MLP with ~a few hundred inputs/outputs is ~0.3-0.5 M multiply-adds per query. At 30 Hz in scalar C that is microseconds to tens of microseconds per horse, so tens of horses fit easily. This is my arithmetic, not a published benchmark.
- MANN/PFNN-style networks (expert blending: a few MLPs with weights blended per frame) cost a small multiple of one MLP, still sub-millisecond in C. Weights are a few MB as float32 and could be halved with float16 or int8.
- Diffusion (Two2Four) and transformer-VAE (Ponymation) models do many network passes per sample. They suit offline baking, not a per-frame C runtime.
- For a physics-RL controller, budget the simulator: 1200 Hz articulated-body stepping per horse (CARL's setting) is likely the dominant cost and the main source of code size and engine coupling.
- No ML framework is needed at runtime: weights exported to a flat binary plus a ~100-line C MLP (matmul, bias, ELU/ReLU) is enough, which fits "engine-agnostic C, low RAM".

### Gaps
- Published ms-per-frame and memory figures for PFNN, MANN, DeepPhase controllers and Learned Motion Matching could not be retrieved (PDFs too large to fetch). The commonly cited "PFNN ~1 ms, ~10 MB" and "LMM cuts memory to a few MB" figures are unverified here and should be checked before quoting.
- No benchmark found of any of these networks compiled to plain C.
