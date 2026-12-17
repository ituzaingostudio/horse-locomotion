# Motion capture, motion matching and horse motion datasets

Research date: 2026-12-17. Licences checked on primary pages where they could be fetched (noted per item).

## How did Rockstar make RDR2's horses (mocap, motion matching or not, Euphoria, talks, number of animations)?

### Takeaway
RDR2's horses come from real horse motion capture plus a large, analysed clip library (about 6,300 "motions" shared with other animals and humans). At runtime the clips are selected and weighted automatically by velocity, inside six 3D blend spaces. The public material describes this, not textbook motion matching, and never mentions Euphoria for horses. The primary source is Tobias Kleanthous's GDC 2021 talk, "Making the Believable Horses of Red Dead Redemption II".

### Cited Findings
- GDC 2021 talk "Making the Believable Horses of Red Dead Redemption II" by Tobias Kleanthous, Lead AI and Gameplay Programmer. Horse AI and controls were built by Rockstar India (Bangalore) and Rockstar North (Edinburgh) — [Game Developer, Tommy Thompson, 18 Nov 2021](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- The locomotion system splits actions into "motions", "around 6300 in the game". The same system drives other animals and human characters. There are 19 horse breeds with different traits — [Game Developer](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- Blend points are not hand-tuned. The system analyses each animation and records its linear, angular and lateral velocity ranges, then picks and weights animations at runtime. Six 3D blend spaces cover three velocities, pitch and lead foot — [Game Developer](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- Slopes: incline, decline and flat animations are clustered, and the article says Rockstar used dedicated incline and decline animations where IK would be the typical approach. The navmesh is queried to detect deep surfaces (water, snow, mud), and wind strength is measured at runtime — [Game Developer](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- Gaits are walk, trot, canter and gallop. Gait changes use continuous acceleration and deceleration cycles within a speed window, synchronised to foot timing. A custom deceleration cycle handles stopping. Lateral movement lets horses drift and turn loosely. Sync points match rider animations to the gait rhythm. Cliff edges were tagged by level designers so horses stop reliably — [Game Developer](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- A utility AI "motivation" system (agitation, tiredness, injury, even a poop meter) affects animation choice and how the horse responds to controls — [Game Developer](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)
- An art department director, Josh Bass, told GameSpot that the research used live, image and film study plus "state-of-the-art motion capture", breaking movement into five states: idle, walk, trot, canter/lope and gallop. Only the search snippet was available (the page returned 403), and that article may be about RDR1 (2010), not RDR2 — [GameSpot](https://gamespot.com/articles/breaking-in-the-digital-horses-of-red-dead-redemption/1100-6261863/)
- An unofficial PDF copy of the GDC 2021 slides exists (too large to fetch) — [gta.com.ua mirror](https://gta.com.ua/img/news/making-horses-rdr2-gdc2021.pdf). Other coverage: [80.lv](https://80.lv/articles/making-believable-in-game-horses-for-red-dead-redemption-2), [Wccftech (art lead: horses iterated on for years)](https://wccftech.com/rockstar-iterated-rdr2-horses-for-years/), [Dan Lowe's animation analysis via Cartoon Brew](https://www.cartoonbrew.com/educational/an-analysis-of-animation-systems-in-red-dead-redemption-2-166968.html)
- Comparable industry practice: Kingdom Come: Deliverance 2's developers also brought a real horse into the motion capture studio — [GamesRadar](https://gamesradar.com/games/rpg/if-you-liked-red-dead-redemption-2s-ultra-realistic-horses-kingdom-come-deliverance-2-devs-also-used-a-real-horse-in-the-motion-capture-studio)

### Inferences
- RDR2's realism rests on data volume (thousands of analysed clips) plus metadata-driven selection by velocity, slope, lead foot and foot phase. Conceptually this is close to motion matching restricted to velocity features, organised as blend spaces. A one-person project cannot reproduce that volume of horse mocap. It can reproduce the architecture: automatic clip analysis, velocity-indexed selection, foot-phase-synchronised transitions, and lead-foot tracking.
- Because Rockstar chose dedicated slope clips over IK, a library with few clips will need IK plus procedural pitch adjustment, accepting somewhat lower fidelity on slopes.

### Gaps
- I found no primary source on the number of mocap sessions, the number of horses captured, the capture studio, or animator interviews specific to RDR2. The GameSpot page was blocked and the PC Gamer body did not load.
- I found no source confirming or ruling out Euphoria (NaturalMotion) on RDR2 horses. Euphoria is known for RDR human ragdolls, but I did not verify that here.
- The GDC 2021 slides (PDF over 10 MB) could not be read. The GDC Vault video was not checked.

## Motion matching (Clavet/For Honor, Zadziuk, Learned Motion Matching): how it works, data needs, CPU and RAM

### Takeaway
Motion matching searches a feature database (foot positions and velocities, hip velocity, future trajectory) every ~10 frames and jumps to the best-matching frame. For a quadruped with about 35 minutes of mocap at 60 Hz, Holden et al. 2020 measured about 136 MB uncompressed and about 11 µs per frame on average (111 µs per search). Learned Motion Matching cut this to 6.5 MB at about 262 µs per frame. Either fits one horse easily on CPU. RAM is the real constraint, and it scales with how much data you have.

### Cited Findings
- GDC 2016: "Motion Matching and The Road to Next-Gen Animation", Simon Clavet (Ubisoft Montreal, For Honor) — [GDC Vault](https://www.gdcvault.com/play/1022985/Motion-Matching-and-The-Road). Coverage describes it as searching all mocap every frame for the best frame and transitioning there ("jump to any frame whenever we want"), at a cost in data size and CPU — [Game Watch (JP)](https://game.watch.impress.co.jp/docs/news/749136.html)
- Kristjan Zadziuk (Ubisoft Toronto animation director) presented "Animation Bootcamp: Motion Matching" at GDC 2016 and organised the mocap shoot with "dance cards", scripted movement sequences covering the needed transitions — [O3DE blog on motion matching](https://docs.o3de.org/blog/posts/blog-motionmatching/), [GameWatcher](https://gamewatcher.com/news/2016-15-03-ubisoft-working-on-motion-matching-new-animation-technology). Sources disagree on which 2016 session Zadziuk spoke in — [DualShockers](https://www.dualshockers.com/ubisoft-introduces-motion-matching-the-first-step-to-next-gen-animation/) vs GDC Vault
- Learned Motion Matching (Holden, Kanoun, Perepichka, Popa, SIGGRAPH 2020, ACM TOG 39(4)):
  - Basic locomotion features: x ∈ R^27, made of the future 2D trajectory positions and facing directions 20, 40 and 60 frames ahead at 60 Hz, foot positions and velocities, and hip velocity. Search every N frames, typically N≈10, or when input changes — [paper PDF](https://www.theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf)
  - Dog scenario: 58 joints, 124,418 frames at 60 Hz (≈34.6 min), 39 features. Matching uses all four paws' positions and velocities plus future trajectory and gait — [paper, Table 2 and §5](https://www.theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf)
  - Memory (Table 3, total MB, uncompressed animation):
    - Locomotion: MM 52.1, DMM 21.4, LMM 5.3
    - Terrain: MM 104.7, LMM 5.5, PFNN 9.3
    - Dog: MM 136.5, DMM 36.3, LMM 6.5, MANN 16.9
    - Bear (≈694k frames, augmented by "carpet unrolling" from 3,581 keyframed frames): MM 995.6, LMM 7.1

    Source: [paper](https://www.theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf)
  - CPU (Table 3, µs per frame, single thread, Xeon 3.5 GHz, search every 10 frames):
    - Locomotion: MM ≈9 average (90 per search), LMM ≈197
    - Dog: MM ≈11 average (111 per search), DMM ≈142, LMM ≈262, MANN ≈2,440
    - Bear: MM ≈94 (946 per search), LMM ≈340

    I read these off a text-extracted table and paired columns by checking that the sums add up. Verify against the PDF before quoting — [paper](https://www.theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf)
  - Animation compression typically achieves ~5× at ~20 µs per frame to decompress. Blending costs ~20 µs per frame. 16-bit weights halve LMM memory. IK removes foot sliding, and terrain needs terrain-height features plus rough-terrain data — [paper §6.2, §5](https://www.theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf)
  - Ubisoft's large production test: the MM data grew to 590 MB, and the LMM controller compressed to about 8.5 MB with 16-bit quantised weights (17 MB before). LMM has "constant CPU cost" — [Ubisoft La Forge blog](https://www.ubisoft.com/en-us/studio/laforge/news/6xXL85Q3bF2vEj76xmnmIu/introducing-learned-motion-matching)
- Holden's reference implementation of MM and LMM (C++ with raylib, PyTorch training) is MIT-licensed. Its data, LaFAN1 (the Ubisoft La Forge animation dataset), is CC BY-NC-ND 4.0, so it cannot ship in an MIT library — [orangeduck/Motion-Matching README and LICENSE](https://github.com/orangeduck/Motion-Matching)

### Inferences
- For one horse, motion matching costs microseconds of CPU per frame, well under 1% of a 16.6 ms frame. With ~30 min of mocap, RAM is roughly 50–140 MB uncompressed, or about 10–30 MB with standard compression and by storing fewer joints. A horse skeleton of ~30–40 bones would sit below the 58-joint dog. LMM brings it to about 5–7 MB but needs PyTorch training and a small inference runtime. A small NN-inference module in C is feasible.
- Motion matching quality depends entirely on dataset coverage: every gait, transition, turn radius and lead change must appear in the data. That makes the data question below the deciding factor, not the algorithm.

### Gaps
- No published motion-matching cost figures for a horse specifically. The dog figures are the closest proxy.

## Horse and quadruped motion datasets: content and exact licence

### Takeaway
No horse or quadruped mocap dataset found is permissive enough to ship inside an MIT library. PFERD, the best horse mocap dataset, along with VAREN, hSMAL/SMAL and the AI4Animation dog data, is non-commercial with no redistribution allowed. The only permissive sources found are CC BY 4.0 gait parameters (walk and trot only, IMU summary values, not motion), CC BY-SA 3.0 VHDC (share-alike, unverified), low-poly CC0 game animations, and public-domain Muybridge plates.

### Cited Findings
- **PFERD (Poses for Equine Research Dataset)**, Li et al., *Scientific Data* 11:497 (2024)
  - Content: 5 horses (Swedish Warmblood, Irish Pony, Miniature Shetland, Lusitano, Connemara), 117–132 markers each, 56 Qualisys mocap cameras at 240 Hz, 10 RGB cameras. Arena of about 19×30 m with a 16×20 m effective volume.
  - Gaits and motions: standing, walk, trot, canter, head movements and backing up, with transitions and stops from canter. Two horses also did piaffe, passage, pirouette, rearing, kicking, jumping, and lying or sitting. Gallop is not stated.
  - Size: 46 sequences, 3,468 s (≈58 min) in total.
  - Formats: C3D, FBX per trial, hSMAL fits (NPZ) and video.

  Sources: [PMC article](https://pmc.ncbi.nlm.nih.gov/articles/PMC11096353/), [GitHub Celiali/PFERD](https://github.com/Celiali/PFERD)
- PFERD data licence, Harvard Dataverse terms of use (doi:10.7910/DVN/2EXONE): "Data Copyright License for non-commercial scientific research purposes". The rights are personal and single-user, for "non-commercial scientific research, non-commercial education, or non-commercial artistic projects". The terms prohibit "incorporation in a commercial product". "The Data may not be reproduced, modified and/or made available in any form to any third party without the Licensors prior written permission". The licensors are SLU and Qualisys. File access requires a request — [Dataverse API, termsOfUse field](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/2EXONE). The PFERD code is CC BY-NC-SA 4.0 — [GitHub](https://github.com/Celiali/PFERD)
  - **Can it ship in an MIT library? No.** Neither the data nor anything derived from it ("modified … made available in any form") can ship without written permission from SLU and Qualisys.
- **VAREN** (horse body model, Zuffi et al., CVPR 2024; MPI-IS, IMATI-CNR, SLU)
  - Licence: "Software Copyright License for non-commercial scientific research purposes". No distribution. The licence says it "prohibits the use of the Data and Software to train methods/algorithms/neural networks/etc. for commercial use". Commercial licences go through ps-license@tue.mpg.de.
  - **Can it ship? No.**

  Sources: [VAREN licence page](https://varen.is.tue.mpg.de/license.html), [CVPR paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Zuffi_VAREN_Very_Accurate_and_Realistic_Equine_Network_CVPR_2024_paper.pdf)
- **SMAL** (base quadruped model): same MPI non-commercial licence, with no copying or distribution and a bar on training methods for commercial use — [SMAL licence](https://smal.is.tue.mpg.de/license.html). **No.**
- **hSMAL** (horse SMAL: 36 body segments, 1,497 vertices, built from scans of toy horses; Li et al., CV4Animals workshop at CVPR 2021). It has separate terms on its project site, which I could not read. It is "100% compatible" with SMAL, which is non-commercial — [cv4horses hSMAL page](https://sites.google.com/view/cv4horses/project/hsmal). Treat it as **No** until verified.
- **AI4Animation dog mocap** (Zhang, Starke, Komura, Saito, "Mode-Adaptive Neural Networks for Quadruped Motion Control", SIGGRAPH 2018). Official README: "This project is only for research or education purposes, and not freely available for commercial use or redistribution. The motion capture data is available only under the terms of the Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) license." It is a dog, not a horse. **Can it ship? No** (NonCommercial is incompatible with MIT's unrestricted commercial grant) — [sebastianstarke/AI4Animation README](https://github.com/sebastianstarke/AI4Animation). The repo also has a 2026 Python remake (AI4AnimationPy) with a quadruped controller showing gait transitions — [same README](https://github.com/sebastianstarke/AI4Animation)
- **Vienna Horse Data Collection (VHDC, hosted at Uni Bonn)**: "free web access to motion sequences from quadrupeds", including sEMG and kinematics for neck exercises (stance, extension, flexion). One mirror states "licensed under a Creative Commons Attribution-ShareAlike 3.0 Unported License" — [VHDC home](https://horse.cs.uni-bonn.de/vhdc-home.html), [dataset4](https://horse.cs.uni-bonn.de/dataset4.html), both via search snippets. The site timed out on direct fetch, so the content and licence are unverified.
  - **Can it ship?** Not inside an MIT library without the derived data carrying CC BY-SA. It could be a separately licensed data package.
- **Zurich/Mendeley horse kinematics** ("Kinematic data from owner-sound horses walking and trotting on a straight line", v3, 30 Apr 2024): 425 horses from 4 breeds, walk and trot in hand, 7 IMUs. It holds averaged values for 28 kinematic parameters (EquiMoves), not time series. Licence: CC BY 4.0 — [Mendeley Data](https://data.mendeley.com/datasets/c24tf9332k/3).
  - **Can it ship?** Yes, as parameters for tuning procedural gaits (CC BY needs attribution in a NOTICE file). It is not animation.
- **Animal3D** (Xu et al., ICCV 2023): 3,379 images of 40 mammal species with 26 keypoints and SMAL pose and shape fits — [ICCV paper](https://openaccess.thecvf.com/content/ICCV2023/html/Xu_Animal3D_A_Comprehensive_Dataset_of_3D_Animal_Pose_and_Shape_ICCV_2023_paper.html). The licence was not found, and the SMAL parameters are bound to SMAL's non-commercial licence. Still images, not motion. **Not useful / likely No.**
- **Horse-10 / Horse-30** (Mathis et al., WACV 2021): 30 Thoroughbreds with 22 body parts in 8,114 expert-labelled 2D video frames. It is a pose-estimation benchmark, not 3D motion — [DeepLabCut site](http://horse10.deeplabcut.org/). The licence was not verified.
- **Free horse animation packs**:
  - Quaternius "LowPoly Animated Animals" is CC0, with horse clips limited to Idle, Walk, Run, Jump and Death. Low-poly and stylised. A commenter questioned whether walk and run are included — [itch.io](https://quaternius.itch.io/lowpoly-animated-animals)
  - OpenGameArt "Animated Horse" is CC0 but a 2D 33×60 sprite (Idle, Eat, Walk, Run) — [OpenGameArt](https://opengameart.org/content/animated-horse)
  - Realistic horse packs with walk, trot, canter and gallop exist on Fab, CGTrader and Blender Market (e.g. Feral Motion, Vfx Grace). They use store licences, not CC0, and do not allow redistributing the raw assets — [Fab listing](https://www.fab.com/listings/5665864c-ce8b-4be3-977d-35359bc66e86), [Blender Market](https://blendermarket.com/products/brown-horse-animation--vfx-grace)
- **Muybridge, *Animal Locomotion* (1887)**: 781 plates, 95 of them of horses. Wellcome Collection labels horse plates, e.g. no. 626 (gallop with rider) and no. 656 (walk), with the Public Domain Mark ("you can use this work for any purpose without restriction under copyright law") — [Wellcome Collection](https://wellcomecollection.org/works/fhcu8gze)

### Inferences
- **Is any dataset big and permissive enough for motion matching on all gaits and transitions? No.**
  - PFERD is the only real horse mocap with transitions (≈58 min, 5 horses, walk, trot and canter), but its licence forbids redistribution and commercial use, so it cannot ship. Gallop at speed is not in it, since an arena of about 19×30 m is too small for gallop.
  - Everything permissive is either summary statistics, stylised, or 2D.
  - A realistic plan is to ship an MIT motion-matching or parametric runtime that loads user-supplied data, so studios bring their own licensed mocap, plus a default procedural (biomechanics-driven) horse that needs no data. PFERD could be used privately to validate the procedural model's accuracy (allowed as non-commercial research) without shipping any of its data. Whether calibration constants fitted to PFERD count as a "modified" derivative is a legal grey area. Prefer constants from published papers and from CC BY data such as the Mendeley dataset.
  - A possible route is to email SLU and Qualisys (PFERD) and MPI (VAREN, ps-license@tue.mpg.de) asking for a permissive licence for the derived animation. That is the user's decision.
- **Video-to-motion from Muybridge or CC0 video**:
  - Legal: Muybridge plates are public domain under Wellcome's assessment, and motion extracted from them can be CC0 or MIT. The tools are the problem. DeepLabCut horse models and SMAL/hSMAL/VAREN-based 3D lifting would either carry non-commercial licences on the model, or bar using the model to train things for commercial use (VAREN and SMAL say this explicitly).
  - Quality: Muybridge gives one view at roughly 12–24 frames per stride (sampling interval not verified here), with some plates having 2–3 synchronised views. That can give a sparse 2D or rough 3D keyframe skeleton per gait, good enough as reference for hand-keyed or procedural cycles. It cannot give mocap-grade, densely sampled transitions or turns.
  - Bottom line: Muybridge plus hand or procedural animation can produce clean-licence gait cycles (walk, trot, canter, gallop, with footfall order and timing), but not a motion-matching database.
- **Runtime for one horse**: see the motion-matching section. Roughly 10 µs per frame CPU for brute-force MM on a 35 min quadruped database, ~130 MB uncompressed RAM (much less with compression or fewer clips), or ~6.5 MB and ~260 µs per frame for LMM.

### Gaps
- Licence text for hSMAL, Horse-10/Horse-30, Animal3D and VHDC was not read from primary pages (site timeouts or not found).
- I found no CC0 realistic horse mocap or keyframed animation set with all four gaits. I did not check Sketchfab CC0 horses or the Blender Studio/Open Movie assets.
- I did not verify the Mixamo licence. My understanding is that Mixamo is humanoid-only with no horses, but that is unverified.
- The frame counts per gait for each Muybridge plate were not checked.
- I found no published work reconstructing 3D horse motion from Muybridge plates.
