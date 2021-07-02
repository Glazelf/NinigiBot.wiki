These commands help to automate common tasks like introductions and role management.
* `?birthday <dd-mm>`: Adds your birthday to be shown in `userinfo`.
  * Aliases: `bday`, `birth`.
* `?personalrole <colorHex>`: Creates/updates a custom role with the given hex.
  * Aliases: `pr`.
  * Requires user to be a Nitro Booster or a Moderator.
  * Can be deleted using `pr delete`.
  * Currently can only be used in `discord.gg/shinx` because role tags haven't been released on stable yet.
* `?role`: Displays a selection menu for people to add roles to themselves.
  * Aliases: `rank`
  * Roles can be added to this list through `?addrole`.
  * If the server has more than 25 selfassignable roles, the command will display a static embed list instead.
  * `?role <roleName>` can be used to add a role to yourself immediately.
  * If the user already has the specified role, it will be removed instead.
* `?switch <friencode>`: Adds your Nintendo Switch friend code to `userinfo`.
  * Aliases: `friendcode`, `fc`.
  * Using without a code instead returns your friend code, if you already set it before.
  * Supported formats:
    * `SW-1234-1234-1234`
    * `1234-1234-1234`
    * `1234 1234 1234`
    * `123412341234`
