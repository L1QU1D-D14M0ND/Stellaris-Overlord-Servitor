# Development Roadmap

## Phase 1: Base Civic (Rogue Servitor Variant)

Create a functional civic similar to vanilla Rogue Servitor with Demonlord-specific mechanics.

**Tasks:**
- Create Demonlord Servitor civic in `common/governments/civics/`
- Create Demonlord species with immortal trait and -99% pop_growth_speed_mult
- Create Demonlord pop job with highest housing/amenities consumption in game
- Add empire-wide bonuses: naval capacity, command limit, robotic pop job efficiency, research speed, unity production
- Implement secondary species system (robotic servants serve Demonlords)
- Set very low starting Demonlord population

**Files:**
- `common/governments/civics/demonlord_civics.txt`
- `common/traits/demonlord_traits.txt`
- `common/pop_jobs/demonlord_jobs.txt`

## Phase 2: Favorability System

Implement the core Favorability meter using Stellaris Situations.

**Tasks:**
- Create Situation for favorability meter UI
- Implement threshold modifiers:
  - 0-25%: -50% Demonlord effects
  - 26-49%: -25% Demonlord effects
  - 50-60%: Normal
  - 61-75%: +10% Demonlord effects
  - 76-100%: +25% Demonlord effects
- Add gift mechanics to increase favorability
- Add failure detection (lost wars, economic crashes) to decrease favorability
- Ensure no penalties for playstyle/build choices

**Files:**
- `common/situations/demonlord_favorability.txt`
- `events/demonlord_favorability_events.txt`

## Phase 3: Demonlord Decree Casus Belli

Implement the special war declaration mechanic.

**Tasks:**
- Create custom Casus Belli in `common/casus_belli/`
- Set requirement: 90%+ favorability
- Enable war declaration on any empire without cost/requirements
- Implement revocation when favorability drops below 90%

**Files:**
- `common/casus_belli/demonlord_cb.txt`
- `common/war_goals/demonlord_war_goals.txt`

## Phase 4: Demonlord Knights

Create the defensive army unit.

**Tasks:**
- Create defense army with Warform-like stats
- Set upkeep to zero
- Make defense-only (cannot invade)
- Implement spawn logic: high favorability when planet attacked

**Files:**
- `common/units/armies/demonlord_armies.txt`

## Phase 5: Orbital Bombardment Mechanics

Implement the complex bombardment interaction system.

**Tasks:**
- Make Demonlord pops immune to bombardment death
- Favorability > 75%: enemy bombarding ships take daily damage scaling with Demonlord pop count
- Favorability < 75%: Demonlord pops instantly resettle to other empire planets when attacked
- Handle no-planet scenario: pops remain until empire destruction

**Files:**
- `events/demonlord_bombardment_events.txt`
- `common/on_actions/demonlord_on_actions.txt`

## Phase 6: Late-Game Events

Implement the three major event chains with stacking mechanics.

**Tasks:**
- **Tyrants Above All Tyrants**: Trigger on galactic crisis spawn, permanent buff after defeat, stacking for multiple crises
- **Bane Of The Old Gods**: Trigger on fallen empire awakening, permanent buff after defeat, stacking for multiple empires
- **Destroyers Of The Heavens**: Trigger on War in Heaven start, permanent buff after victory
- Add player crisis alternate version

**Files:**
- `events/demonlord_lategame_events.txt`
- `common/on_actions/demonlord_lategame_on_actions.txt`

## Phase 7: Advanced Combat (Optional/Experimental)

Implement the orbital bombardment counter-damage system.

**Tasks:**
- Planets with Demonlords cause heavy damage to bombarding ships
- Scale damage to destroy Juggernauts before bombardment completes
- Handle planet cracker variants

**Note:** This requires highly advanced combat scripting. Leave for final polish.

**Files:**
- `common/scripted_effects/demonlord_combat.txt`
- `common/ship_components/demonlord_defenses.txt`