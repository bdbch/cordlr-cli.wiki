# Sending Messages

## sendReply (message, reply)
Sends a reply back mentioning the message author

**Parameters**
* `message` (object) - The Discord.js message object
* `reply` (string) - Reply text send out to the user

## sendPrivateReply (message, reply)
Sends a reply back to the message author in private chat

**Parameters**
* `message` (object) - The Discord.js message object
* `reply` (string) - Reply text send out to the user

## sendEmbed (message, reply, embed)
Sends a reply back mentioning the message author appending a embed to the message

**Parameters**
* `message` (object) - The Discord.js message object
* `embed` (object) - [Embed object](https://discordapp.com/developers/docs/resources/channel#embed-object)

## sendFields (message, fields, *title*, *footer*)
Sends a message back including a embed containing multiple fields

**Parameters**
* `message` (object) - The Discord.js message object
* `fields` (array) - Array of [Embed Fields](https://discordapp.com/developers/docs/resources/channel#embed-object)
* `title` (string) - Embed title (optional)
* `footer` (object) - [Embed Footer](https://discordapp.com/developers/docs/resources/channel#embed-object) (optional)

## sendInfo(message, info, *title*, *footer*, *type*)
Sends a info message (warning, error, success, etc.)

**Parameters**
* `message` (object) - The Discord.js message object
* `info` (string) - The info string your info should contain
* `title` (string) - The title for your info embed
* `footer` (object) - [Embed Footer](https://discordapp.com/developers/docs/resources/channel#embed-object) (optional)
* `type` (string) - A string type to switch between types (default|warning|error|success)

# Embed Functions

## embedField(name, *value*, *inline*)
Returns a embed field object

**Parameters**
* `name` (string) - Field Name
* `value` (string) - Field value (optional)
* `inline` (bool) - Turn inline on / off (optional)

## embedAuthor (name, *url*, *icon*, *proxyIcon*)
Returns a embed author object

**Parameters**
* `name` (string) - Author name
* `url` (string) - URL to author (optional)
* `icon` (string) - URL to icon image (optional)
* `proxyIcon` (string) - URL to proxy icon image (optional)

## embedFooter (text, *icon*, *proxyIcon*)
Returns a embed footer object

**Parameters**
* `text` (string) - Footer string
* `icon` (string) - URL to icon image (optional)
* `proxyIcon` (string) - URL to proxy icon image (optional)

## embedProvider (name, *url*)
Returns a embed provider object

**Parameters**
* `name` (string) - Provider name
* `url` (string) - Provider URL (optional)

## embedImage (url, *proxyUrl*, *height*, *width*)
Returns a embed image object

**Parameters**
* `url` (string) - Image URL
* `proxyUrl` (string) - Proxy Image URL (optional)
* `height` (int) - Image height (optional)
* `width` (int) - Image width (optional)

## embedVideo (url, *height*, *width*)
Returns a embed video object

**Parameters**
* `url` (string) - Video URL
* `height` (int) - Video height (optional)
* `width` (int) - Video width (optional)

# Role Functions

## getRoles(message)
Retrieves all roles from the guild

**Parameters**
* `message` (object) - The Discord.js message object

## getRoleByName(message, roleName)
Retrieves a role via the role name. Returns false if no role is found.

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name

## getRoleMembers(message, roleName)
Retrieves a collection of role members for the requested role. Returns false if role does not exist

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name

## roleHasPermissions(message, roleName, permissions, *explicit*)
Returns a boolean respective to if the requested role has a set of permissions

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name
* `permissions` (array) - Array containing the requested permissions

## setRoleColor(message, roleName, color)
Sets a color for a specific role

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name
* `color` (string) - The color code in HEX

## setRoleName(message, roleName, name)
Sets a new name for a specific role

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name
* `name` (string) - The color name

## setRoleVisibility(message, roleName, visibility)
Sets the visibility in the sidebar for a specific role

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name
* `visible` (boolean) - The visibility for the user sidebar

## setRolePermissions(message, roleName, permissions)
Sets the permissions for a specific role

**Parameters**
* `message` (object) - The Discord.js message object
* `roleName` (string) - The requested role name
* `permissions` (array) - A array containing permission names

# Bot Functions

## botChangeUsername(username)
Changes the bot clients username

**Parameters**
* `username` (string) - new username

## botChangeGame(gameTitle)
Changes the bot clients game

**Parameters**
* `username` (string) - new game

## botSetAfk(isAfk = false)
Sets the bot client to AFK

**Parameters**
* `isAfk` (boolean) - whether bot is afk or not

## botSetAvatar(avatar)
Sets the bots Avatar to Base64 image or a BufferResolvable

**Parameters**
* `avatar` (any) - The new avatar

# Helper functions

## colorToDecimal(color)
Returns the decimal value for a Hex-color

**Parameters**
* `color` (string) - HEX Color to be converted to decimal


# Hooks

## onMemberAdd(callback)
Emitted whenever a user joins a guild.

**Parameters**
* `callback` {function} - callback(member)

## onMemberRemove(callback)
Emitted whenever a user leave a guild.

**Parameters**
* `callback` {function} - callback(member)

## onMemberUpdate(callback)
Emitted whenever a guild member changes - i.e. new role, removed role, nickname

**Parameters**
* `callback` {function} - callback(oldMember, newMember)

## onGuildUpdate(callback)
Emitted whenever a guild is updated - e.g. name change.

**Parameters**
* `callback` {function} - callback(oldGuild, newGuild)

## onDirectMessage(callback)
Emitted whenever a new Direct message

**Parameters**
* `callback` {function} - callback(message)

## onMessageDelete(callback)
Emitted whenever a message is deleted

**Parameters**
* `callback` {function} - callback(message)

## onMessageUpdate(callback)
Emitted whenever a message is updated - e.g. embed or content change.

**Parameters**
* `callback` {function} - callback(oldMessage, newMessage)

## onReactionAdded(callback)
Emitted whenever a reaction is added to a message.

**Parameters**
* `callback` {function} - callback(massageReaction, user)

## onReactionRemoved(callback)
Emitted whenever a reaction is removed from a message.

**Parameters**
* `callback` {function} - callback(massageReaction, user)

## onRoleCreate(callback)
Emitted whenever a role is created.

**Parameters**
* `callback` {function} - callback(role)

## onRoleDelete(callback)
Emitted whenever a guild role is deleted.

**Parameters**
* `callback` {function} - callback(role)

## onRoleUpdate(callback)
Emitted whenever a guild role is updated.

**Parameters**
* `callback` {function} - callback(oldRole, newRole)

## onUserUpdate(callback)
Emitted whenever a user's details (e.g. username) are changed.

**Parameters**
* `callback` {function} - callback(oldUser, newUser)


## onUserBanned(callback)
Emitted whenever a member is banned from a guild.

**Parameters**
* `callback` {function} - callback(guild, user)

## onUserUnbanned(callback)
Emitted whenever a member is unbanned from a guild.

**Parameters**
* `callback` {function} - callback(guild, user)

## onError(callback)
Emitted whenever the Client encounters a serious connection error

**Parameters**
* `callback` {function} - callback(error)

## onChannelUpdate(callback)
Emitted whenever a channel is updated - e.g. name change, topic change.

**Parameters**
* `callback` {function} - callback(oldChannel, newChannel)

## onChannelPinsUpdate(callback)
Emitted whenever the pins of a channel are updated. Due to the nature of the WebSocket event, not much information can be provided easily here - you need to manually check the pins yourself.

**Parameters**
* `callback` {function} - callback(channel, time)

## onChannelDelete(callback)
Emitted whenever a channel is updated - e.g. name change, topic change.

**Parameters**
* `callback` {function} - callback(channel)

## onChannelAdded(callback)
Emitted whenever a channel is created.

**Parameters**
* `callback` {function} - callback(channel)





