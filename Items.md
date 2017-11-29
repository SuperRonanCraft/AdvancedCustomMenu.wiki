This page will explain the Items-part in more detail!

That's the part in the menu, in which you can set Items:
```yaml
Items:
  <UNIQUEID>:
    Slot: 1
    Frame-Delay: 20
    Frames:
      <UNIQUEID>
        <See the Frames-page for more info>
```
## Summary
* [\<UNIQUEID>](#uniqueid)
* [Slot](#slot)
* [Frame-Delay](#frame-delay)
* [Frames](#frames)

## \<UNIQUEID>
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| Yes       | String | Yes (All)              |

Replace `<UNIQUEID>` with any kind of name. Most likely something, that tells, for what that item is.  
(Like "filler" for a item, that fills the emtpy slots)  

**Important!** If you use numbers, make sure, to put them in `' '` (Single quotes)!

---
## Slot
| Required? | Type                 | Supports Placeholders? | Default |
| --------- | -------------------- | ---------------------- | ------- |
| Yes       | Int/Sting/Stringlist | No                     | 1       |

Set the slot, in which the item should be placed.  
You can make a list of values, to fill multiple slots.

You can use the following values (nodes):
* **Integer**: Any number within the total amount of slots (Counting starts at 0)
* **{first-empty}**: The first valid empty slot as the inventory is filled up chronologicaly
* **{random}**: A random slot (Ignores current item)
* **{random_\<from>_\<to>}**: A random slot within \<from> and \<to>

**Important!** Use `' '` (Single quotes) when using string nodes!

---
## Frame-Delay
| Required? | Type    | Supports Placeholders? | Default |
| --------- | ------- | ---------------------- | ------- |
| Yes       | Integer | No                     | 20 |

The amount of ticks to change frames.

---
## Frames
Go to the [Frames-page](Frames) for more infos!