
```statblock
layout: "Basic 5e Layout"
name: "Fiendish Auger"
size: "Huge"
type: "Construct"
alignment: "typically Neutral Evil"
ac: "15 (natural armor)"
hp: 85
hit_dice: "9d12 + 27"
speed: "40 ft., burrow 30 ft."
stats: [23, 10, 17, 6, 12, 5]
damage_immunities: "fire, poison"
condition_immunities: "blinded, charmed, exhaustion, frightened, paralyzed, petrified, poisoned, unconscious"
senses: "blindsight 60 ft. (can't see beyond this radius), passive Perception 11"
languages: "—"
cr: "5"
traits:
  - name: "Siege Monster"
    desc: "The auger deals double damage to objects and structures."
  - name: "Tunneler"
    desc: "The auger can burrow through solid rock at half its burrow speed and leaves a 10-foot-diameter tunnel in its wake."
actions:
  - name: "Flaming Drill"
    desc: "Melee Weapon Attack: +9 to hit, reach 5 ft., one target. Hit: 17 (2d10 + 6) piercing damage plus 7 (2d6) fire damage. If the auger moves at least 20 feet in a straight line toward the target immediately before the hit, the target takes an additional 11 (2d10) piercing damage, and if the target is a creature, it must succeed on a DC 17 Strength saving throw or have the prone condition."
bonus_actions:
  - name: "Burst of Heat (Recharge 5–6)"
    desc: "The auger releases an intense burst of heat in a 30-foot-radius sphere centered on itself. This heat spreads around corners. Each creature in this area must make a DC 17 Constitution saving throw, taking 13 (3d8) fire damage on a failed save, or half as much damage on a successful one."
```
