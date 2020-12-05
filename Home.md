| Command prefix for Bharatiya:   | > |
| ------------------------------- | - |

### General Commands
**Auto Role**
> Bharatiya will automatically assign the role to the user based on their gaming activity in discord. <br>
> Name of the role must match(not case-sensitive) the user's playing status to assign the role. <br>
> If the server has a **Cyberpunk** role and user playing status display **Cyberpunk 2077** then the role will not be assigned. <br>

| Commands     | Permission      | Usages                                                    |
| ------------ |---------------- | --------------------------------------------------------- |
| help         | anyone          | Provide general information about bot and server.         |
| suggest_bot  | anyone          | Can be used to send suggestions about the bot.            |
| clear NUMBER | manage messages | Delete NUMBER of messages from a selected channel.        |
| auto_role    | admin only      | Activate or Deactivate auto role feature.                 |      
| change       | bot owner only  | Can be used to change the playing status of the bot.      |

***

### Member Join/Leave Notification Commands
> If enabled, Bharatiya will send custom messages on member join/leave events.<be>

| Commands                  | Permission | Usages                                                    |
| ------------------------- |----------- | --------------------------------------------------------- |
| set_member_welcome        | admin only | Enable member join/leave notifications in the server.     |
| **help_member_welcome**  | anyone     | Display detailed information about this feature.          |
| remove_member_welcome     | admin only | Disable member join/leave notifications in the server.    |

***

### Self Role Assignment Commands
> Self role assignment allows the user to manually assign a role (to himself/herself) by clicking ✅ to get the role or ❎ remove the role. <br>
> Role color is used to automatically manage the roles. <br>
> Role with selected color will automatically be added and removed from the self-assign channel. <br>
> Special roles can also be added to the list manually. Special roles can have any color. <br>

| Commands             | Permission | Usages                                                                 |
| -------------------- |----------- | ---------------------------------------------------------------------- |
| set_self_assign      | admin only | Enable self-assignment channel.                                        |
| **help__self_assign**| anyone     | Display detailed information about this feature.                       |
| maintain_self_assign | admin only | Automatically detects and fixes all errors in the self-assign channel. |
| special_role         | admin only | Add or remove roles from special role list.                            |
| remove_self_assign   | admin only | Disable self-assignment channel.                                       |      

***

### Twitch Commands
> Send notification when a member goes Live in twitch. <br>
> Can also be used to follow streamers that are not in the server. <be>

#### IMPORTANT NOTE:
```
Before Bharatiya can start sending twitch-notifications for a user. He/She must be online in discord while streaming (**for the first time only**).
So that Bharatiya can identify them as a streamer and detect their twitch username automatically.
```

| Commands                            | Permission | Usages                                                              |
| ----------------------------------- |----------- | ------------------------------------------------------------------- |
| set_twitch                          | admin only | Enable twitch notification in the server.                           |
| **help_twitch**                     | anyone     | Display detailed information about this feature.                    |
| stream_add TWITCH_USER              | anyone     | Follow a twitch user who is not on the server.                      |
| stream_remove TWITCH_USER           | anyone     | Un-follow a previously followed twitch user.                        |
| check_stream TWITCH_USERNAME        | anyone     | Get real-time information about a twitch user.                      |
| twitch_block_user MENTION_USER(S)   | admin only | Block twitch notification for a particular member in the server.    |
| twitch_unblock_user MENTION_USER(S) | admin only | Un-Block twitch notification for a particular member in the server. |
| remove_twitch                       | admin only | Disable twitch notification in the server.                          | 


