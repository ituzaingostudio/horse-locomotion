# Horse anatomy, proportions and natural idles (inputs for a parametric rig and procedural locomotion)

Research done 2026-12-17 with a budget of about 17 web searches and page fetches. Every number below has a source. Anything without a source is under Inferences or Gaps. Several primary papers are paywalled (Buchner 1997, Nauwelaerts 2011, Brooks 2010, the JEB tail paper), so their full tables were not read. These are listed as gaps.

## 1. Body proportions as ratios of withers height

### Takeaway
The best open table found is Matsuura et al. 2008. It gives live-horse lengths for scapula, humerus, radius, metacarpus, phalanges, femur, tibia, metatarsus, body length and chest depth in four size groups, with withers height from 137 to 164 cm. Expressed as ratios of withers height (WH), the fore-limb segments are nearly constant across sizes: scapula about 0.31-0.34, humerus about 0.19, radius about 0.24, cannon about 0.15. That supports a parametric rig built on one set of ratios plus a few per-breed modifiers. I found no open source that gives the same measurements for Mongolian, Thoroughbred, Arabian and draft horses side by side.

### Cited Findings
- Matsuura A, Ohta E, Ueda K, Nakatsuji H, Kondo S (2008), "Influence of Equine Conformation on Rider Oscillation…", J Equine Sci 19(1):9-18. 35 horses in four groups: SN (short-narrow, n=9), SW (short-wide, n=8), TN (tall-narrow, n=13), TW (tall-wide, n=5). Mean lengths in cm — [Matsuura et al. 2008, PMC4019204](https://pmc.ncbi.nlm.nih.gov/articles/PMC4019204/):

| cm | SN | SW | TN | TW |
|---|---|---|---|---|
| Withers height | 136.8 | 140.9 | 158.4 | 163.8 |
| Body length | 140.1 | 143.3 | 160.8 | 171.7 |
| Chest depth | 66.7 | 67.1 | 75.5 | 78.3 |
| Scapula | 46.1 | 46.4 | 49.3 | 53.8 |
| Humerus | 25.5 | 27.0 | 30.0 | 31.2 |
| Radius | 32.2 | 33.4 | 38.3 | 40.3 |
| Metacarpus (fore cannon) | 20.1 | 20.9 | 23.2 | 23.8 |
| Front phalanx (pastern to hoof) | 7.3 | 7.6 | 9.6 | 10.0 |
| Femur | 33.8 | 35.8 | 35.0 | 35.6 |
| Tibia | 44.8 | 42.0 | 50.1 | 55.2 |
| Metatarsus (hind cannon) | 24.8 | 26.2 | 28.8 | 31.9 |
| Hind phalanx | 7.6 | 7.7 | 9.3 | 9.5 |

- The paper groups horses by conformation, not breed. Femur length did not differ significantly between groups (P=0.444); every other length did (P≤0.002) — [Matsuura et al. 2008](https://pmc.ncbi.nlm.nih.gov/articles/PMC4019204/).
- Crook et al. 2010 (J Anat 217:26-37) dissected the pelvic limbs of 6 Quarter Horses and 6 Arabs. Quarter Horses: mean height 1.50 m, mass 457 kg, femur 45.0 cm, tibia 39.0 cm. Arabs: mean height 1.47 m, mass 383 kg, femur 44.0 cm, tibia 36.5 cm. Mass was recorded for only 8 of the 12 horses — [Crook et al. 2010, PMC2913009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2913009).
- Brooks et al. 2010 (Animal Genetics) measured 1,215 horses of 65 breeds, including withers height. It is the largest cross-breed morphometric set, but I did not get its per-breed tables — [Brooks et al. 2010 PDF](https://srvanderplas.github.io/stat-computing-r-python/data/bonus_horse_morphometric_dataset/Brooks_et_al-2010-Animal_Genetics.pdf).
- Other breed studies with scapula, arm, forearm, cannon and pastern lengths, not read in full: Iranian Arab horses, 30 adults, with some stallion-mare differences ([MadBarn summary](https://madbarn.com/research/biometric-evaluation-of-different-limb-regions-in-iranian-arab-horses/)); Menorca horse ([Arch Anim Breed 2013](https://aab.copernicus.org/articles/56/367/2013/aab-56-367-2013.pdf)); Thoroughbreds, where horses with musculoskeletal disorders had longer arm and forearm lengths ([PMC7316700](https://pmc.ncbi.nlm.nih.gov/articles/PMC7316700)).

### Inferences
- Ratios to withers height that I computed from Matsuura's means (my arithmetic, not values printed in the paper):

| ratio to WH | SN (137 cm, pony-type) | SW | TN | TW (164 cm, large) |
|---|---|---|---|---|
| Scapula | 0.337 | 0.329 | 0.311 | 0.328 |
| Humerus | 0.186 | 0.192 | 0.189 | 0.190 |
| Radius | 0.235 | 0.237 | 0.242 | 0.246 |
| Fore cannon | 0.147 | 0.148 | 0.146 | 0.145 |
| Fore phalanges | 0.053 | 0.054 | 0.061 | 0.061 |
| Femur | 0.247 | 0.254 | 0.221 | 0.217 |
| Tibia | 0.327 | 0.298 | 0.316 | 0.337 |
| Hind cannon | 0.181 | 0.186 | 0.182 | 0.195 |
| Body length | 1.024 | 1.017 | 1.015 | 1.048 |
| Chest depth | 0.488 | 0.476 | 0.477 | 0.478 |

- Practical defaults for the parametric rig: humerus 0.19, radius 0.24, fore cannon 0.146, scapula 0.33, chest depth 0.48, body length 1.02-1.05 × WH. Small horses have relatively deeper chests and shorter distal phalanges. Taller horses have relatively longer radius, tibia and hind cannon, which gives longer legs below the chest.
- Leg length from ground to elbow is roughly WH − chest depth, about 0.52 × WH (ground to underside of the chest; my derivation).
- Matsuura's femur values (34-36 cm, measured on live horses, probably from palpated landmarks) are about 10 cm shorter than Crook's dissected bones (44-45 cm). Landmark definitions differ, so values should not be mixed across studies. For a rig, joint-centre-to-joint-centre lengths are what matter, and neither study states those exactly.
- Breed archetypes: these can be expressed as modifiers on the ratios above. The values themselves must come from per-breed data such as Brooks et al. 2010, which I did not get. For example, Thoroughbred and Arabian would have a longer radius and cannon and a shallower chest; draft breeds a deeper chest, thicker cannons and a lower ratio of leg to body. These directions are qualitative, not sourced numbers.

### Gaps
- No open per-breed table (Mongolian, Thoroughbred, Arabian, draft) of segment ratios was read. Brooks et al. 2010, Weller et al. 2006 (conformation of Thoroughbreds and National Hunt horses) and Sadek et al. were not retrieved. Next step: download the Brooks 2010 PDF linked above.
- Neck, head and back lengths as ratios of withers height: not found in the sources I read.
- Mongolian horse morphometrics: not searched within the budget.

## 2. Mass, centre of mass, fore/hind split, segment inertia

### Takeaway
Healthy horses carry about 60% of their weight on the fore limbs and 40% on the hind limbs. Segment masses scale roughly in proportion to body mass below about 600 kg, and breed type has no detectable effect (Nauwelaerts et al. 2011). So one table of mass fractions can drive every horse build. The exact tables (Buchner 1997, Nauwelaerts 2011) are paywalled and were not read.

### Cited Findings
- "Healthy horses evenly distribute their weight, with 60% of the weight on the forelimbs and 40% on the hind limbs" (citing Lawson et al. 2020, Equine Vet Educ) — [Nowak et al. 2024, Front Pain Res, PMC11300370](https://pmc.ncbi.nlm.nih.gov/articles/PMC11300370/).
- Buchner HHF, Savelberg HHCM, Schamhardt HC, Barneveld A (1997), "Inertial properties of Dutch Warmblood horses", J Biomech 30(6):653-658. 26 segments from 6 horses, with mean values and regression models for mass, density, centre of mass and the inertia tensor. Standard error of estimation: 8% for segment mass, 3% of segment length for centre-of-mass position, 17% for moments of inertia — [PubMed 9165402](https://pubmed.ncbi.nlm.nih.gov/9165402); [MadBarn summary](https://madbarn.com/research/inertial-properties-of-dutch-warmblood-horses).
- Nauwelaerts S, Allen WA, Lane JM, Clayton HM (2011), "Inertial properties of equine limb segments", J Anat 218(5):500-509. Limb segments of 38 horses of various breeds and sizes. Mass distribution does not change with size below 600 kg; morphotype (hot-, warm- and cold-blooded) had no detectable effect; moment of inertia is predicted as well or better from mass alone than from mass × length² — [Wiley](https://onlinelibrary.wiley.com/doi/10.1111/j.1469-7580.2011.01353.x); [PubMed 21355866](https://pubmed.ncbi.nlm.nih.gov/21355866/).
- A search summary of Nauwelaerts 2011 gave these approximate shares of body mass: thigh about 6.5%, scapula about 2.8%, brachium about 2.2%, hoof and pastern about 0.1-0.2% each; whole fore limb about 7%, whole hind limb about 8%. The extracted table was partly garbled, so these figures are unverified — [Wiley](https://onlinelibrary.wiley.com/doi/10.1111/j.1469-7580.2011.01353.x).
- Nauwelaerts & Clayton 2018 (J Morphol 279:997-1007) tested a photograph-based method for limb inertial properties on 30 horses. The scaling method was better for moment of inertia — [Wiley](https://onlinelibrary.wiley.com/doi/10.1002/jmor.20829).
- Body masses from Crook et al. 2010: Quarter Horses 419-504 kg at about 1.50 m; Arabs 327-448 kg at about 1.47 m — [PMC2913009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2913009).
- A method for inertial properties from commercial 3D body meshes exists. It is relevant for deriving inertia from the library's own parametric mesh — [PMC8988050](https://pmc.ncbi.nlm.nih.gov/articles/PMC8988050).

### Inferences
- With mass fractions roughly constant below 600 kg, the library can store one table of segment mass fractions and centre-of-mass positions (as a fraction of segment length) and scale it by total mass. For draft horses above 600 kg, the paper flags the scaling as uncertain.
- A 60/40 fore/hind split puts the body's centre of mass at about 40% of the distance from the fore-hoof line to the hind-hoof line, measured from the front (from static balance; my derivation). That is just behind the elbow, consistent with the common description.
- Each limb is light (about 7-8% of body mass), so the trunk, neck and head carry about 70% of the mass. Head and neck motion therefore matters a lot to centre-of-mass dynamics, which matches the "stiff head" failure noted in the earlier research round.

### Gaps
- Exact segment mass, centre-of-mass and inertia tables (Buchner 1997 for the whole body including head, neck and trunk; Nauwelaerts 2011 for limbs) were not read; both are paywalled. Head and neck mass fractions are therefore missing.
- Typical mass by breed and height (pony about 200-300 kg, draft 700-1000 kg) were not sourced in this round.
- The vertical height of the centre of mass was not found.

## 3. A practical game skeleton and joint ranges

### Takeaway
Anatomy that must shape the rig: the fore limb has no clavicle, so the scapula slides on the ribcage; the horse's "knee" is the carpus (wrist) and the "hock" is the tarsus (ankle); and the stay and reciprocal apparatus locks the stifle and couples stifle and hock flexion in the hind limb. Measured joint-angle data at walk and trot exist but are scattered. I found no published bone list from a game or film horse rig.

### Cited Findings
- Stay apparatus, hind limb: the medial patellar ligament hooks over the medial trochlear ridge of the femur and locks the patella, which prevents flexion of the stifle and, through the reciprocal apparatus, of the hock — [Wikipedia: Stay apparatus](https://en.wikipedia.org/wiki/Stay_apparatus); [WikiVet: Stay apparatus](https://en.wikivet.net/Stay_Apparatus_-_Horse_Anatomy).
- Reciprocal apparatus: tendons and muscles force the hock and stifle to flex and extend together, so when the patella is locked the hock is also immobilised — [Wikipedia](https://en.wikipedia.org/wiki/Stay_apparatus); [WikiVet](https://en.wikivet.net/Stay_Apparatus_-_Horse_Anatomy).
- To release the lock, the horse shifts its weight to the other limb and the quadriceps pull the patella up. This lets a horse unload one hind limb while resting — [Wikipedia](https://en.wikipedia.org/wiki/Stay_apparatus).
- A failed release (upward fixation of the patella) leaves the hind limb locked in extension with the fetlock flexed; it usually frees with a sudden jerk — [MSD Vet Manual](https://www.msdvetmanual.com/musculoskeletal-system/lameness-in-horses/intermittent-upward-fixation-of-the-patella-and-delayed-patella-release-in-horses).
- Stifle passive range (cadaver study): extension from 41.7° to 121.6°, range of motion 107.5° ± 7.2°, with 13° ± 3.7° of tibial external rotation and 6° ± 2.7° of adduction coupled to flexion — [PubMed 36576802](https://pubmed.ncbi.nlm.nih.gov/36576802/).
- Stance-phase kinematics (Vicon, 76 markers): median maximum fetlock angle at walk 12.5° fore (IQR 9.7-21.6) and 26.0° hind (IQR 8.9-38.3). At trot, maximum carpal angle 4.3° (IQR 1.6-5.7) and tarsocrural 26.2° (IQR 22.5-43.9). The angle conventions are the study's own — [PMC9502055](https://pmc.ncbi.nlm.nih.gov/articles/PMC9502055) (search snippet; not read in full).
- Walking surface changes carpus, tarsus and fetlock flexion and extension in healthy horses — [Univ. of Minnesota Experts](https://experts.umn.edu/en/publications/impact-of-walking-surface-on-the-range-of-motion-of-equine-distal/).

### Inferences
- Suggested minimal real-time skeleton, as a design proposal (not from a source): root/pelvis; spine of 3-4 lumbar and thoracic bones up to the withers; neck chain of 4-7 bones (one per cervical vertebra C1-C7 at most; 4 is common for budget); head; jaw; 2 ears (each 1-2 bones); eyelids optional. Fore limb per side: scapula (free to translate and rotate on the thorax, no clavicle), humerus, radius, carpus (the "knee"), cannon, fetlock/pastern, coffin/hoof. Hind limb per side: femur, tibia (stifle joint), tarsus (the "hock"), cannon, pastern, hoof. Tail chain of 5-10 bones (the horse tail has about 15-21 caudal vertebrae; not sourced here). Mane as 6-12 secondary chains along the neck crest, or cards on spring bones. Total roughly 50-70 bones.
- IK constraints implied by the anatomy: carpus and fore fetlock behave as hinges that lock straight in stance (carpus maximum angle about 4° at trot means near-full extension); the scapula needs a sliding or rotating degree of freedom of its own rather than a fixed shoulder; stifle and hock should be coupled with a ratio constraint (reciprocal apparatus), not solved independently.
- For "resting a hind leg": lock one stifle and hock extended on the weight-bearing side, flex the hock, fetlock and pastern of the rested leg with the hoof tipped on its toe, and drop the pelvis on the rested side.

### Gaps
- No published bone list from a game or film horse rig was found (for example RDR2, or a commercial asset). The skeleton above is my proposal.
- Full joint range-of-motion tables (shoulder, elbow, carpus, fetlock, coffin, hip, hock across walk, trot, canter and gallop) were not gathered here; the earlier biomechanics research notes may cover gait kinematics.
- Neck and back range of motion (lateral and vertical bending) was not sourced.
- Caudal vertebra count was not sourced in this round.

## 4. Natural idles: ethology with timings

### Takeaway
Concrete numbers exist for weight shifting (median 2 per hour in pain-free hospitalised horses), resting and feeding time shares, grazing bite and chew rates (about 37-58 bites/min depending on sward height; 84 chews/min on pasture), tail swishing under insect pressure (about 29 per minute), resting breathing (about 8-16 breaths/min), and sleep (standing dozing; REM only when lying, at least about 30 min of lying per day). I found no baseline rates for ear movement, blinking or head shaking, nor how often the rested hind leg is switched.

### Cited Findings
- Ethogram definitions from Nowak et al. 2024: "Resting standing" is motionless and not eating, possibly drowsy, head roughly at withers height, ears and tail may move. "Unstable resting" is fewer than 3 steps and not eating, with small repetitive movements (weight shifting, swaying, head nodding; "fidgeting", after Torcivia & McDonnell); a bout counts only if it lasts more than 5 s. "Weight shifting" is "Frequent shifting of the primary weight-bearing limb or limbs with or without lifting the hooves" — [Nowak et al. 2024, PMC11300370](https://pmc.ncbi.nlm.nih.gov/articles/PMC11300370/).
- Pain-free group (P0, n=8, hospitalised, medians with ranges): weight shifts 2/h (1-86); feeding 48% of time; resting standing 17%; unstable resting 18%; lying 0%; locomotion 0.5%; resting-standing bouts 4/h; unstable-resting bouts 9/h; feeding bouts 5/h — [Nowak et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11300370/). Caveats: a stabled hospital population, small n, and the table has apparent typos.
- Healthy horses may occasionally rest one hind limb at a time while keeping their overall weight distribution balanced. Weight shifting reliably separated painful from pain-free horses — [Nowak et al. 2024, Frontiers](https://www.frontiersin.org/articles/10.3389/fpain.2024.1410302/full).
- Resting a hind limb is normal during standing rest. Prolonged resting of one particular limb, especially while alert or foraging, may indicate discomfort — [ethogram table, PMC7931104](https://pmc.ncbi.nlm.nih.gov/articles/PMC7931104/table/animals-11-00580-t001).
- Time budgets: grazing takes about 46-64% of 24 h (about 11-15 h) — [PMC12345507](https://pmc.ncbi.nlm.nih.gov/articles/PMC12345507). Horses on pasture or hay graze 12-15 h/day — [Penn State Extension](https://extension.psu.edu/recognizing-a-healthy-horse). A 2025 meta-analysis (14 studies, 364 horses) found more resting in young, small, grouped and grazing horses and more standing in stabled, isolated, adult and larger horses — [search summary, Frontiers/Nowak PDF](https://www.frontiersin.org/journals/pain-research/articles/10.3389/fpain.2024.1410302/pdf) (the meta-analysis itself was not opened).
- Grazing bite rate fell with sward height, from 57.9 bites/min (shortest) to 37.4 bites/min (tallest), indoors on harvested turf with racehorses — [Int. Grassland Congress 1993](https://uknowledge.uky.edu/igc/1993/session37/1).
- Chew rate: 84 chews/min on pasture versus 69 on hay; eating time 14.8 versus 12.0 h/day (EquiWatch) — [Kentucky Equine Research](https://ker.com/?p=24304).
- Insect-repelling behaviour (39 horses, Denmark): tail swishing 29.4 ± 1.1 per min and skin shivering 13.8 ± 0.6 per min were the most frequent behaviours, higher with more tabanids and without shelter access — [Univ. of Copenhagen summary](https://animalethics.ku.dk/new-publications/2022/insect-repelling-behaviour-in-horses/). Stable flies also cause flank twitching and foot stamping — [UMN Extension](https://extension.umn.edu/horse/fly-control-around-horses).
- Tail swish frequency rises with the number of insects (Mooring et al. 2007, cited in Matherne et al. 2018, J Exp Biol 221:jeb178905) — [JEB](https://cob.silverchair.com/jeb/article-pdf/221/20/jeb178905/1904091/jeb178905.pdf) (PDF returned 403; claim taken from the search summary).
- Resting breathing rate, adults: 8-12 breaths/min ([TheHorse.com](https://thehorse.com/tools/normal-vital-signs/)); about 8-14 ([UMN Extension](https://extension.umn.edu/horse-health/basic-first-aid-your-horse-and-preparing-emergencies)); 10-24 under AAEP-based ranges ([Penn State Extension](https://extension.psu.edu/recognizing-a-healthy-horse)). The sources conflict; 8-16 is the overlap.
- Blinking: spontaneous blink rate fell (a startle response) during the first minute of clipping, but the abstract gives no resting rate — [Sci Rep 2020, DOAJ](https://doaj.org/article/ff825281fa5d439b9590b8f665641b89). Blink and ear-flick frequency rise during interventions that raise heart rate, and ear movements, blinking and nostril dilation rise in stressful situations ([SLU](https://pub.epsilon.slu.se/id/document/20376757); [PMC8177539](https://pmc.ncbi.nlm.nih.gov/articles/PMC8177539)).
- Facial ethogram covering ear, eye, nostril and mouth actions, with evolutionary context — [PeerJ 2025, 19309](https://peerj.com/articles/19309).
- Sleep: horses can reach slow-wave sleep standing but not REM — [Scientific American](https://www.scientificamerican.com/article/horses-stand-up-to-sleep-but-lie-down-perchance-to-dream/). They need at least about 30 min of lying per day to get 3.5-4.5 min of REM — [PMC8614510](https://pmc.ncbi.nlm.nih.gov/articles/PMC8614510). Sources conflict on whether REM occurs only in lateral or also in sternal recumbency (same sources).

### Inferences
- Idle state machine parameters a designer could start from (derived from the above, not measured directly): when standing to rest, rest a hind leg; perform about 2 weight shifts per hour as a baseline, more in "unstable resting" phases; lower the head to about withers height or below while dozing. When grazing, take 40-60 bites per minute with continuous chewing at about 1.4 Hz (84/min). With flies present, swish the tail about every 2 s (29/min) plus skin twitches; with no flies, swish rarely. Breathe at about 0.15-0.25 Hz at rest, rising after exercise.
- Since lying is out of scope for the first version ("Natural idles only", riderless), standing doze is the main sleep idle. REM-style lying could be a later feature.

### Gaps
- How often the rested hind leg is switched, and how often each side is used: no source found.
- Grazing step pattern (steps per bite or per minute while grazing, head-down posture angle): not found. The sound-recorder study ([MDPI Animals 2025](https://www.mdpi.com/2076-2615/15/15/2273/xml)) may report bites/min; not read.
- Baseline ear movement rate, blink rate per minute and head-shake frequency in calm horses: not found. Per-minute baselines appear scarce because EquiFACS coding is labour-intensive ([arXiv 2505.03554](https://arxiv.org/html/2505.03554v1)).
- Breathing after exercise (breaths/min, recovery time) and nostril flare amplitude: not sourced.
- McDonnell's "The Equid Ethogram" (2003) is a book, not open; not consulted.

## 5. Mane and tail: lengths, carriage, real-time techniques

### Takeaway
Almost nothing citable was found in this round. The only quantitative tail sources are the insect-swishing rates above and the J Exp Biol 2018 tail study, which could not be fetched. Mane and tail lengths, tail carriage per gait, and spring or Verlet chain parameters remain open.

### Cited Findings
- The 2018 J Exp Biol study (Matherne et al., "Mammals repel mosquitoes with their tails") measured tail swish frequency in horses, zebras, giraffes and elephants. Even at top speed, a horse's tail would intercept only about one insect every 90 s; its main effect is to create airflow that keeps insects away — [JEB PDF](https://cob.silverchair.com/jeb/article-pdf/221/20/jeb178905/1904091/jeb178905.pdf) (403); [Earth.com summary](https://earth.com/news/horses-tails-blow-insects-away); [phys.org](https://phys.org/news/2018-10-swishing-tails-voracious-insects-curtain.pdf).

### Inferences
- Common real-time approach (general practice, not sourced here): drive the tail and mane with spring-damper or Verlet bone chains on the rig's tail and mane bones. Per-bone stiffness and damping fall toward the tip, gravity acts on the chain, and a collision capsule on the hindquarters stops the tail clipping through the legs. The swish itself is an active rotation at the tail root with the chain lagging behind it. A designer can tune frequency against the insect-driven 29/min figure above.

### Gaps
- Mane and tail hair lengths, tail dock length and caudal vertebra count: not found in the budget.
- Tail carriage per gait (raised at canter and gallop, and in Arabians generally): common knowledge but not sourced here.
- Spring and Verlet chain parameters (stiffness, damping, iteration counts) from published game or film work: not found. Worth a dedicated search (for example GDC talks on hair and fur secondary motion, or engine documentation for spring bones).
