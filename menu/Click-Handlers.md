The click-handler lets you add different actions/commands to a item.

## Example:
```yaml
Click-Handler:
  <UNIQUEID>:
    Click-Type: 'left, right, middle'
    Shift: false
    Commands:
    - 'message: &7You clicked me!'
    Close: true
```
## Summary
* [\<UNIQUEID>](#uniqueid)
* [Shift](#shift)
* [Commands](#commands)
* [Close](#close)
* [Price](#price)
* [Price-Message](#price-message)
* [Points](#points)
* [Points-Message](#points-message)
* [Experience](#experience)
* [Experience-Message](#experience-message)
* [Permission](#permission)
* [Permission-Message](#permission-message)
* [Delay](#delay)
* [Delay-Message](#delay-message)
* [Sounds](#sounds)

## \<UNIQUEID>
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| Yes       | String | No                     |

Same like [\<UNIQUEID>](Items#uniqueid) in the Items-page.  
Make sure to use `' '` if you only use numbers.

If you want use different actions for different clicks (See [Click-Type](#click-type) for infos), you need to make a new unique-id.

---
## Click-Type
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Choose a click-type, that the player must click on a item, to perform the action.  
If this option isn't set, then the plugin will accept all click-types

You can use:
* **Left**: Player must left click
* **Right**: Player must right click
* **Middle**: Player must middle click (mouse wheel)

---
## Shift
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Specifies whenever the handler needs a shift click, to perform the action.

---
## Commands
| Required? | Type       | Supports Placeholders? |
| --------- | ---------- | ---------------------- |
| Yes       | Stringlist | Yes                    |

List of commands, that will be performed once a click-handler passed successfully.  
You can use placeholders inside the commands.

The entered text will be run as a player-command by default.  
You can use the following formats, to perform different actions:
* **'menu: <Menu name without .yml>'** Opens another menu without using `/acm open <menu>`
* **'server: <servername>'** Sends a player to another server on the BungeeCord
* **'player: <command>'** Runs a command as a player (*Default*)
* **'console: <command>'** Runs a command as a console
* **'chat: <message>** Makes the player send a chat message
* **'broadcast: <message>'** Broadcast a message on the server
* **'give: <item>'** Gives a item to the player
* **'op: <command>'** Lets the player execute a command as an operator
* **'tellraw: <json message>'** Sends a json-message
* **'tellallraw: <json message>'** Sends a json-message to all online players
* **'banner: <Banner-pattern>'** Give a banner with the specified [Banner-pattern](Frames#banner-pattern)

---
## Close
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Choose, if the menu should be closed after clicking on the item.

---
## Price
| Required? | Type    | Supports Placeholders? | Needs                    |
| --------- | ------- | ---------------------- | ------------------------ |
| No        | Integer | Yes                    | [Vault](https://www.spigotmc.org/resources/vault.41918/) + a Economy-plugin |

Set a price that the player needs to pay, to perform the action(s).

---
## Price-Message
| Required? | Type       | Supports Placeholders? | Needs       | Default                  |
| --------- | ---------- | ---------------------- | ----------- | ------------------------ |
| No        | Stringlist | Yes                    | A price set | [Config-message](Config) |

Sends a message, if the player doesn't have enouth money.  
`%price%` will display the price to pay.

---
## Points
| Required? | Type    | Supports Placeholders? | Needs                    |
| --------- | ------- | ---------------------- | ------------------------ |
| No        | Integer | Yes                    | [PlayerPoints](https://dev.bukkit.org/projects/playerpoints) |

Set a amount of points that the player needs to pay, to perform the action(s).

---
## Points-Message
| Required? | Type       | Supports Placeholders? | Needs       | Default                  |
| --------- | ---------- | ---------------------- | ----------- | ------------------------ |
| No        | Stringlist | Yes                    | A price set | [Config-message](Config) |

Sends a message, if the player doesn't have enouth points.  
`%points%` will display the points to pay.

---
## Experience
| Required? | Type  | Supports Placeholders? |
| --------- | ----- | ---------------------- |
| No        | Float | No                     |

Set a amount of experience that the player needs to pay, to perform the action(s)!  
You can use normal numbers for experience or add a *L* (example: `10L`) for levels.

---
## Experience-Message
| Required? | Type       | Supports Placeholders? | Default                  |
| --------- | ---------- | ---------------------- | ------------------------ |
| No        | Stringlist | Yes                    | [Config-message](Config) |

Sends a message, if the player doesn't have enouth experience.  
`%experience%` will display the experience to pay.

---
## Permission
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| No        | String | Yes                    |

Set a permission, that the player need to have, to perform the action(s).  
Use a `-` in fron of the permission to NOT require it. (Example: `-some.permission`)

---
## Permission-Message
| Required? | Type       | Supports Placeholders? | Default                         |
| --------- | ---------- | ---------------------- | ------------------------------- |
| No        | Stringlist | Yes                    | Default "No Permission" message |

Sends a message, if the player doesn't have the required permission.

---
## Delay
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Set a delay (cooldown) for clicking on the item.

---
## Delay-Message
| Required? | Type       | Supports Placeholders? |
| --------- | ---------- | ---------------------- |
| No        | Stringlist | Yes                    |

Sends a message, if the cooldown is still active.

You can use the following special placeholders in the message:
* **{hoursleft}**: Returns the amount of hours left
* **{minutesleft}**: Returns the amount of minutes left
* **{secondsleft}**: Returns the amount of seconds left

---
## Sounds
| Required? | Type     | Supports Placeholders? |
| --------- | -------- | ---------------------- |
| No        | Key list | No                     |

Plays a sound under specific circumstances.  
The format is `[Sound]:<volume>:<pitch>`

Volume and Pitch can be a double (Example: 0.3 or 0.7)

1.9+ Sounds can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)!  
Sounds for 1.8 can be found [here](https://github.com/Attano/Spigot-1.8/blob/master/org/bukkit/Sound.java)!

There are three different types:
* **Basic**: Plays the sound on every click
* **Success**: Plays the sound, if the click-handlers where successful
* **Failed**: Plays the sound, if the click-handler has failes

---