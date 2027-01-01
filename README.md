> **Language / Resources:** **English** | [日本語 (Japanese)](./devlog_ja.md) | [Tripo API Generation Log (97 tasks)](./tripo-log.json) | [Audio Credits (CC0)](./audio-credits.md)

# Scrapping by — Daily Development Log (Dec 16, 2026 – Jan 1, 2027)
**Tripothon S1.5: Chapter Zero (Action & Adventure Track)**  
*15 active development days, built from scratch for the browser*

![Final title screen of Scrapping by — weathered MK-0 loader under a moonlit wasteland sky with the clean military stencil wordmark](./devlog_images/12_final_title_screen.jpg)

This is the day-by-day build log of **Scrapping by**. Nothing is smoothed over into a clean marketing timeline—every day records what we built, what broke in playtesting, what we threw out or rolled back, and why we changed course.

---

## 2026-12-16 — Day 1: Scope Pivot, First Vertical Slice & Compressing Tripo Meshes by 95.6%

- **Design Pivot**: Locked the core hook right away—instead of a standard arena mech shooter, every system orbits a **predatory 7-day debt cycle** (compounding interest, weekly living expenses, mech upkeep, and recurring cyberware maintenance).
- **Playable Loop on Day 1**: Built a complete end-to-end browser loop in Vanilla Three.js + TypeScript + Vite (Sector Map → Contract Board & 3-axis Negotiation → 3D Combat with FPS cockpit + sensor-gated TPS toggle → Salvage → Hangar / Market / Clinic / Debt Console) using procedural placeholder geometry and 0 KB synthesized Web Audio beeps so we could playtest immediately.
- **First Tripo 3D Pipeline Test & Compression Fix**: Generated our first two desert arena landmarks via the **Tripo API** (a cyberpunk relay tower and a derelict scrap mech wreck). Raw downloads totaled **26.6 MB**, which was far too heavy for a browser game. We wrote an automated GLB optimization script on the spot and crushed them down by **95.6% to 1.17 MB** (1024px color + 512px PBR textures) without losing silhouette readability.
- **First Playtest Fixes**: Even on Day 1, browser checks caught overlapping top-bar toasts, duplicate service buttons, bad TPS aim convergence, and recoil fighting the boost FOV—all fixed before wrapping the day.

![2026-12-16 — First two Tripo 3D arena landmarks tested for silhouette and 95.6% browser compression](./devlog_images/01_day1_tripo_landmarks.jpg)

---

## 2026-12-17 — Day 2: Scrapping Synth Beeps, Removing Arena Walls & Deformable Fluid Sand

Day 2 was our first major tear-down and rebuild after hands-on playtesting:

- **Threw Out Procedural Synth Audio**: The Day 1 Web Audio beeps felt thin and toy-like. We replaced all of them with **21 curated CC0 real-world recordings** (gunfire, explosions, metal hits, part breaks, quick-boost jet, hover thruster, radio squelch, and fading dead-carrier static) totaling just 176 KB.
- **Tore Down All Perimeter Walls**: Enclosing walls made high-speed jet boosters feel cramped. We expanded arenas to 240–280 m first, then **ripped out all four perimeter walls completely**, building a **600 m × 600 m open desert** with a real-time **granular-fluid sand dune heightfield** where rockets and explosions blast craters and surrounding dunes slump past their angle of repose—destroying physical cover mid-battle.
- **First 4 Tripo Multiview Hero Mechs**: Generated 4-view orthographic turnarounds for our first four playable frames and ran them through **Tripo `multiview_to_model`**, compressing each ~20 MB raw mesh down to **612–633 KB** with standardized weapon sockets and thruster jets.
- **Outlaw Route & Edge-Case Rollbacks**: Built the **Outlaw / Repo Squad** branch (refuse debt → fight the 3-mech squad to burn your ledger) and **Corporate Refinancing** (0% interest + 50% payroll deduction, or betray your corp to wipe debt). Code review caught **7 state-transition bugs** (late fees colliding with `debt_free`, pardons failing to cancel active hunter contracts, betrayal lockout softlocks inside shops), all patched the same day.
- **Playtest Control & Pacing Fixes**: Hands-on testing caught inverted mouse bindings (`LMB` and `RMB` were swapped—fixed to `LMB = Right Arm Primary`, `RMB = Left Arm Melee`), overly punishing tutorial damage (halved light fodder HP to 18–48 and tuned enemy damage down to forgiving starter levels), and clipped radio dialogue. Added hit/kill confirmation audio + X-markers, incoming missile proximity alerts, a forward lunge on the hydraulic claw, and **mid-prologue checkpoints** so dying to wingman Chapman wouldn't force a full restart.

