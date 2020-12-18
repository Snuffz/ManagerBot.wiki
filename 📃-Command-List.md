* ## 🛡 Automod
### **`..antibad <strikes>`**

Configures how many strikes a user acquired when sending a dirty word.

### **`..anticopypasta <strikes>`**

Configures how many strikes a user acquired when sending a copy pasta.

### **`..antieveryone <strikes>`**

Configures how many strikes a user acquired when sending a @everyone/@here.

### **`..antiinvite <strikes>`**

Configures how many strikes a user acquired when sending an invitation from another server.

### **`..antinsfw <strikes>`**

Configures how many strikes a user acquired when sending an NSFW image.

### **`..antireferral <strikes>`**

Configures how many strikes a user acquired when sending referral links.

### **`..antispam <strikes>`**

Configures how many strikes a user acquired when making spamming.

### **`..autodehoist <character | OFF>`**

Do not let a user stay on top of the server using special characters.

### **`..ignoredchannels <add | remove> <channel>`**

Added channels will be ignored in the automod system.

### **`..ignoredroles <add | remove> <role>`**

Added roles will be ignored in the automod system.

### **`..ignoredusers <add | remove> <user>`**

Added users will be ignored in the automod system

### **`..maxlines <number | OFF>`**

Defines the maximum number of lines that a message can have. Any message that contains more than the maximum will be deleted and users will receive a strike for each additional line.

### **`..maxmentions <number | OFF>`**

Defines the maximum number of mentions that a message can have. Any message that contains more than the maximum will be deleted and users will receive a strike for each additional line.

### **`..filter <add | remove> <category> <strikes> <words...>`**

Filter the provided words separately and apply a number of strikes to the author.

### **`..maxmentions roles <number | OFF>`**

Defines the maximum number of roles mentions that a message can have.

### **`..raidmode <ON | OFF>`**

Enable/Disable anti-raid mode.

### **`..resolvelinks <ON | OFF>`**
Enable/Disable resolve links mode. When active, any links redirected to other malicious servers or websites are deleted.

* ## 🗺 General
### **`..info`**
See informations regarding bot itself.

### **`..invite`**
Sends the Manager's invite.

### **`..ping`**
Shows the ping.

### **`..roleinfo <role>`**
Shows information about a role.

### **`..serverinfo`**
Shows information about the guild in which the command is used.

### **`..userinfo [user]`**
Shows information about a given user, and if it does not include anyone, shows information about who issued the command.


* ## 👮‍♂️ Moderation

### **`..ban <@user or userIDs...> [duration] [reason]`**

Ban the given users (@users or userIDs). If a period of time is included, the user will be disbanded after the time provided. If a reason to include, that reason will be used without an audit log and a moderation log.

### **`..check`**

Check how many strike's a user has, as well as their mute or ban status, if any.

### **`..clean <parameters>`**

Delete messages when given the [parameters](https://github.com/Snuffz/ManagerBot/wiki/%F0%9F%9A%A8-Clean-Messages) provided.

### **`..kick <@user or userIDs...> [reason]`**

Kicks all of the provided users (@user or userIDs). If a reason is included, that reason is used in the audit log and moderation log.

### **`..mute <@user or userIDs...> [duration] [reason]`**

Mute all members provided (@user or userIDs), if it has a duration included, after it ends the mute is automatically removed.

### **`..scan <warn | ban>`**

Scans all members of the server and checks if any of them are on my blacklist.

### **`..silentban <@user or userIDs...> [duration] [reason]`**

Same as ban, but without deleting any messages.

### **`..softban <@users or user IDs...> [reason]`**

Ban and at the same time remove the user ban provided. This is useful for kicking the user from the server and clearing all his messages.

### **`..strike [number] <@users> <reason>`**

Gives the specified number of warnings (or 1, if not specified) to the users provided. Each user will receive a private message informing them of strikes and the reason for them.

### **`..unban <@users or user IDs...> [reason]`**

Unbans all of the provided users. If a reason is included, that reason is used in the audit log and moderation log.

### **`..unmute <@users or userIDs...> [reason]`**

Remove Muted role from all users provided (@user or userIDs).

### **`..voicekick <@user or userIDs...>`**

Kicks all users provided by the voice channel

### **`..voicemove [channel]`**

Move all members from one channel to another.

* ## ⚙ Settings

### **`..avatarlog <#channel or OFF>`**

Defines the channel on which the avatar changes of the server members will be sent.

### **`..messagelog <#channel or OFF>`**

Defines the channel on which deleted and edited messages will be sent.

### **`..modlog <#channel or OFF>`**

Define the channel in which the Moderation logs will appearo.

### **`..modrole <role>`**

Set the moderation role on the server. Members with this role can use all Moderation Commands, even without the original permissions.

### **`..prefix <prefix>`**

Change the prefix and change all commands that had the old prefix.

### **`..punishments <add | remove> <number> <action> [duration]`**

Defines the punishment to be applied when a certain number of strikes is reached.

### **`..serverlog <#channel or OFF>`**

Defines the punishment to be applied when a certain number of strikes is reached.

### **`..settings`**

View your guild's settings, like a boss!

### **`..setup`**

Makes the bot completely configure something on the server.

### **`..timezone <zone>`**

Sets the time stamp for server-log, mod-log and member-log records.

### **`..voicelog <#channel or OFF>`**

Defines the channel on which the voice channel inputs and outputs of the server will be sent, etc.

* ## 🛠 Tools

### **`..announce <channel> <role> <message>`**

Announce something on some channel.

### **`..audit [number]`**

Shows the latest audit logs.

### **`..dehoist [symbol]`**

Changes the nickname of all users who have such a symbol provided.

### **`..lookup <ID | invite>`**

Search for a user or guild using the ID or invite.

### **`..track <invite-code>`**

See information about an invite code.