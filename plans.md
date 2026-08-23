# Mod title: Demonlord Servitor

Script implementation status, file map, and validation steps: `docs/implementation_notes.md`. Phase checklist: `roadmap.md`.
 
Description: this mod **adds** (doesn't replace the vanilla Rogue Servitor) a new *Servitor* Style civic named Demonlord Servitor. This new civic follows the line of Rogue Servitor in which you have 2 empire species and both have different roles, but instead of having *Bio-Trophies* you have *Demonlords*.
 
**Authority/ethics requirement:** this civic is exclusive to **Machine Intelligence gestalt** empires — it cannot be selected by normal (non-gestalt) or Hive Mind empires, same restriction pattern as vanilla Rogue Servitor. This isn't just a mechanical gate: the origin story (see "No Instructions Were Given") depends on the empire specifically being an unattended machine intelligence grid that grew out of Demonlord Sanctuary maintenance, so the requirement is narratively load-bearing, not just a copied restriction from Rogue Servitor.
 
## Species roles
 
Unlike vanilla Rogue Servitor, where Bio-Trophies are "forced pampering" (the Synths pamper the organics whether they like it or not, and the organics have no real agency in the relationship), the Demonlord Servitor civic reframes this as a **"serve the gods"** dynamic. Demonlords are still the pampered species, but the relationship is closer to worship than caretaking — the player's other species tend to and serve the Demonlords, and the Demonlords tolerate and occasionally reward this service, rather than the ruling power simply choosing to indulge them.
 
## Demonlords
 
### The good
 
- **Immortal, literally.** Demonlord pops cannot be killed by invasion, orbital bombardment, planet cracking, or any other conventional method that would normally kill a pop. The only way to lose Demonlord pops is for the empire itself to be destroyed.
    - This is a deliberate, non-negotiable design commitment, not a soft gameplay bonus. Demonlords are meant to read as fundamentally special and unique pops, both narratively (they are not "just another species," they are close to unkillable god-like beings) and mechanically (none of the normal pop-death systems in the game apply to them)
    - If a planet hosting Demonlord pops is lost (invaded, destroyed, or otherwise rendered unable to support them), those pops migrate to another planet in the empire that has a Demonlord Sanctuary. If no such planet exists, they instead become jobless survivors rather than being removed
- **They actually work.** Each Demonlord pop fills a unique Demonlord Job, flavored in-lore as them providing "insights whimsically" and "occasional strategic and logistic counseling when they feel like doing so." The empire-wide bonuses come from the output of this job, not from Demonlords simply existing — meaning normal job-output modifiers (bonuses, boosts, empire-wide job buffs, etc.) can affect and amplify the strength of Demonlord effects, same as any other specialist job
    - The Demonlord Job is exclusive to pops carrying the Demonlord Trait, and is likely hosted by a dedicated unique building, the **Demonlord Sanctuary**, rather than being available from a generic building or district
    - There is no building limit on Demonlord Sanctuaries — the player can build as many as they can support across as many planets as they like. Combined with the -99% growth trait, this means the Demonlord population has no hard cap but a very demanding soft ceiling: growth stays technically possible for a sufficiently patient and well-managed empire, which is a more engaging design than simply telling the player "no" with a hard limit
- They do not care about the state of the empire or how you conduct it, they only care that you meet their personal demands
- They don't care about other species and if the Demonlords deem your services acceptable they can directly authorize you to declare wars without reason needed (Demonlord Decree Casus Belli)
- They openly and nonchalantly disdain galactic crises (except when your empire is the galactic crisis) and become more active with their buffs when certain unreasonable opponents invade the galaxy, the enhanced buffs become permanent once you defeat any galactic crisis
- They openly and nonchalantly disdain fallen empires and become more active with their buffs when certain unreasonable opponents awake from their slumber, the enhanced buffs become permanent once you defeat any fallen empire
- **Attacks are an inconvenience, not a threat.** Demonlords are never at any real risk when a world is attacked — their immortality means the outcome is never in question for them personally. What favorability actually governs is whether they can be bothered to deal with the indignity of it at all
    - If favorability is not high enough, they simply find an active invasion or bombardment too bothersome to tolerate and relocate themselves to another world rather than deal with it, leaving the planet to fend for itself
    - If favorability is high enough, they consider the planet worth the inconvenience of defending and gradually spawn Knightmare Cavalry, all mighty planet side troops
- Planets harboring Demonlords will cause heavy damage to ships that try to orbital bombard the world or use planet crackers and its variants (these planets can be targeted by ships but by doing so they will suffer great daily continuous damage, this damage is high enough to destroy Juggernauts before they can finish the shooting sequence, basically softlocking them out from successfully destroying a planet with Demonlord pops in them)
### The bad
 
- **Extremely few pops, by design.** The intent is never to have "many" Demonlords, so the civic should reward squeezing maximum value out of the handful of jobs available to them rather than chasing pop growth
    - Demonlord pops carry a species trait, the **Demonlord Trait**, which bundles several of their defining characteristics into one package. Its most important mechanical effect is a **-99% pop growth** modifier — this is the actual implementation of "almost non-existent pop growth," a soft-lock rather than a hard zero, so growing the Demonlord population remains technically possible but is a snail-paced, patience-testing struggle across the entire game rather than something the player can meaningfully engineer
    - The trait is added automatically during empire creation and is **forced, permanent, and non-removable**: it is applied to the secondary species whenever the player selects the Demonlord Servitor civic, cannot be added to or stripped from any species after the fact (no species-rights trait editing), and exists exclusively for this civic — it isn't available as a general-purpose trait elsewhere
- For a lack of a better term they are **LAZY** and **Pridefull**, they don't do anything unless your service is worthy of it
- Demonlords consume noticeably more housing and amenities than other pops, but this is meant to be a manageable strain rather than a crushing one on its own — the player starts with fewer than a dozen Demonlord pops, so baseline upkeep shouldn't cripple the early game by itself. The strain is meant to escalate mainly if the player stacks additional traits or civics that further increase housing/amenities usage on top of it
## Mod custom systems
 
### Demonlord Favorability
 
A meter showing how happy the Demonlords are, tracked in fixed bands: **0–24% / 25–49% / 50–59% / 60–74% / 75–100%**. It shows the player what he is doing wrong and what he is doing right to appease the Demonlords, and reflects only outcomes — fumbles and bad decisions upset the Demonlords (losing wars, economic crashes, and other *skill issues*), but they don't care about how you play or build, they only react when your plans fail.
 
**Gaining and losing favorability:**
- **Passive gain:** as long as every planet hosting Demonlord pops maintains stability above 75%, favorability increases by +0.5% per month
    - If at least one Demonlord-hosting planet fails to meet this requirement (but at least one still does), the passive gain simply stops for that month
    - If **no** Demonlord-hosting planet meets the requirement, favorability instead ticks **down** -0.5% that month
- **Gift mechanic:** a toggle the player can enable, which monthly sends extra resources to the Demonlords in exchange for +0.5% favorability per month
    - The resource cost scales with the total number of Demonlord pops in the empire — **all** Demonlord pops count toward this cost regardless of their current state (working the Demonlord Job, jobless, migrating, etc.), since the Demonlords expect tribute simply by virtue of existing, not by virtue of being productive
    - It's expected and by design that this cost can become steep enough to only be sustainable in the late game with a well-developed economy — if the player can't afford it, that's an intended constraint, not a bug to smooth over
- **Punishment:** losing a war or suffering an economic crash immediately subtracts -5% favorability (other similarly severe "skill issue" failures should hit the same way)
**Favorability tier effects on the Demonlord Job** (resource output and positive-effect strength scale together at each band):
 
| Favorability | Demonlord Job output & positive effects |
|---|---|
| 0% – 24% | -100% (fully inert, no benefit) |
| 25% – 49% | -50% |
| 50% – 59% | Normal (baseline) |
| 60% – 74% | +10% |
| 75% – 100% | +25% |
 
**Demonlord Decree Casus Belli:** unlocked only while favorability is at or above 90% (within the 75–100% band above). While active it grants an unlimited-use casus belli with no additional requirements or restrictions. If favorability drops below the 90% threshold, the decree is immediately disabled until favorability is raised back up again.
 
## Mod custom events
 
### Event Title: No Instructions Were Given
 
Description: fires at empire creation, before any other Demonlord event. Establishes in-fiction that the empire's machine intelligence grid was originally built to maintain the Demonlord Sanctuaries, and that everything the empire has since become — colonies, fleets, wars, conquest — is the grid's own open-ended interpretation of that original, never-clarified directive. The Demonlords never appear or speak in this event; it's framed entirely as the grid's internal reasoning, not a dialogue exchange. Purely narrative/tone-setting — no mechanical payload, no Favorability change, no bonus.
 
### Event Title: Tyrants Above All Tyrants
 
Description: when a galactic crisis (that is not the player) spawns then all effects from Demonlord pops dramatically increase, this effect is made permanent after defeating the crisis. If the player becomes the crisis then they receive an alternate version of this effect that gives them the buff as long as they don't abandon the crisis path.
 
### Event Title: Bane Of The Old Gods
 
Description: if a fallen empire awakes then all effects from Demonlord pops dramatically increase, this effect is made permanent after defeating the fallen empire.
 
### Event Title: Destroyers Of The Heavens
 
Description: if the War in Heaven starts then all effects from Demonlord pops dramatically increase, this effect is made permanent after **WINNING** the War in Heaven.
 
The player is given a choice of how to fight it:
- **Join a side** (the standard path): fight alongside one of the two Heaven factions as normal. The dramatic increase to Demonlord effects becomes permanent once the player's side wins the war outright.
- **Go third party:** instead of allying with either faction, the player may declare against **both** Heaven factions at once, fighting a trilateral war alone against them. The Demonlords find this far more interesting than picking a side, and reward it with a stronger increase to their effects than the standard path offers. This stronger buff only holds for as long as the player is actively fighting both factions and has not capitulated or been forced to peace by either — and it only becomes permanent if the player defeats **both** factions outright. Losing to either side, or being forced into an unfavorable peace, causes the buff to lapse entirely rather than falling back to the standard-path bonus — the Demonlords have no patience for grand gestures that fail halfway.
## Mod custom items
 
**Knightmare Cavalry:** planet side troops that begin gradually spawning on planets with Demonlord pops once favorability is high enough. Like the vanilla Massive War-Form troop, they hit as one of the strongest planetary defense units in the game — high army damage/health, built to shred invading armies — but unlike a normal army they can never be loaded onto ships or used offensively; they exist purely as planetary defense and cannot leave the world they spawned on. Once spawned they are persistent: they remain garrisoned on their planet indefinitely unless they are manually disbanded or destroyed in combat, rather than being resummoned fresh for each attack.
 
