# Oxygen: Store Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Store/blob/info/wiki/images/config_structure.png)

Parameters:
  Client
  - "enable_store_menu_key" [boolean] - enable the "open store menu" key

  - "store_menu_key" [int] - the key code for the "open store menu" key

     Used to set the default key value in the control menu and in the Oxygen Menu. Keycodes are available here: https://minecraft.gamepedia.com/Key_codes

  Server
  - "store_currency_index" [int] (synchronized) - the index of the virtual currency used by the store

  - "enable_gifts" [boolean] (synchronized) - allow players to buy goods as a gift

  - "gifts_inventory_size" [int] (synchronized) - maximum number of pending/returned gifts that a player can have at a time

  - "gift_expire_time_hours" [int] (synchronized) - time in hours after which gifts awaiting receipt will be returned to senders (return occurs only when the server is restarted)

  - "store_menu_operations_timeout_millis" - [int] - timeout of operations in the shop menu in milliseconds

    The timeout is used to prevent unauthorized buying and selling operations (in case of modification of the client by intruders). The timeout is reset when the menu is opened using the command and comes after the time specified by this value. For operators timeout disabled.

  - "enable_store_access" [boolean] (synchronized) - defines default access to the shop for all players

  - "enable_store_menu_access_clientside" - [boolean] (synchronized) - allow the client to open the store menu

    The value of this parameter determines the access rules in the trade menu. If "true", then the player will be able to open the menu in the usual way and make any operations. If "false", then opening the menu for the player will be possible only with chat command and the timeout for operations will be used.

  - "enable_store_management_ingame" [boolean] - permission to reload store offers during the game

  - "debug_scripts" [boolean] - output debugging information to the console when executing scripts

  - "advanced_logging" [boolean] - advanced operations logging 

     If active, every purchase operation in the shop will be logged.