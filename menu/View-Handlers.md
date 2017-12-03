The View-Handlers helps you prevent players from seeing an item!  
This is also helpful for creating dynamic items that change if certain requirements are successful.

## Example
```yaml
Items:
  <UNIQUEID>:
    Slot: 0
    Frames:
      <UNIQUEID>:
        Item: 'stone'
    View-Handlers:
      Permission: 'example.permission'
      Price: 50
      Points: 25
```

## Summary
  * [Permission](#permission)
  * [Price](#price)
  * [Points](#points)

## Permission
| Required? | Type    | [Supports Placeholders?](Placeholders) |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Set the permission a player must have to see the item.  
Add a `-` before the permission to show the item if the player does *NOT* have the permission!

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