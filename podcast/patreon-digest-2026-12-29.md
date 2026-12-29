# THE TUESDAY REPORT — Patreon Digest
**Week of Dec 29, 2026 · Episode 11 companion**
*Brought to you by MarshinTechnologies — a private AI secretary on the computer you already own. Local. Private. Yours. marshintech.com*

Every patent we found this week, in plain English. Predictions are our opinion, clearly flagged, never stated as fact. Nearly everything below is a published application (a request that may never be granted); where a write-up gave a status we note it — "waiting for an examiner" means nobody has ruled yet. Details come from secondhand roundups (mainly Patentlyze's Dec 24 release of 421 patents) and company releases; we did not open USPTO records ourselves. **Research note:** a good week for application-level detail, thin for The Long Game (Abbott's Libre Duo is *planned* for a December U.S. launch; we couldn't confirm it's on shelves, and found no patent link) and thin on the two Sony items and the Brand Engagement Network grant (headline/press-release level only). Writers' guesses are marked as guesses.
🟢 = we think it ships · 🟡 = maybe / slow · 🔴 = drawer

---

## The full list

**Apple — earbuds that read silent speech** 🟡 *(Patent of the Week; application, pending)*
*Who:* Apple; inventors Daniel Kriger, Avishay Asulin, Yonatan Wexler, Yuval Kramer. *What:* "Distributed processing for determining subvocalization," US 2026/0415241 A1. Earbuds sense tiny facial-muscle movements when you mouth words silently, send the raw signal to a second device (case, other earbud or phone) that decodes it to text or speech, encrypts it and sends it to an authorized recipient; could use a language model and identity check. Filed Aug 16, 2026; published Dec 24; 20 claims; continuation of PCT/IB2025/061602 (Nov 2025). The roundup says Wexler co-founded Q.ai, which Apple bought in January 2026 (other outlets reported close to $2B; we did not verify). *Built before:* Meta's silent-speech glasses (Ep5) and OpenAI's silent-speech earbuds (Ep7). *Our call (opinion):* Maybe — eventually, probably as a small feature; accuracy per wearer is the roundup's main worry (it describes thousands of training examples plus a personal tuning session).

