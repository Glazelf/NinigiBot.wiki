These commands help moderate or manage your server but require moderative or even admin permissions to use.
* `?ban <userTag> (<reason>)`: Bans the tagged user for the reason specified.
  * `<userTag>` can be replaced by a user ID. This way can also ban people not in the server.
* `?kick <userTag> (<reason>)`: Kicks the tagged user for the reason specified.
* `?log (<channel>)`: Starts logging events into the assigned channel.
  * Replace `<channel>` with `disable` to remove logging.
* `?mute <UserTag> (<time>)`: Mutes the target for an amount of time.
  * Time is in minutes.
  * Default time is 60 minutes if unspecified.
* `?prefix (<prefix>)`: Sets a new prefix for this server.
  * Replace `<prefix>` with `reset` to reset to default prefix.
* `?purge <number> (<UserTag>)`: Bulk deletes a number of messages.
  * Aliases: `clear`.
  * Tagging a user will delete the last `<number>` messages sent by that user.
  * Discord doesn't allow more than 100 messages to be deleted at once and doesn't allow messages older than 14 days to be bulk deleted.
* `?slowmode (<number>)`: Changes the slowmode in the current channel to the number provided in seconds.
  * Aliases: `slow`.
  * Providing no number or 0 removes the slowmode.
  * The maximum slowmode is 21600 seconds or 6 hours.
* `?starboard (<channel>)`: Makes that channel into a starboard, posting starred messages there.
  * Replace `<channel>` with `disable` to remove current starboard.
* `?starlimit <number>`: Changes the amount of stars necessary for a message to appear on starboard.
  * Requires `Manage Channels` permission.
* `?roleadd <roleName>`: Makes a role selfassignable using `role`.
  * Aliases: `addrole`.
  * ";" can be used to add a description.
  * Example: `?roleadd Minecraft; Unlocks Minecraft-related channels!`
* `?togglechannel <channel>`: Toggles whether commands can be used or not in the specified channel.
  * Aliases: `tc`.
  * Currently the channel has to be specified by either its name or ID, not a tag.
  * By default commands can be used in any channel.
* `?togglemod`: Toggles whether the bot will automatically moderate the server or not.
  * Aliases: `tm`.
  * By defaul this setting is disabled.
* `?togglepersonalroles`: Toggles if personal roles can be created and managed on this server.
  * Aliases: `tpr`.
  * Currently can only be used in `discord.gg/shinx` because role tags haven't been released on stable yet.
* `?vctextchannel (<channel>)`: Toggles a text channel to be only available while users are in a voice chat.
  * Aliases: `vtc`, `voicetext`, `vcchannel`.
  * While in voice chat, permissions are *granted* to the user, meaning you should *deny* them by default through roles.