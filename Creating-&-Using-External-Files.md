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
  YOUR_ITEM:
    name: "name" # Must
    lore: # Must
    - ""
    discount_lore: # Optional, lore used when item is in discount.
    - ""
    material: <material> # Must
    damage: 0 # Optional, item damage, also called durability.
    enchanted: false #Optional, whether item will be enchanted or not.
    default_stock: 1 # Optional, amount of item stocks.
    req_perm: "required.permission" # Optional, required permission to buy the specific item.
    blacklisted_perm: "blacklisted.permission" # Optional, unallowed permission.
    head: "" # Optional, texture for minecraft head.
    cost: 10 # Must, 0 for no price.
    action: MVIPACTION # Must, executes the action when item is bought.
```

To create an action section (Optional):
```YAML
Actions: # Main section "Actions" (MUST)
  BUYPERK: #Your action key
  - "%TITL Thank you-Dude" # Action Contents
```
