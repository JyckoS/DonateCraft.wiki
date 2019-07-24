### Ok, you got the plugin with you. What to do now? How can you get the max out of the plugin?

First things first, you have to set it up. And I have to tell you first that this might take a plenty of time. 

There will be 3 things that you need to modify:
1. Actions.yml
2. Items.yml
3. GUI.yml

Before setting them up, you need to:
* Know what you will be selling
* Know their price
* Know how they will get the cash
* Understand how DonateCraft works

Now you got the plans ready, all you have to do is:
## Set them up.

### Beginning
Let's start with the Actions.yml,
action is something that will be executed once a person bought the item. 

# Example: Classic ranks
```Actions:
   VIPACTION: # Action Name
   - "%CGUI" # Close gui
   - "%BCST&e&l[!] &6Thank you &e$p &6for buying VIP!" # Announces that player bought the vip
   - "manuaddp $p essentials.fly" # Add player the permissions to fly, (eula?, idk)
   - "eco give $p 1000" # Give them money
   - "%TITL&a&lPurchase Complete-&f&l VIP &a&lpurchased." # Show them a title they bought vip.

```

Now that is the action that will be executed when they bought vip,
all you have to do is to have an item which allows them to buy the vip.
```
items:
  YOUR_ITEM:
    name: "name" # Must
    lore: # Must
    - ""
    discount_lore: # Optional, lore used when item is in discount.
    - ""
    material: WHITE_WOOL # Must
    damage: 0 # Optional, item damage, also called durability.
    enchanted: false #Optional, whether item will be enchanted or not.
    default_stock: 1 # Optional, amount of item stocks.
    req_perm: "required.permission" # Optional, required permission to buy the specific item.
    blacklisted_perm: "blacklisted.permission" # Optional, unallowed permission.
    head: "" # Optional, texture for minecraft head.
    cost: 10 # Must, 0 for no price.
    action: MVIPACTION # Must, executes the action when item is bought.

# Just like this one
  BUYVIP: 
    name: '&1&m--&b&l Purchase VIP&1&m--' 
    lore:
    - '  '
    - '&7Get the &b&lVIP &7rank!'
    - '&67It's &bAMAZING'
    discount_lore: # Optional, add different lore when item is in discount. 
    - '&e&l- ON DISCOUNT -'
    - " "
    - '&7Get the &b&lVIP &7rank!'
    - '&67It's &bAMAZING'
    material: DIAMOND
    cost: 50000
    action: VIPACTION
```

You have your action, and your item. Now you need to have it in the gui.
```
GUI:
  Main: # This is the main gui, never erase this one.
    Size: 36
    Title: "&eExample Server &m &r &c&lDonation &f&lStore"
    Items:
       0: "NEUTRAL"
       1: "BUYVIP" # Our vip item. 
       2: "NEUTRAL"
```

There you go, now your item will appear in the main store!

If you do need assistance in setting them up, please do hop on my discord:
[Here](https://discordapp.com/invite/WxDHM6y)
