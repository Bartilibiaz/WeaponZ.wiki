# Recoil System

WeaponZ uses a camera-only recoil system.
Recoil affects only the player’s view rotation, not movement or velocity.

✔ No player knockback
✔ No position teleport abuse
✔ Smooth and configurable
✔ Per-weapon settings

Core Principles

Recoil modifies yaw & pitch

Player position is never changed

Recoil is applied only when firing a weapon

Fully configurable via YML

Supports horizontal + vertical recoil

## Enabling Recoil

Recoil is enabled by default when recoil values are present in the weapon configuration.
```yalm
weapon:
  recoil:
    vertical-base: 0.4        
    vertical-growth: 0.05     
    horizontal-base: 1.5      
    horizontal-growth: 0.15   
    reset-time-ms: 300
```
Recoil Configuration
Recoil Fields
Field	Description
vertical-base	Vertical camera recoil (up/down)
horizontal	Horizontal recoil (left/right)

## Vertical Recoil
```yalm
vertical-base: 0.35
```

Positive value = camera moves upward

Lower values = more controllable weapon

Recommended range: 0.1 – 0.6

## Horizontal Recoil
```yalm
horizontal: 0.15
```

Random left/right sway

Simulates weapon instability

Recommended range: 0.05 – 0.3

## Example Recoil Profiles
```yalm
SMG (Low Recoil)
recoil:
  vertical: 0.15
  horizontal: 0.05
```
```yalm
Assault Rifle
recoil:
  vertical: 0.35
  horizontal: 0.15
```
```yalm
Heavy Weapon
recoil:
  vertical: 0.6
  horizontal: 0.25
```
How Recoil Is Applied (Concept)

Player fires a weapon

Weapon recoil values are read from YML

Random horizontal offset is calculated

Vertical offset is applied

Camera rotation is updated smoothly

No Movement Interference

The recoil system:

>❌ Does NOT use velocity

>❌ Does NOT teleport the player

>❌ Does NOT interfere with walking or jumping

This ensures:

No block placement issues

No anti-cheat conflicts

Vanilla-like movement

## Compatibility

✔ Paper 1.21.4
✔ Resource packs
✔ PvP & PvE
✔ Full-auto & single-shot

Common Mistakes
>❌ Too much vertical recoil

>❌ Lower the vertical value.

>❌ Weapon feels unstable

Reduce horizontal or increase smoothness.

❌ Camera snaps too hard

Increase smoothness.