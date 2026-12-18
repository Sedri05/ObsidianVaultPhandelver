
```statblock
layout: "Basic 5e Layout"
name: "Nezzar the Spider"
size: "Medium"
type: "Humanoid"
subtype: "Elf, Wizard"
alignment: "Neutral Evil"
ac: "11 (14 with mage armor)"
hp: 27
hit_dice: "6d8"
speed: "30 ft."
stats: [9, 13, 10, 16, 14, 13]
saves:
  int: "5"
  wis: "4"
skillsaves:
  arcana: "5"
  perception: "4"
  stealth: "3"
senses: "darkvision 120 ft., passive Perception 14"
languages: "Common, Elvish, Undercommon"
cr: 2
traits:
  - name: Legendary Resistance (2/day)
    desc: "If the spider fails a saving throw, it can choose to succeed instead."
  - name: "Special Equipment"
    desc: "Nezznar has a fully charged [[Spider Staff]] (see appendix B)."
  - name: "Fey Ancestry"
    desc: "Nezznar has advantage on saving throws to avoid or end the charmed condition on himself, and magic can't put him to sleep."
  - name: "Sunlight Sensitivity"
    desc: "Nezznar has disadvantage on attack rolls while he or his target is in sunlight."
actions:
  - name: "Multiattack"
    desc: "Nezznar makes two Poison Blast attacks."
  - name: "Poison Blast"
    desc: "Melee or Ranged Spell Attack: +5 to hit, reach 5 ft. or range 120 ft., one creature. Hit: 9 (2d8) poison damage."
  - name: "Spellcasting"
    desc: "Nezznar casts one of the following spells, using Intelligence as the spellcasting ability (spell save DC 13 unless otherwise noted):\nAt will: dancing lights, mage hand, spider climb (from spider staff), web (from spider staff; save DC 15)\n1/day each: darkness, faerie fire, invisibility, mage armor, magic missile, suggestion, fireball"
```
When taken down, the amulet he wears around his neck starts glowing intensely, transforming him in to a Drider and driving him mad with rage, attacking anything that isn't a spider. He also summons a magical longsword in his hand.
```statblock
name: Nezzar Phase 2
source: 5e SRD
size: Large
type: monstrosity
subtype: ""
alignment: chaotic evil
ac: 16
hp: 123
hit_dice: 13d10 + 51
speed: 30 ft., climb 30 ft.
stats:
  - 16
  - 16
  - 18
  - 13
  - 14
  - 12
skillsaves:
  - perception: 5
  - stealth: 9
saves:
  - con: 7
  - Wis: 5
  - Int: 4
  - Str: 6
damage_vulnerabilities: ""
damage_resistances: ""
damage_immunities: ""
condition_immunities: ""
senses: darkvision 120 ft., passive Perception 15
languages: Elvish, Undercommon
cr: "6"
bestiary: true
traits:
  - name: Legendary Resistance (2/day)
    desc: "If the spider fails a saving throw, it can choose to succeed instead."
  - name: Fey Ancestry
    desc: The drider has advantage on saving throws against being charmed, and magic can't put the drider to sleep.
    attack_bonus: 0
  - name: Innate Spellcasting
    desc: |-
      The drider's innate spellcasting ability is Wisdom (spell save DC 13). The drider can innately cast the following spells, requiring no material components:
      At will: dancing lights
      1/day each: darkness, faerie fire
  - name: Spider Climb
    desc: The drider can climb difficult surfaces, including upside down on ceilings, without needing to make an ability check.
  - name: Sunlight Sensitivity
    desc: While in sunlight, the drider has disadvantage on attack rolls, as well as on Wisdom (Perception) checks that rely on sight.
  - name: Web Walker
    desc: The drider ignores movement restrictions caused by webbing.
actions:
  - name: Multiattack
    desc: The drider makes three attacks, either with its longsword or its longbow. It can replace one of those attacks with a bite attack.
  - name: Bite
    desc: "Melee Weapon Attack: +6 to hit, reach 5 ft., one creature. Hit: 2 (1d4) piercing damage plus 9 (2d8) poison damage."
  - name: Longsword
    desc: "Melee Weapon Attack: +6 to hit, reach 5 ft., one target. Hit: 1 (2d6 + 3) magical slashing damage, or 1 (2d8 + 3) magical slashing damage if used with two hands."
  - name: Longbow
    desc: "Ranged Weapon Attack: +6 to hit, range 150/600 ft., one target. Hit: 1 (1d8 + 3) piercing damage plus 1 (1d8) poison damage."
mythic_description: "Nezzar can forgo one of its attacks to initiate a battlefield action. A battlefield action takes one or more turns to resolve. If a battlefield action resolves on its turn, it can't use that battlefield action again untill its next turn."
mythic_actions:
  - name: "Summon"
    desc: "Nezzar raises its hands, creating a 2 summoning circles at 2 unoccupied points it can see within 60 feet of itself. At the beginning of its next turn, one [[Giant Spider|giant spider]] appears in each circle if the space is unoccupied."
  - name: "Cleave"  
    desc: "Nezzar winds up his sword. Until the beginning of its next turn, whenever a creature deals damage to it, Nezzar turns to face that creature if it is withing 10ft. of him. At the beginning of its next turn, Nezzar unleash a sweeping strike targeting all spaces 10ft. in front of it. Each creature in that area must make a DC14 Dexterity saving throw, taking 1 (3d10) magical slashing damage on a failed save, or half as much damage on a successful one."
  - name: "Eruption"  
    desc: "Nezzar slams the ground, causing the earth to tremble beneath a point it can see within 60 feet of itself. At the beginning of its next turn, the ground erupts with webbing in a 10-foot-radius, 20-foot-high cylinder centered on that point. Each creature in that area must make a DC14 Dexterity saving throw, taking 1 (2d10) bludgeoning damage on a failed save and becoming restrained, or half as much damage on a successful one. The area becomes difficult terrain for 1 minute."
  - name: "Heal"  
    desc: "Nezzar raises its hands, causing a green glowing aura around them as if concentrating on a spell. If at the beginning of its next turn its concentration has not been broken, Nezzar heals for 1 (2d10+10) Hit Points."
```
