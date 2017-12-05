The click-handler lets you add different actions/commands to a item.

## Example:
```yaml
Items:
  <UNIQUEID>:
    Slot: 0
    Frames:
      <UNIQUEID>:
        Item: 'stone'
    Click-Handlers:
      <UNIQUEID>:
        Click-Type: 'left, right, middle'
        Shift: false
        Commands:
        - 'message: &7You clicked me!'
        Close: true
```
## Summary
  * [Click-Type](#click-type)
  * [Shift](#shift)
  * [Commands](#commands)
  * [Close](#close)
  * [Permission](#permission)
  * [Permission-Message](#permission-message)
  * [Delay](#delay)
  * [Delay-Message](#delay-message)
  * [Price](#price)
  * [Price-Message](#price-message)
  * [Points](#points)
  * [Points-Message](#points-message)
  * [Experience](#experience)
  * [Experience-Message](#experience-message)
  * [Sound](#sound)

---
## Click-Type
| Type | [Supports Placeholders?](Placeholders) | Default |
| ---- | ---------------------- | ------- |
| Node | No                     | All     |

Choose a click-type, that the player must click on a item, to perform the action.  
If this option isn't set, then the plugin will accept all click-types

*These can all be combined using commas *(ex: 'left, right, middle')**  
Available Nodes:
* **`left`**: Player must left click
* **`right`**: Player must right click
* **`middle`**: Player must middle click

---
## Shift
| Type    | [Supports Placeholders?](Placeholders) | Default |
| ------- | ---------------------- | ------- |
| Boolean | No                     | All     |

Specifies if the click-handler needs shift to be pressed to perform the action.

---
## Commands
| Type       | [Supports Placeholders?](Placeholders) |
| ---------- | ---------------------- |
| StringList | Yes                    |

List of commands, that will be performed once a click-handler passed successfully.  
You can use placeholders inside the commands.

The entered text will be run as a player-command by default.  
You can use the following formats, to perform different actions:
  * **`menu: <Menu name without .yml>`** Opens another menu without using `/acm open <menu>`
  * **`server: <servername>`** Sends a player to another server on the BungeeCord
  * **`player: <command>`** Runs a command as a player (*Default*)
  * **`console: <command>`** Runs a command as a console
  * **`chat: <message>`** Makes the player send a chat message
  * **`broadcast: <message>`** Broadcast a message on the server
  * **`give: <item>`** Gives a item to the player. Format `<ItemName/Number>:[data]:[amount]`
  * **`op: <command>`** Lets the player execute a command as an operator
  * **`tellraw: <json message>`** Sends a json-message
  * **`tellallraw: <json message>`** Sends a json-message to all online players
  * **`banner: <Banner-pattern>`** Give a banner with the specified [Banner-pattern](Frames#banner-pattern)

---
## Close
| Type  | [Supports Placeholders?](Placeholders) | Default |
| ----- | ---------------------- | ------- |
| Node  | No                     | False   |

Choose if the menu should be closed after clicking on the item.

Available nodes:
  * **`true`** will close the menu after the player clicks
  * **`false`** will not close the menu
  * **`onsuccess`** will close if the click-handler was successfully passed

---
## Permission
| Type   | [Supports Placeholders?](Placeholders) |
| ------ | ---------------------- |
| String | Yes                    |

Set a permission, that the player need to have, to perform the action(s).  
Use a `-` in front of the permission to NOT have the permission. (Example: `-some.permission`)

---
## Permission-Message
| Type       | [Supports Placeholders?](Placeholders) | Needs        | Default           |
| ---------- | ---------------------- | ------------ | ----------------- |
| StringList | Yes                    | [Permission](#permission) | [Config](Config) `No-Permission:` |

Sends a message if the player doesn't have the required permission.

---
## Delay
| Type    | [Supports Placeholders?](Placeholders) | Default |
| ------- | ---------------------- | ------- |
| Integer | No                     | 0       |

Set a delay (cooldown) to be allowed to click the item again.  
Saves over restarts, reloads and join/leave events.  
*This section will generate a new file *

---
## Delay-Message
| Type       | [Supports Placeholders?](Placeholders) | Needs   | Default           |
| ---------- | ---------------------- | ------- | ----------------- |
| StringList | Yes                    | [Delay](#delay) | [Config](Config) `Delay:` |

Set the message when the cooldown is still active.

You can use the following special placeholders in the message:
  * **`{hoursleft}`**: Returns the amount of hours left
  * **`{minutesleft}`**: Returns the amount of minutes left
  * **`{secondsleft}`**: Returns the amount of seconds left

---
## Price
| Type    | [Supports Placeholders?](Placeholders) | *Required Dependencies*    |
| ------- | ---------------------- | ------------------------ |
| Integer | Yes                    | [Vault](https://www.spigotmc.org/resources/vault.41918/) + an Economy-plugin |

Set the price that the player needs to pay to perform the action(s).

---
## Price-Message
| Type       | [Supports Placeholders?](Placeholders) | Needs    | Default                  |
| ---------- | ---------------------- | -------- | ------------------------ |
| StringList | Yes                    | [Price](#price) | [Config](Config) `Price:`|

Set a custom message when the player doesn't have enough money.  
`%price%` will display the price to pay.

---
## Points
| Type    | [Supports Placeholders?](Placeholders) | *Required Dependencies*    |
| ------- | ---------------------- | ------------------------ |
| Integer | Yes                    | [PlayerPoints](https://dev.bukkit.org/projects/playerpoints) |

Set the amount of points that the player needs to pay to perform the action(s).

---
## Points-Message
| Type       | [Supports Placeholders?](Placeholders) | Needs       | Default                  |
| ---------- | ---------------------- | ----------- | ------------------------ |
| StringList | Yes                    | [Points](#points) | [Config](Config) `Points:` |

Set a custom message when the player doesn't have enough points.  
`%points%` will display the points to pay.

---
## Experience
| Type  | [Supports Placeholders?](Placeholders) |
| ----- | ---------------------- |
| Float | No                     |

Set a amount of experience that the player needs to pay, to perform the action(s)!  
You can use normal numbers for experience or add a *L* (example: `10L`) for levels.
***Do Not Use this yet! Highly experimental at the moment! This will output debug messages to the player!***

---
## Experience-Message
| Type       | [Supports Placeholders?](Placeholders) | Needs       | Default                  |
| ---------- | ---------------------- | ----------- | ------------------------ |
| StringList | Yes                    | [Experience](#experience) | [Config](Config) `Experience:` |

Set a custom message if the player doesn't have enough experience.  
`%experience%` will display the experience to pay.

---
## Sound
| Type   | [Supports Placeholders?](Placeholders) |
| ------ | ---------------------- |
| String | No                     |

Plays a sound under specific circumstances.  
Format: `<sound>:[volume]:[pitch]`
Volume and Pitch are optional
This can also be a section

* ### Basic
  Plays a sound everytime this item is clicked
  
* ### Success
  Plays a sound if the click-handler passed

* ### Failed
  Plays a sound if the click-handler failed

Sounds for 1.8 can be found on **[GitHub](https://github.com/Attano/Spigot-1.8/blob/master/org/bukkit/Sound.java)**
1.9+ Sounds can be found on **[Spigot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)**  

Example:
```yaml
# Basic Sound
Sound: 'BLOCK_ANVIL_BREAK:1:1'

# Advanced Sounds
Sound:
  Basic: 'BLOCK_ANVIL_BREAK:1:1'
  Success: 'BLOCK_NOTE_BELL:0.5'
  Failed: 'BLOCK_STONE_BUTTON_CLICK_ON'
```