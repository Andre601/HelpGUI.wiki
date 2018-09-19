The config.yml has a lot of comments that should help explaining everything you Need to know.  
This page explains the different options in more Detail.

# Main
The Section `Main` contains all options of HelpGUI.  
If you want to change a certain behaviour of HelpGUI, like eg. change the GUI to only display staff-members, then this is the section, where you most likely can change it!
```yaml
Main:
  #
  # Should the banner be visible on startup?
  #
  ShowBanner: true
  DisabledPlayers:
    #
    # Choose which player heads are shown in the GUI
    #
    # Modes:
    #   blacklist  ->  Players listed below will *NOT* be shown in the GUI (Default Option)
    #   whitelist  ->  Players listed below *WILL ONLY* be shown in the GUI
    #   staff      ->  Only players with the "helpgui.staff" permission node will be shown in the GUI
    #
    Mode: 'blacklist'
    #
    Players:
    - player1
    - player2
    - player3
  DisabledWorlds:
    #
    # Choose which worlds the /help command works in
    #
    # Modes:
    #   blacklist  ->  Worlds listed below will *NOT* have /help functioning (Default Option)
    #   whitelist  ->  Worlds listed below *WILL ONLY* have /help functioning
    #
    Mode: 'blacklist'
    #
    Worlds:
    - Example_World
    - Example_World_the_end
    - Example_World_nether
```

## ShowBanner
| Type:   | Default Option: |
| ------- | --------------- |
| boolean | true            |

Lets you enable/disable the banner, that is shown in the console on startup.

----
## DisabledPlayers
Contains the settings for how HelpGUI should list players in the GUI.

### Mode
| Type:  | Default Option: |
| ------ | --------------- |
| String | blacklist       |

The option `Mode` defines, how HelpGUI should display all players in the GUI.  
There are currently three modes available:
* **`blacklist`** Players, that are listed in `Players`, won't be visible in the GUI.
* **`whitelist`** ONLY players, that are listed in `Players`, will be visible in the GUI.
* **`staff`** ONLY players, that have the permission `helpgui.staff` will be visible in the GUI.

HelpGUI will use blacklist, if an invalid mode is chosen.


### Players
| Type:      | Default Option:                     |
| ---------- | ----------------------------------- |
| Stringlist | - player1<br>- player2<br>- player3 |

This list is for players, that should or should not be visible in the GUI.  
How these list works depends on the Mode, that was chosen.

----
## DisabledWorlds
Settings for how HelpGUI should handle the listed worlds.

### Mode
| Type:  | Default Option:  |
| ------ | ---------------- |
| String | blacklist        |

Option to set on how HelpGUI should handle the listed worlds.
* `blacklist` Players shouldn't be able to use `/help` in the listed worlds.
* `whitelist` Players are only able, to use `/help` in the listed worlds.

HelpGUI will use `blacklist` if an invalid mode was set.


### Worlds
| Type:      | Default Option:                                                      |
| ---------- | -------------------------------------------------------------------- |
| Stringlist | - Example_World<br>- Example_World_the_end<br>- Example_World_nether |

This list contains all worlds, in which players should or should not be able to use `/help`.

----
# Messages
HelpGUI has a lot of messages, that can be changed.  
Those messages can be found in the section `Messages`.
```yaml
Messages:
  HelpInv:
    #
    # Title:     The title of the inventory
    # NextPage:  Text for the "next page" item
    # PevPage:   Text for the "previous page" item
    # Info:      Title of the Book
    # InfoDesc:  Description of the book (lore)
    #
    Title: '&8[&aHelp&2GUI&8] '
    Info: '&7Click a playerhead!'
    InfoDesc:
    - ''
    - '&7Click on a playerhead in'
    - '&7the inventory, to send a'
    - '&7help-request to that player!'
    - ''
    NextPage: '&bNext page >'
    PrevPage: '&b< Previous page'
  Startup:
    #
    # These messages appear at startup of the plugin
    # Color codes are *NOT* supported here
    #
    # VaultFound:     Will be shown if Vault is found and connected to successfully
    # VaultNotFound:  Will be shown if Vault isn't found
    #
    VaultFound: '&aFound Vault! Enabled Group-Search option.'
    VaultNotFound: '&cCouldn''t find Vault. The group-search option only works with Vault installed and enabled!'
  HelpRequest:
    #
    # Messages for help send/recieved
    #
    # Sender:     Message sent to the sender of the request
    # Recipient:  Message sent to the recipient of the request
    #
    # Placeholders:
    #   %sender%     ->  Name of the sender. (Only in Recipient available!)
    #   %recipient%  ->  Name of the recipient. (Only in Sender available!)
    #
    Sender: '&7Help-Request sent to &b%recipient%&7!'
    Recipient: '&b%sender% &7needs your help!'
  Errors:
    #
    # Messages for different issues.
    #
    # CommandDisabled:  If the player has the permission helpgui.disablehelp
    # NotOnline:        If the targeted player is offline
    # DisabledWorld:    Shown when a player uses the command in a disabled world
    # NoPlayersFound:   If /help [player] had no results
    # VaultNotEnabled:  If you use /help group:[group] but Vault isn't enabled/installed
    # NoPermission:     No permission message
    #
    CommandDisabled: '&cYou are not allowed to use this command.'
    NotOnline: '&cThis player is not online!'
    DisabledWorld: '&cYou cannot use HelpGUI in this world.'
    NoPlayersFound: '&cNo players found. :,('
    VaultNotEnabled: '&cVault is not enabled/installed!'
    NoPermission: '&cYou do not have permission for that!'
  Config:
    #
    # Messages for reloading the config.
    #
    # AttemptReload:  Message on start of reload.
    # Reloaded:       When the plugin successfully reloaded the config.
    # ReloadNotifyPlayer:  Players with helpgui.notify receive this message.
    #
    # Placeholder:
    #   %player%  ->  Name of the player, that reloaded the plugin.
    #
    AttemptReload: '&7Reloading config.yml...'
    Reloaded: '&aconfig.yml successfully reloaded!'
    ReloadNotifyPlayer: '&b%player% &7reloaded the config!'
```

