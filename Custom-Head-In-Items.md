# Using Custom Heads in items

This is very easy, you might wonder where can I get myself some custom heads?
You can use websites like [https://minecraft-heads.com/](https://minecraft-heads.com/).

Let's say I want to create a **Doge Head** ![](https://minecraft-heads.com/media/k2/items/cache/748dfc69c7afd86d8c5a715bfb1dac42_XS.jpg)

Come to this link: [https://minecraft-heads.com/custom-heads/animals/30031-doge](https://minecraft-heads.com/custom-heads/animals/30031-doge)

Scroll down and take the **Minecraft-URL** section of it. 
![](https://i.imgur.com/ciVmv5w.png)

This is your typical items.yml
```YAML
Items:
  GOLD:
    ITEM_NAME: "&6&lPouch Of Gold"
    ITEM_LORE:
    - "  "
    - "&7Trade your cash into "
    - "&7a &a$10000. "
    ITEM_LORE_DISCOUNT:
    - "  "
    - "&7Trade your cash into "
    - "&7a &a$10000. "
    MATERIAL: EMERALD
    BLACKLISTED_PERM: "purchased.vip"
    REQUIRED_PERM: "buy.vip"
    DURABILITY: 0
    COST: 100
    DISCOUNT: 0
    ACTION: "BUYPOUCH"
```

To add a custom texture, simply add this line:
```HEAD: "<Put your minecraft-url here>"```

So it looks something like this:
```YAML
Items:
  GOLD:
    HEAD: "55be644416f02822d98836975eff940c0e17fd5c2d49e402fef900e0f5c8f879"
    ITEM_NAME: "&6&lPouch Of Gold"
    ITEM_LORE:
    - "  "
    - "&7Trade your cash into "
    - "&7a &a$10000. "
    ITEM_LORE_DISCOUNT:
    - "  "
    - "&7Trade your cash into "
    - "&7a &a$10000. "
    MATERIAL: EMERALD
    HEAD: "7e285c5c85599437ac42e27f4921c805aed1dc5774f952a27ea7e8c9abe6e"
    BLACKLISTED_PERM: "purchased.vip"
    REQUIRED_PERM: "buy.vip"
    DURABILITY: 0
    COST: 100
    DISCOUNT: 0
    ACTION: "BUYPOUCH"
```