**Tesla — two self-driving computers, hardware handoff** 🟢 *(application, pending)*
*Who:* Tesla; ten inventors incl. Tsang-Yung Wu, Ohad Israel Benjamin. *What:* "Multiple Autonomous Compute Systems with Hardware Arbitration," US 2026/0413758 A1. Two computers run at once; a hardware circuit picks the one in control from health signals; if both fail, a saved pullover plan stops the car. Filed June 18, 2026 (provisional June 20, 2025); 20 claims. No product named (Cybercab/Robotaxi ties are the roundup's guess); the filing admits a bug could keep a computer from letting go. *Built before:* Tesla's earlier parallel-processor backup filings (reported by Teslarati; not this one). *Our call:* Ships — redundancy is standard in serious machines.

**Nvidia — video calls that send voice and redraw your face** 🟡 *(application, pending)*
*What:* "Synthesizing Video from Audio Using One or More Neural Networks," US 2026/0415204 A1. Sends mostly audio; the receiver draws a talking face from a reference photo, and a new photo goes out when your look changes too much. Settings can tone down anger or make a distracted speaker look attentive. Filed May 4, 2026; continuation of a May 2021 application; inventors Ming-Yu Liu, Ting-Chun Wang, Arun Mallya; 20 claims. *Built before:* Nvidia's 2020–21 Vid2Vid Cameo research (press coverage), which pitched ~10x less bandwidth. The roundup doesn't discuss consent. *Our call:* Maybe.

**Meta — home cameras that dispatch cleaning robots** 🟡 *(application, pending)*
*What:* "Systems for Controlling Autonomous Cleaning Devices via a Smart Home System," US 2026/0409478 A1. Cameras (maybe smart glasses) spot a spill or muddy footprints, pick a robot that can handle it, send it, and bring it home once clean; robots hold off if a person is cleaning. Filed June 23, 2026 (provisional Jan 13, 2026); inventors Andrew Garrod Bosworth, Joshua G.B. To; 20 claims. No robot maker or Meta product named; filing offers only a "general promise of user consent" (roundup). *Our call:* Maybe — you'd need cameras *and* robots.

**OpenAI — AI math done inside the memory** 🟡 *(application, pending)*
*What:* "Floating Point Multiplications," US 2026/0414432 A1. Multiplies inside the memory cells holding model weights to cut power spent moving data; supports 4-, 6- and 8-bit formats. Example: 32 inputs against a 32×32 grid of weights. Filed Aug 26, 2026; continuation of a Nov 2025 application; six inventors incl. Cagla Cakir, Burak Erbagci; 20 claims. No chip or date named. *Our call:* Maybe — and invisible if it ships.

**Boeing — drink cart that becomes a wheelchair** 🟡 *(application, pending)*
*What:* US 2026/0409875 A1. One frame: add the cart box and it's a galley cart; remove it and it's an onboard transfer chair; sized like a half-size cart; adjustable seat height and wheel spread. Filed Sep 1, 2026; continuation of an Aug 2024 application that the roundup says became US 12,788,646 on Nov 10, 2026; inventors Darren Carl McIntosh, Christopher B. Singleton; 20 claims. Would need safety approval and airline adoption. *Our call:* Maybe.

**Signify (Philips Hue) — ceiling light that replays a fall** 🟡 *(application, pending)*
*What:* US 2026/0409589 A1. A 64-zone distance sensor (no camera) records a fall and replays the head's path in a 3D room map, showing speed and distance to fixed objects, to help judge head-injury risk; ~20-second rolling record. Filed July 3, 2025 (PCT Dec 2023); inventors Jia Long Qiu, Ying Dong Wei, Gang Wang; 14 claims. Coarse resolution; the roundup says treat as one clue, not a diagnosis. *Our call:* Maybe — medical-sounding features ship slowly.

**GM — car that opens windows for a pet in danger** 🟢 *(application; roundup says "approved, patent expected soon" — unverified)*
*What:* "Cabin Temperature Hold Architecture," US 2026/0411055 A1. Detects a living thing in a hot or cold parked car, ranks severity, escalates from fan/heat to opening windows, doors or hatch. Filed June 24, 2025; inventors Justin Anthony Bunnell, Alexander K. Suttman, Matthew Edward Gilbert-Eyres; 19 claims. No models named; theft and rain risk not addressed (roundup). *Built before:* GM's self-evacuating battery-fire car (Ep10). *Our call:* Ships.

**Sony — digital poker face for online fighting games** 🟡 *(application; headline-level source only)*
*What:* Shows opponents a fake facial expression instead of your real one in online games. We couldn't open the article; details unverified. *Our call:* Maybe.

**Sony — farm software that dials in a crop's taste** 🔴 *(application; headline-level source only)*
*What:* Growing-bed sensors and controls that adjust conditions affecting flavor. Details unverified. *Our call:* Drawer-ish.

**Brand Engagement Network — AI-enabled services system** ⚪ *(granted, per company release)*
*What:* US 12,831,842, announced Dec 17. Company says it brings its portfolio to 31 issued U.S. patents and 21 pending applications. Release-level only; we can't tell what it does in detail. *Our call:* Can't tell.

**Abbott — Libre Duo 10 Day glucose + ketone sensor** 🟢 *(The Long Game; planned U.S. launch "later this year")*
FDA De Novo authorization Aug 25, 2026 after breakthrough designation; first system to meet both the iCGM and new iCGK standards; wears up to 10 days (84.1% of adult sensors lasted the full 10); ages 2+ with Type 1 or 2 diabetes, especially those at higher ketone risk. Planned compatibility with Beta Bionics' iLet and Sequel's twiist by end of 2026; Insulet, Tandem, MiniMed in 2027. A mid-Nov article said Abbott's site still said "coming soon"; we couldn't confirm it's on shelves. No patent link found. Abbott says Libre has been changing diabetes care for "more than 10 years" and serves 8 million+ people in 60+ countries. *Our call:* Ships — it's already authorized; coverage and price are the open questions.

---

## The Schematic, Decoded — Tesla's two-brain handoff

Think of a pilot and a co-pilot, with one rule: only one of them holds the controls at a time — and the rule is enforced by a physical lever, not by the two of them talking it over.

1. **Two brains drive at once.** Both computers see the road and both decide what to do. One is "in charge"; the other is shadowing it, ready to take over.
2. **A plain switch decides who's in charge.** Each computer sends a steady "I'm healthy" signal. A hardware circuit — not software — watches both and hands control to whichever one is okay. Doing it in hardware means a software bug can't argue its way into keeping the wheel. (The filing admits its own weak spot: a bug that keeps a computer from letting go.)
3. **If both fail, pull over.** A pre-saved pullover plan, or a fixed set of steps, brings the car to a safe stop.

Why care: if your car's computer fails, you want a second one to catch it without a pause. This is our everyday-analogy reading of a write-up, not a technical diagram.

---

## Ships-or-Drawer Scoreboard

| Week | Patent | Our call | Update |
|---|---|---|---|
| Ep1 | Microsoft — rent out your idle computer | 🟢 Ships | Published app Nov 5; no product plans disclosed |
| Ep1 | Jumptuit — AI health prediction | 🔴 Drawer (legal swamp) | Separate AI patent US 12,817,922 issued Dec 1 (company release); health call unchanged |
| Ep2 | Google — earbuds that remember the room | 🟡 Files & waits | No news |
| Ep2 | NVIDIA — mouse-movement anti-cheat | 🟢 Ships | No news |
| Ep2 | Samsung — ransomware-guard drive | 🟢 Ships | One roundup says approved pending final fee |
| Ep2 | Amex — kernel-level AI leash | 🟢 Ships | No news |
| Ep2 | Sony — automatic AI video edits | 🟡 Ships, slowly | No news |
| Ep2 | Cognizant — self-tuning AI (x3) | 🟡 Ships invisibly | No news |
| Ep2 | Wandercraft — exoskeletons | 🟢 Already shipping | No news |
| Ep3 | Google — glasses that remember | 🟢 Ships (simple version) | Google/Samsung glasses in pre-order; not confirmed to contain this patent |
| Ep3 | Apple — camera-on indicator glasses | 🟡 Ships if glasses ship | One Aug report: glasses ~WWDC 2027, camera decision pending |
| Ep3 | Oura — ring illness detection | 🟢 Already shipping | No news |
| Ep3 | Samsung — hold-the-line assistant | 🟢 Ships | No news |
| Ep3 | Waymo — falling-pedestrian detection | 🟢 Ships quietly | No news |
| Ep3 | Google — sponsored chatbot answers | 🟡 Ships | No news |
| Ep3 | Sony — scent-matching car | 🔴 Drawer | No news |
| Ep3 | Tesla — one-cable robot finger | 🟡 Ships as a part | No news |
| Ep3 | Qualcomm — Wi-Fi contact-tracing map | 🔴 Drawer | No news |
| Ep3 | Sony — controller-habit account matching | 🟢 Ships quietly | No news |
| Ep4 | NVIDIA — mood-reading games | 🟡 Split: behavior-only ships, face-and-pulse slow | No news |
| Ep4 | Samsung — Intelligent Eyewear | 🟢 Already shipping | On sale Dec 10 (US, S. Korea); some preorder estimates Dec 14+; from ~$395; display versions 2027 reported |
| Ep4 | Lumu — autonomous security response | 🟢 Already shipping | No news |
| Ep4 | XTEND — drone control, weak signal | 🟢 Ships | US 12,832,313 (door/window detection) announced to issue Dec 15 by the company; issuance not independently confirmed |
| Ep4 | Arrive AI — shared robot mailbox | 🟡 Slow | No news |
| Ep4 | Polar / Google wearable filings | 🟡 Incremental (titles only) | No news |
| Ep5 | Meta — silent-speech glasses | 🟡 Ships eventually, in pieces | OpenAI filed a cousin (earbuds) — see Ep7; Apple filed earbuds too (Ep11) |
| Ep5 | Apple — HomeView hub | 🟢 Already shipping | New (no patent found) |
| Ep5 | Apple — headset with external compute | 🟡 Maybe | No news |
| Ep5 | Oura — body-heat charging ring | 🔴 Drawer-ish | No news |
| Ep5 | Oura — sleep age score | 🟢 Ships | No news |
| Ep5 | Samsung — ring finger calibration | 🟢 Ships | No news |
| Ep5 | Amazfit — heart-rate jump detection | 🟢 Ships / already | No news |
| Ep5 | Samsung — watch sensors by display | 🟡 Could ship | No news |
| Ep6 | Apple — screen that tilts toward you | 🟡 Ships, simplified | New |
| Ep6 | Apple — cuff-lite blood pressure (US 12,796,943) | 🔴 Drawer-ish | New (granted Nov 17) |
| Ep6 | Garmin — solar cells between watch pixels | 🔴 Drawer-ish | New |
| Ep6 | Samsung — laser heart rate, motion-robust | 🟢 Ships | New |
| Ep6 | Whoop — effective age | 🟢 Ships | New |
| Ep6 | Oura — SpO2 calibration (US 12,796,975) | 🟢 Ships | Sibling grants: artificial arteries (Ep8), adjustable C-ring (Ep9) |
| Ep6 | Amazfit — fatigue score (US 12,788,294) | 🟢 Ships | New |
| Ep6 | Ultrahuman — tube ring, swappable sensor (US 12,788,323) | 🟡 Maybe | New application with the same title published Dec 3 (US 2026/0382062) |
| Ep6 | Polar — replaceable patch | 🟡 Can't tell | New |
| Ep7 | OpenAI — silent-speech earbuds | 🟡 Maybe, eventually | Apple filed a similar earbud application Dec 24 (Ep11); two-camera filing in Ep9 |
| Ep7 | Apple — under-display phone camera (continuation) | 🔴 Drawer-ish for now | New (family dates to 2011 per roundup) |
| Ep7 | Figure AI — wearable robot-training rig (US 2026/0364774) | 🟢 Ships, as an internal tool | New |
| Ep7 | Figure AI — home robot learns from operator pauses (US 2026/0373926) | 🟡 Maybe | New |
| Ep7 | Apple — multi-sensor watch side button (US 2026/0376843) | 🟡 Maybe | New |
| Ep7 | Google — laser-linked AI satellites | 🔴 Drawer | New |
| Ep7 | Samsung — smart rings as stylus | 🟡 Maybe | New |
| Ep7 | Microsoft — gunshot locator among echoes | 🟢 Ships quietly | New |
| Ep7 | IBM — robots rebuilt to fit the job (granted) | 🟢 Ships | New |
| Ep8 | Oura — artificial arteries for ring calibration (US 12,813,726, granted) | 🟢 Ships, quietly | Followed by adjustable C-ring grant (Ep9) |
| Ep8 | Google — heart sensor with built-in antenna (US 12,819,330, granted) | 🟢 Ships | New |
| Ep8 | Google — heart/breathing rate from camera imagery (US 2026/0372630) | 🟢 Ships as a phone feature | New |
| Ep8 | Oura — snoring & environment sound detection (US 2026/0372695) | 🟡 Maybe | New |
| Ep8 | Whoop — interactive physiological monitoring (US 12,809,893, granted) | 🟢 Ships | New |
| Ep8 | Garmin — adaptive biplanar watch antenna (US 12,819,343, granted) | 🟢 Ships | New |
| Ep8 | Samsung — wearable with elastic structure (US 2026/0376664/-665) | 🟡 Maybe | New |
| Ep8 | Solidion — silane-free silicon anode (number unverified) | 🟡 Maybe | New (company release Dec 7) |
| Ep9 | OpenAI — two-camera wearable (application) | 🟢 Ships, eventually | New |
| Ep9 | GM — anti-carjacking, drives to police (application; final rejection, response filed) | 🔴 Drawer (last step); 🟢 phone alert | New |
| Ep9 | Meta — audio-only memories glasses (application) | 🟢 Ships | New |
| Ep9 | Google — circle-in-air glasses search (application) | 🟢 Ships | New |
| Ep9 | Tesla — hidden track-mode rear wing (application) | 🟡 Maybe | New |
| Ep9 | Samsung — mood-matched AI video TV (application) | 🟢 Ships as a demo | New |
| Ep9 | Microsoft — draft scored on recipient acceptance (application) | 🟢 Ships | New |
| Ep9 | Apple — landmark-based navigation (application) | 🟢 Ships | New |
| Ep9 | Nintendo — Switch 2 / Switch dual cartridge (application) | 🟢 Ships | New |
| Ep9 | XTEND — opening detection and tracking (US 12,832,313, issuing Dec 15) | 🟢 Ships | New |
| Ep9 | Snap — hand-guidance glasses for visually impaired (application) | 🟡 Maybe | New |
| Ep9 | Oura — adjustable C-ring (US 12,821,455, granted Dec 8) | 🟡 Maybe | New |
| Ep9 | Snap — SPECS AR glasses ($2,195) | 🟢 Already shipping (preorders) | Snap newsroom: shipping began Dec 3; new online orders ship 2027 |
| Ep10 | GM — car drives itself away from battery fire (application; notice of allowance) | 🟡 Maybe: alert ships, self-evacuation slow | New |
| Ep10 | Apple — Vision Pro food nutrition score (application) | 🟡 Maybe | New |
| Ep10 | Snap — your face in video ads (application) | 🟡 Maybe | New |
| Ep10 | Honda — parked car judges nearby people (application; first rejection) | 🔴 Drawer | New |
| Ep10 | Ford — self-driving test drive + onboard LLM (application; notice of allowance) | 🔴 Drawer, for now | New |
| Ep10 | Sony — predictive controller button (application; first rejection) | 🟡 Maybe | New |
| Ep10 | Nvidia — live content-editing stream (application; notice of allowance) | 🟡 Maybe | New |
| Ep10 | Toyota — battery gas-release countdown (application) | 🟡 Maybe | New |
| Ep10 | Samsung — remove camera operator's voice (application) | 🟢 Ships | New |
| Ep10 | Toyota — LiDAR-visible black fabric (application) | 🔴 Drawer | New |
| Ep10 | Samsung — earbuds fix ambient music (application) | 🟡 Maybe | New |
| Ep10 | IBM — contrail-control diffuser (application; notice of allowance) | 🔴 Drawer-ish | New |
| Ep10 | Boeing — collision-course radar (application; final rejection) | 🟡 Maybe | New |
| Ep10 | Milwaukee — cordless line launcher (application) | 🟢 Ships | New |
| Ep10 | Microsoft — calls that redact sensitive talk (application; first rejection) | 🟡 Maybe | New |
| Ep10 | Palladyne AI — robot task planning (US 12,822,346, granted Dec 8) | 🟢 Ships | New |
| Ep10 | Nothing — Ear (note) + Essential, $199 (The Long Game; no patent link found) | 🟢 Already shipping | New |
| Ep11 | Apple — silent-speech earbuds (US 2026/0415241; application) | 🟡 Maybe, eventually | New |
| Ep11 | Tesla — twin self-driving computers, hardware handoff (US 2026/0413758; application) | 🟢 Ships | New |
| Ep11 | Nvidia — calls that redraw your face from audio (US 2026/0415204; application) | 🟡 Maybe | New |
| Ep11 | Meta — home cameras dispatch cleaning robots (US 2026/0409478; application) | 🟡 Maybe | New |
| Ep11 | OpenAI — in-memory AI math chip (US 2026/0414432; application) | 🟡 Maybe | New |
| Ep11 | Boeing — drink cart that becomes a wheelchair (US 2026/0409875; application) | 🟡 Maybe | New |
| Ep11 | Signify/Philips Hue — ceiling-light fall replay (US 2026/0409589; application) | 🟡 Maybe | New |
| Ep11 | GM — windows open for pets in hot cars (US 2026/0411055; "approved" per roundup, unverified) | 🟢 Ships | New |
| Ep11 | Sony — digital poker face for online games (application; headline only) | 🟡 Maybe | New |
| Ep11 | Sony — dial-in crop taste farm software (application; headline only) | 🔴 Drawer-ish | New |
| Ep11 | Brand Engagement Network — AI services system (US 12,831,842, granted per company) | ⚪ Can't tell | New |
| Ep11 | Abbott — Libre Duo glucose+ketone sensor (The Long Game; planned Dec launch, unconfirmed on shelves; no patent link found) | 🟢 Ships | New |

*Track us. Yell when we're wrong. That's the fun.*

**Sources:** Patentlyze, Dec 24, 2026 release and its per-patent write-ups (Apple, Tesla, Nvidia, Meta, OpenAI, Boeing, Signify/Philips Hue, GM; Sony items from headlines only); Abbott press release (Aug 25, 2026), Drug Delivery Business and a Nov 17 availability article (Libre Duo); Brand Engagement Network release (Dec 17); Snap newsroom (SPECS shipping); Wareable and others (Apple/Q.ai, as reported); NVIDIA blog and PetaPixel (Vid2Vid Cameo background); Teslarati (earlier Tesla backup-processor filings).
