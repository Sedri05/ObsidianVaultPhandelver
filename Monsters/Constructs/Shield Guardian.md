
```statblock
name: Shield Guardian
source: 5e SRD
size: Large
type: construct
subtype: ""
alignment: unaligned
ac: 17
hp: 142
hit_dice: 15d10 + 59
speed: 30 ft.
stats:
  - 18
  - 8
  - 18
  - 7
  - 10
  - 3
damage_vulnerabilities: ""
damage_resistances: ""
damage_immunities: poison
condition_immunities: charmed, exhaustion, frightened, paralyzed, poisoned
senses: blindsight 10 ft., darkvision 60 ft., passive Perception 10
languages: understands commands given in any language but can't speak
cr: "7"
bestiary: true
traits:
  - name: Bound
    desc: The shield guardian is magically bound to an amulet. As long as the guardian and its amulet are on the same plane of existence, the amulet's wearer can telepathically call the guardian to travel to it, and the guardian knows the distance and direction to the amulet. If the guardian is within 60 feet of the amulet's wearer, half of any damage the wearer takes (rounded up) is transferred to the guardian.
    attack_bonus: 0
  - name: Regeneration
    desc: The shield guardian regains 10 hit points at the start of its turn if it has at least 1 hit. point.
    attack_bonus: 0
  - name: Spell Storing
    desc: A spellcaster who wears the shield guardian's amulet can cause the guardian to store one spell of 4th level or lower. To do so, the wearer must cast the spell on the guardian. The spell has no effect but is stored within the guardian. When commanded to do so by the wearer or when a situation arises that was predefined by the spellcaster, the guardian casts the stored spell with any parameters set by the original caster, requiring no components. When the spell is cast or a new spell is stored, any previously stored spell is lost.
    attack_bonus: 0
actions:
  - name: Multiattack
    desc: The guardian makes two fist attacks.
    attack_bonus: 0
  - name: Fist
    desc: "Melee Weapon Attack: +7 to hit, reach 5 ft., one target. Hit: 11 (2d6 + 4) bludgeoning damage."
    attack_bonus: 7
    damage_dice: 2d6
    damage_bonus: 4
reactions:
  - name: Shield
    desc: When a creature makes an attack against the wearer of the guardian's amulet, the guardian grants a \+2 bonus to the wearer's AC if the guardian is within 5 feet of the wearer.
    attack_bonus: 0
mythic_description: "At the end of the Shield Guardians turn it can initiate a battlefield action. A battlefield action takes one or more turns to resolve. But usually resolves at the start of this creature's next turn."
mythic_actions:
  - name: "Eruption"  
    desc: "The Shield Guardian stomps the ground, causing the earth to tremble beneath it. At the beginning of its next turn, the ground erupts in a 15-foot-radius, 20-foot-high cylinder centered on that point. Each creature in that area must make a DC15 Dexterity saving throw, taking 1 (3d10) bludgeoning damage on a failed save, or half as much damage on a successful one."
  - name: "Charge"
    desc: "The Shield guardian changes his stance, preparing to sprint forward towards the last creature that attacked it. Until the beginning of its next turn, whenever a creature deals damage to it, the Shield Guardian turns to face that creature. At the beginning of its next turn, it sprints forward 30ft. pinning the first creature in its way pushing it to the ends of the Shield Guardians charge. The creature must make a DC15 Strength saving throw, taking 1 (3d10) bludgeoning damage and becoming prone on a failed save, or half as much damage on a successful one."

```
