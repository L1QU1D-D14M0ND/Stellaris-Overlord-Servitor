# Implementation notes (Phase 1–2 script repair)

This document records what was broken, what was changed, and how to verify it in Stellaris 4.4. Design intent still lives in `plans.md`. Phase order still lives in `roadmap.md`.

## Why this pass existed

The civic/trait/job files were loadable Paradox script. The Favorability system and event hooks were not. They mixed Crusader Kings 3 event syntax with on_action names Stellaris does not have, so the meter never initialized, never ticked, and never applied its bands. The civic also tried to scale those bands with `triggered_country_modifier`, which civics do not support. Nothing granted the Demonlord job, so even a working civic would have had unemployed unique pops.

## What changed

### Fatal script repairs

| Problem | Fix |
|---|---|
| Events used CK3 `namespace.id = { }` | Rewritten as Stellaris `country_event = { id = ... }` in `events/demonlord_events.txt` |
| `on_new_game` and `monthly_pulse` are not Stellaris on_actions; `on_game_start` has no country scope | `on_game_start_country` + `on_monthly_pulse_country` + `on_war_lost` |
| Init/monthly events ran for every empire | Gated with `is_country_type = default` and `has_valid_civic = civic_demonlord_servitor` |
| Civic key `demonlord_servitor` did not match loc/icon `civic_demonlord_servitor` | Civic key renamed to `civic_demonlord_servitor` |
| `triggered_country_modifier` on a civic is ignored | Removed. Bands now live on the Situation (job output) and on the job (empire bonuses) |
| Invented modifiers `job_demonlord_produces_mult` / `job_demonlord_country_modifier_mult` | Custom economic category `planet_demonlords` generates `planet_demonlords_produces_mult`. Empire bonuses use per-band `triggered_country_modifier` on the job |
| Gift event used invalid option `cost = {}` and could show zero valid options | Replaced by a Situation approach with real upkeep |
| Monthly poll applied −10 Favorability while losing a war | `on_war_lost` applies −5 once, matching `plans.md` |
| `has_deficit = yes` is not a trigger | Per-resource `has_deficit = energy` (etc.), one-shot via country flag |
| `leader_lifespan_mult` is not a valid immortal hook | `immortal_leaders = yes` |
| Trait was selectable in normal species creation | `initial = no`, `modification = no` |
| `supported_version="v4.4.4"` flags the mod on every hotfix | `v4.4.*` |

### Favorability is a Situation

`common/situations/demonlord_favorability.txt` is the meter.

- Progress **is** Favorability (0–100). Starts at 50 (Tolerated).
- Direction is **bidirectional**. Completing or failing does not destroy the Situation; progress is clamped so the relationship stays on the Situation Log.
- Stages match `plans.md`: 0–24 inert (−100% job output), 25–49 diminished (−50%), 50–59 baseline, 60–74 +10%, 75–100 +25%.
- Monthly tick: +0.5 if every Demonlord-hosting planet has stability ≥ 75; −0.5 if none do; no passive change if the worlds are mixed.
- Approaches: **Withhold Tribute** (default) and **Send Tribute** (+0.5/month, energy + consumer goods upkeep). Extra tribute scales with Demonlord pop-group size in `demonlord_apply_scaled_tribute`.
- Abort if the civic is lost.

Empire bonuses (naval cap, command limit, research, unity, robotic output) cannot be multiplied as job `country_modifier` values. Each band therefore has its own `triggered_country_modifier` on the job, scaled to the same ratios as the design table. At 0–24% no empire bonus block is active.

### Sanctuary building

`building_demonlord_sanctuary` grants `job_demonlord_add = 200` and matching housing. No planet unique flag (no building cap). Potential is the civic. Capital gets one copy at game start via `demonlord_ensure_capital_sanctuary`. Icon reuses Organic Sanctuary so a missing custom DDS cannot blank the button.

### Origin event

`demonlord.2` fires one day after game start: **No Instructions Were Given**. Flavor only, no Favorability change.

## Architecture (what talks to what)

