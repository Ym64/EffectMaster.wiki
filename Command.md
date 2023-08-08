![Commands Banner](https://imgur.com/N6mmLRe.png)

***

Help page for all the commands.

# Command
Everything in the plugin works from the /effectmaster command. You may also use /efma and /em.

**The permission for this command is** `effectmaster.command`.
**The player needs this permission to be able to access the sub commands!**

# Sub Commands
This plugins contains some sub commands to modify and configure the plugin.

## Help Command
* `/em help` shows the list of possible (sub)commands.

## Create Command
* `/em create <category> <name>` creates a new show in a specific category. This plugin works with categories because it is easier for the user to sort and manage their shows.
* Permission: `effectmaster.command.create`

## Delete Command
* `/em delete <category> <name>` deletes the given show.
* Permission: `effectmaster.command.delete`

## Play Command
* `/em play <category> <name>` plays a show from the start.
* `/em play <category> <name> from <id>` starts the show from the given effect ID, with that effect included.
* `/em play <category> <name> only <id>` only plays the given effect. This can be useful while testing effects.
* Permission: `effectmaster.command.play`

## Private Play Command
* `/em privateplay <category> <name> <selector>` plays a show that's only visible for certain players. Read more about selectors [here](https://minecraft.fandom.com/wiki/Target_selectors).
* Permission: `effectmaster.command.privateplay`

## Location Command
* `/em location` gives 4 locations. The first one is the location of your feet. The second one is the same as your feet location, but as a block location (without the commas). The third one is the location of the top of your head. The fourth one is the location of the block you're looking at, but this one will only appear if you are looking at one.
* Permission: `effectmaster.command.location`

## Rename Command
* `/em rename <category> <name> <new name>` Rename a show within minecraft.
Renaming the files in the server panel is easier though.
* Permission: `effectmaster.command.rename`

## Edit Command
* `/em edit <category> <name> edit <effect id> <parameter> <value>` Edit a parameter of an effect. 
* `/em edit <category> <name> create <effect type>` Add a new effect to a show.
* `/em edit <category> <name> delete <effect id>` Delete a specific effect from a show.
* Permission: `effectmaster.command.editor`

## Editor Command
* `/em editor <category> <name>` This will open a new editor GUI for the show.
* Permission: `effectmaster.command.editor`

## Cancel Command
* `/em cancel` This will cancel the editing session of an effect. You can also type `cancel` in chat but some mods/plugins may prevent you from using the chat, so you can use this command as an alternative.
* Permission: `effectmaster.command.cancel`

## Enter Command
* `/em enter <value>` This will enter the value of the parameter you are editing that you will normally type in chat. Some mods/plugins may prevent you from using the chat, so you can use this command as an alternative.
* Permission: `effectmaster.command.enter`