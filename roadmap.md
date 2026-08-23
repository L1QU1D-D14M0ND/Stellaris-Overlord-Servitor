# Development Roadmap

Numbers and band effects in this file must match `plans.md`. Implementation status and file-level notes are in `docs/implementation_notes.md`.

## Standing rule: validate before adding systems

After any script change, launch Stellaris with this mod and read `error.log` (see `docs/implementation_notes.md`). Do not start the next phase on top of a civic that fails to load.

## Phase 1: Base Civic (Rogue Servitor Variant) — in progress

Create a functional civic similar to vanilla Rogue Servitor with Demonlord-specific mechanics.

**Done in the script-repair pass:**
- Civic `civic_demonlord_servitor` in `common/governments/civics/demonlord_civics.txt` (Machine Intelligence only; incompatible with Servitor / Terminator / Assimilator)
- Trait `trait_demonlord`: −99% growth, high housing/amenities, immortal leaders, not freely addable/removable
- Job `demonlord` with baseline empire bonuses (naval cap, command limit, research, unity, robotic output)
- Building `building_demonlord_sanctuary` (unlimited; grants the job)
- Origin event **No Instructions Were Given**
- English loc + civic/trait sprites

**Still open:**
- Species rights so Demonlord organics are legal, employed, and not purged in a machine empire
- Confirm 4.x starting pop / workforce counts vs "fewer than a dozen"
- Confirm −99% `pop_growth_speed_mult` is a soft lock and not a hard zero
- Pop immortality (moved to Phase 5; leaders only are immortal today)

**Files:**
- `common/governments/civics/demonlord_civics.txt`
- `common/traits/demonlord_traits.txt`
- `common/pop_jobs/01_demonlord_jobs.txt`
- `common/buildings/demonlord_buildings.txt`
- `common/economic_categories/demonlord_categories.txt`
- `events/demonlord_events.txt`
- `localisation/english/demonlord_servitor_l_english.yml`

## Phase 2: Favorability System — in progress

Implement the core Favorability meter as a Stellaris Situation (not a hidden variable).

**Done:**
- Situation `situation_demonlord_favorability` (visible 0–100 meter, starts at 50)
- Stage effects matching `plans.md`:
  - 0–24%: −100% Demonlord job output, no empire bonuses
  - 25–49%: −50%
  - 50–59%: baseline
  - 60–74%: +10%
  - 75–100%: +25%
- Passive ±0.5 from Demonlord-world stability
- Tribute approach (toggle) for +0.5/month
- One-shot −5 on lost war (`on_war_lost`) and on entering deficit

**Still open:**
- In-game check that stage modifiers and tribute pop-scaling parse on 4.4
- Tune tribute cost once pop-group size is confirmed
- Player-facing breakdown of "what you did right / wrong" beyond stage tooltips

**Files:**
- `common/situations/demonlord_favorability.txt`
- `common/scripted_effects/demonlord_effects.txt`
- `common/scripted_triggers/demonlord_triggers.txt`
- `common/on_actions/demonlord_on_actions.txt`
- `events/demonlord_events.txt`

## Phase 3: Demonlord Decree Casus Belli

Implement the special war declaration mechanic.

**Tasks:**
- Create custom Casus Belli in `common/casus_belli/`
- Set requirement: Situation progress ≥ 90
- Enable war declaration on any empire without extra requirements
- Disable immediately when Favorability drops below 90

**Files:**
- `common/casus_belli/demonlord_cb.txt`
- `common/war_goals/demonlord_war_goals.txt`

## Phase 4: Knightmare Cavalry

Create the defensive army unit.

**Tasks:**
- Defense army with Massive War-Form-like stats
- Zero upkeep
- Defense-only (cannot load onto ships / cannot invade)
- Spawn on high Favorability when a Demonlord world is attacked
- Persistent until disbanded or destroyed

**Files:**
- `common/armies/demonlord_armies.txt`

## Phase 5: Immortality, relocation, bombardment

Implement pop immortality and attack-as-inconvenience.

**Tasks:**
- Demonlord pops do not die to bombardment, invasion, or planet destruction
- Lost host world: migrate to another Sanctuary planet; if none, remain as jobless survivors
- Favorability ≥ 75: hold the world (Phase 4 spawn)
- Favorability < 75: relocate rather than "defend"
- Planet-cracker / colossus / crisis scripted kills need explicit handling so vanilla kill events cannot delete these pops

**Files:**
- `events/demonlord_bombardment_events.txt`
- `common/on_actions/demonlord_on_actions.txt` (extend)

## Phase 6: Late-Game Events

Implement the three major event chains. Draft texts are in `demonlord_events_texts.md`.

**Unresolved before coding:** bonus stacking if crisis + awakening + War in Heaven overlap; exact "defeat" triggers per crisis type.

**Tasks:**
- **Tyrants Above All Tyrants**: galactic crisis spawn; permanent after defeat; player-crisis alternate
- **Bane Of The Old Gods**: fallen empire awakening; permanent after that empire is defeated
- **Destroyers Of The Heavens**: War in Heaven; join-a-side vs fight-both paths

**Files:**
- `events/demonlord_lategame_events.txt`
- `common/on_actions/demonlord_lategame_on_actions.txt`

## Phase 7: Advanced Combat (Optional/Experimental)

Orbital bombardment counter-damage (Juggernaut-scale ship damage, planet-cracker denial).

**Note:** Requires combat scripting that vanilla barely exposes. Leave for last. Do not block Phases 3–6 on this.

**Files:**
- `common/scripted_effects/demonlord_combat.txt`
- `common/ship_components/demonlord_defenses.txt`
