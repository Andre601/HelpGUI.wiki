The config.yml has a lot of comments that should help explaining everything you Need to know.  
This page explains the different options in more Detail.

# Main
The Section `Main` contains all options of HelpGUI.  
If you want to change a certain behaviour of HelpGUI, like eg. change the GUI to only display staff-members, then this is the section, where you most likely can change it!
```yaml
Main:
  DisabledPlayers:
    #
    # How "Players" will act like
    #
    # Modes:
    #   blacklist  ->  NOT showing players in the GUI, that are set in "DisabledPlayers"
    #   whitelist  ->  ONLY show players in the GUI, that are set in "DisabledPlayers"
    #   staff      ->  Only show players in the GUI, that have the permission "helpgui.staff"
    #
    # HelpGUI will use blacklist as default mode, if a invalid mode was set.
    #
    Mode: 'blacklist'
    #
    # Set players here, that should or should not be shown in the GUI
    # This depends on what you've set in "Mode"
    #
    Players:
    - player1
    - player2
    - player3
  DisabledWorlds:
    #
    # How "Worlds" will act like
    #
    # Modes:
    #   blacklist  ->  DISABLE the command /help for all worlds set in "Worlds"
    #   whitelist  ->  ENABLE the command /help ONLY in the worlds set in "Worlds"
    #
    # HelpGUI will use blacklist as default mode, if a invalid mode was set.
    #
    Mode: 'blacklist'
    #
    # Set worlds here, in which /help should or should not work.
    # This depends on what you've set in "Mode"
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
    # PrevPage:   Text for the "previous page" item
    #
    Title: '&8[&aHelp&2GUI&8] '
    NextPage: '&bNext page >'
    PrevPage: '&b< Previous page'
  SearchInv:
    #
    # Title:         The title of the inventory
    # PlayersFound:  Displayname of the Item (Book)
    #
    # Placeholders:
    #   %count%  ->  Will be replaced with the amount of players found
    #
    InvTitle: '&8[&aPlayer&2Search&8]'
    PlayersFound: '&aFound &2%count% &aplayers!'
  Startup:
    #
    # These messages appear at startup of the plugin.
    # Colorcodes are NOT supported here!
    #
    # PluginLoaded:   Will be shown, if the plugin was successfully enabled.
    # VaultFound:     If Vault is installed and the plugin successfully connected.
    # VaultNotFound:  Opposite of "VaultFound".
    #
    PluginLoaded: 'HelpGUI successfully enabled!'
    VaultFound: 'Found Vault! Enabled Group-Search option.'
    VaultNotFound: 'Couldn''t find Vault. The group-search option only works with vault installed and enabled!'
  Console:
    #
    # Console-messages.
    # Colorcodes are NOT supported here!
    #
    # NoPlayer:  If you run /help in the console
    #
    NoPlayer: 'The command is only for players!'
  HelpRequest:
    #
    # Messages for help send/recieved
    #
    # Sender:     Message for the sender of the help-request.
    # Recipient:  Message for the recipient of the help-request.
    #
    # Placeholders:
    #   %player%  ->  Sender:    Name of the recipient.
    #                 Recipient: Name of the sender.
    #
    Sender: '&7Help-Request send to &b%player%&7!'
    Recipient: '&b%player% &7 needs your help!'
  Errors:
    #
    # Messages for different issues.
    #
    # CommandDisabled:  If the player has the permission helpgui.disablehelp
    # NotOnline:        If the player is not online.
    # DisabledWorld:    Shown, when a player uses the command in a world, that is in "DisabledWorlds"
    # NoPlayersFound:   If /help [player] had no results.
    # NoGroup:          If you didn't give a group after "group:"
    # VaultNotEnabled:  If you use /help group:[group] but Vault isn't enabled/installed.
    #
    CommandDisabled: '&cYou are not allowed to use this command'
    NotOnline: '&cThis player is not online!'
    DisabledWorld: '&cYou cannot use HelpGUI in this world.'
    NoPlayersFound: '&cNo players found. :,('
    NoGroup: '&cPlease add a groupname after group:'
    VaultNotEnabled: '&cVault is not enabled/installed!'
  Commands:
    #
    # FewArgs:             If no arg is given after /helpgui
    # UnknownArg:          If a invalid arg is used
    # NoPerm:              No permission message
    # CommandDescription:  Description of /helgui help
    #
    # Placeholders (only in CommandDescription):
    #   %CommandHelp%    ->  /hgui help
    #   %CommandReload%  ->  /hgui reload
    #
    # Hint: Use a single space, to make a empty line
    #
    FewArgs: '&7To few arguments. Type &b/hgui help &7for commands.'
    UnknownArg: '&7Unknown argument. Type &b/hgui help &7for commands.'
    NoPerm: '&cSry. No Permission for that!'
    CommandDescription: |-
      &m----------{&a Help&2GUI
      &b%CommandHelp%
      &7Shows all /hgui commands
       
      &b%CommandReload%
      &7Reloads the files.
```

## HelpInv
`HelpInv` has all messages related to the main GUI of the plugin.

----
### Title
| Type:  | Default Option:      |
| ------ | -------------------- |
| String | '&8[&aHelp&2GUI&8] ' |

This is the text, that is used as the title of the GUI.  
It is also used as the prefix for chat-messages.

----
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
### CommandDescription
| Type:  | Default Option:     |
| ------ | ------------------- |
| String | \|-<br>&m----------{<br>&a Help&2GUI<br>&b%CommandHelp%<br>&7Shows all /hgui commands<br><br>&b%CommandReload%<br>&7Reloads the files. |

Look of the command-usage, when typing `/hgui help`  
You can use a empty space (or a colorcode) to make a empty line.