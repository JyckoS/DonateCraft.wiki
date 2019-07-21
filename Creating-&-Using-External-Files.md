## Locations
External Files are located at the folder **plugins/DonateCraft/externals**

Acceptable form: **YAML**

## Tutorial, Creating your First External File
In the folder **externals** (_**plugins/DonateCraft/externals**_), create a new file called ```"<anyname>.yml"``` like ```"perks.yml"```.

To create a GUI Section (Optional):
```YAML
GUI: #Create the main root section "GUI" (MUST)
  Ranks: # Add your GUI Key
    Size: <9/18/27/36/45/54> # Size
    Title: "&c&lStore &e&l&m &e&l> &a&lRanks" # Title for you gui
    Items: # Items in your GUI
       0: "YOURITEM" # Slot: <Item Key>
```

To create an Item Section (Optional):
```YAML
items: # Main item Section (MUST)
  youritemkeyhere: #Item Key
    name: 'itemnamehere'
    lore:
    - '  '
    discount_lore:
    - ' '
    material: <MATERIAL>
    damage: 0
    blacklisted_perm: <BPERM>
    req_perm: <RPERM>
    cost: <PRICE>
    discount: <DISCOUNT>
    action: <ACTION>
```

To create an action section (Optional):
```YAML
Actions: # Main section "Actions" (MUST)
  BUYPERK: #Your action key
  - "%TITL Thank you-Dude" # Action Contents
```
