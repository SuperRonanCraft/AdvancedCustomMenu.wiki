Before you make any issues on GitHub, make sure, to read the following page carefully.  
A answer of your problem is maybe listed here...

## AdvancedCustomMenu+ won't load
Make sure, that you have the latest version and that AdvancedCustomItemAPI is installed.

## the inventory shows a bedrock with the name "INVALID ITEM"
That means, that the item-name is typed wrong.  
Make sure, to have no spaces in the itemname and that you use the right Item-name, because Spigot sometimes has different Item-names then vanilla-minecraft.

A list of item/material-names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)!

## Why does sound XY not work?
You probably use a 1.9+ sound-name on a 1.8 server (or vise-versa)  
The sound-names have changed with 1.9.

Sounds for 1.8: **[Here](https://github.com/Attano/Spigot-1.8/blob/master/org/bukkit/Sound.java)**  
Sounds for 1.9+: **[Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)