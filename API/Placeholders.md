The [AdvancedCustomItemAPI](https://www.spigotmc.org/resources/advancedcustomitemapi.49628/) allows for placeholders in an item!

# Summary
  * [Local](#local)
  * [Expressions](#expressions)
  * [PlaceholderAPI](#placeholderapi)

---
## Local

Placeholders that can be used inside any text area within the plugin!  

**Valid Nodes:**
  * **`%argument_<id>%`**: Replaces with the argument given when opening the menu
  * **`%argument_<id>_<placeholder>%`**: Replaces with the placeholder respecting the player in the argument
  * **`%argument_<idFrom>-<idTo>%`**: Replaces with with all arguments in the index 
  * **`%argument_<idFrom>+%`**: Replaces with with all arguments starting from the index 
  * **`%player_name%`**: Replaces with the name of the player
  * **`%player_uuid%`**: Replaces with the players UUID
  * \***`{perm:<PERM>, <PERM2>}`**: If a player has all permission nodes, that line will be shown, opposite action if node begins with a '-'.
  * \***`{cords: x1=<x1> x2=<x2>, y1=<x1> y2=<x2>, z1=<x1> z2=<x2>}`**: If a player is within every coordinate specified, such as `{cords: x1=100 x2=500}`. There MUST be a pair of x's, y's or z's! *(Error log if lines are incorrect)*

**Nodes starting with `argument_`**
  * *Only function if the menu has [arguments](Menu#arguments)*
  * *`<id>`: Starts from the first argument, deemed `0`*
  * *`<placeholder>`: Any placeholder from PlaceholderAPI or a local placeholder*

---
## Expressions

Placeholders that can be used to do math! Just start an expression with `<` and end it with `>`  

Examples:
  * **`<10 + 5>`**: Will return "15.0"
  * **`<10 * 2 + 5>`**: Will return "25.0"
  * **`<%vault_eco_balance% + 500>`**: Supports numerical placeholders! *(Placeholders that return a number)*

---
## PlaceholderAPI

Placeholders that requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

**Valid Nodes:**
  * **`%advancedcustommenu_total%`**: Returns the amount of menus a player can access
  * **`%advancedcustommenu_total_all%`**: Returns the amount of menus loaded
  * **`%advancedcustommenu_name%`**: Returns the name of the last menu the player has opened
  * **`%advancedcustommenu_items%`**: Returns the amount of items in the last menu the player has opened
  * Any [placeholder](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

---
##### Legend: #####
   \* = *Warning!* If using these, lines that require a value such as the name of an item or such, this will remove the line, making the title nulled, only use this in an items Lore!
