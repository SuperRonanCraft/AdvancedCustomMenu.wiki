The Menu-Item is a item, that can be used, to open the menu.

## Item  
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| Yes       | String | Yes (Numbers)          |

Set the item here. The format is `<Itemname>:[Data]:[Amount]`  
Data and Amount are optional.

Placeholders can be used in the data and amount.

---
## Name  
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| No        | String | Yes (All)              |
  
Set the displayname of the Item.  
Make sure, to put the string in `''`

---
## Lore  
| Required? | Type       | Supports Placeholders? |
| --------- | ---------- | ---------------------- |
| No        | Stringlist | Yes (All)              |

A list of text, that should be displayed in the Itemlore.  
The format is:  
```yaml
Lore:
- 'Line 1'
- 'Line 2'
```

---
## Enchantments
| Required? | Type       | Supports Placeholders? |
| --------- | ---------- | ---------------------- |
| No        | Stringlist | Yes (Numbers)          |

A list of enchantments, that the item should have.  
The format is:  
```yaml
- '<enchantment>:<level>'
```

Placeholders can be used in the level.

---
## Hide-Flag
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Can be used, to hide certain flags.  
To hide multiple flags, just use the summary of the numbers. (f.e. 63 to hide all)

**Valid Numbers:**
* 1 = Attributes
* 2 = Destroys ("Can destroy: [Block]")
* 4 = Enchantments
* 8 = Placed-On ("Can be placed on [Block]")
* 16 = Potion-Effects
* 32 = Unbreakable

---
## Give-Join
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the plugin give the Item on join?

---
## Give-Slot
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Set the slot in which the item should be placed.  
Counting starts at 0 (0 = 1, 1 = 2, ...)

---
## Give-Delay
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Integer | No                     |

Sets a delay (in Seconds) after that the item is given to the player.  
Usefull for servers, that have starter-kits or a Auth-plugin like AuthMe.

---
## Item-Move
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the player be able, to move the item in his inventory?

---
## Item-Drop
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the player be able, to drop the Item?

---
## Ignore-Amount
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the plugin ignore the item-amount?

---
## Ignore-Durability
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the plugin ignore the item-durability?

---
## Ignore-Meta
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Should the plugin ignore the item-meta?

---