# Explosions

WeaponZ supports configurable explosive weapons.
Explosions are fully server-side and do not use vanilla TNT logic.

Enabling Explosive Weapons
```yalm
weapon:
  shooting:
    type: explosion
```

When enabled, the weapon will trigger a custom explosion on hit.

## Explosion Configuration
```yalm
weapon:
  explosion:
    radius: 4.0
    damage: 14.0
    knockback: 1.2
    destroy-blocks: false
    fire: false
```
Fields
Field	Description
radius	Explosion radius (blocks)
damage	Maximum damage at center
knockback	Knockback strength
destroy-blocks   Allow to destroy block
fire    Make a fire on explosion

Damage scales with distance from explosion center.

Explosion Damage Logic

Entities closer = more damage

Entities at edge = reduced damage

Armor is applied normally

Damage bypasses vanilla hurt resistance (WeaponZ only)

## Explosion Sounds
```yalm
weapon:
  explosion:
    sound: "entity.generic.explode" 
```

✔ Supports custom resource pack sounds
✔ Safe string-based sound playback
✔ No Sound.valueOf() crashes

Explosion Visual Effects

Explosions use:

Custom particles

Custom Sounds

Safe for:

Survival

PvP

Minigames

## Example Explosive Weapon
```yalm
weapon:
  name: "rpg"
  display-name: "&cRPG Launcher"

  shooting:
    type: explosion
    right-click: false

  explosion:
    radius: 6.0
    damage: 20.0
    knockback: 1.8
    destroy-blocks: false
    fire: false
    sound: "rpg.explode"

```
Notes & Limitations

Explosions do not break blocks (if you have ```yalm destroy-blocks: false ```)

Damage is fully controlled by YML

Compatible with armor & enchantments

Safe for Paper 1.21.4