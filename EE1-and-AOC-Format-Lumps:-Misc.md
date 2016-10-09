# Part 1. The misc file (lump_misc)
The misc file stores many global variables that are not appropriate for other places.
# Structure
| Name          | Type          | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
| teams         |array\<array\<u32\>\>| An array of arrays of player ids, which define the teams.                   |
| wonders_for_victory | u32           | Number of wonders a player must own to start the victory countdown timer.          |
| time_of_day   | f32           | Time of day **Investigate meaning**                                          |
|water_elevation| i8            | Elevation the water is at. Usually 0.                                        |
| zoom          | f32           | Zoom level **Investigate meaning**                                           |
| max_units     | u32           | Maximum amount of units, divided by the amount of players.                   |
| game_speed    | f32           | Current speed of the game                                                    |
|victory_allowed| bool          | Is victory attainable without triggers **Unverified**                        |
| unit_improvements| bool          | Can units be upgraded and improved?                                           |
| lock_teams    | bool          | Can players change thier diplomacy while in game?                            |
| cheats        | bool          | Are cheats enabled (cheat codes)                                             |
|town_id_counter| u16           | Counter for town ids. **TODO: What is this used for?**                           |
|herd_id_counter| u16           | Counter for herd ids. **TODO: What is this used for?**                           |
| chat_messages | array\<message\>| Chat messages that the current player of the scenario/map has recieved.      |

# Part 2: Chat messages (message)
A chat message received by the player.
# Structure
| Name          | Type          | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
|               | u32           |                                                                              |
|               | u32           |                                                                              |
|               | f32           |                                                                              |
|               | f32           |                                                                              |
|               | f32           |                                                                              |
|               | f32           |                                                                              |