## HelpInv
`HelpInv` has all messages related to the main GUI of the plugin.

### Title
| Type:  | Default Option:      |
| ------ | -------------------- |
| String | '&8[&aHelp&2GUI&8] ' |

This is the text, that is used as the title of the GUI.  
It is also used as the prefix for chat messages.

### Info
| Type:  | Default Option:         |
| ------ | ----------------------- |
| String | '&7Click a playerhead!' |

The displayname of the book in the inventory.

### InfoDesc
| Type:      | Default Option:         |
| ---------- | ----------------------- |
| StringList | - ''<br>- '&7Click on a playerhead in'<br>- '&7the inventory, to send a'<br>- '&7help-request to that player!'<br>- '' |

The displayname of the book in the inventory.

### NextPage
| Type:  | Default Option: |
| ------ | --------------- |
| String | '&bNext page >' |

Displayname of the NextPage-item.

----
### PrevPage
| Type:  | Default Option:     |
| ------ | ------------------- |
| String | '&b< Previous page' |

Displayname for the PrevPage-item

----
## Startup
`Startup` contains messages that appear on startup of the plugin.

### VaultFound
| Type:  | Default Option:                               |
| ------ | --------------------------------------------- |
| String | '&aFound Vault! Enabled Group-Search option.' |

Console-message that appears, when the plugin Vault was found.

### VaultNotFound
| Type:  | Default Option:                                                                                |
| ------ | ---------------------------------------------------------------------------------------------- |
| String | '&cCouldn''t find Vault. The group-search option only works with Vault installed and enabled!' |

Same like **VaultFound** but for the case, that Vault isn't installed or enabled!

----
## HelpRequest
Messages that will be used, when a help-request was send/received.

### Sender
| Type:  | Default Option:                           |
| ------ | ----------------------------------------- |
| String | '&7Help-Request sent to &b%recipient%&7!' |

Message that the sender of a help-request get, when he clicked on a player-head.  
You may use the placeholder `%recipient%` to show the name of the player, that receives the request.

### Recipient
| Type:  | Default Option:                 |
| ------ | ------------------------------- |
| String | '&b%sender% &7needs your help!' |

Same like **Sender** but for the recipient.  
You may use the placeholder `%sender%` to show the name of the player, that send the request.

----
## Errors
Error-messages that appear, if something isn't right.

### CommandDisabled
| Type:  | Default Option:                              |
| ------ | -------------------------------------------- |
| String | '&cYou are not allowed to use this command.' |

For players that have the permission `helpgui.disablehelp` which disables `/help` for them.

## NotOnline

| Type:  | Default Option:                |
| ------ | ------------------------------ |
| String | '&cThis player is not online!' |

For the case, that you click on a playerhead and the player is no longer online.

### DisabledWorld
| Type:  | Default Option:                           |
| ------ | ----------------------------------------- |
| String | '&cYou cannot use HelpGUI in this world.' |

When you use the command in a disabled/blacklisted world.

### NoPlayersFound
| Type:  | Default Option:           |
| ------ | ------------------------- |
| String | '&cNo players found. :,(' |

When the group/player-search or even the normal search won't have any players.

### VaultNotEnabled
| Type:  | Default Option:                     |
| ------ | ----------------------------------- |
| String | '&cVault is not enabled/installed!' |

When you want to use the group-search (`/help group:<group>`) but Vault isn't enabled/installed.

### NoPermission
| Type:  | Default Option:                          |
| ------ | ---------------------------------------- |
| String | '&cYou do not have permission for that!' |

The message players get, when they don't have permission for `/helpgui help` and/or `/helpgui reload`

----
## Config
Messages for/about the config

### AttemptReload
| Type:  | Default Option:             |
| ------ | --------------------------- |
| String | '&7Reloading config.yml...' |

When HelpGUI starts to reload the config.

### Reloaded
| Type:  | Default Option:                       |
| ------ | ------------------------------------- |
| String | '&aconfig.yml successfully reloaded!' |

When the reload was successful.

### ReloadNotifyPlayer
| Type:  | Default Option:                     |
| ------ | ----------------------------------- |
| String | '&b%player% &7reloaded the config!' |

Message that gets send to all players with `helpgui.notify`, when someone reloads the config.yml  
You can use `%player%` to display the name of the player, that run the command.