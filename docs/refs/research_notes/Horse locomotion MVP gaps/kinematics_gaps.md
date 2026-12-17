# Equine kinematics gaps for a procedural horse locomotion library

Scope: numbers missing from the earlier research (Robilliard 2007 limb phases, duty-factor/speed, stride frequency/speed, trunk pitch and poll bob from PMC2768006, Froude scaling). Researched 2026-12-17. Paper numbers below can be used as cited constants; no datasets were used.

## 1. Sagittal joint angles through the stride (walk, trot, canter, gallop)

### Takeaway
One open-access paper gives a full fore+hind joint table (max flexion, max extension, ROM) at walk, trot and canter for 35 horses: Pizzi et al., Ciência Rural (SciELO, OA). It gives extremes, not full curves; curve shape and timing must come from figures (PMC9502055 fetlock curves) or be tuned by eye. No open gallop joint-angle table was found.

### Cited Findings
Pizzi et al., 2D video at 240 fps, 35 sound Criollo horses (5-10 y), over ground, speeds walk 1.79, trot 3.82, canter 5.61 m/s. Angles in degrees, inner joint angle convention (fetlock >180 = extended/hyperextended). Values are left/right (walk, trot) or leading/trailing (canter) means; SD 3-16 deg — [Pizzi et al., Ciência Rural (SciELO)](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)

| Joint | Walk min / max (ROM) | Trot min / max (ROM) | Canter min / max (ROM) |
|---|---|---|---|
| Shoulder | 114 / 120 (5-6) | 114-115 / 120-121 (6) | 116-118 / 120-123 (4-5) |
| Elbow | 103-106 / 151-152 (46-48) | 102-104 / 149-150 (46-48) | 112-118 / 143-148 (29-31) |
| Carpus | 119-120 / 184-185 (64) | 109-110 / 183-184 (72-75) | 120-123 / 163-165 (42) |
| Fore fetlock | 167-168 / 228-232 (60-65) | 162-163 / 228-231 (66-68) | 157-161 / 201-204 (43-44) |
| Hip | 89 / 105-106 (16-17) | 90-93 / 106 (13-16) | 91-97 / 99-107 (9-10) |
| Stifle | 134-135 / 160-161 (26-27) | 125-127 / 151-152 (25-26) | 132 / 145-147 (14-15) |
| Hock (tarsus) | 129-130 / 165-166 (36) | 116-122 / 161-162 (40-44) | 131-133 / 158-159 (26-27) |
| Hind fetlock | 150 / 221-224 (71-73) | 148-150 / 226-230 (76-82) | 147-152 / 199-201 (49-52) |