---

## 2026-12-18 — Day 3: Scrapping the Open-Desert Prologue, Widening the Canyon & Falling Wrecks

- **Threw Away the Open-Desert Prologue**: Playtesting showed that dropping first-time players into a wide 600 m open desert left them wandering without direction and weakened the story arc with wingman **Chapman**. We scrapped the open-desert tutorial and rebuilt it as a **linear 3-sector canyon push** (`180 m × 720 m`) with destructible gate turrets and towering reactor facilities.
- **Immediate Width Rollback (180 m → 360 m)**: Playing the very first canyon build revealed that 180 m felt too narrow for lateral quick-boost dodging. That same evening, we **doubled the canyon width to 360 m**, staggered 9 cover dunes across the valley, and generated sculpted sandstone cliffs and rocks via **Tripo v2.5** (520 KB / 477 KB compressed) to line the canyon walls.
- **Combat & Immersion Upgrades**:
  - Added **falling wreck physics** so downed drones and mechs tumble under gravity, trail smoke, and detonate with secondary sand plumes on impact.
  - Upgraded the hydraulic claw into a true **3D-aim boost dash** (72 m/s along full yaw+pitch—allowing diagonal aerial lunges up at flying drones).
  - **Removed the `[P] IGNITE` cold-start HUD banner** because it broke immersion; players now actually listen to Chapman's radio cue to boot the reactor.
  - **Moved Chapman's betrayal turn earlier** (`Beat 25`) so combat erupts live while he delivers the rival corp's 3× pay offer, plus added mid-duel low-HP taunts (`<20% HP`) and dialogue-synced top-left drill checkboxes that check themselves off as you perform each move.
  - Replaced thin early gunfire/explosions with heavier remastered CC0 military ordnance and added manual reload audio.

![2026-12-18 — Early FPS cockpit and widened 360 m sandstone canyon combat prototype](./devlog_images/02_day3_early_canyon_fps.jpg)

---

## 2026-12-19 — Day 4: Killing the Flat 2D Hub, Fixing Muffled Audio & Filming 50 Weapon Previews

Day 4 was a massive overhaul of presentation, feel, and content:

- **Replacing the Flat 2D Sector Map & Hangar**: Our early hub was functional but visually bare—a flat 2D node diagram of 5 circles on a dark canvas:

![2026-12-19 — Early 2D flat sector map prototype before the 3D holographic rebuild](./devlog_images/03_day4_early_2d_map.jpg)

  We tore it out and built two live 3D stages: a **3D Hangar turntable** showing your actual mech and mounted weapons, and a **3D Holographic Sector Map** expanded to 6 factions and 10 desert nodes.
- **Audio, AI & Script Rollbacks**:
  - Our heavy-ordnance SFX pass from Day 3 sounded muffled in combat, so we **redid the mix** with unmuffled deep-bass CC0 samples and added near-miss bullet whiz flybys.
  - Enemy AI aim felt unnaturally robotic and instant; we added a **0.2-second human-like tracking delay** and lowered aim snap.
  - We had previously trimmed Chapman's pre-betrayal line `Beat 21` for brevity, realized the turn felt too abrupt without it, and **restored Beat 21**, re-tuned his betrayal HP to 50% of 2× max armor (25% low-HP taunt threshold), and moved his IFF flip to trigger **mid-sentence** while reading.
  - Removed the penalty for backing out of the Contract Board without accepting a job, and fixed a harsh starter economy by separating high-price legitimate shops from cheaper Black Market gear.
- **50 Weapons & Live In-Engine Firing-Range Videos**: Expanded the roster to 27 frames (with frame traits) and **50 weapons** (bloom cluster missiles, stingers, 16-pod barrages, hand missiles, sidearms) with armor penetration and structure damage. Instead of writing long text descriptions, we filmed **30 fps in-engine FPS firing-range footage** for every weapon and paired it with live trajectory diagrams inside `?` hover tooltips.

---

## 2026-12-20 — Day 5: Fixing Cramped Negotiation, 100k Debt Pressure & Day-7 Foreclosure Climax

