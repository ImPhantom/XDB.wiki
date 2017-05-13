# XDB Command List
This is a full command list, some commands are only usable by certain ranks/permissions

## Chat

### ~8ball `<question>`
Asks the 8ball a question, and gives you the result.

### ~user `<user>*`
If you specify a user, the bot will provide the specified users information, (*) if you do not specify a user the bot will provide your information.

### ~guild
Displays all available guild information.

### ~info
Displays XDB's information.


## Moderation
All commands in this module require the Administrator permission.

### ~kick `<user>` `<reason>`_(optional)_
Kicks the specified user, sends log to logging channel if set. DM's user with the reason they were kicked.

### ~ban `<user>` `<reason>`_(optional)_
Bans the specified user, sends log to logging channel if set. DM's user with the reason they were banned.

### ~clean `<number>` (Limit: 100)
Cleans up the specified number of messages from chat.

### ~clean user `<user>` `<number>`_(optional)_
Cleans up an amount of a certain users messages.

### ~cleanup bot `<number>`
Cleans up bot messages from the channel.

### ~filters
Displays the current list of blacklisted words.

### ~addword `<word/string>`
Adds a word/string to the blacklist.

### ~delword `<word/string>`
Removes a word/string from the blacklist.

### ~ignore `<text_channel_id>`
Ignores a text channel from any filters/logging.

### ~unignore `<text_channel_id>`
Unignores a text channel from any filters/logging. _(I couldn't think of a better word, I'm sorry)_

### ~ignored
Displays a list of the currently ignored channels.

### ~welcome `<welcome_message>`
Sets the welcome message. (if enabled)

### ~leave
Makes the bot leave the guild.

## Self
All of these commands require the bot owners permission, unless stated otherwise.

### ~nick `<nickname>`
Sets the bots nickname. (Requires Administrator permission)

### ~status `<string>`
Sets the bots "playing" status.

### ~pres `<presence>` _(online, idle, dnd, invis)_
Sets the bots presence.

### ~avatar `<image_url>`
Sets the bots avatar using any raw image url.

### ~logchannel `<text_channel_id>`
Sets the logging channel for bans/message logging.







