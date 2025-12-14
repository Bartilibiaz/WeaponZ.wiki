# WeaponZ Configuration (YML)
WeaponZ uses YAML-based weapon definitions.
Each weapon is defined in its own .yml file located in:

plugins/WeaponZ/weapons/

This system allows full per-weapon customization without recompiling the plugin.

## Basic Weapon File Structure
```yalm
weapon:
  name: "ak47"
  display-name: "&cAK-47"

  mainhand:
    type: WARPED_FUNGUS_ON_A_STICK
    custom-model-data: 101

  offhand:
    type: WARPED_FUNGUS_ON_A_STICK
    custom-model-data: 102
```
Weapon Identification

WeaponZ identifies weapons only by Custom Model Data (CMD).

❌ No NBT

❌ No name prefixes

❌ No PersistentDataContainer

✅ CMD only

This ensures:

High performance

Compatibility with resource packs

Clean item handling

## Ammunition Settings
```yalm
weapon:
  ammunition:
    item-type: SNOWBALL
    custom-model-data: 3
    magazine-size: 30
    reload-time: 1.5
```
Explanation
Field	Description
item-type	Bukkit Material used as ammo
custom-model-data	CMD for ammo item
magazine-size	Bullets per magazine
reload-time	Reload duration (seconds)
## Combat Settings
```yalm
weapon:
  combat:
    damage: 7.5
    fire-rate: 0.1
    range: 100

    spread-normal: 0.25
    spread-scoped: 0.05
```
Combat Fields
Field	Description
damage	Damage per hit
fire-rate	Time between shots (seconds)
range	Raycast range (blocks)
spread-normal	Bullet spread (hip fire)
spread-scoped	Bullet spread (scoped)
## Shooting Mode
```yalm
weapon:
  shooting:
    type: normal
    right-click: true
```
Shooting Types
Type	Description
normal	Hitscan raycast
explosion	Explosive projectile logic
right-click

true → Full-auto enabled

false → Right click disabled

## Sounds
```yalm
weapon:
  sounds:
    shoot: "ak47.shoot"
    reload: "entity.armor_stand.place"
    empty: "entity.item.break"
```

Supports:

Vanilla sounds

Resource pack custom sounds

## Example Full Weapon File
```yalm
weapon:
  name: "ak47"
  display-name: "&cAK-47"

  mainhand:
    type: WARPED_FUNGUS_ON_A_STICK
    custom-model-data: 101

  offhand:
    type: WARPED_FUNGUS_ON_A_STICK
    custom-model-data: 102

  ammunition:
    item-type: SNOWBALL
    custom-model-data: 3
    magazine-size: 30
    reload-time: 1.5

  combat:
    damage: 7.5
    fire-rate: 0.1
    range: 100
    spread-normal: 0.25
    spread-scoped: 0.05

  shooting:
    type: normal
    right-click: true

  recoil:
    vertical: 0.35
    horizontal: 0.15

  sounds:
    shoot: "ak47.shoot"
    reload: "entity.armor_stand.place"
    empty: "entity.item.break"
```