- **Moving Negotiation Out of the Cramped Sidebar**: Putting negotiation sliders inside the Sector Map's right panel felt squeezed and confusing. We **pulled them back out into a dedicated Negotiation & Launch screen**, rebalanced negotiation points to scale smoothly from `1 pt` at Rank 0 upward, and upgraded repair coverage to **5 steps (up to 100%) covering both armor repair and ammo**.
- **Raising Economic Stakes**: Early playtests felt too comfortable financially. We raised starting debt to **100,000 CR**, pushed all 27 mech frames to `30,000–140,000 CR`, and wired the **Day-7 Foreclosure Climax** (refusing payment forces a 3-mech Repo Squad showdown; surviving or paying triggers the Chapter Zero milestone celebration).
- **8 New Tripo v2.5 Facility & Hero GLBs + Dusk Shader VFX**: Logged our next wave of Tripo v2.5 models (reaching 23 total generations), added custom GLSL plasma/beam shaders and GPU ribbon particles, and rebuilt arenas with an ochre dusk sky, drifting dust motes, and crater scorch rims.
- **Desktop Local Server Streaming Fix**: Discovered that our local playtest launcher broke WebM weapon preview videos because it lacked HTTP `206 Partial Content` Range support—patched the server immediately so all 50 videos streamed cleanly.

---

## 2026-12-21 — Day 6: Building the 3D Cyberware Clinic, Workshop Ambience & Forced Ambushes

- **Rebuilding the Clinic in 3D**: Replaced the text-only cyberware upgrade menu with a **3D surgical bay** powered by a **Tripo v2.5 patient model and operating chair**. Getting the **first-person surgery sequence** (staring up into the operating lamp while implants lock in) right took several failed iterations—early cameras clipped the chair frame, diffuse lighting washed out the body normals, and the cyborg mesh overlay needed careful UV and normal-map debugging:

![2026-12-21 — Early 3D Cyber-Clinic camera framing and first-person operating lamp tests](./devlog_images/04_day6_clinic_wip.jpg)

  Once calibrated, each installed slot visibly transforms the patient's body on the operating chair:

![Final 3D Cyber-Clinic — per-slot cybernetic upgrades with live body transformation](./devlog_images/08_final_clinic_3d.jpg)

- **Workshop Audio & Volume Mixer**: Added looping CC0 hangar industrial ambience with randomized drill/clang/crane accents, a 3-channel volume mixer (`Master / BGM / SE`), and a boot-screen `EN / 日本語 / 中文` language gate.
- **Transit Danger & Weapon Telemetry**: Upgraded highway travel ambushes from simple passive HP chip damage into **forced live multi-mech combat sorties**, and added per-weapon damage/hit telemetry to the Debrief screen.

---

## 2026-12-23 — Day 8: First Full 27-Mech Tripo v2.5 Pass, 10 Megastructure Arenas & 50 Re-Filmed Previews

*(Skipped Dec 22 for rest/planning.)*

- **Full 27/27 Mech Roster (First Pass)**: Scaled from our initial hero set to **all 27 playable mech hulls** (first full pass generated via Tripo v2.5), paired with vertex-shader mech locomotion, baked PBR normal maps, and multi-layer dusk atmosphere VFX.
- **10 Megastructure Arenas & Reflective Hangar**: Built out 10 distinct desert and industrial combat arenas, upgraded the FPS cockpit interior, and gave the 3D Hangar a reflective industrial floor and gantry lighting.
- **Re-Filming All 50 Previews**: Because the new lighting, shaders, and weapon models made the Day 4 preview clips look outdated, we **re-filmed all 50 weapon firing-range previews** so tooltips matched the live combat look.

---

## 2026-12-25 — Day 10: Tripo H3.5 Pilot Prototypes, Crimson Iris II Generation & Trailer Asset Direction

*(Skipped Dec 24.)*

