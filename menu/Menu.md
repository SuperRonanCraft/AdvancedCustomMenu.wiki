This page will explain you, how to create a basic menu with items.

## Example  
This example here shows a basic menu, with one item:  
```yaml
Title:
- '&2Title #1'
- '&aTitle #2'
Frame-Delay: 20
Type: 'chest'
Rows: 4
Commands: 'example; ex'
Auto-Close: 0
Menu-Item:
  <Go to the page "Menu-Item">
Items:
  <Go to the page "Items">
```
# Summary
  * [Title](#title)
  * [Commands](#commands)
  * [Frame-Delay](#frame-delay)
  * [Type](#type)
  * [Rows](#rows)
  * [Auto-Close](#auto-close)
  * [Menu-Item](#menu-item)
  * [Items](#items)

## Title
| Required? | Type              | [Supports Placeholders?](Placeholders) |
| --------- | ----------------- | ---------------------- |
| Yes       | String/StringList | Yes              |

This section is for setting the title of the menu.  
It can be just one string, or a list:
```yaml
# One title
Title: 'This is one title'

# multiple titles, delayed by the frame-delay
Title:
- 'Title 1'
- 'Title 2'
```

## Commands
| Required? | Type   |
| --------- | ------ |
| No        | String/Key List |

This can also be a section to state more details
  
* #### Name
  | Required? | Type   | [Supports Placeholders?](Placeholders) |
  | --------- | ------ | ---------------------- |
  | No        | String | No                     |

  The command string, use an `;` to add an alias command *(ex: `cmd1; cmd2`)*  

* #### Description
  | Required? | Type   | [Supports Placeholders?](Placeholders) | Default |
  | --------- | ------ | ---------------------- | -------- |
  | No        | String | No                     | `Opens the <menu> Menu!` |

  The description when someone types `/help <menuCommand>`  
  
* #### Usage-Help
  | Required? | Type   | [Supports Placeholders?](Placeholders) | Default |
  | --------- | ------ | ---------------------- | -------- |
  | No        | String | No                     | `/<menuCommand> +Arguments` |

  The usage to the command when the someone types `/help <menuCommand>`  

* #### Usage-Command
  | Required? | Type   | [Supports Placeholders?](Placeholders) | Default |
  | --------- | ------ | ---------------------- | -------- |
  | No        | String | No                     | `Usage: /<cmd> [Argument]` |

  The usage to the command when the command doesn't have enough arguments when someone types `/<menuCommand> [Arguments]`  

* #### Leniant-Args
  | Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
  | --------- | ------- | ---------------------- | -------- |
  | No        | Boolean | No                     | `True` |

  Should we ignore if a command has more arguments than nessesary, or strinctly prohibit arguments to the amount stated *(usually no arguments if just using simple menu commands)*   

* #### Arguments
  | Required? | Type | [Supports Placeholders?](Placeholders) |
  | --------- | ---- | ---------------------- |
  | No        | Node | No                     |

  The type of argument an argument must be to open the menu, these can be placed in unison so a command needs mutliple arguments   
  **These arguments can be used as placeholders, called by `%argument_<id>_<placeholder>%`, the id is the place the argument is in, and the placeholder is any [placeholder](Placeholders)**   

  **Valid Types:**  
  * **`String`**: Anything, argument can be literaly anything but empty
  * **`Integer`**: A Number, argument must be a numerical value
  * **`Player`**: A Player, argument must be the name of an online player
  * **`Offline`**: Any player, argument must be the name of any player *(Warning, placeholders will not function on offline players)*

  **Example:**  
  ```yaml
    # Arguments Example
    Commands:
      Arguments: 'Player Integer'
  ```
  The first argument *(in the example above)* `Player`, can be used to get placeholder pointing to that player with `%argument_0_<Placholder>%`, lets say we want to get the players name, we would do `%argument_0_%player_name%%`  

**Example:**
```yaml
# Just Commands
Commands: 'cmd1; cmd2'

# Detailed Commands
Commands:
  Name: 'cmd1; cmd2' # Anything after 'cmd1' is an alias
  Description: 'Opens the cmd1 menu'
  Usage: '/cmd1 <player> <integer>'
  Leniant-Args: true'
  Arguments: 'Player Integer'
```

## Frame-Delay
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | Integer | No                     | `20`      |

Let's you set the delay (in ticks) in which the inventory [Title](#title) will switch through (if more than one).
If delay is set to 0, it will be forced to 20!

## Type
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | String  | No                     | `Chest`   |

Sets the type of inventory to display.  
The default is "Chest", if none is specified.

**Valid types:**
* **`Chest`** See [Rows](Creating-a-menu#rows) to change the size *(max of 63 visually)*
* **`Dispenser`**' Create a dispenser-inventory *(9 slots)*
* **`Dropper`** Create a dropper-inventory *(9 slots)*
* **`Hopper`** Create a hopper-inventory *(5 slots)*
* And... any other inventory types on the [Spigot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html) api. **Warning** *not all types are supported!*

## Rows
| Required? | Type    | [Supports Placeholders?](Placeholders) |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Can only be used, if [Type](#type) is set to "Chest".  
Set the amount of rows that should be displayed (1 row is 9 slots)

**Important** A value above 6 will create a bugged texture!

## Auto-Close
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------------ |
| No        | Integer | No                     | `0` *(disabled)* |

Amount in ticks after being opened should the menu be closed again.  
A value of 0 disables this feature.  

## Menu-Item
| Required? | Type    |
| --------- | ------- |
| No        | Section |

Learn how to create a valid [Menu-Item](Menu-Item)!

## Items
| Required?              | Type        |
| ---------------------- | ----------- |
| No *(But Recommemded)* | Key Section |

Learn how to fill an inventory with [Items](Items)!