- Same study, protraction/retraction of the limb (deg): forelimb protraction 16-17 at walk/trot, 23-29 at canter; forelimb retraction 21-23 (walk/trot), 18-27 (canter); hindlimb protraction ~10-11 (walk/trot), 8-19 (canter); hindlimb retraction ~30-31 (walk/trot), 30-36 (canter) — [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)
- Mid-stance fetlock angle (hyperextension under load): fore 227-229 walk, 238-241 trot, 245-247 canter; hind 214-215 walk, 233-237 trot, 240-242 canter — [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)
- Same study stride data: walk stride 1.61 m / 0.90 s, trot 2.30 m / 0.60 s, canter 2.68-2.86 m / 0.51 s; duty factor walk 0.53-0.55, trot 0.34-0.35, canter 0.28-0.30 — [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)
- Caveats from the paper itself: speed not controlled; text vs table inconsistencies (e.g. discussion quotes trot 3.61 and canter 3.91 m/s vs results 3.82 / 5.61 m/s); lead/trail canter column mapping is ambiguous in the HTML — check the PDF before using canter lead/trail values individually — [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)
- Hind-limb fetlock ROM by IMU (MOVIT), sound horses: 60.5 ± 6.1 deg walk, 89.4 ± 4.9 deg trot; paper (PMC9502055) has the full fetlock angle pattern through the stride (figures) — [PMC9502055](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9502055/)
- 3D lower forelimb study: fetlock total ROM 50.3 deg walk, 52.1 trot, 56.0 canter (method differs from 2D, so magnitudes not interchangeable) — [ScienceDirect, J Equine Vet Sci (abstract)](https://www.sciencedirect.com/science/article/abs/pii/S0737080606814760)
- Markerless full-body study (Animals 2025, OA) reports much smaller ROM (carpus ~10-14, fetlock 16-28, hock ~6-8 deg), likely due to different joint definitions; do not mix with the above — [PMC12345546](https://pmc.ncbi.nlm.nih.gov/articles/PMC12345546)

### Inferences
- The Pizzi table is enough to set per-joint clamp limits and amplitude targets per gait for a parametric rig; use the midpoint of L/R values. Fetlock ROM is the biggest of any joint and grows walk to trot; canter ROM values are lower than trot in this dataset, likely due to 2D camera placement and lower canter speed control, so treat canter numbers with caution.
- Shoulder (scapulohumeral) ROM in 2D is only ~5-6 deg; most fore-limb protraction comes from scapular rotation on the trunk, which 2D joint angle data does not capture. Scapula rotation must be modelled from protraction/retraction angles and tuned by eye.
- Gallop joint angles: none found openly; extrapolate from canter and tune by eye against CC0 footage.

### Gaps
- Full time-normalised angle curves (timing of peak flexion within swing) for all joints: found only for fetlock (PMC9502055 figures, not tabulated). Classic Back/Clayton treadmill curves (EVJ 1995) are paywalled.
- Coffin (distal interphalangeal) joint angles: not found in open sources.
- Gallop joint angles: not found.

## 2. Gallop (transverse) vs canter

### Takeaway
Horses use the transverse gallop: footfall order non-lead hind, lead hind, non-lead fore, lead fore, then one aerial phase. Open JEB papers (Witte 2006, Parsons 2008) give closed-form stride frequency and duty factor vs speed for Thoroughbreds at 9-17 m/s; aerial phase is ~120-135 ms and nearly speed-independent.

### Cited Findings
| Quantity | Value | Conditions | Source |
|---|---|---|---|
| Footfall order (gallop) | non-lead hind, lead hind, non-lead fore, lead fore, aerial phase | 9 Thoroughbreds, field, 8-17.3 m/s | [Witte et al. 2006 JEB 209:4389](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Stride frequency | f = 1.7052 + 0.0305 v + 0.0004 v^2 (Hz); 2.02 Hz at 9 m/s, 2.41 Hz at 17 m/s (reported means; fit gives ~2.34) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Stride duration | 495 ms at 9 m/s to 415 ms at 17 m/s (derived stride length ~4.5 m to ~7.1 m) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Duty factor fore | 0.4334 - 0.0274 v + 0.0008 v^2; 0.27 at 9 m/s, 0.18 at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Duty factor hind | 0.5071 - 0.0339 v + 0.001 v^2; 0.29 at 9 m/s, 0.22 at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Stance duration fore / hind | 131 / 143 ms at 9 m/s; 77 / 94 ms at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Swing (protraction) fore / hind | 364 / 355 ms at 9 m/s; 342 / 326 ms at 17 m/s (nearly constant) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Aerial phase | 135 ms at 9 m/s, 119 ms at 17 m/s; not significant, effectively speed-independent | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Limb overlap | 183 ms (36% of stride) at 9 m/s to 35 ms (15%) at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Lead vs non-lead | no significant difference in stance/swing | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) |
| Stride frequency level | 2.01 Hz (9.5 m/s), 2.10 Hz (12.5 m/s) | 6 Thoroughbreds, 0-2% track | [Parsons et al. 2008 JEB 211:935](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| At 18 m/s | 2.3 Hz, stride length 8 m (cited in intro) | Thoroughbred racing | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Max straight speed used in model | 18 m/s, duty factor 0.2, swing 0.33 s | racehorses | [Tan & Wilson 2011, PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) |
| Older kinematic range | 10-15 m/s, 2.16-3.04 Hz, stride 4.41-5.56 m | thesis, Illinois | [IDEALS thesis](https://www.ideals.illinois.edu/items/70192) |
| Canter (3-beat) reference | stride 2.68-2.86 m, 0.51 s, DF 0.28-0.30 at ~5.3-5.6 m/s | Criollo | [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) |
| Canter at 10 m/s (treadmill) | stride 502 ms, DF fore 25%, hind 27% | 7 Thoroughbreds | [Takahashi 2024 PLoS One, PMC11178216](https://pmc.ncbi.nlm.nih.gov/articles/PMC11178216) |
| Transverse vs rotary (mammals) | transverse gallop: both hind or both fore airborne together; DF 29.1 ± 5.5% vs rotary 23.3 ± 5.2% | cross-species | [Biancardi & Minetti 2012 JEB (PDF)](https://www.originalwisdom.com/wp-content/uploads/bsk-pdf-manager/2019/10/Biancardi-and-Minetti_2012_Biomechanical-determinants-of-transverse-and-rotary-gallop-in-cursorial-mammals.pdf) |

- Stride frequency rises linearly at low speed then plateaus; further speed comes from stride length — [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred)

### Inferences
- Canter vs gallop: canter is 3-beat because the diagonal pair (lead hind + non-lead fore) lands together; gallop splits that pair into 4 beats. The Witte footfall order with a split diagonal implements the gallop; collapsing the lead-hind/non-lead-fore interval to 0 gives the canter. The library can use one parametric "asymmetric gait" with a diagonal-split parameter rising with speed (assumption; tune by eye).
- Constant swing time (~0.33-0.36 s) plus a speed-dependent stance time is a compact, well-sourced generator for gallop timing.

### Gaps
- Intervals between the four footfalls (limb phase offsets) for horse gallop were not tabulated in Witte 2006 (only order). Robilliard 2007 (already held) may cover canter; gallop phase offsets must be tuned or read from figures.
- Breed top speeds other than Thoroughbred (~17-18 m/s here): not found in this pass (Quarter Horse sprint ~ 88 km/h is a commonly quoted but unverified figure).

## 3. Rein-back

### Takeaway
Rein-back is a symmetric two-beat diagonal gait without a suspension phase; no open source with rein-back speed or stride numbers was found. Backward walking in hand is slower than forward walking but keeps the stance:swing ratio.

### Cited Findings
- Rein-back is "a symmetric diagonal gait without a swing phase" (i.e. no suspension), forehand and hindquarters evaluated separately — [Taylor & Francis book chapter (Equine Locomotion)](https://www.taylorfrancis.com/books/9780429190445/chapters/10.1201/b16104-13)
- Backward walking (10 horses, EMG): performed at a significantly slower speed than forward walk, but stance:swing duration ratio stays consistent — [Eldridge et al., UCLan (PDF)](https://clok.uclan.ac.uk/id/eprint/56519/9/56519%20Eldridge%20et%20al.%20VOR.pdf)
- Jobst et al. 2024 (Vet J) compared trunk kinematics and hoof height in backward vs forward walk; reports hoof height as % hoof width (values not extracted) — [Jobst et al. 2024 (SLU OA PDF)](https://pub.epsilon.slu.se/34854/1/jobst-i-d-et-al-20240827.pdf)

### Inferences
- Implement rein-back as diagonal pairs (trot-like phasing, hind/fore of a diagonal in phase), duty factor >0.5 (no flight, from the walk-like stance:swing), and speed well below walk; tune speed/stride by eye (likely ~0.3-0.6 m/s, unsourced).

### Gaps
- Rein-back speed, stride length, diagonal dissociation timing: not found openly. Jobst 2024 PDF may hold backward-walk stride numbers; not read in full.

## 4. Gait transitions, preferred speeds, leads

### Takeaway
Hoyt & Taylor (1981, Nature 292:239) used 3 ponies of 110-170 kg on a treadmill; exact transition speeds were not retrievable here. A 2019 review gives pony transitions ~2 m/s (walk-trot) and 4-5 m/s (trot-gallop). Trot-gallop is triggered by musculoskeletal force, not energy alone (Farley & Taylor 1991). No open data on number of strides per transition or flying-change mechanics.

### Cited Findings
- Hoyt & Taylor 1981: three small horses (110-170 kg) trained to walk, trot, gallop on treadmill; concluded gait choice minimises energy; later reviewers note transition speeds were not rigorously determined — [Nature 292:239 (PDF)](https://www.nature.com/articles/292239a0.pdf); [review PMC6826507](https://pmc.ncbi.nlm.nih.gov/articles/PMC6826507)
- Ponies transition walk-trot ~2 m/s and trot-gallop ~4-5 m/s — review cited in search ([PMC6916616](https://pmc.ncbi.nlm.nih.gov/articles/PMC6916616)) — secondary source
- Farley & Taylor 1991: trot-gallop transition occurs at a lower speed when the pony carries a load, so it correlates with musculoskeletal force — cited in [Griffin et al. 2004 JEB 206:1557](https://cob.silverchair.com/jeb/article/206/9/1557/14682/The-energetics-of-the-trot-gallop-transition) (page returned 403; content via search summary)
- Preferred (uncontrolled) speeds in Criollo horses: walk 1.79 m/s, trot 3.82 m/s, canter 5.3-5.6 m/s — [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)
- Flying lead change (secondary/coaching sources only): change happens during the suspension phase; hindlimbs should change with/before forelimbs; forelimbs changing first with hind staying on the old lead = "late behind", a temporarily disunited canter — [Wikipedia: Lead (leg)](https://en.wikipedia.com/wiki/Cross-fire); [Equus via PressReader](https://www.pressreader.com/usa/equus/20210527/282278143224161)
- Dressage Olympic kinematics: lead-change strides had lower velocity, shorter stride length, longer duration than normal canter strides — reported by a secondary source, original not located (unverified)

### Inferences
- With Froude Fr = v^2/(g h), h ~1.5 m withers/hip height: v = 2 m/s gives Fr ~0.27; 4.5 m/s gives Fr ~1.4. These are pony numbers; for scaling across builds use Froude (already in hand).
- Transitions: implement as phase-continuous blending over one stride (assumption), with the leading-limb of canter chosen by turn direction (inside lead) — standard equitation, tune by eye.

### Gaps
- Exact Hoyt & Taylor 1981 preferred and transition speeds (paper is paywalled; PDF link above may load in a browser).
- Strides per transition, deceleration rates, flying-change limb timing: no open quantitative source found.

## 5. Turning

### Takeaway
Tan & Wilson (PMC3107634) give the key rule: on radii < 30 m speed is grip-limited (friction coefficient ~0.6), on radii > 30 m limb-force-limited; they did not measure lean. Lean-in on a lunge circle reaches ~20 deg at trot (Pfau 2012). Circle work shortens stride frequency and lengthens inside forelimb stance.

### Cited Findings
| Quantity | Value | Conditions | Source |
|---|---|---|---|
| Grip-limited turning | max speed fits friction model with mu = 0.6 (r = 0.96); mean error 4.7% at 3-12 m/s | 17 polo horses, 0-12 m/s | [Tan & Wilson, PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) |
| Radius threshold | < 30 m friction-limited; > 30 m limb-force-limited | polo + 168 racehorses | [PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) |
| Surface friction | 0.58 (concrete brick), 0.68-0.69 (rubber) | prior measurements cited | [PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) |
| Lean angle | not reported | — | [PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) |
| Lean-in on lunge | up to 20 deg at trot; increases with speed and smaller circles | citing Pfau et al. 2012 | [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/) |
| Stride frequency straight / 15 m / 10 m circle | walk 0.85 / 0.82 / 0.78 Hz; trot 1.43 / 1.34 / 1.35 Hz | preferred speeds | [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/) |
| Inside vs outside fore stance | trot 10 m circle 0.387 vs 0.343 s; walk 10 m 0.859 vs 0.839 s; canter 0.21 vs 0.20 s | same | [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/) |
| Spinal kinematics circle vs straight | trot study (OA) | — | [PMC8213771](https://pmc.ncbi.nlm.nih.gov/articles/PMC8213771/) |

### Inferences
- Max speed on a turn: v_max = sqrt(mu g r) with mu ~0.6 (e.g. r = 10 m gives ~7.7 m/s); above 30 m radius cap at a limb-force-reduced straight-line speed. Lean angle can be derived physically as atan(v^2/(g r)) (standard physics, not horse-sourced): trot ~4 m/s on 5 m radius gives ~18 deg, consistent with Pfau's "up to 20 deg".
- Minimum turn radius per gait: not sourced; derive from the friction rule plus tune by eye (a horse can pivot nearly on the spot at walk).

### Gaps
- Direct measured lean angle vs speed/radius table (Pfau 2012 / Clayton & Sha 2006 are paywalled).
- Minimum turn radius per gait.

## 6. Slopes

### Takeaway
Uphill: stride frequency slightly up and swing shorter at the same speed (gallop/canter), hind duty factor slightly up, forelimb load shifts to hind (fore:hind impulse 57:43 level to 52:48 at 10%). Downhill walk/trot: longer, slower strides. No open head/neck-on-slope data.

### Cited Findings
| Quantity | Value | Conditions | Source |
|---|---|---|---|
| Gallop stride freq level / incline | 2.01 / 2.08 Hz (9.5 m/s); 2.10 / 2.17 Hz (12.5 m/s) | ~1% vs ~10% incline, 6 Thoroughbreds, 4861 strides | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Gallop swing level / incline | fore 351 / 336 ms, hind 347 / 332 ms (9.5 m/s) | same | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Gallop duty factor level / incline | fore 0.30 / 0.31, hind 0.31 / 0.32 (9.5 m/s); fore 0.26 / 0.28, hind 0.28 / 0.29 (12.5 m/s) | same | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Peak vertical force change on incline | fore -11 to -12%, hind +6 to +7% | same | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Fore:hind impulse | 57:43 level, 52:48 on 10% incline (trot) | Dutto 2004, 6 horses 2.2-5.0 m/s | Dutto et al. 2004 JEB 207:3507 (doi:10.1242/jeb.01171), as cited by [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) |
| Trot on incline | duty factor unchanged vs level; stride frequency reduced (review) | Dutto 2004, Wickler 2005 | [Dutto 2004 summary](https://madbarn.com/research/ground-reaction-forces-in-horses-trotting-up-an-incline-and-on-the-level-over-a-range-of-speeds) |
| Canter 10 m/s, -4 / 0 / +4 / +8% grade | stride 505 / 502 / 497 / 487 ms; hind swing 369 / 366 / 361 / 350 ms; hind DF 27.0 / 27.1 / 27.5 / 27.8% | 7 Thoroughbreds treadmill | [Takahashi 2024, PMC11178216](https://pmc.ncbi.nlm.nih.gov/articles/PMC11178216) |
| Walk/trot -6% to +6% | longer stride length and duration, lower frequency on negative gradients vs positive | treadmill | [Comparative Exercise Physiology](https://resolve.cambridge.org/core/journals/comparative-exercise-physiology/article/heart-rate-net-transport-cost-and-stride-characteristics-of-horses-exercising-at-walk-and-trot-on-positive-and-negative-gradients/0273DEF4205DC44D688EC661ADD5C50A) |
| Trot 6% incline | reduced max fore fetlock extension (less load), hind loaded more | Dutch Warmblood treadmill | [Madbarn summary of EVJ study](https://madbarn.com/research/effects-of-treadmill-inclination-on-kinematics-of-the-trot-in-dutch-warmblood-horses) |
| Walk 3.5% slope | no significant effect on stride parameters | treadmill | [PubMed 8470471](https://www.ncbi.nlm.nih.gov/pubmed/8470471) |

### Inferences
- A simple slope model: per +10% grade, raise stride frequency ~3-4% and shorten swing ~4% at gallop; shift weight (fetlock sink) from fore to hind by ~5 percentage points; reverse on descent with longer, slower strides. Head/neck lowering uphill and raising downhill must be tuned by eye.

### Gaps
- Head/neck posture on slopes; steep slopes (>12%); decline joint angles.

## 7. Spine, neck, tail

### Takeaway
Thoracolumbar flexion-extension is small: ~4 deg walk to ~9 deg canter (circle, unridden); treadmill walk ~7 deg caudal to T10, trot 2.8-4.9 deg; lateral bending ~2-6 deg, lowest at trot. Pelvic pitch 7 deg walk to 15-16 deg canter. Neck lateral motion and tail carriage: no open numbers.

### Cited Findings
| Quantity | Value | Conditions | Source |
|---|---|---|---|
| TL flex-ext ROM | ~4 deg walk to ~9 deg canter; lateral bending lowest at trot; pelvic pitch ~7 deg walk to 15-16 deg canter | unridden horses on circle, IMU (SLU) | [Back motion in unridden horses ... on a circle (SLU)](https://research.slu.se/en/publications/back-motion-in-unridden-horses-in-walk-trot-and-canter-on-a-circl/) (abstract via search; page 403 on fetch) |
| Walk treadmill | flex-ext ~7 deg caudal to T10; lateral bending up to 5.6 deg (cranial thoracic, pelvis), < 4 deg T17-L5 | Faber et al. 2000 | [PubMed 10772104](https://pubmed.ncbi.nlm.nih.gov/10772104/) |
| Trot treadmill | flex-ext 2.8-4.9 deg; lateral bending 1.9-3.6 deg, all vertebrae | Faber et al. 2001 | [PubMed 11341399](https://pubmed.ncbi.nlm.nih.gov/11341399/) |
| IMU back flex/ext | ~3.9 deg trot; ~9.5-9.8 deg gallop on large circle | 3-IMU method | [MDPI Sensors 23:9625](https://www.mdpi.com/1424-8220/23/24/9625) |
| Straight trot whole back | flex-ext 5.42 deg; highest segment T12 4.28 deg | OA | [PMC8213771](https://pmc.ncbi.nlm.nih.gov/articles/PMC8213771/) |

### Inferences
- Use a 3-4 segment spine chain with a total sagittal swing of ~4 deg walk, ~3-5 deg trot, ~9-10 deg canter/gallop, mostly at lumbosacral; lateral bend ~2-6 deg, synced to the stride (walk 2x lateral pulses per stride per hind limb). Concentrate canter/gallop flexion at the lumbosacral joint (cadaver data in search summary say it is far more mobile than T17-L1, 5.4 deg).
- Neck lateral sway and tail carriage are best handled by the secondary-motion layer (spring chains) and tuned by eye.

### Gaps
- Neck lateral ROM per gait, tail carriage angles per gait: no open numbers found.

## 8. Hoof trajectory

### Takeaway
Forelimb flight arc is bimodal: main peak soon after lift-off, smaller second rise near max protraction (Clayton). Absolute swing heights in cm at walk/trot were not found in open tables; tölt (Icelandic) fore arc 163-228 mm by speed.

### Cited Findings
- Forelimb hoof flight arc peaks soon after lift-off, with a smaller second elevation near maximal protraction; hind swing rotates around the hip — [Clayton, Mechanics of Equine Locomotion (PDF)](https://www.quia.com/files/quia/users/medicinehawk/3307-Biomechanics/MECHANICS-OF-EQUINE-LOCOMOTION.pdf)
- Icelandic tölt fore flight-arc height ~163 ± 55 mm (slower) and ~228 ± 60 mm (faster); hind height not significantly affected by speed — [Rumpler et al. 2010 EVJ](https://beva.onlinelibrary.wiley.com/doi/10.1111/j.2042-3306.2010.00231.x)
- Trot: two forelimb arc heights (early "a", late "b") measured; aluminium shoes lowered "a" vs steel (values not extracted) — [PMC12383219](https://pmc.ncbi.nlm.nih.gov/articles/PMC12383219/)

### Inferences
- Breakover and landing: standard farriery knowledge is flat or slight-lateral/heel-first landing on hard ground and toe-last breakover; no number was retrieved this pass, so tune by eye.

### Gaps
- Walk/trot swing height in cm fore vs hind, breakover duration, landing pattern percentages: not retrieved; PMC12383219 full text likely has trot arc heights in cm.

## 9. Vertical CoM displacement

### Takeaway
Body CoM rises and falls 53 ± 6 mm at trot (27% less than trunk markers), two oscillations per stride at walk and trot, one at canter (high in suspension, low mid-stance). Walk CoM vertical motion is 43% smaller than trunk motion. No open canter/gallop CoM amplitude.

### Cited Findings
- Trot BCM vertical amplitude 53 (6) mm; 27% less than trunk; walk BCM vertical, mediolateral and sagittal movements 43, 65 and 65% smaller than trunk — [Buchner et al. 2000, Vet J, PubMed 11061959](https://pubmed.ncbi.nlm.nih.gov/11061959/)
- Two CoM oscillations per stride in walk and trot, one in canter; highest during suspension, lowest mid-stance — [Clayton, Mechanics of Equine Locomotion](https://www.quia.com/files/quia/users/medicinehawk/3307-Biomechanics/MECHANICS-OF-EQUINE-LOCOMOTION.pdf)
- Flight (aerial) phases: gallop 119-135 ms per stride (Witte 2006); trot suspension implied by duty factor 0.34-0.35 at 3.8 m/s (Pizzi) — [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses); [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)

### Inferences
- Trot pelvis/trunk vertical marker amplitude ~73 mm (53 / 0.73), walk trunk amplitude can be set from the poll/trunk data already held. Canter/gallop CoM amplitude can be derived from the ballistic aerial phase: h = g t^2 / 8, t = 0.12-0.135 s gives ~18-22 mm of pure flight drop, plus stance compression (tune).

### Gaps
- Canter and gallop CoM vertical amplitude; walk BCM amplitude in mm (Buchner abstract gives only ratios).

## Summary: open vs tune-by-eye

- Openly sourced, usable as constants: joint min/max/ROM at walk/trot/canter (Pizzi); gallop stride frequency, duty factor, stance/swing, aerial time vs speed (Witte 2006, Parsons 2008); slope effects on gallop/canter timing (Parsons, Takahashi) and fore/hind load shift (Dutto); turning grip rule mu ~0.6 and 30 m threshold (Tan & Wilson); circle stride changes and inside/outside stance (PMC10181099); trunk/back ROM per gait (Faber, SLU); trot CoM 53 mm (Buchner).
- Must be tuned by eye (no open numbers found): full joint curve timing (except fetlock), coffin joint, all gallop joint angles, gallop footfall intervals, scapula rotation, rein-back speed/stride, transition stride count and deceleration, flying-change timing, lean angle table, minimum turn radius, head/neck on slopes, neck lateral sway, tail carriage, hoof heights in cm and breakover, canter/gallop CoM amplitude, exact Hoyt & Taylor speeds.
