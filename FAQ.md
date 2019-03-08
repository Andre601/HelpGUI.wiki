This FAQ contains questions, that most people may have, when they're using HelpGUI.

## How can I use Group-Search?
Before you can use Group-Search, make sure, to have Vault installed and enabled on your server.  
HelpGUI requires Vault, to use the Group-Search!  
If that's done, just search for a group with `/help group:[group]` (replace `[group]` with your group)

----
## Does this plugin work on BungeeCord?
Not *yet*.  
I have planned, to implement a way, to use HelpGUI on you BungeeCord and maybe add some extra functions like that you can exclude Servers from the `/help` command (similar to the current DisabledWorlds option).  
But I can't and won't guarante, that I will ever implement something like that.

----
## Why does the changed item show as sign?
If you changed the items in the [[Inventory section of your config|Config#inventory]] and they show as signs in the inventory after a restart, you most likely defined a wrong item name.  
HelpGUI uses 1.13 item names, which means that
- Item names from 1.12 and older won't work and
- That item IDs won't be supported at all.

A list of all item (material) names available in spigot can be found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html