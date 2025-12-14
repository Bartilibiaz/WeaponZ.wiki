# Frequently Asked Questions

This page answers the most common questions about WeaponZ.

## General
### ❓ What Minecraft versions are supported?

WeaponZ officially supports:

Paper 1.21.4

Java 21

Other versions or server software (Spigot, forks) are not supported.

### ❓ Does WeaponZ require a resource pack?

Yes.
WeaponZ relies on Custom Model Data (CMD) for weapon identification and visuals.

Without a resource pack:

Weapons will function

Models will look like normal items

### ❓ Does WeaponZ use NBT or PersistentDataContainer?

No.

WeaponZ uses:

✅ Custom Model Data only

It does not use:

NBT

PersistentDataContainer

Item name prefixes

This improves performance and compatibility.

## Combat & Damage
### ❓ Why do weapons ignore vanilla damage cooldown?

WeaponZ intentionally disables:

Hurt resistance

Knockback

Only for WeaponZ hits.

This allows:

Full-auto weapons

Consistent damage per bullet

FPS-style combat

### ❓ Why do some bullets not deal damage?

Common reasons:

Weapon raycast range is too short

Entity was not detected in raycast

Another plugin modifies combat events

Incorrect weapon CMD

### ❓ Do explosions damage blocks?

No.

### WeaponZ explosions:

Do not break blocks

Do not create fire

Are safe for survival worlds

## Recoil
### ❓ Why does recoil not move the player?

Recoil is camera-only by design.

This avoids:

Anti-cheat conflicts

Block placement issues

Unwanted player displacement

### ❓ Can I disable recoil?

Yes.

Set recoil values to zero:
```yalm
recoil:
  vertical: 0.0
  horizontal: 0.0
```
## Controls
### ❓ Why can’t I break or place blocks?

This usually happens when PlayerInteractEvent is cancelled too early.

✔ Always check if the player is holding a weapon before calling:

event.setCancelled(true);

### ❓ Can I disable right-click shooting?

Yes.

weapon:
  shooting:
    right-click: false


This disables full-auto for that weapon.

## Configuration
### ❓ Do I need to restart the server after editing weapons?

Recommended: No

For every edit in YALM file use:
/weapons reload


### ❓ Can each weapon have different recoil and sounds?

Yes.

WeaponZ supports:

Per-weapon recoil

Per-weapon sounds

Per-weapon explosion behavior

All controlled via YML.

## Performance
### ❓ Is WeaponZ optimized?

Yes.

Uses hitscan (raycast), not projectiles

No NBT scanning

No heavy schedulers

Events are filtered early

WeaponZ is safe for:

PvP servers

Minigames

Survival with custom combat

### ❓ Can WeaponZ cause lag?

Under normal use: No

Lag can occur if:

Very high fire-rate weapons are spammed

Extremely long raycast ranges are used

Too many particles are spawned

## Compatibility
### ❓ Is WeaponZ compatible with anti-cheat plugins?

Mostly yes.

Because WeaponZ:

Does not move players

Does not modify velocity

Uses server-side logic

However, very strict anti-cheats may need exceptions.

### ❓ Can I use WeaponZ with other combat plugins?

Not recommended.

Plugins that modify:

Damage

Knockback

Invulnerability frames

may conflict with WeaponZ.

## Development
### ❓ Can I add my own weapons?

Yes.

Create a new .yml file inside:

plugins/WeaponZ/weapons/


No recompilation required.

### ❓ Is WeaponZ open-source?

If published on GitHub:

Code can be modified

Pull requests are welcome

Documentation contributions are encouraged

Troubleshooting
### ❓ Weapons don’t shoot at all

Check:

Weapon CMD matches resource pack

Ammo exists

Fire-rate is not zero

PlayerInteractEvent is not blocked by another plugin

❓ Explosions deal no damage

Make sure:

shooting.type: explosion

explosion.damage is set

Explosion radius is greater than 0

## Support
### ❓ Where can I report bugs or request features?

Use:

GitHub Issues

Include:

Paper version

Weapon config

Console logs

Final Notes

## WeaponZ is designed to feel:

Modern

Predictable

FPS-like

While still respecting Minecraft server stability.