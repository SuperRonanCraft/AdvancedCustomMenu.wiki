This page will teach you how to create an Item in the Menu!

```yaml
Items:
  <UNIQUEID>:
    Slot: 1
    Frame-Delay: 20
    Frames:
      <See the Frames page>
    View-Handlers:
      <See View-Handlers page>
    Click-Handlers:
      <See Click-Handlers page>
```
# Summary
  * [Slot](#slot)
  * [Frame-Delay](#frame-delay)
  * [Frames](#frames)
  * [View-Handlers](#view-handlers)
  * [Click-Handlers](#click-handlers)

---
## Slot
| Required? | Type      | [Supports Placeholders?](Placeholders) | Default           |
| --------- | --------- | ---------------------- | ----------------- |
| No        | Int/Node  | Yes *(Numerical)*      | `'{first-empty}'` |

Set the slot, in which the item should be placed.  
You can make a list of values, to fill multiple slots.
*All slots can be overriden, as the last item in the file will take over an already filled slot!*

**Available Nodes**:
* **`Integer`**: Any positive number within the total amount of slots *(starting from 0)*
* **`Placeholders`**: Any [placeholder](placeholders) that returns a numerical string!
* **`{first-empty}`**: The first empty slot as the inventory is filled up chronologicaly
* **`{random}`**: A random slot, ignoring current items
* **`{random_<from>_<to>}`**: A random slot within \<from\> and \<to\> *(ex: `{random_10_18}`)*
* **`{fill}`**: Fills up every empty slot in the inventory *(This must be the only slot configured!)*

**Important!** Use `' '` (Single quotes) when using these nodes!
Example:
```yaml
# Single slot
Slot: '{first-empty}'

# Multiple slots
Slot:
- '{first-empty}'
- '{random}'
- '21'

# Fill all Slots
Slot: '{fill}'
# or
Slot:
- '{fill}'
```

---
## Frame-Delay
| Required? | Type    | [Supports Placeholders?](Placeholders) | Default |
| --------- | ------- | ---------------------- | ------- |
| No        | Integer | No                     | 20      |

The amount of ticks between frames *(If more than one)*

---
## Frames
| Required? | Type     |
| --------- | -------- |
| Yes       | Key List |

Go to the [Frames](Frames) page for more information!

---
## View-Handlers
| Required? | Type     |
| --------- | -------- |
| No        | Key List |

Go to the [View-Handlers](View-Handlers) page for more information!

---
## Click-Handlers
| Required? | Type     |
| --------- | -------- |
| No        | Key List |

Go to the [Click-Handlers](Click-Handlers) page for more information!