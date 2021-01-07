These commands help to automate common tasks like introductions and role management.
* `?biography <text>`: Creates a biography that will be shown in `userinfo`.
  * Aliases: `bio`.
* `?birthday <dd-mm>`: Adds your birthday to be shown in `userinfo`.
  * Aliases: `bday`, `birth`.
* `?personalrole <colorHex>`: Creates/updates a custom role with the given hex.
  * Aliases: `pr`.
  * Requires user to be a Nitro Booster or a Moderator.
  * Can be deleted using `pr delete`.
  * Currently can only be used in `discord.gg/shinx` because role tags haven't been released on stable yet.
* `?role <roleName>`: Adds the specified role to the user.
  * Aliases: `rank`
  * `role help`: Returns a list of selfassignable roles.
  * `role <roleName> <targetUser>` can be used by mods to edit the target's roles.
  * If the user already has the specified role, it will be removed instead.
* `?switch <friencode>`: Adds your Nintendo Switch friend code to `userinfo`.
  * Aliases: `friendcode`, `fc`.
  * Using without a code instead returns your friend code, if you already set it before.
  * Supported formats:
    * `SW-1234-1234-1234`
    * `1234-1234-1234`
    * `1234 1234 1234`
    * `123412341234`
