**not comprehensive, personal notes to help track new balance measures**

# Characters

## Acrid
<details><i>"Acrid changes are focused mostly on discouraging Acrid users from sitting back and kiting enemies for most of the game. It's still very possible, but there is new downtime in which using melee or poisoning single targets with your secondary would be a good idea. Many of these changes are intended to help Acrid feel more fluid in combat, to support the aggressive play style Acrid was meant to have."</i></details>

- base movement speed increased from `7m/s` -> `8m/s`
### Poison
- duration decreased from `10s` -> `8s`
### Vicious Wounds
- attack speed doubled`?`
### Neurotoxin
- cooldown increased from `2s` -> `3s`
- damage increased from `240%` -> `360%`
### Ravenous Bite
- cooldown increased from `2s` -> `3s`
- damage increased from `310%` -> `460%`
- now slightly lunges forward
### Caustic Leap
- cooldown decreased from `6s` -> `5s`
- now can be aimed further downwards
### Frenzied Leap
- cooldown decreased from `10s` -> `8s`
- now can be aimed further downwards
### Epidemic
- cooldown increased from `10s` -> `12s`
- damage increased from `100%` -> `200%`
- spread radius increased from `?` -> `100m`

## Bandit
<details><i>"The BANDIT changes give them more of a cooldown-juggling style of gameplay. It's slower, but more rewarding, with a higher emphasis on using Lights Out to dish extra damage in bursts. Backstabbing with secondaries is made easier and more viable with extra stealth, mobility, and damage.

Desperado, too, has been buffed considerably to compensate for Lights Out's new prominence!"</i></details>

### Burst
- damage decreased from `5x100%` -> `5x75%`
- reload speed decreased from `0.5s` -> `0.7s`
### Blast
- damage decreased from `330%` -> `280%`
- bloom decreased from `?` -> `?`
- reload speed decreased from `0.5s` -> `0.7s`
### Serrated Dagger
- damage increased from `360%` -> `600%`
- now **actually** lunges forward
- cooldown increased from `4s` -> `5s`
### Serrated Shiv
- damage increased from `240%` -> `400%`
- cooldown increased from `4s` -> `5s`
### Hemorrhage
- now deals more damage (`?`, amount unknown) to targets with more (current or max`?`) health
  <details><i>"makes it easier to execute with specials</i></details>
### Smoke Bomb
- duration increased from `3s` -> `4s`
- cooldown increased from `6s` -> `9s`
- character lift decreased from `?` -> `?`
### Lights Out
- damage increased from `600%` -> `700%`
- cooldown increased from `4s` -> `5s`
- now marks targets for execution below `15% health` for `1s`
### Desperado
- damage decreased from `600%` -> `250%`
- cooldown decreased from `4s` -> `3s`
- now carries `?` tokens over between stages, based on Bandit's current level
- now marks targets for execution below `15% health` for `1s`

## Captain
<details><i>"The Captain changes are, like that of Bandit, mostly focused on making him less of a "m1 character". Less of his gameplay is skewed towards spamming primary attacks all the time, and instead on the interesting quirks that arise from his unique kit. For Captain, that means area denial and general crowd control."</i></details>

- added 1 new Primary, 2 new Secondary skills
### Microbots
- cooldown increased from `0.5s` -> `1.5s``?`
  <details>"attacks about 1/3 as often"; not given exact numbers here, and assuming it still scales with attack speed</details>
### Vulcan Shotgun
- cooldown increased from `0s` -> `1.5s`; cooldown begins at start of cast
- stock increased from `0` -> `2`; recharges all stock at once
- damage decreased from `120%` -> `100%`
- proc coefficient decreased from `0.75` -> `0.5`
### Power Tazer
- impact radius increased from `2m` -> `6m`
- damage increased from `100%` -> `200%`
- now deals `500%` damage after bouncing
- cooldown decreased from `6s` -> `5s`
### OGM-72 'DIABLO' Strike
- now bypasses one-shot protection
### Orbital Supply Beacon
- all beacons are now refunded at the start of the teleporter event
- **Beacon: Healing**
  - radius increased from `9m` -> `12m`
- **Beacon: Shocking**
  - radius increased from `9m` -> `12m`
  - fire rate increased from `3s` -> `2s`
  - damage increased from `?` -> `50%`
  - proc coefficient increased from `0` -> `0.4`
    <details>the probe landings themselves maintain their proc coefficient of `0` and `2000%` damage</details>
  - force increased`?`
- **Beacon: Hacking**
  - hack rate decreased from `15s/chest cost` -> `30s/chest cost`
  <details>note that Beacon: Hacking does not work on Shrine of Dio for balance reasons</details>
- **Beacon: Resupply**
  - now grants 25% cooldown reduction to nearby allies

## Commando
<details><i>"Commando has been deserving of some kit love since day 1! The hope with these changes is that it will help Commando feel more versatile with kit options, and less like he must be played a certain way or with a certain set of skills."</i></details>

