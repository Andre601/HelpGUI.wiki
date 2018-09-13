The config.yml has a lot of comments that should help explaining everything you Need to know.  
This page explains the different options in more Detail.

# Main
The Section `Main` contains all options of HelpGUI.  
If you want to change a certain behaviour of HelpGUI, like eg. change the GUI to only display staff-members, then this is the section, where you most likely can change it!
```yaml
Main:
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
    #
    CommandDisabled: '&cYou are not allowed to use this command.'
    NotOnline: '&cThis player is not online!'
    DisabledWorld: '&cYou cannot use HelpGUI in this world.'
    NoPlayersFound: '&cNo players found. :,('
    VaultNotEnabled: '&cVault is not enabled/installed!'
  Config:
    #
    # Messages for reloading the config.
    #
    # AttemptReload:  Message on start of reload.
    # Reloaded:       When the plugin successfully reloaded the config.
    #
    AttemptReload: '&7Reloading config.yml...'
    Reloaded: '&aconfig.yml successfully reloaded!'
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

**Coming soon**