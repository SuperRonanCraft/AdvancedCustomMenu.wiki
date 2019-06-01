The View-Handlers helps you prevent players from seeing an item!  
This is also helpful for creating dynamic items that change if certain requirements are successful.

## Example
```yaml
Items:
  <UNIQUEID>:
    View-Handlers:
      Permission:
      - 'example.permission'
      - '-example.permission#2'
      World: 
      - 'world_nether'
      Price: 50
      Points: 25
      Arguments: []
```

# Summary
  * [Permission](#permission)
  * [Price](#price)
  * [Points](#points)
  * [World](#world)
  * [Arguments](#arguments)

## Permission
| Type       | [Supports Placeholders?](Placeholders) |
| ---------- | ---------------------- |
| StringList | Yes                    |

Set the permission(s) a player must have to see the item.  
Add a `-` before the permission to show the item if the player does *NOT* have the permission!

---
## World
| Type       | [Supports Placeholders?](Placeholders) |
| ---------- | ---------------------- | 
| StringList | Yes                    | 

Set the world the player must be in to see the item.
Add a `-` before the world name to show the item only in the player is *NOT* in the world!

---
## Price
| Type    | [Supports Placeholders?](Placeholders) | *Required Dependencies*  |
| ------- | ---------------------- | ------------------------ |
| Integer | Yes                    | [Vault](https://www.spigotmc.org/resources/vault.41918/) + an Economy-plugin |

Set the amount of currency the player needs to *have* to see the item. *(Does not take/remove currency)*

---
## Price
| Type    | [Supports Placeholders?](Placeholders) | *Required Dependencies*    |
| ------- | ---------------------- | ------------------------ |
| Integer | Yes                    | [PlayerPoints](https://dev.bukkit.org/projects/playerpoints) |

Set a amount of points the player needs to have to see the item. *(Does not take/remove points)*

---
## Arguments
| Type | Added |
| ---- | ---- |
| Key Section | *4.2.0* |

Learn how to check for conditions being met with [Arguments](Arguments)!