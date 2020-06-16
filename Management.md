# Store Management

To manage goods in the store, JSON files are used, which must be manually created in the ".minecraft/config/oxygen/data/server/store/offers/" folder. Textures for widgets and icons should be placed in the ".minecraft/config/oxygen/data/server/store/offers/textures/" folder. To reload data during the game, you can use the command "/oxygenop store -reload-offers" (available to operators and console only with the value "enable_store_management_ingame: true" in the Store configuration file).

Store offers (description and textures) are synchronized with the players automatically and are cached on the client to optimize the store usage.

An example configuration can be found here https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/example
You can download and put the contents of this folder into the root folder of the game and test everything yourself.

An example of a JSON file structure for describing offers in a store:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/store_offers_config_example.png)

The offers configuration file is an array of JSON objects, where each object contains information about one offer. The Store will try to download the contents of all JSON files in the ".minecraft/config/oxygen/data/server/store/offers/" folder (including subfolders), so it is proposed to create a separate file for each offers category for convenience.

To reload data during the game, you can use the command "/oxygenop store -reload-offers", be sure to update **"version_id"** of edited offer first.

_Note: the order of offers in the store depends on their order in the config_

### Offer Description

Each item is represented by a separate JSON object.

**"persistent_id"** (long) - unique offer identifier

The identifier is used to save the link to the offer in the gift system, so if the offer can be purchased as a gift, then this identifier should not be changed. The number must be unique relative to the "persistent_id" and "version_id" of other products.

**"version_id"** (long) - offer version

After making changes (edit of the description, price, etc.), this number must be updated, while maintaining uniqueness regarding the "persistent_id" and "version_id" of other products. Updating this value synchronizes changes with players.

**"type"** (string) - type of goods

There are three types of goods: ITEM (item set), COMMAND (command execution on behalf of the console), and SCRIPT (script execution).

**"category"** (string) - offer category

The category defines the section in which the offer will be displayed in the store interface. You can use the category value "as is" (eg. "Weapon") or the localization key for lang files (eg. "oxygen.store.category.weapon", with the further addition of localization for the key).

**"name"** (string) - offer name

The name will be displayed in the store interface.

**"description"** (string) - offer description

The description will be displayed in the store interface. The description during display will be automatically divided into lines if necessary, it is possible to manually specify the line break location using the separator "\n".

**"price"** (long) - offer price

If the price is "0", then the goods can be received free of charge an unlimited number of times. In this case, it is recommended to set the limit **"max_purchases"** and/or **"purchase_cooldown"**.

**"sale_price"** (long) - sale price

If the value is greater than zero, then it will be used as a offer price, and a discount indication will appear in the store’s interface at the offer widget.

**"available"** (boolean) - offer availability

If you want to remove the offer from sale, set the value to "false". This will hide offer from the store, but save them in the gift system (pending or returned gifts).

**"can_be_gifted"** (boolean) - opportunity to buy goods as a gift

If the offer can be bought as a gift to another player, set to "true".

**"max_purchases"** (int) - maximum number of transactions for the purchase of goods for one player

The value "- 1" means no restrictions. When the limit of purchases is exhausted, the player will not be able to buy the goods for himself, as a gift or receive the goods as a gift.

**"purchase_cooldown"** (int) - cooldown in seconds

A value of "0" means no cooldown. During the cooldown, the player will not be able to buy the goods for himself, as a gift or accept the goods as a gift.

**"widget_size"** (string) - offer widget size in the store interface

The widget can be of two sizes: "BIG" (large, 170 by 56 pixels) and "SMALL" (small, 84 by 56 pixels). The size of the widget determines the size of the texture for it. The size of the texture must be a multiple of the size of the widget.

**"widget_texture"** (string) - widget texture name

Each offer can have a unique widget (background) texture. The texture should be located in the ".minecraft/config/oxygen/data/server/store/offers/textures/" folder. Textures can be located in subfolders, then the name must additionally contain a directory (eg. "weapon/weapon_pack_1.png"). If there is no file, the standard texture "MISSING_TEXTURE" will be used.

**"goods_icons"** (array of JSON objects) - product information icons

Optionally. Icons can be of two types: "ITEM" (standard item) and "TEXTURE" (texture with tooltip). Icons allow you to supplement the product widget with important information - show items included in the set or describe the offer with several services.

**ITEM icon type**

Example:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/icon_type_item.png)

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/icon_item_config.png)

Parameters description:

* "type" (string) - icon type

* "x" (int) - icon horizontal coordinate (on the widget)

Coordinates are set manually, this allows you to place icons on the widget anywhere. Widget sizes: large - 170 by 56 pixels, small - 84 by 56 pixels.

* "y" (int) - vertical coordinate of the icon (on the widget)

* "itemstack" (JSON object) - object with data of the displayed item

The data of any item can be obtained in the game with the chat command "/oxygenc core -item -to-json {file name (single world, without '.json')}" (with item in hand). File will be created in the ".minecraft/config/oxygen/data/client/core/itemstack/" folder.

* "amount" (int) - displayed item quantity

**TEXTURE icon type**

Example:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/icon_type_texture.png)

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/icon_texture_config.png)

Parameters description:

* "type" (string) - icon type

* "x" (int) - icon horizontal coordinate (on the widget)

Coordinates are set manually, this allows you to place icons on the widget anywhere. Widget sizes: large - 170 by 56 pixels, small - 84 by 56 pixels.

* "y" (int) - vertical coordinate of the icon (on the widget)

* "icon" (string) - icon texture name

The texture should be located in the ".minecraft/config/oxygen/data/server/store/offers/textures/" folder. Textures can be located in subfolders, then the name must additionally contain a directory (eg. "icons/icon_64x64.png"). If there is no file, the standard texture "MISSING_TEXTURE" will be used.

* "tooltip" (string) - tooltip or text that is displayed on hover

To wrap text on the next line, use the delimiter "\n".

**"goods"** (JSON element) - information about items/"services" that the player receives when purchasing goods

There are three types of goods: ITEM (item set), COMMAND (command execution on behalf of the console), and SCRIPT (script execution). Depending on the type specified in **"type"**, this object should contain:

**ITEM (item set)**

A set of items is represented as an array of JSON objects containing item data and the amount of each item.

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/goods_item.png)

Parameters description:

* "itemstack" (JSON object) - object with item data

The data of any item can be obtained in the game with the chat command "/oxygenc core -item -to-json {file name (single world, without '.json')}" (with item in hand). File will be created in the ".minecraft/config/oxygen/data/client/core/itemstack/" folder.

* "amount" (int) - item quantity

**COMMAND (set of commands for console execution)**

A set of commands is represented as an array of strings. Commands must begin with a slash "/". Pointers: "@p" is the player’s nickname, "@pX" is the player’s coordinate in X, "@pY" is the player’s coordinate in Y, "@pZ" is the player’s coordinate in Z, "@dim" - dimension id.

_Note: some commands require command blocks to be enabled._

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/goods_command.png)

**SCRIPT (JavaScript, TypeScript и Groovy executable script)**

The script should be located in the ".minecraft/config/oxygen/data/server/store/offers/scripts/" folder. Scripts can be located in subfolders, then the name must additionally contain a directory (eg. "misc/misc_1.ts"). The script should return boolean "true" on successful execution to successfully complete the purchase operation.

_Note: Script support is provided by the Scripting Adapter (WIP) add-ons, however Core has a built-in adapter for ECMAScript (TypeScript, JavaScript) and to activate it you need to set the value "enable_ecmascript_adapter: true" in the config "core.json"._

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/goods_script.png)