- **Tripo H3.5 Pilot Prototypes & Hero Crimson Mech (Logged in `tripo-log.json`)**: Generated **4 promotional pilot prototypes** (`promo_pilot_v1`, `promo_pilot_v2`, `promo_pilot_v2_rigged`, `promo_pilot_head_v3`) and **2 extreme-detail hero renders of the rival red mech (`Crimson Iris II` — `hero_crimson_v1_extreme` & `hero_crimson_v2_extreme`)** via the **Tripo H3.5 API** (all 6 real API runs recorded in `tripo-log.json`).
- **Choosing the Right Tool for Rin (Dec 25–30)**: After evaluating the Tripo H3.5 pilot prototypes, we saw that our rival ace pilot **Rin** needed tight facial shape-key acting (`Tease`, `Grin`, `OpenSmile`), crisp lip-sync, and bone-driven jacket/pose control for the *Beyond Chapter Zero* trailer. From **December 25 through December 30**, we built Rin's final model in **Blender 5.3 + Sculta / procedural scripts** and finalized the **Tripo H3.5-generated Crimson Iris II** mech alongside her—while keeping all trailer R&D files outside the game's `dist/` payload to keep browser downloads lean.
- **Preparing the Full Roster Upgrade**: Impressed by Tripo H3.5's crisp hard-surface edge definition on `Crimson Iris II`, we locked the plan to rebuild all 27 playable game mechs in Tripo H3.5 the next day.

---

## 2026-12-26 — Day 11: Redoing All 27 Mechs in Tripo H3.5 & Auditing 71 Bespoke SFX

- **Full 27-Mech Roster Rebuild**: Even though all 27 hulls were already playable from Dec 23, inspecting them under the reflective hangar lights showed softer details than we wanted. Instead of tweaking a few frames, we **rebuilt all 27 playable mechs from scratch**—reviewing 162 isolated 4-view concept turnarounds (6 per chassis across agile high-speed vs. heavy walking-tank silhouettes) and generating the entire final roster via **Tripo H3.5 (`multiview_to_model`)**, then re-rendering all 27 hangar portraits:

![2026-12-26 — 4-view turnaround sheets across Tiers 1–4 for the full Tripo H3.5 mech rebuild](./devlog_images/05_day10_multiview_4tier.jpg)

![Final 3D Hangar — Tripo H3.5 chassis with modular weapon, leg, and sensor callouts](./devlog_images/07_final_hangar_3d.jpg)

- **71-SFX Audition & Chainsaw Stacking Bug Fix**: Built a local SFX audition studio with 710 candidates synced to 70 in-game WebM clips and **replaced 71 combat and weapon sound effects**. Fixed a nasty bug where rapid-firing chainsaws stacked multiple audio voices and clipped horribly—split chainsaws into a single non-stacking engine bed plus gated tier-specific cut samples, and added dedicated `forward_boost_charge` and `forward_boost_cruise` layers.

---

## 2026-12-27 — Day 12: Melee Cadence, Post-Tutorial Field Guide & F9 Live Balance Tuner

- **Playtest Fixes**: Tuned melee swing cooldowns and AI close-quarters spacing so melee enemies neither stun-locked nor whiffed endlessly; buffed the `M12 Flechette` shotgun's effective range to `220 m` after playtesting showed it fell off too early; added a **Buyable-Only filter** to Market Buy so broke pilots stopped clicking unaffordable gear.
- **Animated Field Guide & Dev Balance Tuner**: Built an interactive animated Field Guide explaining debt, billing, travel/escort, negotiation, corporate contracts, and mech building, plus a dev-only **`F9` Live Balance Tuner** (tree-shaken completely out of submission builds) so we could tune weapon/frame/economy numbers live during playtests without restarting.

---

## 2026-12-28 — Day 13: Anti-Softlock Insurance, Shootable Missiles, Radar Charts & 7-Day Strip

- **Fixing Early-Run Softlocks**: Full playthroughs revealed that losing your very first mission could trap a new player in an unrecoverable debt spiral. We added a once-per-run **predatory "first-defeat insurance"** (keeps your gear intact, pays half on defeat, and sends a darkly comedic fine-print contract email), switched to 0-day auto-repair, and imposed a 30% mobility penalty when launching overweight.
- **Combat Counterplay**: Made incoming enemy missiles **shootable out of mid-air**, added the **FLK-40 airburst flak cannon**, and upgraded the Joint Debt Raid with **30-second allied reinforcements** (plus a secret solo-clear bonus, radio line, and mail branch if you wipe the enemies before backup arrives).
- **UI Overhaul**: Replaced dense text stat blocks with a **6-axis Frame Radar Chart**, a baseline-aligned **Weapon Comparison Sheet**, inline Buy buttons, and an animated **7-day billing week strip** in the top bar (highlighting Day 7 in crimson).

---

## 2026-12-29 — Day 14: 3D Tripo Radio Portraits, Cutting Market Bloat & 6 Sensors

