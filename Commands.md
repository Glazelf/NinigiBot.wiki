## Discord Commands:
This page is a list of all commands that can be used through Ninigi, sorted by the same categories as the [file structure](https://github.com/Glazelf/NinigiBot/tree/master/commands).
This list doesn't provide a prefix before every command but the default prefix is `?`.

### Info:
These commands return (or create) some kind of (hopefully usefull) information.
* `avatar <targetUser>`: Returns the avatar of the targeted user.
  * Aliases: `avi`, `pfp`.
  * You can either tag the target or provide their userID.
* `botinfo`: Returns information about the bot.
  * Aliases: `bot`, `info`.
* `convert <type> <number>`: Converts systems associated to the USA to other, more commonly used ones.
  * Aliases: `conv`.
  * Converts Fahrenheit to Celsius.
  * Converts feet to meters.
  * Converts lbs to kilos.
* `help`: Returns some helpful information about the bot.
  * Might beautify it later to present the commands in Discord in a nice embed, but for now I prefer linking to this page since it supports markdown, has no character limit and doesn't take a commit to each seperate file to change.
* `inventory`: Lists the items the user has.
  * Aliases: `inv`, `items`.
* `ping`: Returns a placeholder message, then edits it with the ping.
  * Aliases: `pong`.
* `roleinfo`: Returns information about the role. Provide role by either name or ID.
* `serverinfo`: Returns information about the server. Provide server by ID. Defaults to the server the message was sent in.
  * Aliases: `server`, `guild`, `guildinfo`.
* `starlimit`: Returns the amount of ⭐ reactions a message needs to appear on #starboard.
  * Aliases: `sl`.
* `sysbot`: Returns online checks about the various sysbots in the home server.
  * Aliases: `sb`.
  * Only works in the home server, as this is the only server that has these sysbots.
* `userinfo <targetUser>`: Returns information about the target user.
  * Aliases: `user`, `profile`.
  * User can be specified by either tagging them or providing their userID.
  * If no target is specified, will return information about the user instead.
  * Displays the balance of the user. Read Shinx Store for more information.

### Auto:
These commands help to automate common tasks like introductions and role management.
* `biography <text>`: Creates a biography that will be shown in `userinfo`.
  * Aliases: `bio`.
* `birthday <dd-mm>`: Adds your birthday to be shown in `userinfo`.
  * Aliases: `bday`, `birth`.
* `personalrole <colorHex>`: Creates/updates a custom role with the given hex.
  * Aliases: `pr`.
  * Requires user to be a Nitro Booster or a Moderator.
  * Can be deleted using `pr delete`.
  * Currently can only be used in `discord.gg/shinx` because role tags haven't been released on stable yet.
* `role <roleName>`: Adds the specified role to the user.
  * Aliases: `rank`
  * `role help`: Returns a list of selfassignable roles.
  * `role <roleName> <targetUser>` can be used by mods to edit the target's roles.
  * If the user already has the specified role, it will be removed instead.
* `switch <friencode>`: Adds your Nintendo Switch friend code to `userinfo`.
  * Aliases: `friendcode`, `fc`.
  * Using without a code instead returns your friend code, if you already set it before.
  * Supported formats:
    * `SW-1234-1234-1234`
    * `1234-1234-1234`
    * `1234 1234 1234`
    * `123412341234`

### Money:
These commands manage Ninigi's currency or interact with it.
* `balance <targetUser>`: Shows the balance of the specified user.
  * Aliases: `bal`, `money`.
  * If no user is specified, it defaults to yourself.
* `buy <item>`: Buys the specified item from the store.
  * No refunds accepted.
* `coinflip <amount>`: Gambles the amount specified. If you flip heads, you win the specified amount. If you flip tails, you lose the specified amount.
  * Aliases: `cf`, `flip`.
* `leaderboard`: Displays the top 10 users who have the most money in the current server.
  * Aliases: `lb`.
  * `leaderboard global`: Displays the top 10 users who have the most money across all servers.
* `roulette`: Starts a roulette minigame, where you bet money on slots. Payout is 36x the money you invested on that slot. The game will keep restarting automatically untill noone places a bet for 10 seconds.
  * `bet <amount>, <slots>`: Bets the specified amount of money on every specified number.
    * Example: `bet 10, 1-4 6 9`. This will bet 10 money on slots 1, 2, 3, 4, 6 and 9.
    * Only works when a roulette is ongoing.
    * You will need the amount you specified multiplied by the amount of slots you specified, not just the amount you specified unless you bet on only one number.
* `rps <choice> <amount>`: Play Rock Paper Scissor against the bot.
* `shop`: Displays the items available to buy from the store.
  * Aliases: `store`.
* `transfer <number> <userTag>`: Transfer the specified amount of money from the author to the specified user.
  * Aliases: `give`.
  * Action is not reversible.
* `use <itemName>`: Uses an item from your inventory.

### Games
These commands display information about or otherwise interact with outside games.
* `pokemon <pokemonName>`: Displays information about a Pokémon.
  * Aliases: `pkmn`, `pkm`.
  * `pokemon ability <abilityName>`: Displays information about an ability.
  * `pokemon item <itemName>`: Displays information about an item.
  * `pokemon move <moveName>`: Displays information about a move.

### Shinxmon
These commands are for raising your own Shinx, check the [Shinxmon page](https://github.com/Glazelf/NinigiBot/wiki/Shinxmon) for more info.
* `battle <target>`: Challenges the target to a battle.
* `shinx`: Interacts with your Shinx!
  * `shinx data`: Displays your Shinx's summary.
  * `shinx equip <item>`: Equips an item from your inventory to Shinx.
  * `shinx feed <item>`: Feeds Shinx some food.
  * `shinx gender`: Changes your character's gender.
  * `shinx nick <nickname>`: Changes Shinx's nickname.
  * `shinx play`: Take Shinx outside to play.
  * `shinx tap`: Tell Shinx to take a nap.
  * `shinx shiny`: Makes your Shinx shiny.
    * Requires a Shiny Charm key item.
    * Using this again will revert the shiny effect.

### Other:
These commands don't fall under other categories and but also don't necessarily require specific permissions on the user.
* `8ball <question>`: Ask the 8ball for its wisdom.
  * Aliases: `magicconch`.
* `calculator <input`: Calculates stuff.
  * Aliases: `calc`.
* `gif <category> <target>`: Returns a gif of the specified category interacting with the target.
  * Possible categories:    
    > **Pokémon:**  
    > Squirtle, Jigglypuff, Slowpoke, Flareon, Snorlax, Mewtwo, Mew, Wooper, Espeon, Scizor, Heracross, Celebi, Torchic, Lotad, Turtwig, Chimchar, Piplup, Shinx, Pachirisu, Gible, Glaceon, Gliscor, Gallade, Azelf, Oshawott, Maractus, Zweilous, Reshiram, Lurantis, Dracovish  
    > **Not Pokémon:**  
    > Dango, Jojo, Stitch, Kuzco  
    > **Interactions:**  
    > Hug`  
  * Target only works for gif categories sorted under `Interactions/Emotions`.
* `invert (<targetUser>)`: Returns the provided image but inverted in color.
  * An image can be provided either through tagging a user, putting a userID as an argument or attaching your own image.
* `say <message>`: Creates a quote of you saying things and returns it.
  * If bot owner, you can use this command to have the bot say anything, disabled for other users to avoid abuse.

### Mod:
These commands help moderate or manage your server but require moderative or even admin permissions to use.
* `ban <userTag> <reason>`: Bans the tagged user for the reason specified.
* `bioreset <targetUser>`: Resets the target's biography.
  * Requires administrator permissions on the user.
* `kick <userTag> <reason>`: Kicks the tagged user for the reason specified.
* `log <channel>`: Starts logging events into the assigned channel.
  * Replace `<channel>` with `disable` to remove logging.
* `mute <UserTag> <time>`: Mutes the target for an amount of time.
  * Time is in minutes.
  * Default time is 60 minutes if unspecified.
* `prefix <prefix>`: Sets a new prefix for this server.
  * Replace `<prefix>` with `reset` to reset to default prefix.
* `purge <number> <UserTag>`: Bulk deletes a number of messages.
  * Aliases: `clear`.
  * Tagging a user is optional, doing this will delete the last `<number>` messages sent by that user.
  * Discord doesn't allow more than 100 messages to be deleted at once and doesn't allow messages older than 14 days to be bulk deleted.
* `starboard <channel>`: Makes that channel into a starboard, posting starred messages there.
  * Replace `<channel>` with `disable` to remove current starboard.
* `roleadd <roleName>`: Makes a role selfassignable using `role`.
  * Aliases: `addrole`.
* `togglechannel <channel>`: Toggles whether commands can be used or not in the specified channel.
  * Aliases: `tc`.
  * Currently the channel has to be specified by either its name or ID, not a tag.
  * By default commands can be used in any channel.
* `togglemod`: Toggles whether the bot will automatically moderate the server or not.
  * Aliases: `tm`.
  * By defaul this setting is disabled.
* `togglepersonalroles`: Toggles if personal roles can be created and managed on this server.
  * Aliases: `tpr`.
  * Currently can only be used in `discord.gg/shinx` because role tags haven't been released on stable yet.

### Owner:
These commands require ownership of the bot to use.
* `channellist <targetServerID>`: Returns a list of channels in the provided server.
  * Aliases: `channels`.
  * Unreliable, doesn't work if servers are big enough to break the character limit on this command.
* `dm <targetID> <message>`: Sends a DM to the target user.
* `invitelist <targetServerID>`: Returns a list of invites in the provided server.
  * Aliases: `invites`.
* `kill`: Shuts down the bot.
  * Aliases: `destroy`.
* `moneyadd <number> <targetTag>`: Adds money to the target.
  * Aliases: `addmoney`.
* `reload <commandName>`: Reloads the provided command.
  * Currently not functional due to a restructuring in folders.
* `restart`: Restarts the bot.
  * Currently not functional.
* `serverlist`: Returns a list of servers the bot is in.
  * Aliases: `servers`.
* `starlimit <number>`: Changes the star limit globally.
* `userlist <targetServerID>`: Returns a list of users in the provided server.
  * Aliases: `users`.
  * Unreliable, doesn't work if servers are big enough to break the character limit on this command.