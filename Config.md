The config.yml is the main part of HelpGUI.  
Nearly everything that HelpGUI can do, can be changed here in this config.

## Config.yml
```yaml
#   _   _          _             _____            _   #
#  | | | |        | |           / ____)          (_)  #
#  | |_| |   ___  | |   ____   | /  __   _    _   _   #
#  |_____|  / o \ | |  |  _ \  |_| (__| | |  | | | |  #
#   _   _  |  __/ | |_ | |_) |  ______  | \__/ | | |  #
#  |_| |_|  \___) |__/ |  __/   \____/   \____/  |_|  #
#                      | |                            #
#                      |_|  By Andre_601              #
#                                                     #
# Spigot-Link:                                        #
#   https://www.spigotmc.org/resources/helpgui.33245/ #
#                                                     #
# GitHub:                                             #
#   https://github.com/Andre601/HelpGUI               #
#                                                     #
# Wiki:                                               #
#   https://github.com/Andre601/HelpGUI/wiki          #

Main:
  #
  # Mode: Mode of the plugin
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
  # Depending on the Mode above are only players visible that are (not) in this list.
  #
  DisabledPlayers:
  - player1
  - player2
  - player3
  #
  # Set worlds here, in which /help shouldn't work.
  #
  DisabledWorlds:
  - Example_World
  - Example_World_the_end
  - Example_World_nether
Messages:
  HelpInv:
    #
    # Title:     The title of the inventory
    # NextPage:  Text for the "next page" item
    # PevPage:   Text for the "previous page" item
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

The config is well equiped with comments, that explain every important detail of what each thing does.  
This page will explain every thing of the config.

## Mode
| Type:  | Default Option: |
| ------ | --------------- |
| String | blacklist       |

The option `Mode` defines, how HelpGUI should display all players in the GUI.  
There are currently three modes available:
* **`blacklist`** Players, that are listed in `DisabledPlayers`, won't be visible in the GUI.
* **`whitelist`** ONLY players, that are listed in `DisabledPlayers`, will be visible in the GUI.
* **`staff`** ONLY players, that have the permission `helpgui.staff` will be visible in the GUI.

HelpGUI will use blacklist, if a invalid mode is choosen.

----
## DisabledPlayers
| Type:      | Default Option:                     |
| ---------- | ----------------------------------- |
| Stringlist | - player1<br>- player2<br>- player3 |

This list is for players, that should or should not be visible in the GUI.  
The output of this list depends on the Mode, that was choosen.

----
## DisabledWorlds
| Type:  | Default Option:                                                          |
| ------ | ------------------------------------------------------------------------ |
| Stringlist | - Example_World<br>- Example_World_the_end<br>- Example_World_nether |

This list contains all worlds, in which players shouldn't be able to use `/help`.  
This is good for Servers with a Arcade/Game-world.