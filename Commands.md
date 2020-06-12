# Oxygen: Store Commands

Module commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Server - Operators

**Open the store menu:** "/oxygenop store -open-menu {target}"

_Available for: console, player_

As the target can be used the username or selector (only players, except @a).

**Reload store offers:** "/oxygenop store -reload-offers"

_Available for: console, player_

Offers are stored in a JSON file in the folder ".minecraft/config/oxygen/data/server/store/offers/". The command can be used in case of manual editing of a file to apply changes.

### Client
 
**Open store menu:** "/oxygenc store"

**Delete cached store data:** "/oxygenc store -reset-data"

Data will be reloaded when you open the menu.