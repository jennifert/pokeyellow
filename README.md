# Pokémon Soul Yellow

Pokémon Soul Yellow is a personal enhancement project based on pret/pokeyellow.

## Goals

- Preserve the feel and structure of Pokémon Yellow
- Make all Generation I Pokémon obtainable
- Reduce unnecessary version/trade restrictions
- Add modern quality-of-life features
- Improve weaker Pokémon and moves without completely changing Gen I
- Incorporate selected mechanics and moves from later generations where
  they fit naturally into Pokémon Yellow

## Running Task List

Current priorities, in order. Update this list as work is completed or priorities change.
Detailed test results are tracked in [the playthrough testing issue](https://github.com/jennifert/pokeyellow/issues/1).
The [updated project plan](docs/project-plan.md) consolidates chat decisions, implementation status, and the recommended development sequence.

- [ ] Complete the current integration playthrough to Indigo Plateau
- [ ] Address bugs and balance findings from the playthrough, then verify the fixes
- [ ] Add a Poké Ball caught indicator in the Pokédex and appropriate wild encounter interfaces
- [ ] Add a battle EXP progress bar inspired by Pokémon Crystal
- [ ] Remove overworld poison and burn damage and fainting; keep poison and burn damage during battle

Other planned features remain listed under **Planned / Under Consideration** below.

## Battle Mechanics

### Type Chart

- Uses updated type interactions where applicable
- Psychic/Ghost interaction corrected

### Experience (planned / not yet implemented)

- Pokémon gain EXP when caught

### TMs and HMs

- TMs are reusable
- HM moves can be overwritten when learning another move
- Planned: Allow compatible Pokémon to use field moves without needing to know the move

## Pokémon Changes

### Partner Pikachu

- Partner Pikachu cannot evolve
- Pikachu has increased base stats and starts with Tackle
- Pikachu can learn HM03 Surf, enabling access to the Surfing Pikachu minigame without Pokémon Stadium

### Evolution Changes

These Pokémon evolve by leveling up at level 36 instead of trading:

| Pokémon | Evolves Into |
|---|---|
| Kadabra | Alakazam |
| Machoke | Machamp |
| Graveler | Golem |
| Haunter | Gengar |

### In-Game Trades

| Give | Receive |
|---|---|
| Lickitung | Chansey |
| Clefairy | Mr. Mime |
| Kangaskhan | Eevee |
| Tangela | Scyther |
| Golduck | Dratini |
| Growlithe | Pinsir |
| Cubone | Tauros |

### Movesets

Detailed Pokémon learnsets and Move Relearner options will be documented
on the Soul Yellow companion site.

## Wild Pokémon

Detailed wild Pokémon encounter tables will be documented on the
Soul Yellow companion site.

### Encounter Changes from Pokémon Yellow

The following encounters differ from the original Pokémon Yellow.
Repeated entries indicate separate encounter slots.

| Location | Pokémon and Levels |
|---|---|
| Viridian Forest | Weedle Lv. 4 (two slots); Kakuna Lv. 6 |
| Route 4 | Ekans Lv. 9, 11 |
| Route 5 | Meowth Lv. 16 |
| Route 6 | Meowth Lv. 16 |
| Route 7 | Meowth Lv. 22 |
| Route 8 | Ekans Lv. 22; Meowth Lv. 20 |
| Route 9 | Ekans Lv. 18 |
| Route 10 | Ekans Lv. 18 |
| Route 11 | Ekans Lv. 17 |
| Route 21 | Tentacool Lv. 25, 27, 29; Poliwhirl Lv. 28, 30; Tentacruel Lv. 30, 32, 38; Slowbro Lv. 32; Gyarados Lv. 35; Tangela (levels to be documented) |
| Route 23 | Arbok Lv. 41 |
| Route 25 | Kakuna Lv. 15 |
| Pokémon Mansion 1F | Koffing Lv. 37 |
| Pokémon Mansion 2F | Koffing Lv. 40; Weezing Lv. 40 |
| Pokémon Mansion 3F | Koffing Lv. 43; Weezing Lv. 43; Magmar Lv. 34 |
| Pokémon Mansion B1F | Koffing Lv. 43; Weezing Lv. 46; Magmar Lv. 38 |
| Seafoam Islands B2F | Jynx Lv. 37 |
| Seafoam Islands B4F | Jynx Lv. 39 |

## Design Notes

Soul Yellow generally prefers:

- Reusing existing Gen I systems when they provide a clean way to implement new features
- Later-generation moves and mechanics that can be represented cleanly in Gen I
- Improving underpowered Pokémon and moves without making every Pokémon identical
- Modernizing outdated or unintended Gen I mechanics while preserving the overall feel of Pokémon Yellow
- Fixing bugs and unintended behaviour while providing intentional alternatives where useful
- Avoiding unnecessary complexity when an existing mechanic can achieve a similar result

## Bug Fixes

If you find a new glitch or an original-game glitch that has been missed,
please [open a GitHub issue](https://github.com/jennifert/pokeyellow/issues/new).
Include steps to reproduce it, what you expected, what happened, and the
build or commit you tested. Screenshots or a save file are helpful when available.

### Battle

- Psychic/Ghost type interaction corrected

## Shop Updates

Shop item changes will be mentioned here when implemented.

## Planned / Under Consideration

### Future Battle Mechanics

- Additional game mechanics will be reviewed and modernized where appropriate
- Fix the Gen I sleep behaviour so a Pokémon can act on the turn it wakes up
- Review and modernize Gen I accuracy/evasion behaviour
  - Flatten extreme accuracy/evasion modifiers where appropriate
  - Prevent AI trainers from excessively stacking evasion
  - Reduce AI preference for repeated accuracy/evasion moves where appropriate
  - Consider resetting accuracy/evasion modifiers when switching

### Types

Dark, Steel, and Fairy will be added to Soul Yellow, bringing later-generation
types into the Gen I battle system.

Planned changes:

- Implement Dark type
- Implement Steel type
- Implement Fairy type
- Update the type chart for the added types
- Update affected Pokémon typings where appropriate
- Update move typings where appropriate

### Move Changes

#### Existing Move Changes

Moves that remain in Soul Yellow but have their power, accuracy, effects,
or other behaviour changed.

| Move | Planned Change | Reason |
|---|---|---|
| Gust | Power increased to 60 | Give early Flying Pokémon a better STAB option |
| Leech Life | Power increased to 75 | Bring it closer to its modern version |
| Wing Attack | TBD | TBD |
| Roar | TBD | Repurpose or update its Gen I battle behaviour |
| Teleport | TBD | Update battle behaviour and use as a pivot-style move |
| Whirlwind | TBD | Repurpose or update its Gen I battle behaviour |
| Hyper Beam | TBD | Update behaviour to better match later-generation mechanics |
| Bite | Type change | Modernize to Dark type |

#### Added / Repurposed Moves

Moves added to Soul Yellow or existing move slots repurposed as different moves.
Where practical, new moves will reuse existing Gen I animations, effects, and
battle mechanics to keep their implementation compatible with the original engine.

| Move | Planned Implementation | Reason |
|---|---|---|
| Disarming Voice | Replaces Psywave | Adds a Fairy-type move using an existing move slot |
| Scale Shot | Uses Wrap-style 2–5 hit behaviour | Adds a Dragon-type multi-hit move using existing Gen I mechanics |
| Drain Punch | Replaces Counter TM | Adds a useful Fighting-type draining move |
| Water Pulse | Replaces Bubble | Adds a more useful Water-type move |
| Shadow Ball | Replaces Constrict | Adds a stronger Ghost-type attack |
| Dragon Breath | Replaces Dragon Rage | Replaces a fixed-damage move with a more useful Dragon-type attack |
| Metal Claw | Replaces SonicBoom | Adds a Steel-type attack while removing a fixed-damage move |

Planned — TM12: Replace Water Gun with Water Pulse when Water Pulse is implemented. Review TM compatibility and early-game balance.

#### Removed / Replaced Moves

Moves that may be removed entirely or have their move slots reused.

| Move | Planned Change | Reason |
|---|---|---|
| Bide | Replace with another move; replacement TBD | Provide a more useful move option |
| Explosion | TBD | Review self-KO moves |
| Selfdestruct | TBD | Review self-KO moves |
| Fissure | TBD | Review one-hit KO moves |
| Horn Drill | TBD | Review one-hit KO moves |
| Guillotine | TBD | Review one-hit KO moves |

#### Moves Under Consideration

These moves may be added or repurposed later, but are not currently planned
for implementation.

| Move | Notes |
|---|---|
| Dual Wingbeat | Could use existing two-hit move mechanics; thematic fit for Flying Pokémon |
| Magnet Rise | Potential utility move; implementation and usefulness still need to be evaluated |
| Nuzzle | Electric-type move with 20 power and 100 accuracy; reuse Lick's damaging paralysis effect with a guaranteed paralysis chance after a successful damaging hit, subject to immunity and status restrictions | Adds a low-power attack with reliable paralysis alongside the Dark, Steel, and Fairy move additions |

### Dark, Steel, and Fairy Addition

Adding Dark, Steel, and Fairy types will also require existing moves to be
reviewed and, where appropriate, retyped or repurposed.

Planned work includes:

- Retype existing moves where their later-generation typing fits Soul Yellow
- Repurpose suitable existing move slots for later-generation moves
- Update Pokémon learnsets and TM compatibility for the new types

### Pokémon Center Second Floor

Repurpose the second floor of Pokémon Centers from its original multiplayer
functions into useful move-related services.

Planned services:

- Move Relearner
- Move Tutor
- Additional move-related service or second Move Tutor

HM moves can already be deleted normally, so a dedicated Move Deleter is not
required.

#### Move Relearner

The Move Relearner will allow Pokémon to relearn standard level-up moves.

In addition, the Move Relearner can provide selected later-generation or
thematic moves when an equivalent can be represented using existing Gen I
mechanics.

Planned substitutions include:

- Sludge for Pokémon compatible with Sludge Bomb
- Teleport for selected Pokémon that can learn U-turn, Volt Switch, or Flip Turn
- Mist or Haze for selected Pokémon that can learn Crafty Shield
- Confuse Ray for Weezing as a thematic reference to Strange Steam
- Recover for selected Pokémon that learn comparable recovery moves such as Synthesis

### Celadon Shop

- Add Moon Stones to the evolution-stone vendor
- Replace Counter TM with Drain Punch

### Pokémon League Shop

Make otherwise limited resources renewable after reaching the Pokémon League.

Potential items:

- Rare Candy
- Ether / Max Ether
- Elixir / Max Elixir
- PP Up

### Future Shop Items

Additional useful items may be added to appropriate shops as new systems
are implemented.

Potential items include:

- EXP Candies
- Other new or repurposed miscellaneous items
- Useful consumables that would otherwise be unnecessarily limited

### Trainer and Boss Changes

- Review late-game trainer teams and expand teams that are unusually small
- Give appropriate late-game trainers more complete teams instead of relying on only 2–3 Pokémon
- Preserve trainer themes and progression when adding Pokémon
- Add stronger post-game rematches for major trainers
- Review unused or underused Gen I trainer classes for new optional and post-game battles
- Consider using the Cooltrainer♀ sprite for Daisy or importing an appropriate Gen II-style sprite
- Add optional post-game battles for Daisy and the player's Mom
- Review Gym Leader and Elite Four teams for fuller, more thematic rosters while preserving Gen I species
- Consider giving Lorelei Articuno as part of her late-game Ice specialist team
- Consider replacing the Champion's Pidgeot with Dragonite

#### Professor Oak

Restore the unused Professor Oak battle as an optional post-game superboss.

Planned requirements and behaviour:

- Unlock after entering the Hall of Fame and catching Mewtwo in Cerulean Cave
- Give Professor Oak a full team of six at approximately levels 80–88
- Allow the player to check the Pokédex or challenge Oak
- Make the battle repeatable after the first victory
- Use an appropriate Champion/post-game battle theme
- Determine Oak's final team later; the starter-dependent final slot remains under consideration

#### Rival

- TBD

#### Elite Four

- TBD

### Quality of Life

- Running Shoes
- Escape Rope key item
- Exp. All becomes a Key Item that can be toggled on or off
- Repurpose Exp. Share as the Pocket PC Key Item
- Add a Poké Ball caught indicator in the Pokédex and appropriate wild encounter interfaces
- Disable Poké Ball selection in trainer battles, or show a standard item-block message without consuming a ball
- Consider importing Pokémon Crystal-style party icons
- Add a battle EXP progress bar inspired by Pokémon Crystal

#### Pokémon Center and PC Access

- Restore the unused PC in the Celadon or Saffron hotel
- Allow the PC in the player's bedroom to access Pokémon storage
- Pocket PC allows access to Pokémon storage from the Key Items menu
- Automatically switch to the next available PC box when the current box is full
- Allow caught or received Pokémon to be deposited without requiring the player to manually change boxes first

### Future Bug Fixes

Soul Yellow will fix bugs and unintended behaviour from the original game.
Where a glitch previously provided a useful quality-of-life function, Soul Yellow
may provide an intentional alternative through normal gameplay.

#### Game Mechanics

- Additional battle mechanics will be reviewed and modernized where appropriate.
- Fix Slot Machine odds/behaviour where the original implementation is incorrect or misleading
- Fix the Infinite Fly glitch
- Fix the long-range Trainer glitch (Trainer-Fly glitch)
- Review the maximum number of Game Corner coins that can be purchased at once
- Consider allowing Game Corner prize/shop interactions to award or exchange coins or money where appropriate
- Limit TMs to one obtainable copy each, since TMs are reusable
- Modernize status damage so burn and poison only cause HP loss during battle
- Remove overworld poison damage and overworld fainting from poison

#### Overworld

- Overworld bugs and unintended behaviour will be reviewed and fixed where appropriate.

##### Cinnabar Encounter Behaviour

- Remove unintended/glitch behaviour, including invalid Pokémon encounters
- Ensure the Pokémon previously obtainable through useful encounter glitches remain obtainable through normal gameplay
- Where appropriate, make those Pokémon easier to obtain intentionally

##### Cycling Road

- Fix the Cycling Road bike-check bug that allows the player to bypass the Bicycle requirement
- Require the Bicycle to enter and use Cycling Road normally

##### Travel and Healing

- Register a city's Fly destination when the player first enters the city rather than requiring entry into the Pokémon Center
- Update the player's healing/respawn location when entering a city rather than requiring entry into the Pokémon Center

#### Trainer Tips and Game Scripts

- Review all Trainer Tips signs for mechanics that have changed in Soul Yellow
- Review NPC dialogue and tutorial scripts that explain game mechanics
- Update references to changed systems such as TMs, HMs, Exp. All, type interactions, and the Safari Zone
- Preserve original dialogue where it remains accurate
- Add or repurpose tutorial text where useful for new mechanics
- Review scripts affected by new post-game battles, storage behaviour, travel changes, and the Wild Sanctuary

### Optional Flavor Text

Consider adding occasional Gen I-style humorous messages without slowing down normal play.

Potential locations include:

- Saving the game
- PC storage access
- Teleport, Escape Rope, Dig, and similar transitions
- Pokémon Center healing
- Post-game battle facilities or special encounters

Keep messages short and rotate them where practical. Possible themes include Porygon handling save data,
Bill's PC behaving strangely, Pokémon helping organize storage, and MissingNo. references.

### Future Partner Pikachu Mechanics

Expand interactions with the partner Pikachu while preserving the style of
the original Pokémon Yellow friendship system.

Planned changes:

- Add additional locations where the player can talk to Pikachu
- Add additional Pikachu expressions and reactions
- Add an angry Pikachu reaction near the old man outside Erika's Gym
- Add a special Pikachu reaction at home after defeating the Elite Four
- Add a Pikachu/Pokédex joke around Lance's unusually evolved Dragon Pokémon, if appropriate
- Add other location- or event-specific reactions where appropriate
- Reuse existing Pikachu animations and expressions where possible
- Update the title screen so Pikachu effectively insists on the name "Soul Yellow":
  after Pikachu appears, an arrow/annotation points toward a handwritten-style
  "Soul", revealed letter-by-letter

### Upcoming Pokémon Changes

#### Trade Evolutions

- Kadabra, Machoke, Graveler, and Haunter evolve at level 36 instead of requiring a trade.
- Link Cable items are deferred and may be reconsidered after all other planned changes have been implemented and tested.
- Ensure all 151 Pokémon can be obtained without trading

### Companion Tools

- Update the Pokémon Team Builder to support Soul Yellow
- Add a Soul Yellow game option with the appropriate Pokémon, typings, moves,
  learnsets, and other game-specific data
- Allow the Soul Yellow companion website to link directly to the Team Builder
  with Soul Yellow preselected

### New Events

#### Cinnabar Island Fossil

- Add a scientist NPC on Cinnabar Island
- The scientist explains that another fossil was discovered at Mt. Moon
- Receive the fossil that the player did not choose at Mt. Moon
- The reward is determined by the player's original fossil choice
- The fossil can then be revived normally at the Cinnabar Lab

#### Fighting Dojo

- Add a post-game event with the Fighting Dojo's master
- After defeating the Pokémon League, speak with the master to receive the Hitmon the player did not choose previously
- The reward is determined by whether the player originally chose Hitmonlee or Hitmonchan

#### Mew

- Add Mew as a Poké Ball gift encounter under the truck, similar to receiving Eevee
- Mew is received directly rather than fought as a wild or static battle
- Set Mew's level appropriately for the point in the game when Surf becomes available
- Restore permanent access to the S.S. Anne dock after the ship leaves
- Update the dock/truck area as needed so it can be reached normally using Surf
- Use Surf as the progression requirement for reaching Mew
- Add a surprised Pikachu reaction near the truck before obtaining Mew.

#### Special Magikarp Variant

- Consider making the Magikarp sold by the Route 4 salesman a unique variant
- The special Magikarp would evolve into a Water/Dark Gyarados variant
- All normally obtained Magikarp would continue to evolve into standard Gyarados
- Provides a Gen I Pokémon with Dark-type STAB without adding later-generation Pokémon to the roster
- Add a smug Pikachu reaction after purchasing the special Magikarp.

### Wild Sanctuary

- Rename the Safari Zone to the Wild Sanctuary
- Update Fuchsia City dialogue, signs, and map text for the new name

#### Encounters and Capture

- Allow normal Pokémon battles
- Remove bait and rock mechanics
- Remove the fleeing mechanic entirely
- Allow Pokémon to be weakened or affected by status normally before capture
- Keep rare Sanctuary Pokémon rare through encounter rates rather than additional flee mechanics
- Consider making Safari Balls function as a specialized capture ball, potentially with a stronger first-turn catch bonus
- Ensure the player can obtain additional Safari Balls if the Sanctuary still relies on them
- Consider level scaling Sanctuary encounters within a limited range around the player's lead Pokémon

#### Lore

- Connect the Sanctuary's lore to Mr. Fuji and Pokémon rehabilitation
- Frame Sanctuary Pokémon as rehabilitated Pokémon that are ready for new trainers but still expect the player to prove themselves in battle
- Add a Trainer Tips sign explaining that the Safari Zone was renamed the Wild Sanctuary in honour of Mr. Fuji and his work caring for Pokémon
- Update Mr. Fuji's post-Pokémon Tower dialogue to foreshadow or explain the Sanctuary project
- Consider connecting Silph Co. researchers to the Sanctuary
- Update the Silph Co. Lapras scientist's follow-up dialogue to hint at the Sanctuary and its EXP-related research
- Consider adding EXP-related items to a Sanctuary research shop

## Concepts Under Consideration

These concepts may be explored in the future but are not currently part of the planned implementation.

### Battle Sprite Refresh

- Consider replacing the original battle sprites with rescaled modern-style sprites
- Soul Yellow still contains only the original 151 Pokémon
- Use only the Gen I Pokémon assets from the larger sprite collection
- Verify each sprite against Game Boy size, palette, tile, and VRAM limitations before adopting it

### Music Updates

- Consider adding unique or alternate music for selected new and post-game content
- Prefer reusing or adapting existing Pokémon Yellow and Gold/Silver/Crystal music rather than composing an entirely new soundtrack
- Consider alternate battle music for Gym Leader rematches
- Consider unique battle music for Professor Oak's optional post-game battle
- Consider unique music for the Wild Sanctuary
- Consider alternate music for other special post-game battles, areas, or events where appropriate
