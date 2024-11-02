xabbo provides commands you can use while in game by entering them into the chat box.
All commands begin with the `/` character.
Any chat message sent to the server starting with `/` is blocked.

# Application

`/x` opens the application window and brings it to the foreground.

# Furni

`/hide f[urni] <name>` or `/hf <name>` hides furni in the room.
* `/hf duck` will hide furni containing "duck" in its name: "Rubber Duck", "Skeleduck", etc.

`/show f[urni] <name>` or `/sf <name>` shows furni in the room.

`/pick[up] <name>` picks up furni in the room owned by you.

`/eject <name>` ejects furni in the room that are not owned by you.

## Moderation

`/mute <name> <duration>(h|m)` mutes a user for the specified number of hours or minutes.
* `/mute user 24h` will mute user for 24 hours

`/unmute <name>` unmutes the specified user.

`/kick <name>` kicks the specified user.

`/ban <name> [hour|day|perm]` bans the specified user for an hour, a day or permanently. Duration defaults to an hour. If the user is not in the room they will be added to a temporary list (cleared when leaving the room) and banned when they next enter.

## Effects

`/fx <name>` enables the effect specified by its name. This will not consume an effect, and the effect will not be enabled if it has not been activated.
* `/fx mer` will enable the Merdragon effect. (Rain effect from the Totem set)

`/fxa <name>` activates the effect specified by its name. *This will consume the effect if it is not currently activated.*

`/dropfx` removes an effect applied by a furni.

## Friends

`/find <name>` finds which room a friend is currently in. The name doesn't need to match their full username, xabbo will find the closest match from users in your friends list.

## Info

`/p[rofile] <name>` or `/p id:<id>` opens a user's profile specified by their name or ID.
* `/p 1234` will open user "1234"'s profile, `/p id:1234` will open the profile of the user with ID 1234.

`/g[roup] <id>` opens information of the group with the specified ID.

## Turning

`/t[urn] <dir>` makes your avatar turn to a specified direction.\
`dir` can be one of `n`, `ne`, `e`, `se`, `s`, `sw`, `w` or `nw`.

## Moodlights / toners

`/mood` toggles the moodlight on/off.

`/mood settings` opens the moodlight settings.

`/bg` toggles the background toner on/off.

`/bg <hex>` sets the background toner to the specified hex color.

## Rooms

`/clear` clears the chat in client.

`/refresh` refreshes the room in client. This clears the chat and shows friends' names who are in the room in green.

`/reload` re-enters the current room.

`/exit` leaves the room.

`/goto <id>` enters the room with the specified ID.

## Profile

`/motto <text>` sets your motto to the specified text.

## Cancelling long operations

Use `/cancel` or `/c` to cancel long operations initiated by commands such as picking up furni in a room.

