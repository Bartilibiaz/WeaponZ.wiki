# Installation

This guide explains how to install and run WeaponZ on a Paper server for Minecraft 1.21.4.

## Requirements

Before installing WeaponZ, make sure you have:

Minecraft Server: Paper 1.21.4

Java: Java 21 (required for 1.21+)

Server type: Paper (Spigot is not recommended)

Operating System: Windows / Linux / macOS

Permissions: Access to server files and console

>⚠️ WeaponZ relies on Paper-specific behavior and advanced event handling.
>Using Spigot or forks may cause unexpected issues.

## Step 1 – Download Paper 1.21.4

Go to the official Paper website

Download Paper for Minecraft 1.21.4

Place the paper-1.21.4.jar file in your server folder

Start the server once to generate default files:

java -jar paper-1.21.4.jar


Accept the EULA in eula.txt:
```text
eula=true
```
## Step 2 – Install WeaponZ

Download WeaponZ.jar

Move the file into the plugins/ directory:

server/
 ├─ plugins/
 │   └─ WeaponZ.jar
 ├─ paper-1.21.4.jar
 └─ server.properties

Start or restart the server

If the plugin loads correctly, you should see something like:

[WeaponZ] WeaponZ enabled

## Step 3 – First Startup & File Generation

On first startup, WeaponZ will generate its default folders and files:

plugins/
 └─ WeaponZ/
     ├─ weapons/
     │   └─ example_weapon.yml
     └─ config.yml

> Do not delete these files unless you know what you are doing.

## Step 4 – Resource Pack (Required)

WeaponZ uses Custom Model Data (CMD) for weapon models.

You must have:

A resource pack

Proper custom_model_data values matching your weapon .yml files

**Example:**
```yalm
mainhand:
    type: "WARPED_FUNGUS_ON_A_STICK"

    custom-model-data: 10
  
  # Konfiguracja drugiej ręki (offhand)
  offhand:
    type: "WARPED_FUNGUS_ON_A_STICK"

    custom-model-data: 10
```

>⚠️ Without a resource pack, weapons will work mechanically
>but will look like normal items.

## Step 5 – Server Settings (Recommended)

Edit server.properties:

allow-flight=true


Paper settings are usually fine by default, but for best results:

Do not use aggressive anti-cheat

Disable plugins that modify combat or knockback

## Step 6 – Reloading Weapons

After editing weapon configuration files:

Recommended:
/restart

If supported:
/weaponz reload


⚠️ Hot reload is not guaranteed for all systems (raycast, recoil, explosion logic).

## Step 7 – Verifying Installation

To verify that WeaponZ works correctly:

Join the server

Obtain a weapon item (with correct CMD)

Left Click → Single shot

Right Click → Full auto (if enabled)

Check:

Damage works

Recoil affects only camera

No knockback / no hurt cooldown on WeaponZ hits