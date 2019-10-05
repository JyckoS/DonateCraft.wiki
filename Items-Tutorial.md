## What are items?
Items are stuff you will be using when doing a setup of DonateCraft. When people purchase something, they will purchase the item. Item holds most of the information including **price** (Price of the item), **action** (Action to be executed when purchased), and much more.

## How to use the items?
You got your items set-up. Now, put them in your gui.
```YAML
#
# Your typical gui 
#
GUI:
 ranks:
    size: 18
    title: "&7Your GUI"
    items:
       0: "YOURITEMKEY" # Slot 0
```

## Available item tags
```YAML
items:
  YOUR_ITEM:
    icons: # Optional, list of materials the item will change into.
    - "IRON_INGOT"
    - "GOLD_INGOT"
    - "DIAMOND"
    icon_rate: 40 # Optional, how often your icons will change in ticks. 20 ticks = 1 second
    name: "name" # Must

    lore: # Must
    - ""

    discount_lore: # Optional, lore used when item is in discount.
    - ""

    amount: 2 # Optional, item amount

    material: WHITE_WOOL # Must

    damage: 0 # Optional, item damage, also called durability.

    enchanted: false #Optional, whether item will be enchanted or not.

    default_stock: 1 # Optional, amount of item stocks.

    req_perm: "required.permission" # Optional, required permission to buy the specific item.

    blacklisted_perm: "blacklisted.permission" # Optional, unallowed permission.

    req_tag: "REQTAG" # Optional, required tag to purchase item.

    req_tag_item: "NEUTRAL" # Optional, Item placed when tag does not exist.

    banned_tag: "BLACKTAG" # Optional, people with this tag may not purchase the item.

    banned_tag_item: "NEUTRAL2" # Optional, item placed when tag exists.

    head: "" # Optional, texture for minecraft head. Head over to 'Using Custom Heads' page in the wiki for more.

    cost: 10 # Must, 0 for no price.

    model: 999 # Optional, Custom Model Data for your item. Suggested by @iRedFox.

    money_cost: 0 # Optional, add a vault price.

    force_discount: true # Optional, if set to true, even if this discount is less than the global discount or this item has no discount, it will still follow this item's discount, ignoring others.

    action: MVIPACTION # Must, executes specific action when item is bought. Head over to 'Actions tutorial' page in the wiki for this.
```