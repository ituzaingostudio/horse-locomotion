# Open data covers the horse MVP's gaits

Nothing found blocks the horse-locomotion MVP, but the sources cover the four gaits much better than the other features. Open papers give cited constants for gait timing at every speed from a slow walk to an 18 m/s gallop. They also give joint ranges at walk, trot and canter, head, neck and trunk motion, trot centre-of-mass bob, the grip limit on turns, slope effects on stride timing, segment proportions as fractions of withers height, the 60/40 fore/hind weight split and idle timings. Together that is enough to build the walk-on-flat-ground first session, and the gait-data CI tests, entirely from sources. Three kinds of gap remain. First, values **no open source gives**: full joint-angle curves through the stride, gallop joint angles and footfall intervals, the walk's fore-hind phase offset from a primary source, rein-back speed and stride, how many strides a transition takes, lean-angle tables, hoof arc heights in cm, head posture on slopes, and every mane, tail and spring-chain parameter. Second, **footage**: public-domain material covers walk, trot, canter, gallop and two transitions only as Muybridge photo sequences. The only PD video is a 12-second corral clip, and rein-back, a rested hind leg and grazing have no PD or CC0 footage at all. Third, the **performance budget** has never been measured. The tools are settled and permissively licensed (SDL3 3.4.x, cgltf, glad2, Godot 4.7 through godot-cpp, Blender 5.3 bpy, Spring-It-On math), with a few version details left unchecked. Several gaps close cheaply by measuring footfall intervals off the public-domain Muybridge plates. That data can ship in the MIT repo, while the rest has to be tuned by eye against those plates.

In the tables below, **[S]** marks a value seen only in a search summary, an abstract, a snippet or a secondary write-up, not read in the primary text. **[C]** marks a value with an internal or cross-source contradiction. **[D]** marks a value derived by arithmetic from sourced numbers, which is not printed in any source.

## Gait timing is fully sourced from 1 m/s to 18 m/s

