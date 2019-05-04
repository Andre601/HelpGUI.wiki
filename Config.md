The config.yml has a lot of comments that should help explaining everything you Need to know.  
This page explains the different options in more Detail.

# Settings
The Section `Settings` contains all options of HelpGUI.  
If you want to change a certain behaviour of HelpGUI, like eg. change the GUI to only display staff-members, then this is the section, where you most likely can change it!

<details>
  <summary><b>Default Settings (Click to open)</b></summary>

```yaml
Settings:
  #
  # Debug:      Enable/Disable debug mode. This will print stacktraces and other information prefixed with "[DEBUG]"
  # ShowBanner: Should the banner be shown in console, when the plugin gets enabled?
  # BStats:     Should statistics be send to BStats?
  #
  Debug: false
  ShowBanner: true
  BStats: true
  DisabledPlayers:
    #
    # Choose which player heads are shown in the GUI.
    #
    # You can define one of three modes available (Listed below).
    #
    # The list (Players:) supports player names and UUIDs.
    # You need to prefix UUIDs with uuid: (Case sensitive)
    #
    # For example:
    # - 'uuid:286f8d0c-b571-4720-b7ab-f2929cb38120' # This is the UUID of the player Andre_601
    #
    # Modes:
    #   blacklist  ->  Players listed below will *NOT* be shown in the GUI (Default Option).
    #   whitelist  ->  Players listed below *WILL ONLY* be shown in the GUI.
    #   staff      ->  Only players with the "helpgui.staff" permission node will be shown in the GUI.
    #
    Mode: 'blacklist'
    #
    Players:
    - 'player1'
    - 'player2'
    - 'player3'
  DisabledWorlds:
    #
    # Choose which worlds the /help command works in.
    #
    # Modes:
    #   blacklist  ->  Worlds listed below will *NOT* have /help functioning (Default Option).
    #   whitelist  ->  Worlds listed below *WILL ONLY* have /help functioning.
    #
    Mode: 'blacklist'
    #
    Worlds:
    - 'Example_World'
    - 'Example_World_the_end'
    - 'Example_World_nether'
  #
  # Settings for the inventory and its items.
  #
  Inventory:
    #
    # The title of the inventory. You can't have more than 32 characters, including color codes.
    # This is also used as the prefix for messages.
    #
    Title: '&7[&aHelp&2GUI&7] '
    #
    # This section allows you to define the shown items, their display name and their lore.
    # Colour codes and placeholders from PlaceholderAPI are supported for both "Name" and "Lore".
    #
    # Placeholders won't be updated/changed, when PlaceholderAPI isn't installed.
    # Exception is the %player% placeholder in "Name" for the Player-item.
    #
    # "Item" uses the 1.13 Item names from Spigot!
    # IDs and the old (1.12 and older) item names aren't supported.
    #
    # Link: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
    #
    Items:
      Info:
        Item: 'BOOK'
        Name: '&7Click on a player head!'
        Lore:
        - ''
        - '&7Click on a playerhead in'
        - '&7the inventory, to send a'
        - '&7help-request to that player!'
        - ''
      NextPage:
        Item: 'SIGN'
        Name: '&bNext page >'
        Lore:
        - ''
      PrevPage:
        Item: 'SIGN'
        Name: '&b< Previous page'
        Lore:
        - ''
      Filler:
        Item: 'BLACK_STAINED_GLASS_PANE'
        Name: '&7'
        Lore:
        - ''
      Player:
        Name: '&7%player%'
        Lore:
        - ''
        - '&7Rank: &b%vault_rank%'
        - '&7Location: &b%player_world%, %player_x%, %player_y%, %player_z%'
        - ''
  #
  # Settings for help requests.
  #
  HelpRequest:
    #
    # The messages for recipient and sender.
    #
    Message:
      #
      # Sender:    The message that is send to the sender of a help request.
      # Recipient: The message that the recipient of a help request recieves.
      #
      # Placeholders:
      #   %sender%     -> Name of the sender of the help request (Only available for Recipient).
      #   %recipient%  -> Name of the recipient of the help request (Only available for Sender).
      #
      #   Placeholders from PlaceholderAPI are supported in both messages.
      #   Those will use values from either the sender or the recipient, depending on where you use them.
      #
      #   Examples:
      #     Sender:    %player_name% -> Name of the sender of the help request.
      #     Recipient: %player_name% -> Name of the recipient of the help request.
      #
      Sender: '&7Help request was sent to &b%recipient%&7!'
      Recipient: '&b%sender% &7needs your help!'
```
</details>

