

## Action Prefixes
Actions are used in actions.yml, these are executed when items are clicked, there are a few action placeholders that you might need:
```YAML
Prefixes:
- "%CGUI" # Close gui

- "%CANC" # Cancel

- "%OGUI <GUI Key>" # Opens a specific gui. 
# Example: "%OGUI Main"

- "%BCST <Msg>" # Broadcasts a plain message with no prefix. Color codes supported. 
# Example: "%BCST &e&lThanks!"

- "%MSGS <Msg>" # Send message to the clicker, color codes supported. 
# Example: "%MSGS &eThanks bruh"

- "%SNDS <SOUND>-<VOL>-<PITCH>" # Plays a sound to the clicker. 
# Example: "%SNDS BLOCK_NOTE_PLING-2.0-1.0"

- "%TITL <Title>-<SubTitle>" #  - Shows a title to the clicker. 
# Example: "%TITL &aThanks-&b&lALOT"

- "%ACBR <Msg>" # Shows a message in action bar. 
# Example: "%ACBR &aPurchase succeed!"

- "%PCMD <Command>" # [Command] - executes a command as the player. 
# Example: "%PCMD spawn"

- "%ITEM <MATERIAL>-<DAMAGE>-<AMOUNT>" # [MATERIAL]-[DAMAGE]-[AMOUNT] - Gives the clicker an item. 
# Example: "%ITEM STONE-0-64"

- "%CONS <Command>" # Executes a console command. You don't actually have to do this because by default you could simply do empty action "say a" and that would execute the console command. 

- "%LINK <Action>" # Executes an action for player. Highly useful for selling items in store on packages.
# Example: "%LINK PACKAGE_1"

- "%RAND <Action>/<Action>/<Action>.." # Randomly executes one of the action. Splits with: / Slash Symbol. 
# Example: "%RAND %LINK PACKAGE_1/%LINK PACKAGE_2/%LINK FAILED/%LINK FAILED"

- "%GBCS <Msg>" #(BungeeCord only) Globally Broadcast a Message to all online servers.
# Example: "%GBCS $buyer bought something"
```

## Placeholders
These are the variable placeholders you can use:
* $p - Shows player name. You can also use this in actions. Example: **_"%BCST&a[Purchase] &7Thanks &f$p &7for purchasing a VIP rank at the store!"_**
* $buyer - Shows buyer name. Specifically useful when using on an ALL-Executed Action. 
* $cash - Shows player cash.
* $acash - Shows player accumulated cash.

## Using Delays

**PROTIP:** 1 Second = 20 ticks

**PROTIP:** Delays always come after '[ALL]' tag (If you have one).

Delay Format:

```DELAY_<ticks>:<action>```

Example:

```DELAY_300:%OGUIMain``` Basically that will open them a GUI after 300 ticks, which is 15 seconds.

```DELAY_20:%CONSsay 1 second later..``` Execute command 'say 1 second later...' after 1 second.

## Action for ALL

**PROTIP:** The '[ALL]' tag comes before everything (delays, etc)

Action Format:
```[ALL]<action>```

Example:
```[ALL]DELAY_20:%TITL&a&lWassup-&c&lDude``` Broadcasts a Title after 1 second.

```[ALL]%PCMDspawn``` Executes command /spawn from everyone.