### Frag Grenade
- damage increased from `700%` -> `1400%`
- cooldown increased from `5s` -> `10s`
- stock decreased from `2` -> `1`
- blast radius increased from `11m` -> `14m`
- damage falloff removed
- can now be cooked; cooldown begins at start of cast
### Phase Round
- cooldown increased from `3s` -> `5s`
- damage increased from `300%` -> `500%`
- projectile size doubled
### Phase Blast
- cooldown increased from `3s` -> `5s`
- damage increased from `8x200%` -> `8x250%`
### Tactical Dive
- stock increased from `1` -> `2`
### Tactical Slide
- cooldown increased from `4s` -> `5s`
### Suppressive Fire
- damage increased from `100%` -> `120%` per bullet
- cooldown reduced from `9s` -> `8s`

## Engineer
### Mobile Turrets
- now sprint whenever possible
- HP regen increased from `0.6 + 0.12/lvl` -> `2.5 + 0.5/lvl`
- armor increased from `0` -> `12`
- range increased from `25` -> `45` (*stationary turrets have a range of 60*)
  <details>
  - this change needs more testing imo. Gauss turrets have more range but experience damage falloff from `25-60m` down to `50% damage` according to the wiki. The numbers in the descriptions seem unreliable on the wiki as well, and might need in-world testing. Carbonizers also scale tick rate with attack speed, but have a `0.6` proc coefficient.
  - even if the testing feels fine, I'd still like to create better descriptions for both of these.
  - [ ] does it match the laser graphically?
  - can they reach flying targets reliably with their default range? **no**
  </details>
### Pressure Mine
- blast radius of both stages increased to `detection radius + 2m`, up to `9.5m` when fully armed
- arm time decreased from `3s` -> `2s`

## Huntress
- range increased by `2m/lvl`
### Strafe
- damage increased from `150%` -> `200%`
### Flurry
<details><i>"These changes make Flurry DPS better at ~50% Crit, Flurry combined DPS better at ~56% Crit, Flurry PPS always better and Flurry Proc DPS better at ~67% Crit when compared to Strafe."</i></details>

- damage increased from `100%` -> `120%` per arrow
- fire rate increased from `1.3s` -> `1.0s`
  <details>time between shots is being decreased, this is a buff</details>
- proc coefficient increased from `0.7` -> `1.0`
- non-crit arrow count decreased from `3` -> `2`
- crit arrow count decreased from `6` -> `4`
### Laser Glaive
- cooldown decreased from `7s` -> `6s`
- proc coefficient increased from `0.8` -> `1.0`
- character lift increased from `30` -> `66`
  - scales with animation speed
- animation speed increased from `1.1s` -> `0.8s`
  <details>time to complete animation is being decreased, this is a buff</details>
### Blink
- speed coefficient increased from `14` -> `17`
- cooldown decreased from `7s` -> `5s`
### Phase Blink
- speed coefficient increased from `15` -> `18`
- max stock decreased from `3` -> `2`
- cooldown increased from `2s` -> `2.25s`
### Arrow Rain
- proc coefficient increased from `0.2` -> `0.5`
- cooldown decreased from `12s` -> `9s`
### Ballista
- cooldown decreased from `12s` -> `10s`

## MUL-T
<details><i>"Mostly just QOL! Some of these changes in particular are meant to help encourage MUL-T to more actively switch between different weapons."</i></details>

- movement speed increased from `7m/s` -> `9m/s`
- acceleration decreased from `30` -> `25`
### Auto-Nailgun
- removed corkscrew pattern introduced in Content Update 6; now fires randomly again
- now always fires its shotgun nail blast (`12 nails`) when the attack ends
### Scrap Launcher
- now no longer resets its cooldown when firing subsequent shots
- cooldown increased from `1.5s` -> `3s`
- projectile duration decreased from `0.3s` -> `0.2s`
- projectile speed increased from `100m/s` -> `150m/s`
  <details>overall, these projectile changes result in the same range (`30m`) but faster and more accurate shots</details>
- projectile now affected slightly by gravity
### Retool
- now grants an armor buff while switching weapons`?`
  <details>actual value unknown</details>
- swap duration increased from `0.4s` -> `0.75s`
- cooldown increased from `0.5s` -> `1.5s`

## Rex
<details><i>"These REX changes are focused on giving them slightly riskier gameplay, almost to invoke the unique feel of REX as they were when they first released in Scorched Acres but with the QOL improvements of Hidden Realms."</i></details>

### DIRECTIVE: Inject
- syringe healing decreased from `60%` -> `30%` of damage dealt
### Seed Barrage
- damage increased from `450%` -> `600%`
- cooldown increased from `0.5s` -> `0.75s`
### DIRECTIVE: Drill
- cooldown decreased from `6s` -> `4s`
### Bramble Volley
- healing decreased from `10% max health` -> `7% max health` per target hit
### DIRECTIVE: Harvest
- now executes targets below `15% max health`
- endlag decreased from `?` -> `0.5s`

# Incomplete Info
- ShareSuite
- ArtificerExtended
