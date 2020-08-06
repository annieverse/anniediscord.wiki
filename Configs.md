# What do I allow you to customize?

There are actually a lot of configurations each server can control. The way you set a setting is by using the `<prefix>config` command. Then specifying which configuration setting you would like to set by its name or corresponding number. This would look like `<prefix>config prefix` or `<prefix>config 59`.

* [Default Configuration settings](https://github.com/klerikdust/anniediscord/wiki/_new#default-ranks)
* [Configuration setting names and the corresponding number](https://github.com/klerikdust/anniediscord/wiki/_new#configuration-setting-names-and-the-corresponding-number)
* [Set values](https://github.com/klerikdust/anniediscord/wiki/_new#how-do-you-set-the-value)

***

## Default Ranks
Here are what the settings are set to by default for each server:

* WANT_CUSTOM_LOGS = false
* channelCreate = true
* channelDelete = true
* channelUpdate = true
* channelUpdate_MASTER = true
* channelUpdate_NAME = true
* channelUpdate_TOPIC = true
* channelUpdate_NSFW = true
* channelUpdate_TYPE = true
* channelUpdate_CATEGORY = true
* emojiCreate = true
* emojiDelete = true
* emojiUpdate = true
* emojiUpdate_MASTER = true
* emojiUpdate_NAME = true
* messageDeleteBulk = true
* messageDelete = true
* messageUpdate = true
* messageUpdate_MASTER = true
* messageUpdate_EDITED = true
* roleCreate = true
* roleDelete = true
* roleUpdate = true
* roleUpdate_MASTER = true
* guildBanAdd = true
* guildBanRemove = true
* guildCreate = true
* guildDelete = true
* guildMemberAdd = true
* guildMemberRemove = true
* guildMembersChunk = true
* guildMemberUpdate = true
* guildUnavailable = true
* guildUpdated = true
* modmail_guildId = `459891664182312980`
* modmail_category = `507048639747850240`
* modmail_logChannel = `460267216324263936`
* modmail_plugin = true
* feeds_channel = null
* log_channel = null
* welcome_module = true
* welcome_text = `Welcome To **{{guild}}** {{user}}!`
* welcome_channel = null
* welcome_autoRole = null
* welcome_roles = []
* nickname_changer = null
* post_collect_channels = []
* post_vip_notification_general_channel = null
* post_vip_notification_module = false
* post_heart_module = false
* nitro_role = null
* nitro_notifications = true
* featured_requirement = 10
* featured_trending_module = false
* set_ranks = []
* booster_color_list = []
* annoncement_channel = null
* mute_role = null
* event_participant = null
* vip_artcoin_package = 10000
* booster_color_messages = []
* booster_colors = []
* nitro_role_color_changer = false
* prefix = process.env.PREFIX || `>`  

***

## Configuration setting names and the corresponding number  

0.	WANT_CUSTOM_LOGS 
1.	channelCreate 
2.	channelDelete 
3.	channelUpdate 
4.	channelUpdate_MASTER 
5.	channelUpdate_NAME 
6.	channelUpdate_TOPIC 
7.	channelUpdate_NSFW 
8.	channelUpdate_TYPE 
9.	channelUpdate_CATEGORY 
10.	emojiCreate 
11.	emojiDelete
12.	emojiUpdate 
13.	emojiUpdate_MASTER 
14.	emojiUpdate_NAME
15.	messageDeleteBulk 
16.	messageDelete 
17.	messageUpdate 
18.	messageUpdate_MASTER 
19.	messageUpdate_EDITED
20.	roleCreate 
21.	roleDelete 
22.	roleUpdate
23.	roleUpdate_MASTER
24.	guildBanAdd
25.	guildBanRemove
26.	guildCreate
27.	guildDelete
28.	guildMemberAdd
29.	guildMemberRemove
30.	guildMembersChunk
31.	guildMemberUpdate
32.	guildUnavailable
33.	guildUpdated
34.	feeds_channel
35.	log_channel
36.	welcome_module
37.	welcome_text
38.	welcome_channel
39.	welcome_autoRole
40.	welcome_roles
41.	nickname_changer
42.	post_collect_channels
43.	post_vip_notification_general_channel
44.	post_vip_notification_module
45.	post_heart_module
46.	nitro_role
47.	nitro_notifications
48.	featured_requirement
49.	featured_trending_module
50.	set_ranks
51.	booster_color_list
52.	annoncement_channel
53.	mute_role
54.	event_participant
55.	vip_artcoin_package
56.	booster_color_messages
57.	booster_colors
58.	nitro_role_color_changer
59.	prefix  

***

## How do you set the value  

Below are the corresponding configuration settings by name and number followed by what you need to enter to change the setting.  

0.	WANT_CUSTOM_LOGS = `true/false`
1.	channelCreate = `true/false`
2.	channelDelete = `true/false`
3.	channelUpdate = `true/false`
4.	channelUpdate_MASTER = `true/false`
5.	channelUpdate_NAME = `true/false`
6.	channelUpdate_TOPIC = `true/false`
7.	channelUpdate_NSFW = `true/false`
8.	channelUpdate_TYPE = `true/false`
9.	channelUpdate_CATEGORY = `true/false`
10.	emojiCreate = `true/false`
11.	emojiDelete = `true/false`
12.	emojiUpdate = `true/false`
13.	emojiUpdate_MASTER = `true/false`
14.	emojiUpdate_NAME = `true/false`
15.	messageDeleteBulk = `true/false`
16.	messageDelete = `true/false`
17.	messageUpdate = `true/false`
18.	messageUpdate_MASTER = `true/false`
19.	messageUpdate_EDITED = `true/false`
20.	roleCreate = `true/false`
21.	roleDelete = `true/false`
22.	roleUpdate = `true/false`
23.	roleUpdate_MASTER = `true/false`
24.	guildBanAdd = `true/false`
25.	guildBanRemove = `true/false`
26.	guildCreate = `true/false`
27.	guildDelete = `true/false`
28.	guildMemberAdd = `true/false`
29.	guildMemberRemove = `true/false`
30.	guildMembersChunk = `true/false`
31.	guildMemberUpdate = `true/false`
32.	guildUnavailable = `true/false`
33.	guildUpdated = `true/false`
34.	feeds_channel = `channel id, name, or link like #general`
35.	log_channel = `channel id, name, or link like #general`
36.	welcome_module = `true/false`
37.	welcome_text = `text`
38.	welcome_channel = `channel id, name, or link like #general`
39.	welcome_autoRole = `role id, name, or @ like @admin`
40.	welcome_roles = `a - (to remove) or + (to add) followed by role id or @ like @admin would look like + 723968269496615014`
41.	nickname_changer = `role id, name, or @ like @admin`
42.	post_collect_channels = `a - (to remove) or + (to add) followed by channel id or link like #general`
43.	post_vip_notification_general_channel = `channel id, name, or link like #general`
44.	post_vip_notification_module = `true/false`
45.	post_heart_module = `true/false`
46.	nitro_role = `role id, name, or @ like @admin`
47.	nitro_notifications = `true/false`
48.	nitro_role_color_changer = `true/false`
49.	featured_requirement = `number`
50.	featured/trending_module = `true/false`
51.	set_ranks = `Use <prefix>setranks command instead`
52.	booster_color_list = `a - (to remove) or + (to add) followed by role id, or @ like @admin would look like + 723968269496615014`
53.	annoncement_channel = `channel id, name, or link like #general`
54.	mute_role = `role id, name, or @ like @admin`
55.	event_participant = `role id, name, or @ like @admin`
56.	vip_artcoin_package = `number`
57.	booster_color_messages = `channel id followed by a - (to remove) or + (to add) followed by role id or @ like @admin would look like 7239682694966435453 + 723968269496615014`
58.	booster_colors = `Use <prefix>setboostercolor`
59.	prefix = `any prefix you would like the bot to use`  

### What do each of these mean?  

* `true/false` means you ether enter `true` to enable or `false` to disable
* `channel id, name, or link like #general` means you enter your target channel by mentioning it like #general, a name like "general", or by turning on developer tools and grabbing the channels' id
* `number` means you enter an integer like 1,2,3, etc.
* `any prefix you would like the bot to use` means you get the freedom of choosing any prefix like `>`,`~`,`!`, etc
* `role id, name, or @ like @admin` means you enter your target role by mentioning it like @moderator, a name like "moderator", or by going into the role settings and getting the role id
* `channel id followed by a - (to remove) or + (to add) followed by role id or @ like @admin would look like 7239682694966435453 + 723968269496615014` means you need to enter in the following format: <channel target> <+ or -> <message id>
> message-id is obtained by turning on developer tools and right-clicking the desired message  
* `a - (to remove) or + (to add) followed by channel id or link like #general` means you enter in the following format <+ or -> <channel target> 
* `a - (to remove) or + (to add) followed by role id or @ like @admin would look like + 723968269496615014` means you enter in the following format <+ or -> <role target> 
* `text` means you have the freedom to type anything you want.