### Footfall order, limb phase and duty factor

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Left-right limb phase, walk / trot | fore 0.50 ± 0.01 / 0.50 ± 0.03; hind 0.50 ± 0.02 / 0.49 ± 0.03 | 8 Icelandic horses, ~9,700 strides | [Robilliard et al. 2007, JEB 210:187](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | |
| Limb phase, left canter | fore 0.73 ± 0.04, hind 0.32 ± 0.04 (right canter 0.27 / 0.67) | same | [Robilliard 2007](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | |
| Limb phase, left gallop | fore 0.78 ± 0.03, hind 0.29 ± 0.03 (right gallop 0.28 / **0.41 ± 0.17**) | same | [Robilliard 2007](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | [C] the right-gallop hind value is not the mirror of the left (0.71) and has a large s.d. Mirror the left-gallop values instead. |
| Duty factor depends on speed, not gait | between-gait difference < 0.05; ~0.33 at 7 m/s | same | [Robilliard 2007](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | |
| Fore/hind stance asymmetry (hind minus fore) | walk +2.7%, trot −1.6%, left canter −0.9%, left gallop +3.0% | same | [Robilliard 2007](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | |
| Gallop footfall order | non-lead hind, lead hind, non-lead fore, lead fore, then one aerial phase (transverse gallop) | 9 Thoroughbreds, 8–17.3 m/s | [Witte et al. 2006, JEB 209:4389](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Duty factor at preferred speeds | walk 0.53–0.55, trot 0.34–0.35, canter 0.28–0.30 | 35 Criollo horses, uncontrolled speed | [Pizzi et al., Ciência Rural](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) | [C] the paper's text and tables disagree on trot and canter speed (see below) |
| Gallop duty factor, fore | 0.4334 − 0.0274 v + 0.0008 v²; reported 0.27 at 9 m/s, 0.18 at 17 m/s | Witte 2006 | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | [C] the fit gives 0.25 and 0.20, about 0.02 off the reported means |
| Gallop duty factor, hind | 0.5071 − 0.0339 v + 0.001 v²; 0.29 at 9 m/s, 0.22 at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | fit agrees with the reported means |
| Canter at 10 m/s | stride 502 ms, duty factor fore 25%, hind 27% | 7 Thoroughbreds, treadmill | [Takahashi 2024, PMC11178216](https://pmc.ncbi.nlm.nih.gov/articles/PMC11178216) | |
| Duty factor, transverse vs rotary gallop | 29.1 ± 5.5% vs 23.3 ± 5.2% | cross-species | [Biancardi & Minetti 2012 (PDF)](https://www.originalwisdom.com/wp-content/uploads/bsk-pdf-manager/2019/10/Biancardi-and-Minetti_2012_Biomechanical-determinants-of-transverse-and-rotary-gallop-in-cursorial-mammals.pdf) | |

The left-right phase alone cannot tell walk from trot, because both are 0.5. What separates them is the **fore-hind (lateral) phase**: about 0.25 at walk and 0.5 at trot, using diagonal pairs. Those are Hildebrand's standard values, but no note pulled them from a primary table, so they belong in the "measure it" list below. Robilliard's speed ranges come from small, gaited Icelandic horses (walk 0.6–3.2, trot 1.8–6.7, left canter 4.0–8.2, left gallop 4.9–8.2 m/s). They have to be rescaled by Froude number before they apply to larger builds ([JEB](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses)).

### Stride frequency, length and flight time against speed

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Walk stride at 1 m/s | 1121 ± 120 ms (~0.9 Hz); frequency rises linearly with speed in every gait | Icelandic | [Robilliard 2007](https://journals.biologists.com/jeb/article/210/2/187/17107/Gait-characterisation-and-classification-in-horses) | |
| Walk | 1.61 m, 0.90 s (1.11 Hz [D]) at 1.79 m/s | Criollo | [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) | |
| Trot | 2.30 m, 0.60 s (1.67 Hz [D]) at 3.82 m/s | Criollo | [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) | [C] the discussion section says trot 3.61 m/s |
| Canter | 2.68–2.86 m, 0.51 s (1.96 Hz [D]) at 5.3–5.6 m/s | Criollo | [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) | [C] the discussion section says canter 3.91 m/s. Length ÷ time = 5.4 m/s, which supports the results table. |
| Gallop stride frequency | f = 1.7052 + 0.0305 v + 0.0004 v² Hz; reported 2.02 Hz at 9 m/s, 2.41 Hz at 17 m/s | 9 Thoroughbreds, field | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | [C] the fit gives 2.34 Hz at 17 m/s. The reported stride time (415 ms) matches 2.41. |
| Gallop stride duration | 495 ms at 9 m/s → 415 ms at 17 m/s (length ~4.5 → ~7.1 m [D]) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Gallop swing time, fore / hind | 364 / 355 ms at 9 m/s; 342 / 326 ms at 17 m/s (almost constant) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Gallop stance time, fore / hind | 131 / 143 ms at 9 m/s; 77 / 94 ms at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Gallop aerial phase | 135 ms at 9 m/s, 119 ms at 17 m/s (difference not significant) | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Gallop limb overlap | 183 ms (36% of stride) at 9 m/s → 35 ms (15%) at 17 m/s | same | [Witte 2006](https://journals.biologists.com/jeb/article/209/21/4389/16347/Effect-of-speed-on-stride-parameters-in-racehorses) | |
| Gallop, other data | 2.01 Hz at 9.5 m/s, 2.10 Hz at 12.5 m/s; frequency plateaus at speed, after which stride length grows | 6 Thoroughbreds | [Parsons et al. 2008, JEB 211:935](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) | |
| Top racing speed | 18 m/s, duty factor 0.2, swing 0.33 s; 2.3 Hz and 8 m stride at 18 m/s | racehorses | [Tan & Wilson 2011, PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634); [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) | |

The gallop is the best-specified gait: **near-constant swing time (~0.33–0.36 s) plus stance time that shrinks with speed** is a compact generator, and the sources agree on it. One earlier search summary claimed Witte found no change in duty factor at gallop. The primary text says otherwise: duty factor falls from 0.27 to 0.18, so use the curve. Walk and trot frequency have only anchor points, not fitted equations. Pizzi's preferred-speed points (1.11, 1.67 and 1.96 Hz) differ from the lunging study's straight-line values (walk 0.85 Hz, trot 1.43 Hz; [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/)), because the horses and speeds differ. For CI, fit a line per gait through the Robilliard and Pizzi points and test with a tolerance of roughly one s.d. Don't test against any single study.

### Gait choice, preferred speeds and Froude scaling

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Froude number | Fr = v² / (g L), L = hip or leg height. Equal Fr means dynamically similar gaits and similar transition Fr across sizes | Alexander & Jayes 1983 | [Donelan & Kram 1997 (PDF)](https://www.sfu.ca/locomotionlab/assets/dynsimwalk1997.pdf) | |
| Preferred speeds settle at each gait's energy minimum | U-shaped cost of transport per gait | 3 ponies, 110–170 kg, treadmill | [Hoyt & Taylor 1981, Nature 292:239](https://www.nature.com/articles/292239a0.pdf) | exact speeds not extracted; [review PMC6826507](https://pmc.ncbi.nlm.nih.gov/articles/PMC6826507) says they were never rigorously determined |
| Pony transitions | walk-trot ~2 m/s, trot-gallop ~4–5 m/s | ponies | review cited in [PMC6916616](https://pmc.ncbi.nlm.nih.gov/articles/PMC6916616) | [S] secondary source |
| Trot-gallop trigger | musculoskeletal force, not energy (it comes earlier under load) | Farley & Taylor 1991 | [Griffin et al. 2004 JEB](https://cob.silverchair.com/jeb/article/206/9/1557/14682/The-energetics-of-the-trot-gallop-transition) | [S] page returned 403; taken from a search summary |
| Preferred speeds, Criollo | walk 1.79, trot 3.82, canter 5.3–5.6 m/s | 35 horses | [Pizzi et al.](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en) | [C] see the trot and canter speed rows above |
| Robot reference | MIT Cheetah trot → gallop at Fr ≈ 2.1 | robot | [IJRR 2016](https://journals.sagepub.com/doi/pdf/10.1177/0278364916640102) | not a horse |

**Transition Froude thresholds for horses are missing.** The pony speeds are secondary, and turning them into Fr needs the ponies' leg length, which no note gives. One note converted them with a 1.5 m leg (Fr ~0.27 and ~1.4). That leg is too long for 110–170 kg ponies, so the true Fr is higher. Treat those Fr values as lower bounds. Until a primary source turns up, the defensible defaults are Pizzi's preferred speeds, converted to Froude numbers with each horse's own leg length, with hysteresis between them tuned by eye.

### Tune by eye or missing (timing)

- **Walk and trot fore-hind phase offset** (~0.25 and ~0.5): standard knowledge, but not taken from a primary table. Measure it from the Muybridge walking plates (PD) and record the measurement as project-derived data.
- **Gallop intervals between the four footfalls**: Witte gives only the order. Measure them from the Muybridge gallop plates and the *Horse in Motion* cards.
- **Canter-to-gallop diagonal split** as a function of speed: one parametric asymmetric gait whose diagonal split grows with speed is a design assumption.
- **Walk and trot frequency equations**: only anchor points exist; fit lines yourself.
- **Transition speeds and Froude thresholds, strides per transition, deceleration rates**: no open numbers.
- **Flying lead change**: it happens in the suspension phase, and the hind limbs change with or before the fore limbs ([Wikipedia: Lead (leg)](https://en.wikipedia.org/wiki/Lead_(leg)) [S]). There is no timing data. A dressage claim that change strides are slower and shorter has no located original, so leave it out.
- **Breed top speeds** other than the Thoroughbred's ~17–18 m/s: not found.

## Joint ranges exist for three gaits; curve shape must be authored

| Joint (inner angle, deg) | Walk min / max (ROM) | Trot min / max (ROM) | Canter min / max (ROM) |
|---|---|---|---|
| Shoulder | 114 / 120 (5–6) | 114–115 / 120–121 (6) | 116–118 / 120–123 (4–5) |
| Elbow | 103–106 / 151–152 (46–48) | 102–104 / 149–150 (46–48) | 112–118 / 143–148 (29–31) |
| Carpus | 119–120 / 184–185 (64) | 109–110 / 183–184 (72–75) | 120–123 / 163–165 (42) |
| Fore fetlock | 167–168 / 228–232 (60–65) | 162–163 / 228–231 (66–68) | 157–161 / 201–204 (43–44) |
| Hip | 89 / 105–106 (16–17) | 90–93 / 106 (13–16) | 91–97 / 99–107 (9–10) |
| Stifle | 134–135 / 160–161 (26–27) | 125–127 / 151–152 (25–26) | 132 / 145–147 (14–15) |
| Hock | 129–130 / 165–166 (36) | 116–122 / 161–162 (40–44) | 131–133 / 158–159 (26–27) |
| Hind fetlock | 150 / 221–224 (71–73) | 148–150 / 226–230 (76–82) | 147–152 / 199–201 (49–52) |

Source for the table: Pizzi et al., 2D video at 240 fps, 35 Criollo horses, s.d. 3–16° ([SciELO](https://www.scielo.br/j/cr/a/78nBthf7XrxbTZFn6jjWJVt/?lang=en)). A fetlock value above 180° means hyperextension. The same paper gives **mid-stance fetlock sink** (fore 227–229 walk, 238–241 trot, 245–247 canter; hind 214–215, 233–237, 240–242) and **limb protraction and retraction**. Fore protraction is 16–17° at walk and trot and 23–29° at canter; fore retraction is 21–23° and 18–27°. Hind protraction is ~10–11° and 8–19°; hind retraction is ~30–31° and 30–36°.

The table has two flagged problems. **[C] The canter ranges are smaller than the trot ranges**, which is probably an artefact of camera placement and uncontrolled speed. The lead and trail canter columns are also mapped ambiguously in the HTML, so check the PDF before using lead and trail values separately. **[C] Fetlock range of motion disagrees across methods.** It is 60–68° in Pizzi's 2D data, 60.5° walk and 89.4° trot for the hind fetlock by IMU ([PMC9502055](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9502055/)), 50–56° in a 3D lower-limb study ([JEVS abstract](https://www.sciencedirect.com/science/article/abs/pii/S0737080606814760) [S]), and 16–28° in a markerless study that defines joints differently ([PMC12345546](https://pmc.ncbi.nlm.nih.gov/articles/PMC12345546)). Use one study per joint and don't mix them. The PMC9502055 stance maxima (fetlock 12.5° fore and 26.0° hind at walk) come from a snippet [S] and use that study's own zero, so they are not comparable with Pizzi's.

The energy split shapes how the limbs move. At trot the **fetlock absorbs about two-thirds of stance energy and the carpus does 74% of swing work** ([arXiv 1108.3980](https://arxiv.org/pdf/1108.3980)), so the fetlock carries the stance spring and the carpus carries the swing flexion. Anatomy adds three hard constraints. There is no clavicle, so the scapula needs its own rotation and translation. The stay apparatus locks the stifle, and the reciprocal apparatus couples hock flexion to stifle flexion ([WikiVet](https://en.wikivet.net/Stay_Apparatus_-_Horse_Anatomy); [Wikipedia](https://en.wikipedia.org/wiki/Stay_apparatus)). The passive stifle range in cadavers is 41.7–121.6° of extension (ROM 107.5 ± 7.2°), with 13° of external rotation coupled to flexion ([PubMed 36576802](https://pubmed.ncbi.nlm.nih.gov/36576802/)). In the forelimb, the shoulder joint itself moves only ~5–6° in 2D data. Most visible forelimb reach therefore comes from scapular rotation, which no table measures.

### Hoof path and body bob

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Body CoM vertical amplitude, trot | 53 ± 6 mm, 27% less than trunk markers (trunk ~73 mm [D]) | Buchner 2000 | [PubMed 11061959](https://pubmed.ncbi.nlm.nih.gov/11061959/) | [S] abstract only |
| Body CoM at walk | vertical, mediolateral and sagittal motion 43%, 65% and 65% smaller than the trunk's (no mm value) | same | [PubMed 11061959](https://pubmed.ncbi.nlm.nih.gov/11061959/) | [S] |
| CoM oscillations per stride | 2 at walk and trot, 1 at canter; highest in suspension, lowest mid-stance | Clayton | [Mechanics of Equine Locomotion (PDF)](https://www.quia.com/files/quia/users/medicinehawk/3307-Biomechanics/MECHANICS-OF-EQUINE-LOCOMOTION.pdf) | |
| Ballistic drop during gallop flight | ~18–22 mm from h = g t²/8, t = 0.12–0.135 s | from Witte's aerial times | [D] | |
| Fore hoof flight arc | main peak soon after lift-off, smaller second rise near maximum protraction | Clayton | [same PDF](https://www.quia.com/files/quia/users/medicinehawk/3307-Biomechanics/MECHANICS-OF-EQUINE-LOCOMOTION.pdf) | |
| Fore arc height, tölt | 163 ± 55 mm slower, 228 ± 60 mm faster | Icelandic | [Rumpler et al. 2010 EVJ](https://beva.onlinelibrary.wiley.com/doi/10.1111/j.2042-3306.2010.00231.x) | [S] abstract; tölt is not an MVP gait |

### Tune by eye or missing (limbs)

- Time-normalised joint curves, i.e. when each joint peaks within swing and stance. Only fetlock curves exist, as figures in PMC9502055, not as tables. Clayton's curves are paywalled. Author them against Muybridge frames, with Pizzi's ranges as clamps.
- Gallop joint angles: none are open. Extrapolate from canter.
- Coffin joint angles, scapular rotation on the thorax, and the hock:stifle coupling ratio.
- Walk and trot hoof arc heights in cm, breakover duration and landing pattern. [PMC12383219](https://pmc.ncbi.nlm.nih.gov/articles/PMC12383219/) probably has trot arc heights in its full text and is the next read.
- Canter and gallop CoM amplitude, and walk CoM amplitude in mm.

## Head, trunk, turning and slopes have partial numbers

### Head, neck, spine

| Constant | Walk / trot / canter | Source | Flag |
|---|---|---|---|
| Trunk-in-space pitch range | 6° / 2° / 8° | [Dunbar et al. 2008, PMC2768006](https://ncbi.nlm.nih.gov/pmc/articles/PMC2768006) | |
| Head-to-trunk pitch range | 11° / 6° / 11°; mean angle 66° / 54° / 53° | same | |
| Head-in-space pitch range | 9° / 5° / 10° | same | |
| Neck-to-trunk / head-to-neck range | 14° / 5° / 12°; 7° / 5° / 11° | same | |
| Poll vertical displacement | 12 / 9 / 23 cm | same | |
| Head pitch vs head bob at trot and canter | largely out of phase (gaze stabilisation) | same | |
| Thoracolumbar flexion-extension | ~4° walk → ~9° canter; pelvic pitch ~7° walk → 15–16° canter; lateral bending lowest at trot | [SLU, unridden horses on a circle](https://research.slu.se/en/publications/back-motion-in-unridden-horses-in-walk-trot-and-canter-on-a-circl/) | [S] abstract via search; page returned 403 |
| Walk, treadmill | flexion-extension ~7° caudal to T10; lateral bending up to 5.6° | [Faber 2000, PubMed 10772104](https://pubmed.ncbi.nlm.nih.gov/10772104/) | [S] abstract. [C] SLU gives ~4° at walk |
| Trot, treadmill | flexion-extension 2.8–4.9°; lateral 1.9–3.6° | [Faber 2001, PubMed 11341399](https://pubmed.ncbi.nlm.nih.gov/11341399/) | [S] abstract |
| Back flexion-extension by IMU | ~3.9° trot; 9.5–9.8° gallop on a large circle | [MDPI Sensors 23:9625](https://www.mdpi.com/1424-8220/23/24/9625) | the only gallop spine number |
| Whole back, straight-line trot | 5.42°; peak segment T12 4.28° | [PMC8213771](https://pmc.ncbi.nlm.nih.gov/articles/PMC8213771/) | |

The trunk-pitch values (Dunbar's 2° at trot) and the intersegmental back-bending values (3–5° at trot) measure different things: the whole trunk tilting in space versus the spine bending. They don't contradict each other, and the rig needs both. The trot is the stiff gait and the canter rocks. Head and neck carry most of the body's mass that isn't in the limbs (see the section on proportions), so this layer matters most for avoiding the "stiff head" failure that physics controllers show.

### Turning

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Grip-limited turning | v_max = √(μ g r), μ ≈ 0.6 (r = 0.96; mean error 4.7% at 3–12 m/s) | 17 polo horses | [Tan & Wilson 2011, PMC3107634](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107634) | |
| Radius threshold | r < 30 m friction-limited; r > 30 m limb-force-limited | polo and 168 racehorses | same | |
| Surface friction | 0.58 concrete brick, 0.68–0.69 rubber | prior measurements | same | maps onto the callback's surface type |
| Lean-in | up to 20° at trot; grows with speed and with smaller circles | citing Pfau 2012 | [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/) | [S] secondary citation; no table |
| Lean, physics | atan(v²/(g r)); 4 m/s on a 5 m radius → ~18° [D] | standard physics | — | consistent with "up to 20°" |
| Lean vs gait | trot vs canter had no significant effect | 20 horses, Brocklehurst 2013 | [MadBarn summary](https://madbarn.com/research/effect-of-turn-direction-on-body-lean-angle-in-the-horse-in-trot-and-canter) | [S] |
| Stride frequency, straight / 15 m / 10 m circle | walk 0.85 / 0.82 / 0.78 Hz; trot 1.43 / 1.34 / 1.35 Hz | preferred speeds, lunging | [PMC10181099](https://pmc.ncbi.nlm.nih.gov/articles/PMC10181099/) | |
| Inside vs outside fore stance | trot 10 m: 0.387 vs 0.343 s; walk 10 m: 0.859 vs 0.839 s; canter 0.21 vs 0.20 s | same | same | |

### Slopes

| Constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Gallop frequency, level vs ~10% incline | 2.01 → 2.08 Hz (9.5 m/s); 2.10 → 2.17 Hz (12.5 m/s) | 6 Thoroughbreds, 4,861 strides | [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) | |
| Gallop swing time, level vs incline | fore 351 → 336 ms, hind 347 → 332 ms (9.5 m/s) | same | same | |
| Gallop duty factor, level vs incline | fore 0.30 → 0.31, hind 0.31 → 0.32 (9.5 m/s); fore 0.26 → 0.28, hind 0.28 → 0.29 (12.5 m/s) | same | same | |
| Peak vertical force on incline | fore −11 to −12%, hind +6 to +7% | same | same | |
| Fore:hind impulse, trot | 57:43 level → 52:48 at 10% incline | Dutto 2004, 2.2–5.0 m/s | as cited by [Parsons 2008](https://journals.biologists.com/jeb/article/211/6/935/18075/High-speed-gallop-locomotion-in-the-Thoroughbred) | secondary citation |
| Trot on incline | duty factor unchanged, stride frequency lower | Dutto 2004 | [MadBarn summary](https://madbarn.com/research/ground-reaction-forces-in-horses-trotting-up-an-incline-and-on-the-level-over-a-range-of-speeds) | [S] [C] frequency goes down at trot but up at gallop |
| Canter at 10 m/s, grade −4 / 0 / +4 / +8% | stride 505 / 502 / 497 / 487 ms; hind swing 369 / 366 / 361 / 350 ms; hind duty factor 27.0 / 27.1 / 27.5 / 27.8% | 7 Thoroughbreds, treadmill | [Takahashi 2024, PMC11178216](https://pmc.ncbi.nlm.nih.gov/articles/PMC11178216) | |
| Walk and trot, −6% to +6% | longer, slower strides downhill | treadmill | [Comp. Exercise Physiology](https://resolve.cambridge.org/core/journals/comparative-exercise-physiology/article/heart-rate-net-transport-cost-and-stride-characteristics-of-horses-exercising-at-walk-and-trot-on-positive-and-negative-gradients/0273DEF4205DC44D688EC661ADD5C50A) | [S] abstract, direction only |
| Walk at 3.5% | no significant stride change | treadmill | [PubMed 8470471](https://www.ncbi.nlm.nih.gov/pubmed/8470471) | [S] |
| Trot at 6% | less fore fetlock extension, more hind load | Dutch Warmbloods | [MadBarn summary](https://madbarn.com/research/effects-of-treadmill-inclination-on-kinematics-of-the-trot-in-dutch-warmblood-horses) | [S] |

A working slope model follows from these rows. Per +10% grade at gallop and canter, raise stride frequency by ~3–4% and shorten swing by ~4%. Shift ~5 percentage points of load from the fore to the hind fetlocks, and reverse both downhill. At trot, leave frequency flat or lower it slightly, since the sources disagree on direction by gait.

### Tune by eye or missing (head, turning, slopes)

- Neck lateral sway per gait, and tail carriage per gait (raised at canter and gallop is common knowledge, not sourced).
- A measured lean angle against speed and radius; Pfau 2012 and Clayton & Sha 2006 are paywalled. Use the physics formula, capped at ~20°.
- Minimum turn radius per gait, including the walk pivot.
- Head and neck posture on slopes, grades above ~12%, and joint angles on declines.
- Which spine segments bend at canter and gallop. A search summary says the lumbosacral joint is far more mobile than T17–L1 [S], so concentrate it there.

## Rein-back and idles lean on ethology, not kinematics

**Rein-back has no numbers.** Sources agree on its form only: a symmetric two-beat diagonal gait with no suspension ([Taylor & Francis chapter](https://www.taylorfrancis.com/books/9780429190445/chapters/10.1201/b16104-13) [S]). It is performed significantly slower than the forward walk, with the same stance:swing ratio ([Eldridge et al., UCLan PDF](https://clok.uclan.ac.uk/id/eprint/56519/9/56519%20Eldridge%20et%20al.%20VOR.pdf)). Jobst et al. 2024 compared backward and forward walking and may hold stride numbers, but it was not read in full ([SLU PDF](https://pub.epsilon.slu.se/34854/1/jobst-i-d-et-al-20240827.pdf)). It is the next read before rein-back work starts. Until then, implement diagonal pairs in phase, duty factor above 0.5, and a speed tuned by eye. The note's guess of 0.3–0.6 m/s has no source.

| Idle constant | Value | Conditions | Source | Flag |
|---|---|---|---|---|
| Weight shifts | median 2/h (range 1–86) | 8 pain-free hospitalised horses | [Nowak et al. 2024, PMC11300370](https://pmc.ncbi.nlm.nih.gov/articles/PMC11300370/) | small n, stabled; the table has apparent typos |
| Time budget, same horses | feeding 48%, resting standing 17%, unstable resting 18%; bouts per hour: resting 4, unstable 9, feeding 5 | same | same | an "unstable resting" bout lasts > 5 s |
| Resting a hind leg | normal; prolonged favouring of one limb while alert suggests pain | ethogram | [PMC7931104](https://pmc.ncbi.nlm.nih.gov/articles/PMC7931104/table/animals-11-00580-t001) | |
| Grazing share of 24 h | 46–64% (11–15 h) | pasture | [PMC12345507](https://pmc.ncbi.nlm.nih.gov/articles/PMC12345507); [Penn State](https://extension.psu.edu/recognizing-a-healthy-horse) | |
| Bite rate | 57.9 → 37.4 bites/min, shortest → tallest sward | racehorses, harvested turf | [IGC 1993](https://uknowledge.uky.edu/igc/1993/session37/1) | |
| Chew rate | 84/min on pasture, 69/min on hay | EquiWatch | [Kentucky Equine Research](https://ker.com/?p=24304) | |
| Tail swish with insects | 29.4 ± 1.1/min; skin shivers 13.8 ± 0.6/min | 39 horses, Denmark | [Univ. of Copenhagen](https://animalethics.ku.dk/new-publications/2022/insect-repelling-behaviour-in-horses/) | press summary of the paper |
| Tail swish rises with insect numbers | — | Matherne 2018 | [JEB PDF](https://cob.silverchair.com/jeb/article-pdf/221/20/jeb178905/1904091/jeb178905.pdf) | [S] PDF returned 403 |
| Resting breathing | 8–12 ([TheHorse](https://thehorse.com/tools/normal-vital-signs/)), 8–14 ([UMN](https://extension.umn.edu/horse-health/basic-first-aid-your-horse-and-preparing-emergencies)), 10–24 ([Penn State](https://extension.psu.edu/recognizing-a-healthy-horse)) breaths/min | adults | — | [C] use the 8–16 overlap |
| Sleep | slow-wave sleep standing, REM only lying; ≥ ~30 min lying per day | — | [PMC8614510](https://pmc.ncbi.nlm.nih.gov/articles/PMC8614510); [Sci Am](https://www.scientificamerican.com/article/horses-stand-up-to-sleep-but-lie-down-perchance-to-dream/) | [C] sources disagree on whether REM needs lateral or also sternal lying; lying is out of scope anyway |
| Stay apparatus release | shift weight to the other hind, quadriceps lift the patella | anatomy | [Wikipedia](https://en.wikipedia.org/wiki/Stay_apparatus) | |

### Tune by eye or missing (idles, secondary motion)

- How often the resting hind leg is switched, and the left/right bias.
- Baseline rates of ear flicks, blinks and head shakes in a calm horse: none were found. EquiFACS coding is too labour-intensive for such baselines to exist ([arXiv 2505.03554](https://arxiv.org/html/2505.03554v1)).
- Grazing step rate and head-down angle; breathing after exercise and recovery time; nostril flare.
- Mane and tail hair lengths, dock length and caudal vertebra count.
- **All spring and Verlet chain parameters** (stiffness, damping, iterations) for mane, tail, muscle jiggle and breathing. No published values exist; these are tuned entirely by eye.

## Proportions and mass support one ratio table for every build

| Ratio to withers height (WH) [D] | Short-narrow (WH 137 cm) | Short-wide (141) | Tall-narrow (158) | Tall-wide (164) |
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

The ratios are computed from mean lengths in cm measured on 35 live horses ([Matsuura et al. 2008, PMC4019204](https://pmc.ncbi.nlm.nih.gov/articles/PMC4019204/)). The forelimb ratios barely move across sizes, which supports the parametric build: **humerus 0.19, radius 0.24, fore cannon 0.146, scapula 0.33, chest depth 0.48, body length 1.02–1.05 × WH**. **[C] Femur lengths conflict between studies.** Matsuura's palpated femur is 34–36 cm, while Crook's dissected femurs are 44–45 cm (Quarter Horse 1.50 m, 457 kg; Arab 1.47 m, 383 kg; [PMC2913009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2913009)). The two studies use different landmarks, and neither gives joint-centre-to-joint-centre lengths, which is what a rig needs.

Mass follows the same pattern. Healthy horses carry **60% of their weight on the forelimbs and 40% on the hind** ([Nowak 2024, citing Lawson 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC11300370/)), which puts the CoM at about 40% of the fore-to-hind hoof base, measured from the front [D]. Limb segment mass distribution does not change with size below 600 kg, and breed type has no detectable effect ([Nauwelaerts et al. 2011, J Anat](https://onlinelibrary.wiley.com/doi/10.1111/j.1469-7580.2011.01353.x)). So one table of mass fractions, scaled by total mass, serves every build up to 600 kg; draft horses above that are not covered. The fractions themselves are **[S] unverified**: about 7% of body mass per forelimb and 8% per hindlimb, with the thigh about 6.5%, came from a garbled search extraction. Buchner 1997 has the whole-body tensor tables, including head and neck, with errors of 8% on mass, 3% of segment length on CoM position and 17% on inertia, but it is paywalled ([PubMed 9165402](https://pubmed.ncbi.nlm.nih.gov/9165402)). A method for deriving inertia from a 3D mesh would let the library compute these values from its own reference mesh ([PMC8988050](https://pmc.ncbi.nlm.nih.gov/articles/PMC8988050)).

**Missing:** per-breed ratio tables (Brooks et al. 2010, 1,215 horses of 65 breeds, has a [PDF link](https://srvanderplas.github.io/stat-computing-r-python/data/bonus_horse_morphometric_dataset/Brooks_et_al-2010-Animal_Genetics.pdf) that has not been read), neck, head and back lengths as fractions of WH, head and neck mass fractions, typical mass by breed, and CoM height. Breed modifiers (Thoroughbred with longer distal limbs, draft with a deeper chest) are only directions, not numbers. The skeleton of ~50–70 bones (3–4 spine bones, 4–7 neck bones, a scapula free to slide, 5–10 tail bones, 6–12 mane chains) is a design proposal: no published game rig bone list was found.

## Muybridge is the only public-domain footage for the gaits

| Gait or action | PD/CC0 footage available | Where |
|---|---|---|
| Walk | yes: stills sequence; LoC scan 5137×4082; animated GIF | [Horses. Walking LCCN2008680823](https://commons.wikimedia.org/wiki/File:Horses._Walking_LCCN2008680823.jpg); plates 576–578 ([NGA 576](https://www.nga.gov/collection/art-object-page.166995.html)) |
| Trot | yes: LCCN2008680835/38/40/46–49, 5165×4115 | [Commons category](https://commons.wikimedia.org/wiki/Category:Horse_motion_studies_by_Eadweard_Muybridge) |
| Canter | yes: Wellcome "A cantering horse and rider" V0048752, "A horse cantering" (Public Domain Mark) | [Wellcome](https://wellcomecollection.org/works/fhcu8gze) |
| Gallop | yes: Wellcome plates L0038057–72, *Horse in Motion* (33 files), *Sallie Gardner*, Gallop8x.gif | [Commons category](https://commons.wikimedia.org/wiki/Category:Horse_motion_studies_by_Eadweard_Muybridge) |
| Walk → trot, trot → gallop | yes: LCCN2008681071/79, LCCN2008681084 | same |
| Turning | partial: circus horse "rears up, turns" | same |
| Rein-back | **none** | — |
| Resting hind leg, grazing, other idles | **none PD/CC0**. Grazing exists only as CC BY 2.0 ([Grazing Horses in California](https://commons.wikimedia.org/wiki/File:Grazing_Horses_in_California.webm)) | — |
| Any modern gait video | **only** a 12 s USFS corral clip, 1080p, PD | [Commons](https://commons.wikimedia.org/wiki/File:180515-FS-ColdCreekEmergencyHorseGather-001_(28303886228).webm) |

Licences were checked through the Commons API on 2026-12-17. Muybridge's sheets show 12–24 frames per stride against a calibrated grid, and some print the shutter interval (e.g. "0.45 Sekunden"). That makes them **measurable data, not just reference pictures**. Footfall intervals and limb angles read from them are PD-derived and can ship in the MIT repo. The side-by-side viewer has to play these frame sequences, not video. The full PD books are also available ([*Animals in Motion* 1899, IA](https://ia601401.us.archive.org/35/items/animalsmotion00muyb/animalsmotion00muyb.pdf); [*Descriptive Zoopraxography*, Gutenberg](https://gutenberg.org/cache/epub/40215/pg40215-images.html)), and LoC paper-print films such as Edison's 1897–98 horse films are PD in the USA ([LoC](https://www.loc.gov/item/98501032)). **[C] NGA's own image descriptions for plates 577 and 578 contradict their titles**, which say walking. Trust the titles, which match the 1887 prospectus ([Wellcome](https://wellcomecollection.org/works/syfdpqb2)). Keep CC BY-SA videos (Swiss national stud clips and others) out of the repo. CC BY clips can be linked, or kept local with attribution, for private comparison.

**Missing:** a full table mapping plates 563–657 to gaits (fetch the 1887 Lippincott *Prospectus and catalogue of plates*), a licence sweep of the remaining Commons video categories (it stopped on HTTP 429), and any PD footage of rein-back or idles. Those need the user's own filming, released as CC0, or a scope note that rein-back and idles are checked against literature descriptions only.

Two datasets from the earlier round still have licence questions. The **EquiMoves four-breed CSV** has 425 horses at walk and trot ([Mendeley](https://data.mendeley.com/datasets/c24tf9332k/3)); its licence was not confirmed. **Horsing Around** is reported as CC0 in one copy and CC BY 4.0 in another [C] ([ResearchGate](https://www.researchgate.net/publication/335978678_Horsing_Around-A_Dataset_Comprising_Horse_Movement)). Check both at the source before copying any file. PFERD stays private-check-only, as decided.

## Tooling is settled and permissively licensed

| Component | Choice and version | Licence | Status |
|---|---|---|---|
| Core | C, no dependencies; math hand-written | MIT (project) | — |
| Viewer windowing | SDL3: upstream 3.4.22 (2026-12-01); Arch `sdl3` 3.4.20 | Zlib | [release](https://github.com/libsdl-org/SDL/releases/tag/release-3.4.22); the GL attribute names were not re-read from the 3.4 wiki |
| GL loader | glad2-generated, GL 3.3 core | generated code PD/WTFPL/CC0 (Khronos specs Apache 2.0) | [glad README](https://github.com/Dav1dde/glad/blob/glad2/README.md) |
| glTF loading | cgltf (viewer and tools only) | MIT | [LICENSE](https://github.com/jkuhlmann/cgltf/blob/master/LICENSE) |
| Viewer math | cglm, optional | MIT | [LICENSE](https://github.com/recp/cglm/blob/master/LICENSE) |
| Skinning | linear blend skinning in the vertex shader, using JOINTS_0/WEIGHTS_0 and inverse bind matrices | — | standard |
| Godot adapter | godot-cpp GDExtension subclassing `SkeletonModifier3D` (4.3+), calling the C core in `_process_modification` and writing `set_bone_pose_rotation`/`_position` | godot-cpp MIT; Godot 4.7.2 (Arch) MIT | [Godot 4.7 C example](https://docs.godotengine.org/en/4.7/engine_details/engine_api/gdextension/gdextension_c_example.html); [SkeletonModifier3D design](https://godotengine.org/article/design-of-the-skeleton-modifier-3d/); the godot-cpp branch matching 4.7 is unchecked |
| Pure-C adapter alternative | `gdextension_interface.h` plus method-bind hashes from `extension_api.json` | MIT | works, but hashes must be maintained by hand for each version; the docs call it "not meant to be used directly" |
| Packaging | `.gdextension` with `compatibility_minimum`, `linux.debug.x86_64` / `linux.release.x86_64` keys | — | same docs page |
| Reference rig | Blender 5.3.0 run headless, `--background --factory-startup --python`, explicit vertex groups for deterministic output, glTF export | Blender GPL; the generated .glb is not GPL-encumbered | exporter parameter names were not checked against the 5.3 manual |
| Springs, damping, inertialization | Holden's Spring-It-On (exact damper, half-life spring, inertialization in C) | MIT; credit it in NOTICE | [repo](https://github.com/orangeduck/Spring-It-On) |
| Transition reference | Bollo, Inertialization, GDC **2018** (also SIGGRAPH 2017; it is not GDC 2016) | free talk and PDF | [SIGGRAPH PDF](https://history.siggraph.org/wp-content/uploads/2022/09/2017-Talks-Bollo_High-Performance-Animation-in-Gears-of-War-4.pdf) |
| Later physics layer | Stable PD (Tan, Liu & Turk 2011) | paper; reimplement from the paper | [preprint](https://www.cc.gatech.edu/~turk/my_papers/stable_pd.pdf) |

The half-life spring Holden publishes is y = 2·ln2/halflife. It integrates as x(dt) = e^(−y·dt)(j0 + j1·dt) + c, with j0 = x − c and j1 = v + y·j0 ([theorangeduck.com](https://theorangeduck.com/page/spring-roll-call)). It is frame-rate independent and costs a few flops per particle, so it covers foot-lock blend-out, mane and tail chains, and transition offsets. The leg solver design (analytic two-bone IK with hock tied to stifle, fetlock driven by load, a world-space hoof lock from touchdown to lift-off) is standard practice. No horse-specific open source for it was found, and the hock:stifle ratio has to be tuned.

**The budget is unmeasured.** No published benchmark exists for procedural IK plus spring chains on one character. An estimate of four two-bone IKs, ~60 bone transforms and ~40 spring particles comes to roughly 10⁴–10⁵ flops, or **0.01–0.05 ms on the i5-7400T (2.4 GHz)** [D]. That is an order of magnitude under 0.5 ms, with well under 1 MB of state. The real risk is the cost of Godot's `set_bone_pose_*` calls, which nobody has measured. Add a `bench` target to local CI from the first session, and measure the Godot path separately.

## Conclusion

The MVP's evidence base is uneven in a useful way. The parts the CI tests check (footfall order, duty factor and stride against speed) are the best-sourced parts. Every CI constant can cite a primary paper with a standard deviation, which sets the test tolerance. The weakly sourced parts (joint-curve shape, rein-back, idles and secondary motion) are judged by eye, against the viewer. The project should be honest that those parts are tuned rather than measured, and it can say so in its docs as a deliberate split between data-driven and artist-driven parameters.

The highest-value move the research reveals is not another literature search but **measuring the Muybridge plates**. They fill four of the biggest timing gaps at once: walk lateral phase, gallop footfall intervals, transition stride counts and swing-phase joint timing. They are public domain, so the measurements can ship as MIT data, and they are also the viewer's comparison footage. Only three reads are worth doing before the relevant feature lands: Jobst 2024 for rein-back, the Brooks 2010 PDF for breed ratios, and PMC12383219 for hoof arc heights. Rein-back and the idles will have no PD footage to compare against unless the user films a horse and releases the video as CC0. That is the one gap money and searching can't close.