### Debug
> **Type**: Boolean

Enables/Disables debug-mode which will print Stacktraces (in case of an error) and various debug messages in console.

### ShowBanner
> **Type**: Boolean

Lets you enable/disable the banner, that is shown in the console on startup.

### BStats
> **Type**: Boolean

Allows you to enable/disable sending statistics to https://bstats.org (I know there's a global config option for that but I thought it would be a nice thing to do)

----
## DisabledPlayers
Contains the settings for how HelpGUI should list players in the GUI.

### Mode
> **Type**: String

The option `Mode` defines, how HelpGUI should display all players in the GUI.  
There are currently three modes available:
* **`blacklist`** Players, that are listed in `Players`, won't be visible in the GUI.
* **`whitelist`** ONLY players, that are listed in `Players`, will be visible in the GUI.
* **`staff`** ONLY players, that have the permission `helpgui.staff` will be visible in the GUI.

HelpGUI will use blacklist, if an invalid mode is chosen.


### Players
> **Type**: String list

This list is for players, that should or should not be visible in the GUI.  
How these list works depends on the Mode, that was chosen in [Mode](#mode).

You can use both player name and UUID.  
If you want to use UUID, you have to prefix it with `uuid:`

----
## DisabledWorlds
Settings for how HelpGUI should handle the listed worlds.

### Mode
> **Type**: String

Option to set on how HelpGUI should handle the listed worlds.
* `blacklist` Players shouldn't be able to use `/help` in the listed worlds.
* `whitelist` Players are only able, to use `/help` in the listed worlds.

HelpGUI will use `blacklist` if an invalid mode was set.


### Worlds
> **Type**: String list

This list contains all worlds, in which players should or should not be able to use `/help`.

----
## Inventory
This section allows you to change the look of the Inventory.

### Title
> **Type**: String

The title that is shown in the inventory.  
The title can't be longer than 32 characters (including colour codes).

### Items
This section contains the different Items that are shown in the inventory.  
Each option contains the same options:
- **Item** The item that is displayed. It uses 1.13 item names of Spigot.
- **Name** The display name of the item. Placeholders from PlaceholderAPI and colour codes are supported.
- **Lore** The lore of the item. Placeholders from PlaceholderAPI and colour codes are supported.

You can change any item with exception of the `Player` item.  
This one always uses the player head.

----
## HelpRequest
Allows configuration of the help-requests.

### Messages
Contains the messages for either the recipient or the sender of a help-request.

Depending on which message can you use different placeholders from HelpGUI, but also have different outputs of PlaceholderAPI placeholders.

#### Examples

**Sender**:  
```
Player ExamplePlayer sends a help request to Andre_601

%recipient%   -> Andre_601     (HelpGUI)
%player_name% -> ExamplePlayer (PlaceholderAPI)
```

**Recipient**: 
```
Player Andre_601 receives a help request from ExamplePlayer

%sender%      -> ExamplePlayer (HelpGUI)
%player_name% -> Andre_601     (PlaceholderAPI)
```

----
# Messages
HelpGUI has a lot of messages, that can be changed.  
Those messages can be found in the section `Messages`.

<details>
  <summary><b>Default messages (Click to open)</b></summary>

```yaml
Messages:
  Startup:
    #
    # These messages appear at startup of the plugin
    # Color codes are *NOT* supported here
    #
    # VaultFound:             Will be shown if Vault is found and connected to successfully
    # VaultNotFound:          Will be shown if Vault isn't found
    # PlaceholderAPIFound:    If PlaceholderAPI was found
    # PlaceholderAPINotFound: If PlaceholderAPI wasn't found
    #
    VaultFound: 'Hooked into Vault for group-search'
    VaultNotFound: 'Vault wasn''t found! Group-search disabled.'
    PlaceholderAPIFound: 'Hooked into PlaceholderAPI.'
    PlaceholderAPINotFound: 'Couldn''t find PlaceholderAPI.'
  Errors:
    #
    # Messages for different errors/issues.
    #
    # CommandDisabled:  If the player has the permission helpgui.disablehelp
    # NotOnline:        If the targeted player is offline.
    # DisabledWorld:    Shown when a player uses the command in a disabled world.
    # NoPlayersFound:   If /help [player] had no results.
    # VaultNotEnabled:  If you use /help group:[group] but Vault isn't enabled/installed.
    # NoPermission:     No permission message.
    # NoGroup:          When the player only types "/help group:" without providing a group name.
    # NoUUID:           When the player only types "/help uuid:" without providing a UUID.
    # UnknownError:     Send when a error happens.
    #
    CommandDisabled: '&cYou are not allowed to use this command.'
    NotOnline: '&cThis player is not online!'
    DisabledWorld: '&cYou cannot use HelpGUI in this world.'
    NoPlayersFound: '&cNo players found. :,('
    VaultNotEnabled: '&cVault is not enabled/installed!'
    NoPermission: '&cYou do not have permission for that!'
    NoGroup: '&cYou need to provide a group after &4group:'
    NoUUID: '&cYou need to provide a valid UUID after &4uuid:'
    UnknownError: '&cThere was an unknown error while performing this action!'
  Config:
    #
    # ConfigKey for reloading the config.
    #
    # AttemptReload:       Message on start of reload.
    # Reloaded:            When the plugin successfully reloaded the config.
    # ReloadNotifyPlayer:  Players with helpgui.notify receive this message.
    #
    # Placeholder:
    #   %player%  ->  Name of the player, that reloaded the plugin. (Only for ReloadNotifyPlayer)
    #
    AttemptReload: '&7Reloading config.yml...'
    Reloaded: '&aconfig.yml successfully reloaded!'
    ReloadNotifyPlayer: '&b%player% &7reloaded the config!'
```
</details>

----
## Startup
`Startup` contains messages that appear on startup of the plugin.

### VaultFound
Console-message that appears, when the plugin Vault was found.

### VaultNotFound
Same like [VaultFound](#vaultfound) but for the case, that Vault isn't installed or enabled!

### PlaceholderAPIFound
Message for when PlaceholderAPI was found.

### PlaceholderAPINotFound
Same like [PlaceholderAPIFound](#placeholderapifound) but for the case, that the plugin isn't found or enabled.

----
## Errors
Error-messages that appear, if something isn't right.

### CommandDisabled
For players that have the permission `helpgui.disablehelp` which disables `/help` for them.

### NotOnline
For the case, that you click on a playerhead and the player is no longer online.

### DisabledWorld
When you use the command in a disabled/blacklisted world.

### NoPlayersFound
When the group/player-search or even the normal search won't have any players.

### VaultNotEnabled
When you want to use the group-search (`/help group:<group>`) but Vault isn't enabled/installed.

### NoPermission
The message players get, when they don't have permission for `/helpgui help` and/or `/helpgui reload`

### NoGroup
When the player uses the group search, but doesn't provide a group (`/help group:`)

### NoUUID
When the player uses the UUID-search, but doesn't provide a UUID (`/help uuid:`)

### UnknownError
Send when a error happens, while the playet tries to send a help request.

----
## Config
Messages for/about the config

### AttemptReload
When HelpGUI starts to reload the config.

### Reloaded
When the reload was successful.

### ReloadNotifyPlayer
Message that gets send to all players with `helpgui.notify`, when someone reloads the config.yml  
You can use `%player%` to display the name of the player, that run the command.