- **3D CRT Radio Portraits**: Generated a 3-view character turnaround and converted it into a 3D bust via **Tripo H3.5**, wired into a reusable low-res CRT radio renderer synced to Chapman's transmissions.
- **Cutting Market Bloat (78 → 30 Items)**: Large city markets had grown to 78 simultaneous items—way too noisy to browse. We cut major hubs down to a curated **30-item daily rotating shelf** with randomized **Featured High-Tier Specials**.
- **6 Sensors, Lock-On Grace & Map Unification**: Expanded sensors into **6 distinct FPS & TPS pods**, added **lock-on hold grace timers** so players can lock a target and loft curved missiles over desert ridges, added Play/Pause + seekbars to every Field Guide animation, and unified node/faction naming across the 11-hub 3D holographic map:

![2026-12-29 — Polished 11-node 3D holographic sector map and 7-day billing strip](./devlog_images/06_final_holo_map.jpg)

---

## 2026-12-30 — Day 15: Rebrand to *Scrapping by*, Massive Playtest Rebalance & Title Rewind Rebuild

Day 15 was our marathon playtest-and-polish sprint, touching almost every corner of the game:

- **Rebrand & Hybrid Starter Loader**: Officially renamed the project to **Scrapping by**. Playtesting made it obvious that our starter `MK-0 Scrap Loader` looked rougher up close than higher-tier hulls. We weighed re-sculpting all 27 mechs again, then made the disciplined call to run a **Tripo H3.5 + Sculta hybrid pass** specifically on the starter loader every player spends their opening hour inside, and added armed weapons to briefing portraits (which had looked silly holding nothing).
- **Fixing Onboarding Overload & Missed `Q / E` Controls**:
  - Testers felt spammed by early tutorials, yet some still never noticed `Q / E` shoulder weapons. We **scrapped redundant tutorial animations**, moved surgery tips into the Clinic, moved retreat tips to the first highway ambush, delayed combat tips until Day 4+, and added an automatic **20-second center-screen `Q / E` reminder** if a player fires their shoulder weapon ≤1 time after ignition.
  - Added a friendly Day-0 advice email recommending 1v1 starter contracts (with red highlights on key warnings across all emails) and added `L / M / H` weight-class tags to enemy mech icons.
- **Fixing Broken Mid-to-Late Economy**:
  - Signing with a megacorp had accidentally spiked mission payouts too high, while weapons topped out at 30,000 CR and left money pointless. We rescaled top buyable frames to **~300,000 CR** and top weapons to **~100,000 CR**, raised high-tier HP (+15%/tier) and repair costs, boosted corporate weekly stipends **10×** with **100% payroll debt deduction**, capped renown farming on low-level missions, and added **mandatory Day-3 & Day-6 corporate directives** (ignoring them costs −20 standing; going negative terminates your contract) plus a dedicated Corporate Contract & Loaner status screen.
  - Added **27 unique frame-paired leg units** with carry-load bonuses (nerfing base hull load by 10% to make leg choice matter), **high-EN endgame weapons** (railgun, pulse rifle, laser AR/shotgun), **tiered shoulder heatsinks**, one-click hangar equip with `E` badges, 3-choice post-buy equip dialogs, and duplicate-purchase lockouts sorted to the bottom.
- **Combat Feel & Camera Fixes**:
  - Reworked **Convoy Raid** into a 10–15 unit convoy strike (armored 6×6 trucks, vehicles, choppers) clearable by wiping the convoy even while dodging escorts.
  - Added a **30-second retreat lock** with live countdown and an automatic **all-weapons-destroyed pause prompt** letting disarmed pilots choose to retreat or press on.
  - **Halved Forward Boost charge (`1.5 s → 0.75 s`) and brake (`0.8 s → 0.4 s`)** because the original windup felt too sluggish.
  - **Re-centered the TPS camera** (`BOOM_RIGHT = 0`) and pulled it higher and farther back (`16.5 m back, 4.6 m up`) so the player mech no longer obscured the crosshairs during heavy missile volleys:

![2026-12-30 — Re-centered elevated TPS chase camera during a sunset convoy raid](./devlog_images/09_final_combat_tps.jpg)

- **Title Screen Rebuild (380k-Tri Hero + 3-Second Time Rewind)**: Replaced the plain boot screen with a moonlit wasteland holding a **scorched, sparking, one-armed MK-0 loader** and borderless white text menu. When the first 3D title pass looked too simple up close, we rebuilt the title-only loader as a **~380k-triangle procedural hero mesh** with a recessed 3D cockpit interior and filmic HDR bloom—and built a **3-second time-rewind sequence** where clicking `NEW RUN` / `CONTINUE` reverses the sparks, snaps the severed arm back into its socket, heals the cracked glass, and dives into the glowing cockpit:

