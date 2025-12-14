# WeaponZ Configuration (YAML)
First create a new file weapon-name.yml in folder weapons.
## Basic Settings
```yalm
weapon:

  name: "ak-74"
  
  display-name: "§c§lAK-74 Rifle"
  
  mainhand:
    type: "WARPED_FUNGUS_ON_A_STICK"

    custom-model-data: 10
  
  offhand:
    type: "WARPED_FUNGUS_ON_A_STICK"

    custom-model-data: 10
  
  ammunition:
    item-type: "SNOWBALL"

    custom-model-data: 3
    
    magazine-size: 30
    
    reload-time: 2.5
```
## Combat
```yalm
  combat:
    damage: 6
    
    recoil:
      vertical-base: 0.4        
      vertical-growth: 0.05     
      horizontal-base: 1.5      
      horizontal-growth: 0.15   
      reset-time-ms: 300
 
    spread-normal: 0.25
    
    spread-scoped: 0.08    

    fire-rate: 0.1
    
    range: 100
```
## Sounds
```yalm 
  sounds:

    shoot: "ak74.shoot"

    reload: "entity.armor_stand.place"

    empty: "entity.item.break"
```