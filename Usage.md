# Store Usage

This page contains notes on the use of the store and its functional features. Before reading, read the other sections and configure the store, the process of which is described in the article [Store Management](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Management). Note that the configuration and products in the store (including textures) are synchronized with the players automatically and are updated when the store menu is opened (note for server owners).

The store uses the Oxygen digital currency and supports its customization. The default currency is Shards [index 1]. You can change the currency through the config using the parameter "store_currency_index". Read about economy and types of currencies here [Economy](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Economy).

### Store Menu Opening

By default, you can open the menu at any time using the "/" (default key). Additionally, there is a command for the client "/oxygenc store", which also opens a menu.

However, if necessary, access to the store menu can be limited by setting the value "enable_store_access_clientside" to "false" in the configuration file "store.json". This will prevent the client from opening the menu with a key or command. The menu can be opened only with the command "/oxygenop store -open-menu {target}" (see the [Commands](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Commands)). The use of the menu (operations in the store) will be unavailable upon the expiration of the time specified by the "store_menu_operations_timeout_millis" parameter (4 minutes by default). The timeout is reset when the menu is opened with the command, and does not allow the menu to be used bypassing restrictions.

There is also a privilege "store:storeAccess" [1700] (boolean) that controls access to the store (see the [Privileges](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Privileges)).

### Purchase

Purchases are made in the store menu in the "Offers" section. If items are used as goods, they will be added to the player’s inventory immediately after purchase. In this case, the purchase will be made only if the player in the inventory has as many (or more) free slots as there are various products in the transaction.

There may be restrictions on purchases in the form of an individual limit on purchases of one product per player or cooldown upon purchase (see the [Store Management](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Management), "max_purchases" and "purchase_cooldown"). The limit and cooldown applies to gifts from other players.

### Gifts

The gift system is active by default ("enable_gifts" in the store.json config).

If during the purchase of goods in the confirmation dialog box you can select the option "Buy as a Gift" (see [Store Management](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Management), the option "can_be_gifted") then this product can be presented to another player. Received and returned gifts are stored in the Gifts section. Gifts awaiting receipt have a storage period ("gift_expire_time_hours" in the store.json config), after which they will be returned to the sender with the "Return" status. 

The gifts returned by players can be "accepted" by yourself or sent to another player. Reverse currency exchange is not possible. Such gifts are stored indefinitely.

The number of gifts pending or returned that the player may have at the same time is limited ("gifts_inventory_size" in the "store.json" config). When returning gifts, they ignore this limit, however, receiving new gifts from players upon reaching it will be impossible.