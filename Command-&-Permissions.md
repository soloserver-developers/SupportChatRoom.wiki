# Commands
The plugin provides the following commands.
| Command | Permission | Description |
| :-- | :-- | :--: |
| /chatroom open | supportchat.open | Create a new room. |
| /chatroom invite | supportchat.invite | Invite the player to the room. |
| /chatroom accept | supportchat.accept | Join the invited room. |
| /chatroom join | supportchat.join | Join the room directly. |
| /chatroom leave | supportchat.leave | Leave the channel. |
| /chatroom close | supportchat.close | Close the room. |
| /chatroom list | supportchat.list | Shows a list of open rooms. |

## Notes on commands
### /chatroom leave
This command can also be used by the room owner, but if you leave the room using this command, the room will not be closed.
If you need to close the room, please run /chatroom close while you are still in the room.

### /chatroom leave
The permissions for this command are not granted by default.
If you want normal players to be able to leave freely, you need to grant them permission.
Also, at this time, the owner cannot allow only specific players to leave.