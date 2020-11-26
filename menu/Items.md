This page will teach you how to create an Item in the Menu!

```yaml
Items:
  <UNIQUEID>:
    Slot: 1
    Frame-Delay: 20
    Item:
      - 'wool:1:14'
      - 'wool:1:1'
    Name: '&4Red wool with an enchantment'
    Lore:
      1:
        - '&4I am Red!'
      2:
        - '&aNow I''m Orange!'
    Enchantments:
      - 'damage_all:1'
    View-Handlers:
      <See View-Handlers page>
    Click-Handlers:
      <See Click-Handlers page>
```
# Summary
  * [Slot](#slot)
  * [Frame-Delay](#frame-delay)
  * [Item](#item)
  * [Name](#name)
  * [Lore](#lore)
  * [Enchantments](#enchantments)
  * [Hide-Flags](#hide-flags)
  * [Skull-Owner](#skull-owner)
  * [Egg-Type](#egg-type)
  * [Color](#color)
  * [Banner-Pattern](#banner-pattern)
  * [Hide-Flags](#hide-flags)
  * [Priority](#priority)
  * [Server](#server)
  * [View-Handlers](#view-handlers)
  * [Click-Handlers](#click-handlers)
  * [CustomModelData](#custommodeldata)

---
## Slot
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) | Default |
| --------- | -------------- | ---------------------- | ----------------- |
| No       | Node, Int, NodeList, IntList  | Yes *(Numerical)*      | `{first-empty}` |

Set the slot/slots in which the item should be placed.  
You can make a list of values, to fill multiple slots.
*All slots can be overriden, as a later item in a menu will take over an already filled slot!*

**Valid Nodes**:
  * **`Integer`**: Any positive number within the total amount of slots *(starting from 0)*
  * **`Placeholders`**: Any [placeholder](placeholders) that returns a numerical string!
  * **`{first-empty}`**: The first empty slot in the inventory *(Best used at the end of a menu)*
  * **`{last-empty}`**: The last empty slot in the inventory *(Best used at the end of a menu)*
  * **`{random-empty}`**: A random empty slot *(Best used at the end of a menu)*
  * **`{random}`**: A random slot, ignoring current items
  * **`{random_<from>_<to>}`**: A random slot within \<from\> and \<to\> *(ex: `{random_10_18}`)*
  * **`{fill}`**: Fills up every empty slot in the inventory *(This must be the only slot configured!)*

**Important!** Use `' '` (Single quotes) when not using `Integer` nodes!
Example:
```yaml
# Single slot
Slot: '{first-empty}'

# Multiple slots
Slot:
- '{first-empty}'
- '{random_0_9}'
- 21

# Fill all Slots
Slot: '{fill}'
# or
Slot:
- '{fill}'
```

---
## Frame-Delay
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | Integer | No                     | 20      |

The amount of ticks between frames *(If more than one)*

## Item
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) | Tags |
| --------- | ------ | ---------------------- | --- |
| Yes       | String, StringList, StringSection | Yes                    | `Item`, `Material` |

Format: `<itemName/number>:[amount]:[data]`  
The item `data` and `amount` are optional!  
You can also use numerical placeholders in Data and Amount.  

***1.8*** *items can be found [here](https://github.com/zJar84/PotPvP/wiki/Items-ID-List#id-list)*  
***1.9+*** *items can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)*

---
## Name
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) |
| --------- | ------ | ---------------------- |
| No        | String, StringList, StringSection | Yes                    |

Set the displayname of the item.  

---
## Lore
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) | Animatable |
| --------- | ---------- | ---------------------- | ---- |
| No        | String, StringList, ListSection | Yes                    | Yes |

Set the lore of the Item.  
Make sure to surround these with `' '` (single quotes) if using color codes.

---
## Enchantments
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) | Animatable |
| --------- | ---------- | ---------------------- | --- |
| No        | String, StringList, StringSection | No   | Yes |

Format: `[enchantment]:<level>`

Valid enchantment names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)!  
(Not all enchantments are available in all Minecraft versions!)

---
## Skull-Owner
| Required? | Type | [Supports Placeholders?](Placeholders) |
| --------- | ---- | ---------------------- |
| No        | Node | Yes                    |

Set the name of whos skin to display on a skull item.
If this section is filled, the item will be replaced with a Skull.

You can use `%player_uuid%` to show the head of the player that opens the menu.
All heads are cached until the server is reloaded/restarted to hold off requests!
**Valid Nodes**
  * **`BASE64`**: You can state the Base64 value of a head texture. Go here *[minecraft-heads.com](https://www.minecraft-heads.com))* and paste the "Value" portion of a head.
  * **`UUID`**: The UUID of the player

---
## Egg-Type CURRENTLY DISABLED
| Required? | Type   | [Supports Placeholders?](Placeholders) |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Set the Entity type of a spawn egg.
If this section is filled, the item will be replaced with a Spawn Egg.

A list of valid Entity types can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)!
(Not all egg types are available on all Minecraft versions!)

---
## Color
| Required? | Type | [Supports Placeholders?](Placeholders) |
| --------- | ---- | ---------------------- |
| No        | Node | No                     |

Changes the color of of leather-armor, tipped arrows and/or potions.
If this section is filled, the item will be replaced with a random leather armor, tipped arrow or potion.

You can generate a color [here](https://minecraftcommand.science/armor-generator)!

**Nodes**:
* **`<Red>, <Green>, <Blue>`**: RGB-colors (Range from 0 to 255. ex. 255, 0, 0 for red)
* **`<raw RGB>`**: The raw color value such as `16711680` for red
* **`#RRGGBB`**: HTML-Notation. R, G and B range from 0-9 and A-F

---
## Banner-Pattern
| Required? | Type   | [Supports Placeholders?](Placeholders) |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Applies a pattern to a banner, with the code generated at [NeedCoolShoes.com/Banner](http://www.needcoolshoes.com/banner).
Make a banner and when you're happy with it, copy the code shown in the image below:
![](https://imgur.com/ahWdXfu.png)

---
## Hide-Flags
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Set a certain value to hide certain flags.  
You can use the sum of certain values to hide multiple flags. (ex. `63` to hide all flags or `6` to hide "Enchantments" and "Destroys")

**Entries**:
  * `1` = Attributes
  * `2` = Destroys ("Can destroy ..."-text)
  * `4` = Enchantments
  * `8` = Placed-On ("Can be placed on ..."-text)
  * `16` = Potion-Effects
  * `32` = Unbreakable

---
## Priority
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Set how important you want this item to show up if another item has the same slot.  
`The higher the priority, the more important it is`

---
## Server
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | [Supports Placeholders?](Placeholders) |
| --------- | ------------------ | ---------------------- |
| No        | String, StringList | No                     |

Set a list of servers to allow this item to be enabled in.  
Set the current server in the `config.yml` file

Example:
```yaml
# Single Server
Server: 'Lobby'

# Multiple Servers
Server:
  - 'Lobby'
  - 'Survival'
```

---
## View-Handlers
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) |
| --------- | -------- |
| No        | Key List |

Go to the [View-Handlers](View-Handlers) page for more information!

---
## Click-Handlers
| Required? | [Type](FAQ#what-does-type-mean-in-the-wiki) | Tags |
| --------- | -------- | --- |
| No        | Key List | `Click-Handlers`, `Commands` |

Go to the [Click-Handlers](Click-Handlers) page for more information!

---
## CustomModelData
| Required? | Type   | [Supports Placeholders?](Placeholders) |
| --------- | ------ | ---------------------- |
| No        | Integer | No                     |

Applies a data id to items, mostly used for custom resource packs.  
Only supported on versions `1.14` and up!