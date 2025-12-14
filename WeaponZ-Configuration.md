# WeaponZ Configuration (YAML)
First create a new file weapon-name.yml in folder weapons.
## Basic Settings
```yalm
weapon:
  # Nazwa broni (identyfikator w kodzie)
  name: "ak-74"
  
  # Nazwa wyświetlana dla gracza
  display-name: "§c§lAK-74 Rifle"
  
  # Konfiguracja głównej ręki (mainhand)
  mainhand:
    # Typ itemu (Material name)
    type: "WARPED_FUNGUS_ON_A_STICK"
    # Custom Model Data dla głównej ręki
    custom-model-data: 10
  
  # Konfiguracja drugiej ręki (offhand)
  offhand:
    # Typ itemu
    type: "WARPED_FUNGUS_ON_A_STICK"
    # Custom Model Data dla drugiej ręki
    custom-model-data: 10
  
  # Konfiguracja amunicji
  ammunition:
    # Typ itemu magazynku
    item-type: "SNOWBALL"
    # Custom Model Data magazynku
    custom-model-data: 3
    
    # Liczba pocisków na magazynek
    magazine-size: 30
    
    # Czas przeładowania w sekundach
    reload-time: 2.5
```