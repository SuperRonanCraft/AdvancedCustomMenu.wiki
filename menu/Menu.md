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
  * [Frame-Delay](#frame-delay)
  * [Type](#type)
  * [Rows](#rows)
  * [Commands](#commands)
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
## Frame-Delay
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | Integer | No                     | 20      |

Let's you set the delay (in ticks) in which the inventory [Title](#title) will switch through (if more than one).
If delay is set to 0, it will be forced to 20!

## Type
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | String  | No                     | Chest   |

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

## Commands
| Required? | Type   | [Supports Placeholders?](Placeholders) |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Set one or more commands to open the menu.  
Use `; ` to seperate the commands (ex. `cmd1; cmd2`)
This can also be a section to state more details

Example:
```yaml
# Just Commands
Commands: 'cmd1; cmd2'

# Detailed Commands
Commands:
  Name: 'cmd1; cmd2'
  Description: 'Opens the cmd1 menu'
  Arg-Type: 'String' # Valid types below
```
  #### Arg-Type
  | Required? | Type | [Supports Placeholders?](Placeholders) | Default |
  | --------- | ---- | ---------------------- | -------- |
  | No        | Node | No                     | `String` |

  The type of argument a command must have to open the menu, these can be placed in unison so a command needs mutliple arguments

  **Valid Types:**
  * **`None`**: Nothing, arguments must be empty
  * **`String`**: Anything, argument must be a string
  * **`Integer`**: A Number, argument must be a number
  * **`Player`**: A Player, argument must be a player
  * **`Offline`**: An offline player, argument must be the name of an offline player *(Warning, placeholders will not function)*

## Auto-Close
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------------ |
| No        | Integer | No                     | 0 (disabled) |

Amount in ticks the menu should be closed automaticly.  
The value 0 disables the Auto-Close feature.  

## Menu-Item
| Required? | Type    |
| --------- | ------- |
| No        | Section |

Learn how to create a valid Menu-Item [here](Menu-Item)!

## Items
| Required? | Type    |
| --------- | ------- |
| No        | Section |

Learn how to create Items [here](Items)!