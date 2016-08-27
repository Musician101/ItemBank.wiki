# **v3.0 and later ONLY**
## Account Command
### Description
Used when a player wishes to add or remove items from their account. It opens a 54 slot GUI with the items that are currently stored in the account. If multi-page use is allowed, the player can add the page number as an argument to the command. If multi-world pages are enabled, the player can add the world name to specify the page even further. If an admin wishes to view another player's storage, they can add the player's name to the command.

### Usage
/account [page:<page> | world:<world> player:<player>]

### Permissions
Base: itembank.account
Bypass configured page limit: itembank.account.page
Bypass configured multi-world limit: itembank.account.world
Access other player storages: itembank.account.admin

## ItemBank Command
###Description
Base command for the plugin. Without any additional arguments, basic plugin information and help info is displayed.

### Usage
/itembank

### Permissions
None

## Help Command
Shows help information for the plugin. When a specific command is entered, the chat will fill with useful information about the command.

### Usage
/itembank help [command]

## Purge Command
### Description
Reset all or a specific player's account.

### Usage
/itembank purge [player]

### Permissions
itembank.purge

## Reload Command
### Description
Reload the plugin.

### Usage
/itembank reload

### Permission
itembank.reload