```
on_game_start_country ──► demonlord.1
                              │
                              ├─ start situation_demonlord_favorability
                              ├─ add capital Sanctuary
                              └─ demonlord.2 (origin)

situation monthly_progress ──► +0.5 / 0 / −0.5 from stability
                            └─ +0.5 from tribute approach

on_monthly_pulse_country ──► demonlord.10
                              ├─ ensure situation still exists
                              ├─ one-shot −5 on entering deficit
                              └─ scaled tribute if approach is tribute

on_war_lost ──► demonlord.20 ──► −5 Favorability + visible ping

job demonlord
  resources.category = planet_demonlords   ◄─ stage produces_mult
  triggered_country_modifier per stage     ◄─ empire bonuses
```

Do **not** store a parallel `demonlord_favorability` variable. The Situation progress bar is the source of truth. Scripted effects in `common/scripted_effects/demonlord_effects.txt` are the only place that should `add_situation_progress`.

## How to validate (do this before writing more script)

Stellaris is not in this workspace. Every pass after this one should start with a launch:

1. Enable only this mod (plus any required DLC for Machine Intelligence).
2. New game, Machine Intelligence, civic **Demonlord Servitor**, biological secondary species (the trait is forced).
3. After the origin event: Situation Log should show **Demonlord Favorability** at ~50. Capital should have a **Demonlord Sanctuary**. Demonlord pops should take the Demonlord job.
4. Open `Documents/Paradox Interactive/Stellaris/logs/error.log` (Windows) or the OS equivalent. Search for `demonlord`. Known classes of errors to act on:
   - Unknown on_action / unknown effect / unexpected token
   - Missing loc key
   - Invalid modifier (`planet_demonlords_produces_mult`, `command_limit_add`, `pop_group_size`, `any_owned_pop_group`)
   - Building set not accepted by a zone (`government` / `unity` / `urban`)
   - `add_building` failed on the 4.x district/zone capital
5. Optional: [CWTools](https://github.com/cwtools/cwtools) for Stellaris in VS Code / Irony Mod Manager validators catch a subset of this without launching.

If `error.log` names a different trigger than the one used here (especially pop-group size and building sets), change the named script — do not add a second meter or a second job to work around it.

## Known remaining gaps

These were **not** in this pass. They are still required for the civic to match `plans.md`.

| Gap | Why it matters |
|---|---|
| Species rights / game rules for organics in a machine empire | Vanilla Rogue Servitor is partly hardcoded to `civic_machine_servitor`. Demonlord organics may be purged, jobless, or illegal until a dedicated citizenship/living standard exists, or until game rules are extended without overwriting the whole vanilla file. **Test this first in empire creation.** |
| Pop immortality (bombardment, invasion, cracking) | Trait only immortalizes **leaders**. Pop death immunity is Phase 5. |
| Starting Demonlord pop count | Secondary species size is still vanilla. Design wants fewer than a dozen (pre-4.0 scale) / a small 4.x workforce. |
| −99% growth vs 4.x pop groups | May round monthly growth to zero. If it does, growth must become a slow scripted grant. |
| Decree CB at 90% | Phase 3. Meter can reach 90; nothing reads it yet. |
| Knightmare Cavalry | Phase 4. |
| Late-game crisis / fallen empire / War in Heaven events | Phase 6. Texts are in `demonlord_events_texts.md`. Open questions (stacking, defeat definitions) are still unanswered. |
| Custom Sanctuary DDS | Building uses the Organic Sanctuary icon on purpose. Civic/trait DDS files are DX10; if they render blank, re-export as DXT5. |
| Gift cost tuning | Approach has a visible base upkeep **and** a per-100-pops extra debit. If both feel too steep, cut the extra first. |
| `bio_trophy` job category | May inherit Rogue Servitor-only assumptions. If Demonlords cannot take the job, switch category after checking error.log. |

## Design numbers used in code

Aligned with `plans.md`, not the old roadmap table:

- Inert 0–24% = **−100%** job output, no empire bonuses
- Punishments are **−5 once** (lost war, entering deficit), not a monthly bleed
- Passive ±0.5 from Sanctuary stability
- Tribute +0.5 as a toggle (Situation approach)

`roadmap.md` was updated to match these numbers so the two docs cannot drift again.
