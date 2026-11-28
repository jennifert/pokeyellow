# Soul Yellow project plan

Updated: November 27, 2026

## Scope and evidence

This plan consolidates the accessible Soul Yellow chats, the current README, the local `soul-yellow` source, and [playthrough issue #1 and its comments](https://github.com/jennifert/pokeyellow/issues/1). It distinguishes implemented code from verified gameplay, and firm requests from ideas still being considered.

Chat coverage: all turns exposed for **Clarify Oak’s Pikachu dialogue**, **Run pret programs on Windows 11**, **Add Nuzzle move**, **Check computer settings**, **Summarize Soul Yellow chat plans**, and **Track Pokémon Teams**. The earlier planning chat was interrupted before producing a final plan. Some ChatGPT assistant messages are exposed only as content references. The app lists at most 50 recent chats and provides no older-page cursor for that list, so this is not a verified review of every historical project chat. Older decisions preserved in the README are included below; undiscovered chats may contain additional details.

The October 26 user-supplied **Notes Consolidation & Decision Log (v1/v2 Scoped)** supplies additional decisions from the older notes. Its resolved positions supersede earlier tentative wording below. These are design decisions, not evidence of implemented code. The ordering after the explicitly agreed immediate priorities remains a recommended implementation sequence. A future in-game post-game feature is not automatically a post-release feature.

## Release scope and settled decisions

**v1:** stable core progression through the Champion, verified one-save 151 access, and no unresolved progression/save/capture blockers, with the following planned systems included:

- Modern battle/status rules, wake-turn action, and Hyper Beam recharge after a KO.
- Dark and Steel use physical damage; Fairy uses special damage. Keep type-based damage categories for v1.
- The move rework, Nuzzle, full 151 learnset audit, and fishing-rod overhaul.
- Third Eevee access, both fossils, both Dojo Pokémon, and the Mew truck event.
- Caught indicator, EXP bar, overworld status damage removal, storage/PC changes, Running Shoes, Escape Rope, Pocket PC, and toggleable Exp. All.
- Wild Sanctuary, trainer/team expansion, Elite Four/Champion changes, rematches, and Oak's superboss battle.
- Text cleanup and the identified battle/overworld bug fixes.
- One Modern gameplay build. No Classic patch or player-facing glitch toggles. Regular/debug ROMs remain development variants of the same ruleset.

**v2+ deferred:** per-move physical/special split, gender selection, special Water/Dark Gyarados from the salesman Magikarp, and Link Cable items. EXP Candies remain undecided and deferred; v1 shop candidates are the League consumables. Battle sprite refresh, music updates, and Crystal party icons are optional v2+ polish unless trivial to include in v1 without affecting its planned work.

**Not yet scoped:** Reflect/Light Screen modernization, Explosion/Selfdestruct/OHKO rules, and Rage/Bide/Counter behavior beyond their agreed replacements or bug fixes. Specific unresolved choices are tracked below. Other inherited roadmap items retain their planned/optional status unless this update explicitly scopes them.

## Project direction

- Preserve Yellow's structure, tone, partner Pikachu, and original 151-species roster.
- Make all 151 obtainable in one save without trading or relying on glitches.
- Improve convenience and weaker Pokémon while retaining distinct roles and meaningful progression.
- Selectively adapt later-generation types, moves, and mechanics using existing engine systems where practical.
- Keep level-36 trade-evolution replacements. Link Cables are deferred until other changes have been implemented and tested.

## Current baseline

Local branch: `soul-yellow`. HEAD when reviewed: `bb9af671` (`Update README.md`). The gameplay changes discussed in the latest testing chat are in `7720c3ef` (`Update move balance and early-game fixes`). Record the actual ROM build revision for each future test session; HEAD alone does not establish which ROM was tested.

Source checks against the added notes: Power Plant Raichu is already present at Lv.37. The current Silph Lapras gift is still Lv.15, Seafoam B4F's rare Surf Lapras is Lv.35, and Route 20 currently has no Lapras. The new Lv.30 gift and roughly Lv.40–45 wild Lapras targets are planned changes. The Sabrina/Mr. Psychic TM reward swap is also planned, not implemented.

| Area | Implemented state | Verification still needed |
|---|---|---|
| Partner Pikachu | Increased stats, starting Tackle, HM03 Surf compatibility; partner evolution restriction retained | Mid/late-game balance, Thunder Stone refusal, battle/field Surf, Surfing Pikachu minigame |
| TMs and HMs | Reusable TMs; HM moves can be overwritten when learning another move | Repeated teaching, incompatible/already-known moves, cancellation, HM overwrite by TM and level-up, re-teaching |
| Evolution | Kadabra, Machoke, Graveler, Haunter evolve at level 36 | All four in-game evolutions |
| Type chart | Ghost→Psychic, Bug→Poison, Poison→Bug, Ice→Fire corrections | Targeted damage/message checks and retained immunities |
| Moves | Initial modernization plus later power/accuracy/type edits | Broad battle coverage and balance; numeric edits retain existing Gen I effect logic |
| Encounters | Restored species and Route 21 Surf variety | Remaining changed locations, capture, levels, and balance |
| NPC trades | Seven revised trades | Requested/received species, dialogue, nicknames, usability |
| Shops | Moon Stones on Celadon 4F; PP Ups at Indigo Plateau | Purchase/use; Moon Stone price review |
| Oak dialogue | Parcel text now says “How is your Pokémon?” | Passed in the reported fresh-game check |

Reported gameplay passes include the opening, saving/loading, healing, partner following/interactions, starting Tackle, Gust's Flying typing (including on an existing save), Oak's dialogue, Weedle capture, and Kakuna encounter. These are reported passes, not newly repeated emulator tests.

Keep current balance provisionally: Gust 60 power; Wing Attack 60 power; Leech Life 80 power / 100 accuracy / 10 PP; Blizzard 110 power / 90 accuracy. Early results do not justify a further Pikachu or Leech Life adjustment by themselves.

## 1. Finish the current integration playthrough

**Agreed immediate priority.** Continue the existing save to Indigo Plateau, with checks as changed content becomes available. The Elite Four is optional for this milestone; it becomes required for later post-game and release testing.

- [ ] Test reusable TMs and HM replacement, including cancellation and teaching the HM again.
- [ ] Test the four type interactions and Normal/Ghost immunities. Use Lick to test Ghost→Psychic; fixed-damage Night Shade does not demonstrate the multiplier.
- [ ] Verify the four level-36 evolutions.
- [ ] Check restored encounters, gifts, seven NPC trades, stone evolutions, and changed shops.
- [ ] Verify Pikachu's Surf compatibility, field use, minigame access, and evolution refusal.
- [ ] Check normal PC/box operation, progression, trainer battles, and saving/loading at Indigo Plateau.
- [ ] Record Seen/Owned totals, expected acquisition gaps, unresolved findings, and the tested build.

Latest party plan: **Pikachu / Machamp / Alakazam / Golem / Lapras / Parasect**. Swap Haunter/Gengar in for its evolution check around Victory Road. The older full-time Gengar slot has been superseded by Parasect for this run.

Keep new feature ideas outside this run unless a change is needed to resolve a progression blocker or invalid test. Classify findings as BUG, BALANCE, SOURCE CHECK, or TEXT (dialogue/localization issues); use checked items or TEST/PASS for successful tests.

### Correct the tracking notes before closing issue #1

These are follow-up tasks; this planning update does not edit GitHub issues.

- [ ] Correct Eevee coverage: the Celadon gift and Kangaskhan trade provide two Eevee. Test two distinct Eeveelutions; only the third remains an expected gap.
- [ ] Replace old “HM deletion not implemented” and “Route 21 has only Tentacool” notes with their implemented/testing-pending status.
- [ ] Fix the erroneous ₽0 Moon Stone price before further shop testing; the replacement price is undecided (₽500 is a suggestion). Then test purchase/use. PP Up already sells for ₽9,800 and needs a direct purchase/use check.
- [ ] Correct the final comment's revision/title pairing: `bb9af671` is `Update README.md`; `7720c3ef` is the gameplay-change commit. Preserve the actual build revision when it can be established.
- [ ] Keep future acquisition work outside the current milestone's pass criteria.

## 2. Fix findings and integrate upstream

**Agreed sequence from the latest chat:** finish issue #1, commit the remaining fixes and record the tested revision, then integrate upstream and test the combined result.

- [ ] Resolve confirmed bugs and material balance problems, then retest affected paths.
- [ ] Record the finished checkpoint and carry remaining nonblocking work into follow-up issues before closing #1.
- [ ] Review current upstream changes and confirm the state of the fork's `master`; the earlier “21 commits behind” observation is historical.
- [ ] Bring the reviewed upstream changes into `soul-yellow` after the checkpoint, preferably through a separate integration branch.
- [ ] Build regular and debug ROMs; test opening, saving/loading, core battle changes, TMs/HMs, and affected scripts in a new integration issue.

“No merge conflicts” is not build or gameplay verification. Back up the test `.sav` separately and keep source changes committed so another computer failure does not lose progress.

**Exit:** a recorded, tested baseline with no unresolved progression blockers.

## 3. Implement the next agreed quality-of-life changes

Preserve the README's current priority order after playthrough fixes and upstream verification:

1. **Caught indicator:** add a Poké Ball indicator in the Pokédex and appropriate wild encounter interfaces. Check caught/uncaught species, display layout, and screen transitions.
2. **Battle EXP bar:** add a Crystal-inspired experience progress bar. Check no gain, small gains, level-ups, multiple level-ups, and level 100.
3. **Overworld status damage:** remove overworld poison HP loss and fainting, preserving battle status damage. Audit actual burn behavior before treating it as an existing overworld effect; the requested result is that neither poison nor burn causes overworld HP loss/fainting.

Keep these as individually reviewable changes with targeted in-game checks.

## 4. Complete one-save access to all 151

Required for v1. Recommended next milestone because this is a core project goal.

- [ ] Add a third obtainable Eevee or another intentional route to the missing Eeveelution. Acquisition method remains undecided.
- [ ] Add the Cinnabar scientist who gives the fossil not chosen at Mt. Moon, using the original choice to select the reward. Revive it through the normal lab flow.
- [ ] Add the Dojo master's post-League reward for the unchosen Hitmon.
- [ ] Add Mew as a direct Poké Ball gift under the truck, accessible with Surf. Restore dock access after the S.S. Anne leaves; choose an appropriate level and make the reward one-time.
- [ ] Add the surprised Pikachu reaction before obtaining Mew if included with that event.
- [ ] Keep the Silph Lapras gift and raise it to Lv.30; provide rare wild Lapras around Lv.40–45 in Seafoam/Route 20 as planned. Do not replace the Lapras gift with Porygon.
- [ ] Add a separate post-Rocket Silph gift/source for Porygon so casino play is unnecessary. Preserve the slot-machine fix as separate work.
- [ ] Add rare Bulbasaur/Charmander/Squirtle spawns following the Let's Go placement rule from the notes. Existing starter gifts remain; confirm the exact maps, encounter rates, and levels with the availability audit.
- [ ] Rebalance Seafoam encounters toward upper-floor levels around 38–42 and lower-floor levels around 42–46.
- [ ] Audit every species' acquisition path, including all Eeveelutions, fossil evolutions, gifts, trades, and legends.
- [ ] Complete a dedicated 151/151 test once the required methods exist.

**Exit:** a documented, verified route to all 151 in one save, including the post-League rewards.

## 5. Add Dark, Steel, Fairy, and the associated move update

Required for v1 and unimplemented in the current baseline. Complete their integration before the broad learnset review.

- [ ] Define types, names, chart interactions, affected Pokémon typings, and move typings.
- [ ] Implement fixed categories: Dark and Steel physical, Fairy special. Audit the engine's numeric type/category boundary and every affected lookup; a per-move physical/special split is deferred to v2.
- [ ] Review AI, effectiveness messages, immunity handling, and all type-indexed tables.
- [ ] Retype Bite to Dark and add enough usable attacks to support the new typings.

Move work preserved from the roadmap:

| Move | Planned approach |
|---|---|
| Disarming Voice | Replace Psywave; custom 90 power / 100 accuracy / 10 PP / 10% Special drop; Mr. Puck (the Saffron Mr. Psychic NPC in the notes) gives TM46, Sabrina gives TM29 Psychic |
| Scale Shot | Adapt the proposed Wrap-style 2–5-hit behavior; specify trapping/turn semantics before coding |
| Drain Punch | Replace the Counter TM; settle the move-slot implementation and compatibility |
| Water Pulse | Replace Bubble; also replace TM12's Water Gun assignment |
| Shadow Ball | Replace Constrict |
| Dragon Breath | Replace Dragon Rage |
| Metal Claw | Replace SonicBoom |
| Nuzzle | Electric, 20 power, 100 accuracy; guaranteed paralysis attempt after a successful damaging hit, subject to immunity/status restrictions; adapt Lick's effect |
| Absorb / Mega Drain | Increase power from 20→30 and 40→60 respectively |
| Bide replacement | Replacement undecided |

Nuzzle belongs in this milestone because the user explicitly requested it alongside the new-type moves, even though the README currently places it under consideration.

Hyper Beam must recharge even after a KO in v1. Review Teleport as a pivot and Roar/Whirlwind separately. Self-KO/OHKO and Rage/Bide/Counter behavior beyond replacements or bug fixes remain unscoped. Numeric modernization does not automatically modernize engine behavior. Update TM rewards, item names, dialogue, event flags, and compatibility together when moving TM46/TM29 rewards.

Open ideas: Poison Fang versus giving Golbat/Ekans and other suitable species Sludge or Smog; Dual Wingbeat; Magnet Rise. None has a settled implementation or slot allocation.

**Exit:** a validated type chart and coherent move set with usable same-type attacks, compatibility, and documented slot replacements.

## 6. Learnsets, move services, and battle refinement

- [ ] Audit all 151 learnsets before the v1 exit, after the new types/moves exist. Selectively compare with Let's Go Pikachu/Eevee; improve same-type attacks, coverage, and progression using supported moves.
- [ ] Give every Bug-type access to Leech Life; change Butterfree's Whirlwind slot to Wing Attack; expand Paras/Parasect learnsets and rebuild Ponyta/Rapidash's progression.
- [ ] Add Double Kick to partner Pikachu around Lv.9 as the planned Brock option. Existing Brock results remain evidence for the old learnset; retest after adding it.
- [ ] Repurpose Pokémon Center second floors for a Move Relearner, Move Tutor, and a further move service/tutor. Dedicated HM deletion is unnecessary if ordinary replacement remains sufficient.
- [ ] Design relearner menus, eligibility, cost, and move tables; test full movesets, duplicates, cancellation, and persistence.
- [ ] Preserve the proposed substitutions: Sludge for Sludge Bomb compatibility; pivot Teleport for selected users; Mist/Haze for selected Crafty Shield users; Confuse Ray for Weezing's Strange Steam reference; Recover for appropriate recovery users.
- [ ] Implement catch EXP with an explicit distribution rule. Exclude scripted demonstrations such as Oak and the old man; verify full-party and storage paths.
- [ ] Fix wake-up behavior so Pokémon can act on the turn they wake.
- [ ] Implement v1 paralysis rules: Electric-type immunity, half Speed, 25% full-paralysis chance; allow Body Slam to paralyze Normal-types; Thunder Wave fails against Ground and Glare against Electric.
- [ ] Implement v1 freeze rules: 20% thaw chance per action, Ice/Fire immunity, and immediate thaw from Fire moves. Specify and test the exact thaw-trigger cases before implementation; Blizzard's freeze chance remains open.
- [ ] Implement confusion with a 1/3 self-hit chance and 1–4-turn duration.
- [ ] Reset Toxic to ordinary poison on switch-out; modernize Toxic/Leech Seed/Bind interactions rather than preserving the earlier glitch behavior. Define the remaining interaction details before coding.
- [ ] Review accuracy/evasion stages and AI repetition. Investigate existing switch-reset behavior before scheduling a reset change.

Possible later test party: **Magneton / Jynx / Gyarados / Golbat / Pikachu / Clefable**. Use it to test newly added typings, move access, and balance after this milestone. Golbat is intentional: Crobat is outside the original-151 roster. The special Gyarados variant is deferred to v2+.

### Fishing overhaul — v1

Use a unified species pool with rod-specific level bands and eligibility. Define how the shared pool is filtered and weighted before editing tables.

| Rod | Intended species access | Level band |
|---|---|---|
| Old | Unevolved only; retain Lv.5 Poliwag/Magikarp/Goldeen-class catches | 5–12 |
| Good | Include rare evolved forms appropriate around Lv.20 | Around 20 |
| Super | Evolved only under the scoped rule | 30–40; post-Elite-Four cap 60 |

Open design conflict: the notes also propose drawing from the full pool and clamping levels, potentially producing Lv.39 Magikarp. That would relax the evolved-only Super Rod rule. Settle strict filtering versus that alternative and weighted rarity before implementation. Decide new post-Elite-Four tables versus a level offset early; coordinate the Hall-of-Fame progression check with rematch table changes. A cap of 60 alone does not define the final post-game level distribution.

## 7. Storage, travel, items, and economy

Recommended as smaller feature groups rather than one large patch:

- **Storage:** enable bedroom Pokémon storage; restore the unused hotel PC after confirming its location; add Pocket PC by repurposing Exp. Share; switch to another available box automatically when full; handle all-boxes-full cases and received Pokémon safely.
- **Field/travel:** Running Shoes; reusable Escape Rope Key Item; compatible Pokémon can use field moves without knowing them; register Fly destinations and healing/respawn points on city entry.
- **EXP/items:** toggleable Exp. All Key Item in v1. EXP Candies are undecided and deferred to v2+; do not add them to v1 shop requirements.
- **Shops:** maintain implemented Moon Stone/PP Up sales; add Drain Punch when ready; review League Rare Candy, Ether/Max Ether, Elixir/Max Elixir availability, prices, and progression.
- **Reusable TMs:** limit redundant obtainable copies and handle existing duplicate gifts/purchases intentionally.
- **Trainer battles:** block Poké Ball selection or show a standard refusal without consuming the ball.
- **Game Corner:** fix incorrect/misleading slot behavior; review bulk coin purchases and prize/exchange flows.

Storage, field-move, and item-ID changes need explicit save-compatibility checks before using an existing long-running test save.

## 8. Convert the Safari Zone into the Wild Sanctuary

- [ ] Rename signs, dialogue, and map references throughout Fuchsia.
- [ ] Use normal battles/capture with weakening and status; remove bait, rocks, and Pokémon fleeing.
- [ ] Keep rare species rare through encounter rates.
- [ ] Decide admission, step limits, ball supply, and Safari Ball behavior before replacing the existing mode.
- [ ] Preserve access to Surf, Gold Teeth, and Strength-related progression.
- [ ] Connect the location to Mr. Fuji's rehabilitation work; update Fuji and the Silph Lapras scientist's follow-up dialogue.
- [ ] Consider limited encounter scaling, Silph researchers, and a research shop. These remain optional choices; EXP Candies are deferred beyond v1.

**Exit:** normal progression and rare-species access work under the new capture rules.

## 9. Trainer expansion and in-game post-game content

Trainer/team expansion, Elite Four/Champion changes, rematches, and Oak's superboss are in v1. The proposed curve below is a tuning target, not a finalized roster or implemented balance change.

| Gym | Proposed ace level |
|---|---|
| Brock | About 10 |
| Misty | About 17 |
| Surge | About 25 |
| Erika | About 32 |
| Koga | About 40 |
| Sabrina | About 43 |
| Blaine | About 47 |
| Giovanni | About 51 |

Elite Four aces: roughly 58–65. Rematch ladder: Brock around 54–57 through the interim Viridian battle around 68–72. The supplied notes refer to full proposed rosters in a prior consolidation without reproducing them; retrieve those details before finalizing teams.

- [ ] Expand unusually small late-game teams while preserving themes and progression.
- [ ] Review fuller Gym Leader/Elite Four rosters; design stronger rematches.
- [ ] Restore Oak as a repeatable optional superboss after Hall of Fame entry and catching Mewtwo. Aim for six Pokémon around levels 80–88; retain Pokédex access and choose the final team/music later.
- [ ] Design optional Daisy and Mom battles and suitable use of unused trainer classes.
- [ ] Replace Champion Blue's Pidgeot with Dragonite in v1. Interim non-Hyper-Beam moves: Fly or Wing Attack, Dragon Breath once implemented, Thunder Wave, and Blizzard. Only enable Hyper Beam after the recharge fix is verified; the replacement itself need not wait if using the interim moveset.
- [ ] Decide the remaining rival and Elite Four specifics, including Lance's second Dragonair.

Open: whether Lorelei uses Articuno on the first clear or only a rematch. Daisy's sprite and alternate battle music remain optional; full rosters are not finalized.

## 10. Fix original bugs and update explanations

Address relevant bugs alongside the features they affect, with a final audit before release:

- Trainer-Fly/long-range Trainer glitch and Infinite Fly.
- Invalid Cinnabar encounter behavior, with intentional acquisition paths for useful Pokémon formerly obtained through glitches.
- Cycling Road's Bicycle-check bypass.
- Counter's stale-damage bug, Pikawalk follow-buffer overflow, options-menu joypad initialization, and scripted battle transitions from `docs/bugs_and_glitches.md`. These are v1 fixes; Counter's broader redesign remains a separate open question even if its TM is replaced.
- Other confirmed battle, overworld, and slot-machine bugs recorded in issues or `docs/bugs_and_glitches.md`.
- Trainer Tips, NPC tutorials, and scripts covering reusable TMs, HMs, types, Exp. All, storage, travel, post-game battles, and the Wild Sanctuary.

Keep original text where accurate. Add brief explanations for new mechanics as they are implemented.

### Text and localization cleanup — v1

- [ ] Sweep Red/Blue leftovers: version-exclusive claims, inappropriate starter references outside gift scenes, and explanations invalidated by new systems.
- [ ] Update rod gurus, the fishing-contest NPC, Sanctuary signs, and TM/HM tutorials for the final rules.
- [ ] Add a League rule-change NPC to frame the Trainer-Fly fix in-universe.
- [ ] Add the Vermilion NPC's post-Mew truck line and Cinnabar Memory Coast flavor text. Preserve the supplied `FEATURE_CINNABAR_MEMORY_COAST` content flag concept without introducing another gameplay build or a player-facing glitch toggle.
- [ ] Track text findings with the TEXT tag. Oak's parcel correction is already done and reported verified.

## 11. Presentation and partner-Pikachu polish

Planned v1 partner work includes reactions at the Route 4 salesman, Rocket disguise, first Mewtwo sighting, League entrance, and Mom/Oak post-game interactions. Keep the smug salesman reaction independent of the deferred Magikarp variant. Existing plans also include additional talk locations, anger near the old man outside Erika's Gym, a home reaction after the Elite Four, and an optional Lance/Pokédex joke. Reuse existing expressions where practical.

The title-screen concept has Pikachu insist on “Soul Yellow,” with an annotation/arrow toward handwritten-style “Soul,” revealed letter by letter.

Optional polish: short rotating flavor text. Crystal-style party icons, rescaled modern-style battle sprites for the original 151, and adapted Yellow/GSC music are deferred to v2+ unless effortless to include without delaying v1. Validate sprite size, palette, tile, and VRAM limits before adopting replacement art.

Deferred v2+ Magikarp event: reconsider the Route 4 salesman's unique Water/Dark Gyarados after the type additions, while ordinary Magikarp retain standard Gyarados. Persistent variant representation and acquisition rules need design before implementation. The independent smug Pikachu reaction can ship in v1.

## 12. Late milestone: Soul Yellow companion site

Added November 27, 2026. Follow the reference-site approach discussed in **Modernize Pokémon Platinum Enhancements**, adapted to Soul Yellow's implemented mechanics and original-151 roster. Schedule the site after the main game systems and data have stabilized; its exact relationship to the ROM release date remains open.

- [ ] Build a lightweight, privacy-first, ad-free reference site with interconnected Pokédex, AttackDex, ItemDex, locations/encounters, evolutions, TM/HM, shops, trainers, Gym Leaders, Elite Four, walkthrough, mechanic guides, changes, and changelog pages.
- [ ] Document each Pokémon's actual Soul Yellow stats, typing, learnsets, evolution, and acquisition methods. Link moves, items, trainers, and locations to their relevant entries.
- [ ] Include move power, accuracy, PP, effects, type-based damage category, and learning methods; item effects, prices, acquisition locations, progression requirements, and renewability; TM/HM numbers, moves, compatibility, field behavior, and changed locations.
- [ ] Add search/filtering and a “changes from original Yellow” view, including relocated items and replaced TMs. Every obtainable Pokémon, move, and item should have a documented acquisition or learning method; mark unresolved development values as TBD.
- [ ] Export and validate structured JSON from this ROM project's source wherever practical, supplemented by Markdown explanations and walkthroughs. Associate published data with a tested game revision/release.
- [ ] Keep the existing Team Builder as a separate interactive application sharing the same game datasets; retain Soul Yellow deep links using `?game-id=soul-yellow`.
- [ ] Prefer Eleventy (11ty), with Nunjucks templates, Markdown/JSON, Pico CSS, and vanilla JavaScript for search/filtering. Python export/validation and GitHub Actions build/deployment are proposed supporting tools. This replaces the earlier Astro preference; finalize tooling and hosting when site development begins.
- [ ] Build the companion site in [jennifert/pokemon-soul-yellow](https://github.com/jennifert/pokemon-soul-yellow), confirmed by the user on November 27, 2026 as the existing, currently blank repository reserved for this site. Reuse a common companion-site foundation across the Pokémon projects while giving Soul Yellow its own theme, banner/art, data, and guides.

Use Serebii-style reference depth and cross-linking as inspiration. Platinum's AbilityDex, BerryDex, breeding, held-item, and game-mode sections apply only where the target game implements those systems; they do not add those systems to Soul Yellow's scope.

**Exit:** the site accurately documents the selected Soul Yellow release, its generated references and cross-links validate, and its shared data agrees with the Team Builder. Keep the original Yellow walkthrough separate as historical reference.

## Release and work after launch

**v1 release gate:** complete the scoped v1 systems listed above; verify stable core progression through the Champion and one-save 151 access; resolve progression/save/capture blockers; and update documentation. Settle the remaining behavior and scope questions before announcing a date.

- [ ] Freeze the selected release scope and finish its targeted tests.
- [ ] Run a fresh end-to-end playthrough, post-game checks, and the dedicated completion test.
- [ ] Confirm regular/debug builds and record the release revision and known limitations.
- [ ] Document save compatibility, installation/build steps, changed mechanics, and bug reporting.
- [ ] Update the README and Soul Yellow walkthrough against the shipped source.
- [ ] Prepare release notes and a distributable patch with clear base-version requirements.

The companion site is the late milestone described above, using stable game data and sharing datasets with the Team Builder. Coordinate its launch with the ROM release once the game's remaining work is clearer; no site launch date has been agreed.

After launch, prioritize reported bugs, save compatibility, balance findings, and synchronized guide/site/Team Builder updates. The deferred v2+ backlog includes the per-move physical/special split, gender selection, special Magikarp/Gyarados, Link Cables, and optional presentation changes. Deferral is not a promise to implement every concept; EXP Candies remain undecided.

## Open decisions and dependencies

| Decision | Current position / dependency |
|---|---|
| Blizzard freeze chance | Choose 10% or 30% with the new thaw system; keep power/accuracy separate from this choice |
| Sleep duration | Choose a specified modern range or retain Gen I's 1–7 turns; wake-turn action is already decided |
| Reflect / Light Screen | Timed versus existing persistent behavior; modernization is not yet scoped |
| Explosion / Selfdestruct / OHKO | Rules and release scope remain undecided |
| Rage / Bide / Counter | Replacement/bug-fix work does not settle broader behavior or release scope |
| Third Eevee | Source still undecided; required for one-save 151 |
| Moon Stone price | ₽0 is a bug; choose replacement before shop retest; ₽500 unconfirmed |
| Rod selection | Resolve evolved-only Super Rod versus full-pool/clamp alternative and rod rarity weights |
| Post-E4 fishing | New tables versus offset; coordinate Hall-of-Fame checks with rematches |
| Lorelei's Articuno | First clear versus rematch-only |
| Lance's second Dragonair | Keep or diversify; full boss rosters still needed |

Final values for unspecified learnsets, encounter rates, post-game fishing bands, and new text remain implementation/design work. Do not infer them from approximate levels or earlier superseded proposals.

## Documentation cleanup to carry forward

- Move Gust/Wing Attack out of the README's planned-move table; document current Leech Life as 80 power rather than planned 75.
- Mark Moon Stone sales and League PP Ups as implemented, subject to testing/pricing review.
- Add omitted wild Farfetch'd (including Routes 12/13), Mr. Mime, Raichu, Lapras, and any other source-confirmed changes to the encounter reference. Route 21 Tangela is in grass at levels 27/29/32.
- Add the selective Let's Go learnset review and Poison Fang/Poison coverage question to the appropriate planned/open sections.
- Keep catch EXP and field use without knowing HM moves marked unimplemented.
- Remove duplicate upcoming descriptions of completed level-36 evolutions.
- Carry the supplied v1 status rules, rod overhaul, separate Porygon source, planned Lapras levels, new TM rewards, partner reactions, Modern-only ruleset, and v2+ deferrals into the README as design documentation. Keep planned changes distinct from the current implemented baseline.

## Sources reviewed

- **Clarify Oak’s Pikachu dialogue** — `01a16b65-8350-7492-8baa-66114f098b6d`: latest testing, priority order, implementation corrections, upstream sequence.
- **Run pret programs on Windows 11** — `01a15f03-2321-7641-9e11-843348d87eef`: build setup, lost-save restart, source audit, test scope.
- **Add Nuzzle move** — `01a16401-e968-7752-8d2b-323086531be9`: Nuzzle request, encounter/trade notes, Link Cable deferral.
- **Track Pokémon Teams** — `6ada6917-8970-83ea-a43c-a7f2aaddb6db`: Parasect substitution, second test team, Poison Fang question.
- **Check computer settings** — `01a15efc-5818-72e2-bf1c-dd37ebfeab54`: confirmed repository location.
- **Summarize Soul Yellow chat plans** — `01a1641d-907f-7702-8c1d-5c456bd57918`: interrupted prior consolidation and known historical-access gap.
- [README](../README.md), [testing issue and comments](https://github.com/jennifert/pokeyellow/issues/1), [Soul Yellow guide](../soul-yellow-walkthrough.md), source files, and local Git history through `bb9af671`.
- User-supplied **Soul Yellow — Notes Consolidation & Decision Log (v1/v2 Scoped)**, October 26, 2026: resolved release scope, status rules, fishing, encounter/gift targets, trainer proposals, text work, companion stack, and open decisions. Supplied notes resolve earlier tentative choices; implementation claims were checked against the source where identified above.
- **Modernize Pokémon Platinum Enhancements** — `6b08d9da-6fc0-83ea-ae79-10e7dee563a1`: reviewed the companion-site discussion on November 27, 2026 for interconnected reference databases, item/TM locations, shared exported JSON, and the provisional Eleventy stack. The user's November 27 request applies that approach to Soul Yellow as a late milestone, superseding the earlier Astro preference.

This plan changes documentation only. It does not implement features, update issues, merge branches, or claim fresh emulator verification.
