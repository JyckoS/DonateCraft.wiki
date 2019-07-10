Quick Jump Buttons:
* [actions.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#actionsyml)
* [aliases.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#aliasesyml)
* [config.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#configyml)
* [denyitems.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#denyitemsyml)
* [gui.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#guiyml)
* [items.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#itemsyml)
* [lang.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#langyml)
* [socket.yml](https://github.com/JyckoS/DonateCraft/wiki/Default-Files#socketyml)

## Actions.yml
```YAML
Actions:
   VIPACTION:
   - "%CGUI"
   - "%BCST&e&l[!] &6Thank you &e$p &6for buying VIP!"
   - "manuaddp $p essentials.fly"
   - "eco give $p 1000"
   - "%TITL&a&lPurchase Complete-&f&l VIP &a&lpurchased."

   BUYPERK_RABBIT:
   - "%CGUI"
   - "%BCST&e&l[!] &6Thank you &e$p &6for buying the perk: &fRabbit&6!"
   - "effect $p minecraft:jump_boost 100000 10"
   - "%TITL&a&lPurchase Complete-&f&l Rabbit Perk &a&lpurchased."

   BUYPERK_BUTTERFLY:
   - "%CGUI"
   - "%BCST&e&l[!] &6Thank you &e$p &6for buying the perk: &dButterfly&6!"
   - "manuaddp $p essentials.fly"
   - "%TITL&a&lPurchase Complete-&d&l Butterfly Perk &a&lpurchased."

   MVIPACTION:
   - "%CGUI"
   - "%BCST&e&l[!] &6Thank you &e$p &6for buying MVIP!"
   - "manuaddp $p essentials.fly"
   - "eco give $p 10000"
   - "%TITL&a&lPurchase Complete-&f&l MVIP &a&lpurchased."

   NOTHING:
   - "%CANC"

   OPEN_RANK:
   - "%OGUIRanks"
   - "%ACBR&cOpening Ranks"
   - "%SNDSBLOCK_NOTE_PLING-1.0-2.0"

   OPEN_PERK:
   - "%OGUIPerks"
   - "%ACBR&cOpening Perks"
   - "%SNDSBLOCK_NOTE_PLING-1.0-2.0"

   OPEN_MAIN:
   - "%OGUIMain"
   - "%ACBR&eReturning to Main Menu.."
   - "%SNDSBLOCK_NOTE_PLING-1.0-2.0"

   CELEBRATE_PURCHASE:
   - "%ACBR&2&l< &a&lPurchase Succeed! &2&l>"
```

## aliases.yml
```YAML
store:
- "buy"

redeems:
- "redeemcode"
- "rcode"

donatecraft:
- "dc"
- "dcr"

cash:
- "none"

acash:
- "accash"

purchase: # Reserved for later
- "refill"
```

## config.yml
```YAML
notify_updates: true

current_discount: 10.0
# DISCOUNT IN PERCENTAGE

using_vaultcurrency: false

redeem_commands: #Commands executed after /dc createcodefor <Name> <Code> <Amount>
- "mail send %p You received a redeemcode of the value @a coins, code is @b."

MySQL:
  use_sql: false
  host: "localhost"
  port: 3306
  database: "myDatabase"
  username: "user"
  password: "password"

pricing:
  auto_price: true
  position_first: false
  pricing_normal:
  - "&7&oPrice: &6%price%"
  pricing_discount:
  - "&7&oPrice: &6%final% &c&m%price%"

confirmation:
  size: 27
  title: "&6&l** &e&lConfirm your Purchase &6&l**"
  items:
     variable:
        name: "%ORIGINALNAME% &7[Confirm Purchase]"
        lores:
        - "&e&m                            "
        - "&f You will buy this item for &e%s &7(From &6&m%o&7) "
        - "&e&m                            "
        lores_discountless:
        - "&e&m                            "
        - "&f You will buy this item for only &e%s!"
        - "&e&m                            "
        use_original_lore: false
        use_original_material: true
        material: CHEST
        durability: 0
        slot: 13
        action: NOTHING
     confirm_yes:
        name: "&b[Confirm] &a&lYes!"
        lores:
        - "&7Click to &aconfirm &7purchase."
        material: STAINED_GLASS_PANE
        durability: 5
        action: "CELEBRATE_PURCHASE"
        slot: 12
     confirm_no:
        name: "&b[Confirm] &c&lNo!"
        lores:
        - "&7Click to &ccancel&7 your purchase."
        material: STAINED_GLASS_PANE
        durability: 14
        back_to_original_gui: true
        action: "NOTHING"
        slot: 14
     neutral_items:
         0: "NEUTRAL3"
         1: "NEUTRAL3"
         2: "NEUTRAL3"
         3: "NEUTRAL3"
         4: "NEUTRAL3"
         5: "NEUTRAL3"
         6: "NEUTRAL3"
         7: "NEUTRAL3"
         8: "NEUTRAL3"
         26: "NEUTRAL3"
         25: "NEUTRAL3"
         24: "NEUTRAL3"
         23: "NEUTRAL3"
         22: "NEUTRAL3"
         21: "NEUTRAL3"
         20: "NEUTRAL3"
         19: "NEUTRAL3"
         18: "NEUTRAL3"

```

## denyitems.yml
```YAML
cant_buy_default:
    name: "&c&lWoopsy!"
    lore:
    - " "
    - "&7Can't buy this yet!"
    - " "
    material: BARRIER
cant_buy_anymore:
    name: "&c&lAw.."
    lore:
    - " "
    - "&7Can't buy this anymore!"
    - " "
    material: BARRIER
not_enough_money:
    name: "&c&lWoopsy!"
    lore:
    - " "
    - "&7You do not have enough cash!"
    - " "
    material: BARRIER
out_of_stock:
    name: "&4&l&m  &c&l OUT OF STOCK &4&l&m  "
    lore:
    - " "
    - "&7It has no stock left!"
    - " "
    material: BARRIER
```

## GUI.yml
```YAML
GUI:
  Main:
    Size: 36
    Title: "&eExample Server &m &r &c&lDonation &f&lStore"
    Items:
       0: "NEUTRAL"
       1: "NEUTRAL"
       2: "NEUTRAL"
       3: "NEUTRAL"
       4: "NEUTRAL"
       5: "NEUTRAL"
       6: "NEUTRAL"
       7: "NEUTRAL"
       8: "NEUTRAL"
       11: "GOTO_RANK"
       13: "GOTO_PERK"
       15: "GOTO_OTHER"
       22: "GOTO_OTHER"
       20: "GOTO_OTHER"
       24: "GOTO_OTHER"
       35: "NEUTRAL"
       34: "NEUTRAL"
       33: "NEUTRAL"
       32: "NEUTRAL"
       31: "NEUTRAL"
       30: "NEUTRAL"
       29: "NEUTRAL"
       28: "NEUTRAL"
       27: "NEUTRAL"
  Perks:
    Size: 18
    Title: "&c&lStore &e&l&m &e&l> &b&lPerks"
    Items:
       0: "NEUTRALP"
       9: "NEUTRALP"
       8: "NEUTRALP"
       17: "NEUTRALP"
       2: "BUYPERK_RABBIT"
       4: "BUYPERK_BFLY"
       6: "BUYPERK1"
       15: "BUYPERK1"
       13: "BACK"
       11: "BUYPERK1"
  Ranks:
    Size: 27
    Title: "&c&lStore &e&l&m &e&l> &a&lRanks"
    Items:
       0: "NEUTRALRANK"
       1: "NEUTRALRANK"
       2: "NEUTRALRANK"
       3: "NEUTRALRANK"
       4: "NEUTRALRANK"
       5: "NEUTRALRANK"
       6: "NEUTRALRANK"
       7: "NEUTRALRANK"
       8: "NEUTRALRANK"
       10: "BUYVIP"
       12: "BUYMVIP"
       14: "BUYRANK"
       16: "BUYRANK"
       26: "NEUTRALRANK"
       25: "NEUTRALRANK"
       24: "NEUTRALRANK"
       23: "NEUTRALRANK"
       22: "BACK"
       21: "NEUTRALRANK"
       20: "NEUTRALRANK"
       19: "NEUTRALRANK"
       18: "NEUTRALRANK"
```

## Items.yml
```YAML
Items:
  BUYVIP:
    ITEM_NAME: "&a&m--&a&l Purchase VIP&a&m--"
    ITEM_LORE:
    - "  "
    - "&6&lCost: &e%p% Cash"
    - "  "
    ITEM_LORE_DISCOUNT:
    - "  "
    - "&6&lCost: &e%p% Cash &7(From &8&m%d%&7)"
    - "  "
    MATERIAL: EMERALD
    BLACKLISTED_PERM: "purchased.vip"
    REQUIRED_PERM: "buy.vip"
    DURABILITY: 0
    COST: 25000
    DISCOUNT: 10.5
    ACTION: "VIPACTION"
  BUYMVIP:
    ITEM_NAME: "&1&m--&b&l Purchase MVIP&1&m--"
    ITEM_LORE:
    - "  "
    - "&6&lCost: &e50000 Cash"
    - "  "
    MATERIAL: DIAMOND
    BLACKLISTED_PERM: "purchased.mvip"
    REQUIRED_PERM: "buy.mvip"
    DURABILITY: 0
    DISCOUNT: 10.5
    COST: 50000
    ACTION: "MVIPACTION"
  BUYRANK:
    ITEM_NAME: "&6&m  &6&l Purchase &f<Your Rank Here>&6&m  "
    ITEM_LORE:
    - "  "
    - "&6&lCost: &e<Your Price Here> Cash"
    - "  "
    MATERIAL: STRING
    BLACKLISTED_PERM: "purchased.rankname"
    REQUIRED_PERM: "buy.rankname"
    DURABILITY: 0
    COST: 100
    ACTION: "NOTHING"
  BUYPERK1:
    ITEM_NAME: "&e&lBuy Perk: &f<Your Perk Name Here>"
    ITEM_LORE:
    - "  "
    - "&6&lCost: &e<Price Here> Cash"
    - "  "
    MATERIAL: REDSTONE
    BLACKLISTED_PERM: "purchased.specificperk"
    REQUIRED_PERM: "buy.specificperk"
    DURABILITY: 0
    COST: 100
    ACTION: "NOTHING"
  BUYPERK_RABBIT:
    ITEM_NAME: "&e&lBuy Perk: &aRabbit &7(Permanent)"
    ITEM_LORE:
    - "&eThis will grant you  "
    - "&ethe potion effect: &fJump Boost  "
    - "  "
    - "&6&lCost: &e5000 Cash"
    - "  "
    DEFAULT_STOCK: 0
    MATERIAL: GOLDEN_CARROT
    BLACKLISTED_PERM: "purchased.rabbit"
    REQUIRED_PERM: "buyperk.rabbit"
    DURABILITY: 0
    COST: 5000
    ACTION: "BUYPERK_RABBIT"
  BUYPERK_BFLY:
    ITEM_NAME: "&e&lBuy Perk: &dButterfly &7(Permanent)"
    ITEM_LORE:
    - "&eThis will grant you  "
    - "&ethe permission to: &f/Fly  "
    - "  "
    - "&6&lCost: &e15000 Cash"
    - "  "
    MATERIAL: ELYTRA
    BLACKLISTED_PERM: "purchased.rabbit"
    REQUIRED_PERM: "buyperk.rabbit"
    DURABILITY: 0
    COST: 15000
    ACTION: "BUYPERK_BUTTERFLY"
  NEUTRAL:
    ITEM_NAME: "&a  "
    ITEM_LORE:
    - "  "
    - " &e&lDonation Store "
    - "  "
    MATERIAL: STAINED_GLASS_PANE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 15
    COST: 0
    ACTION: "NOTHING"
  NEUTRALP:
    ITEM_NAME: "&a  "
    ITEM_LORE:
    - "  "
    - " &b&l Perk Store "
    - "  "
    MATERIAL: STAINED_GLASS_PANE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 10
    COST: 0
    ACTION: "NOTHING"
  NEUTRALRANK:
    ITEM_NAME: "  "
    ITEM_LORE:
    - "  "
    - " &7 Purchase your rank! "
    - "  "
    MATERIAL: STAINED_GLASS_PANE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 9
    COST: 0
    ACTION: "NOTHING"
  NEUTRAL2:
    ITEM_NAME: "&a  "
    ITEM_LORE:
    - "  "
    - " &d&lRank Store "
    - "  "
    MATERIAL: STAINED_GLASS_PANE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 1
    COST: 0
    ACTION: "NOTHING"
  NEUTRAL3:
    ITEM_NAME: "&a  "
    ITEM_LORE:
    - "  "
    - " &e*Please confirm your purchase* "
    - "  "
    MATERIAL: STAINED_GLASS_PANE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 15
    COST: 0
    ACTION: "NOTHING"
  GOTO_RANK:
    ITEM_NAME: "&e&l&m       &e&l> &6&lRanks"
    ITEM_LORE:
    - "  "
    - " &e&lVisit Rank Store "
    - "  "
    MATERIAL: GOLD_BLOCK
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 0
    COST: 0
    ACTION: "OPEN_RANK"
  GOTO_PERK:
    ITEM_NAME: "&c&l&m       &c&l> &4&lPerks  "
    ITEM_LORE:
    - "  "
    - " &e&lVisit Rank Store "
    - "  "
    MATERIAL: REDSTONE
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 0
    COST: 0
    ACTION: "OPEN_PERK"
  GOTO_OTHER:
    ITEM_NAME: "&9&l&m       &c&l> &b&lYour Shop Name here  "
    ITEM_LORE:
    - "  "
    - " &e&lVisit <Your Shop> Store "
    - "  "
    MATERIAL: CHEST
    BLACKLISTED_PERM: "none"
    REQUIRED_PERM: "none"
    DURABILITY: 0
    COST: 0
    ACTION: "NOTHING"
  BACK:
    ITEM_NAME: "&a  "
    ITEM_LORE:
    - "  "
    - " &7<&m  &r Back to Main Menu "
    - "  "
    MATERIAL: ARROW
    BLACKLISTED_PERM: "this.unneccessary"
    REQUIRED_PERM: "none"
    DURABILITY: 0
    COST: 0
    ACTION: "OPEN_MAIN"
```

## lang.yml
```YAML
no_permission: "&c&lOops! &7You don't have permission to do that!"

item_bought:
   action: "CELEBRATE_PURCHASE"
   sounds:
     use: true
     sounds:
     #<SOUND>-<VOLUME>-<PITCH>
     - "FIREWORK_TWINKLE-1.0-2.0"
     - "ENDERDRAGON_DEATH-0.5-2.0"
   actionbar:
     use: true
     message: "&a&lITEM BOUGHT! &7(&c-%COST% &6Cash&7)"
   titles:
     use: true
     title: "&e&lPurchase Successful!"
     subtitle: "&7Thank you!"
   messages:
     use: true
     message:
     - "%center%&6&l&m-+-"
     - "%center%&e&lPurchase Succeed!"
     - "%center%&7You bought:&r %ITEM%"
     - "%center%&7Cost:&6 %COST% Cash"
     - "%center%&aCash Left:&6 %CASH% Cash"
     - "%center%&6&l&m-+-"

redeem_attempt:
- "&7Redeeming.."

redeem_success:
- "%center%&a&lSuccess!"
- "%center%&7Your cash is now: &e%CASH% &lcash&7!"

redeem_help:
- "&6&l> &e&lRedeem"
- "&7Use /redeem &f<code> &7and get your reward!"
- " "
- "&b&lTIP: &fYou can purchase redeem code at our Store." 

redeem_failure:
- "%center%&c&l Failure!"
- "%center%&7That redeem code doesn't exist!"

show_cash:
- "&6&lCash"
- "&7You have: &f%CASH% &ecashes."

show_accumulated_cash:
- "&a&lAccumulated Cash&r"
- "&7You have accumulated: &f%CASH% &7ac-cash "

show_accumulated_cash_others:
- "&a&lAccumulated Cash"
- "&f%p &7has: &f%CASH% &7ac-cash."

show_cash_others:
- "&6&lCash"
- "&f%p &7has: &e%CASH% &7cash."

sql_still_loading:
- "&7Please wait while we load your data.."

blacklisted_perm:
- "&c&lOops! &7You can't buy that item anymore!"

required_perm_deny:
- "&c&lOops! &7You can't buy that item yet!"

not_a_number:
- "&c&lOops! &7That's not a number!"

not_enough_cash:
- "&c&lOops! &7You don't have enough cash to do that, you need &6%MORE%&7 more!"

cash_top:
  format: "%center%&f(&6&l%RANK%&f) &e%p &m &7 %cash% cash"
  opening:
  - "%center%&6&lCash Top"
  - "%center%&e(&7Top &e%r &7to &f%m&e)"
  - "%center%&6&m                                "
  closing:
  - "%center%&6&m                                "

ac_cash_top:
  format: "%center%&f(&2&l%RANK%&f) &a%p &m &r %cash% cash"
  opening:
  - "%center%&a&lMost Donations"
  - "%center%&2(&7Top &e%r &7to &f%m&2)"
  - "%center%&2&m                       "
  closing:
  - "%center%&2&m                       "

broadcast:
   broadcast_redeems: true
   message_red:
   - "%center%&e&m--------------------------"
   - "%center%&a%PLAYER% &7has redeemed a code and received"
   - "%center%&e%CASH% &lcash&7!"
   - "%center%&e&m--------------------------"
```

## socket.yml
```YAML
host: 0.0.0.0
port: 8192
using_socket: false

# NOTE: Changes made here won't be affected unless
# the plugin is restarted.
# I recommend you to restart the server
```