![2026-12-30 — 8-frame breakdown of the 380k-tri photorealistic MK-0 loader and 3-second rewind cockpit dive](./devlog_images/10_day15_title_rewind.jpg)

- **Radio Etiquette & Callsign Lock**: Changed default pilot callsign to **`Mutt`** (`Mutt` / `マット` / `野狗`), fixed Chapman's opening radio hail to proper receiver-first military protocol, and added heavy interference collapsing into full snow static on his dying line.
- **Finalizing Crimson Iris II & Rin for the *Beyond Chapter Zero* Trailer (Dec 25–30)**: Wrapped up the final versions of both the **Tripo H3.5-generated red rival mech (`Crimson Iris II`)** and **rival ace pilot `Rin`** (rigged with facial shape keys, lip movement, and bone-driven costume animation in Blender 5.3), staging cockpit radio-hijack cuts and canyon standoffs against our MK-0 scrap loader for the trailer's clearly labeled `CONCEPT — BEYOND CHAPTER ZERO` sequence:

![Rin's rig — mesh, bones and facial shape keys in Blender](./devlog_images/13_trailer_rin_wip_1.jpg)

![From acting preview to final render — poses and lip movement first, then cockpit lighting and depth of field](./devlog_images/13_trailer_rin_wip_2.jpg)

![Cockpit cutaway — the radio camera that Rin hijacks, its view, and the final trailer frame](./devlog_images/13_trailer_rin_wip_3.jpg)

![Canyon layout — Crimson Iris II, the MK-0 loader and the shot camera, with the final composite](./devlog_images/13_trailer_rin_wip_4.jpg)

---

## 2026-12-31 — Day 16 (Submission Eve): 10-Logo Shootout, Last-Minute BGM, the 23:00 Audio Bug & In-Game Trailer

Even on the final day before submission opened at 01:00 JST, four major rescues landed:

- **10-Logo Shootout & Outer Noise Cleanup**: Mocked up **10 distinct offline-ready title logo designs** side by side over the live title screen and picked **#01 (Military Stencil)**. Zooming in revealed distracting white overspray speckle outside the letter edges against the night sky, so we removed both the `#tl-mist` overspray layer and rough `#tl-edge` displacement filter while keeping the internal weathered paint mask—leaving a razor-clean silhouette.

![2026-12-31 — 10 title logo proposals compared directly over the live title screen](./devlog_images/11_day15_logo_10_concepts.jpg)

- **Catching Missing BGM & Fixing Title Startup Latency**: While planning the trailer, we realized the game had 70+ SFX and hangar ambience—but **zero BGM**! We generated 9 tracks via **ACE Music 1.5**, built a dev-only `F8` in-game audition drawer (completely excluded from the submission ZIP), and locked **4 final tracks** (`title`, `hub`, `combat`, and `boss` for Chapman, Repo Squad, Debt Raid, mandates, betrayals, and ace hunts).
  - For **Chapman's betrayal**, we scripted the combat BGM to **fade out over 1.8 s to total silence at the post-fodder checkpoint**, preloading `boss.mp3` in the background so it slams in (`0.25 s` rise) the exact millisecond his IFF flips crimson.
  - Real-device testing revealed the **Title BGM sounded quieter and started noticeably late** compared to other scenes. Waveform analysis caught **0.48 seconds of dead silence** at the head of `title.mp3`, plus audio waited for a click before even starting to download. We trimmed the 0.48 s silence, raised title gain (`0.44 → 0.68`), shortened fade-in (`0.75 s → 0.18 s`), and added eager background preloading.
- **The 23:00 Emergency SFX Bug Fix**: Just two hours before submission opened, during final video review, we discovered that **`hover_jet.mp3` and `forward_boost_cruise.mp3` only played for 0.17 seconds and were `-91 dB` dead silence for the remaining 1.9 seconds of the loop!** An emergency waveform audit across all 70+ SFX confirmed only those two files had corrupted during our Dec 25 MP3 conversion. We re-encoded both cleanly from the original lossless master WAVs (verifying uniform `-14` to `-15.9 dB` loudness across every slice)—and caught a hidden trap in `audio.ts` where `forward_boost_cruise` had been boosted `4×` to compensate for the broken file, normalizing it back to `0.68` before it could blow out players' speakers.
- **Embedding the Compact Trailer Inside Chapter Zero**: Once the 62-second *Beyond Chapter Zero* trailer locked, we encoded a compact **11.5 MB (1280×720 / 30 fps / `+faststart`)** web cut and added a **`WATCH TRAILER`** theater modal right inside the Chapter Zero completion screen (fading out hub BGM while open, zero impact on initial load). Packaged the final clean browser ZIP at **45.0 MB** (`0` dev chunks, `0` dev strings) and smoke-tested it in Headless Edge under itch.io subpath routing with `0` console errors and `0` 404s.

---

## 2027-01-01 — Day 17 (Submission Day): Final Playtest Polish & Fixing UX Contradictions

Even after the submission window opened at 01:00 JST, full start-to-finish playtesting turned up five real gameplay and UI rough edges that were worth fixing immediately before upload:

- **Smarter, Quieter Missile Threat Alarms**: Playtesting caught two issues with `alert_threat`—it was far too loud during sustained firefights, and it kept blaring until a missile despawned even after you dodged it or when an unguided/off-angle shot posed zero danger. We tightened `incomingMissiles()` to trigger **only on hostile locked-on homing missiles actively closing toward the player** (within a ~70° approach cone or climbing in a locked launch loft), and brought the alarm gain down to a balanced level (`0.70 → 0.35`).
- **Cyberware Upkeep Rebalance**: Weekly maintenance on cyberware felt too light relative to the power spike it gave. We raised recurring upkeep across both **Tier 1 (`750–950 CR/wk`)** and **Mk.II (`2,600–3,500 CR/wk`)** implants so every surgery genuinely raises next week's bill.
- **Clearer Disarmed Warning & Faster Retreat Threshold**: Losing every weapon before the emergency retreat window opened previously showed a cryptic `SURVIVE 9s` countdown under the same generic message as an already-open retreat. We lowered the retreat lock from **`30 s → 20 s`** and split the disarmed prompt into two context-aware explanations (hold out until extraction opens vs. abort immediately) across EN / JA / ZH.
- **Contract Board Enemy Roster Label**: Added a clean localized **`ENEMY INFO`** (`出現する敵` / `敌军情报`) header directly above the enemy mech icons on the contract card so new players can tell at a glance what targets await them in the sortie.
- **Fixing the Overweight Launch Contradiction**: The tooltip explained that exceeding max load applies a **`−30%` penalty to mobility, EN cap, and heat cap**—yet `launchError()` and `prepError()` still hard-blocked launching at all! We removed the hard block so overweight rigs can deploy freely, replacing it with an amber **`OVERWEIGHT −30%`** warning chip (with hover details) beside the Launch button and matching warning copy in the Hangar. Re-verified across `npm run typecheck`, **549 unit/UI tests**, and a fresh clean production ZIP (`45.05 MB`, `0` dev chunks, `0` dev strings).

---

## Tools, Credits & AI Disclosure

Built as a brand-new project from **December 16, 2026 to January 1, 2027**:
- **Tripo 3D (`tripo-log.json`, 97 logged API generations)**: **Tripo H3.5** (`multiview_to_model` for all 27 playable mechs and 3D CRT radio portraits) and **Tripo v2.5** (arena landmarks, sandstone canyon cliffs, 3D cyber-clinic patient & operating chair), combined with procedural Three.js hard-surface geometry and automated browser GLB compression.
- **Engine**: Vanilla **Three.js + TypeScript + Vite** (runs natively in desktop browsers; no heavy third-party engine runtime).
- **Sound Effects (`audio-credits.md`)**: Curated and mastered **CC0 1.0 Public Domain** recordings.
- **Music (BGM)**: 4 scene tracks generated with **ACE Music 1.5**, edited and normalized for seamless looping and scripted cues.
- **Concept Art & Trailer**: AI-assisted 4-view concept turnarounds fed the Tripo H3.5 multiview pipeline; the *Beyond Chapter Zero* trailer explicitly separates real gameplay (`ACTUAL GAMEPLAY`) from future concept/AI-assisted footage (`CONCEPT — BEYOND CHAPTER ZERO`).
- **Workflow**: AI-assisted engineering, art direction, and EN/JA/ZH localization driven by continuous hands-on playtesting and daily iteration.
