# Introduction
The triggers in Empire Earth are divided into 3 different levels. The top level is the triggers themselves. They reference the Conditions and Effects on the middle level, which then reference Objects and Areas on the bottom level.

# Trigger (trigger)
A trigger connects conditions and effects together. Triggers are evaluated in the order they appear in the file.
## Structure
| Name               | Type                      | Description                                                                  |
| ------------------ |---------------------------| -----------------------------------------------------------------------------|
| name               | latin_string              | Name of the trigger.                                                         |
| description        | latin_string              | Description of the trigger.                                                  |
| active             | bool                      | Is this trigger evaulated?                                                   |
| looping            | bool                      | Does this trigger stay active after firing?                                  |
| fired              | bool                      | Has this trigger fired?                                                      |
| active_in_cinematic| bool                      | Is this trigger evaluated in cinematics?                                     |
| conditions_true_for| u32                       | How many seconds must the conditions be true for the trigger to fire?        |
| seconds_true       | u32                       | How many seconds have the conditions been true for? (incremented every game second)|
| id                 | u32                       | Unique id of this trigger.                                                   |
| conditions         | array\<condition_binding\>| List of links to conditions.                                                 |
| effects            | array\<effect_binding\>   | List of links to effects.                                                    |

# Chaining
When a chain of conditions such as ```AlwaysTrue And NOT(AlwaysTrue) Or AlwaysTrue``` is evaluated, it is represented in C-like languages as ```(true & !true) | true```.
All elements connected with And are grouped together, then the groups are separated with Or, and finally End signals the end of the chain.
## Chain Types (chain_type)
A u32 representing the following enumeration:
## Enumeration
| Name          | Id            | Description                                                                                                                                  |
| ------------- |---------------| -------------------------------------------------------------------------------------------------------------------------------------------- |
| End           | 0             | Highest priority - terminates the chain.                                                                                                     |
| And           | 1             | Second priority - Conditions are grouped and results of evaluation is combined with logical AND. For effects, evaluates them in order.       |
| Or            | 2             | Last priority - results of evaluating groups is combined with logical OR. For effects, selects one group of effects to be evaluated randomly.|

# Condition bindings (condition_binding)
A condition binding contains the neccesary information to connect a condition with a trigger. It also specifies how this condition interacts with other conditions of the trigger.
## Structure
| Name          | Type          | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
| not           | bool          | Is the result of evaluating the condition inverted?                          |
| chain_type    | chain_type    | Represents how this condition interacts with other conditions in the chain.  |
| condition     | u32           | Id of the condition to be used.                                              |

# Effect bindings (effect_binding)
An effect binding contains the information to connect an effect with the trigger.
## Structure
| Name          | Type          | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
| delay         | u32           | Delay, in GameSeconds, from the firing of the trigger to the activation of the effect.|
| chain_type    | chain_type    | An enumeration, where 0 is End, 1 is And, and 2 is Or. Or induces randomness.|
| effect        | u32           | Id of the effect to be used.                                                 |

# Player selectors (player_selector)
A player selector is an enumeration to select players. The behavior is different for different types of consumers. For example, player attribute comparisons use Any to do multiple comparisons to be combined with logical Or. Likewise, they use All to do multiple comparisons and combine them with logical And.
## Enumeration
| Name          | Id            | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
| *Unknown*     | 0             | *Never used*                                                                 |
| AnyHuman      | 1             | Selects any human player (non-AI)                                            |
| AnyComputer   | 2             | Selects any non-human player (AI)                                            |
| AllHuman      | 3             | Selects all human players (non-AI)                                           |
| AllComputer   | 4             | Selects all non-human players (AI)                                           |
| *Unknown*     | 5             | *Never used*                                                                 |
| NotWorld      | 6             | Selects any non world player (human and AI)                                  |
| Single        | 6+player_id   | Selects a single player, with a non-zero player id.                          |

# Compare modes (compare_mode)
A compare mode specifies how two values will be compared. Assuming ```a``` is the first value and ```b``` is the second value, the expression in Expression represents how it looks in C-like languages.
## Enumeration
| Name          | Id            | Expression   | Description                                                         |
| ------------- |---------------| ------------ |-------------------------------------------------------------------- |
| Less          | 0             | ```a < b```  | Is the first value less than the second value?                      |
| LessOrEqual   | 1             | ```a <= b``` | Is the first value less than or equal to the second value?          |
| Equal         | 2             | ```a == b``` | Is the first value equal to the second value?                       |
| GreaterOrEqual| 3             | ```a >= b``` | Is the first value greater than or equal to the second value?       |
| Greater       | 4             | ```a > b```  | Is the first value greater than the second value?                   |

# Condition (condition)
| Name              | Type          | Description                                                                  |
| ----------------- |---------------| -----------------------------------------------------------------------------|
| name              | latin_string  | Name of the condition.                                                       |
| desc              | latin_string  | Description of the condition.                                                |
| contains          | latin_string  | String to be compared against chat messages.                                 |
| type              | condition_type| Enumeration representing the type of the condition.                          |
| exists_id         | u32           | Id of a selector, used for the "selector exists" condition type.             |
| player            |player_selector| Selector for players.                                                        |
| attribute         | player_attr   | Id of the player attribute, paired with ```player```.                        |
| compare_mode      | compare_mode  | How the attribute value will be compared with the other value.               |
| amount            | u32           | The literal value, the other value for the compare.                          |
| other_player      |player_selector| The other player used for comparing.                                         |
| other_attribute   | player_attr   | Id of the attribute, paired with ```other_player```.                         |
| technology        | u32           | A technology id.                                                             |
| trigger_id        | u32           | Id of a trigger.                                                             |
| trigger_on        | bool          | Trigger Attribute: Is the trigger active?                                        |
| trigger_fired     | bool          | Trigger Attribute: Has the trigger fired?                                        |
| use_other_attr    | bool          | If this is true, then instead of using amount, the value of other_attribute_id will be used.|
| elapsed_time_min  | u32           | Game Attribute: Minimum value for elapsed time (GameSeconds).                    |
| elapsed_time_max  | u32           | Game Attribute: Maximum value for elapsed time (GameSeconds).                    |
| hour_least        | u32           | Game Attribute: Minimum value for the hour (0-24).                               |
| use_difficulty    | bool          | Is difficulty used for Game Attribute condition?                                 |
| use_elapsed_time  | bool          | Is elapsed time used for the Game Attribute condition?                           |
| use_hour_least    | bool          | Is hour_least used for the Game Attribute condition?                             |
| difficulty_level  | u32           | Game Attribute: Difficulty level enumeration.                                    |
| enemies           | bool          | For PlayerDiplomacy                                                          |
| unknown_0         | bool          | *Unknown*                                                                    |
| unknown_1         | bool          | *Unknown*                                                                    |
| unknown_2         | bool          | *Unknown*                                                                    |
| id                | u32           | Unique id of the condition.                                                  |

# Condition types (condition_type)
A condition can have several types.   
## Enumeration
| Name           | Id            | Type                                                                         |
| -------------- |---------------| -----------------------------------------------------------------------------|
| Unknown        | 0             | *none*                                                                       |
| Exists         | 1             | condition_exists                                                             |
| PlayerAttribute| 2             | condition_player_attr                                                        |
| PlayerTech     | 3             | condition_player_tech                                                        |
|TriggerAttribute| 4             | condition_trigger_attr                                                       |
| PlayerDiplomacy| 5             | condition_player_diplomacy                                                   |
| GameAttribute  | 6             | condition_game_attribute                                                     |
| ChatMsgContains| 7             | condition_chat_msg_contains                                                  |

# Views
These structures do not exist in the file, but name the parts that are used for each condition type from the main structure. "Condition name" is the name of the value in the condition structure.

# Exists condition (condition_exists)
Tests if a selector results in at least one result. 
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| selector      | exists_id       | u32           | The selector to be used for testing.                                         |

# Player Attribute condition (condition_player_attr)
This condition compares a player attribute with either a literal value or a another player attribute.
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| player        | player          |player_selector| Id of the first player.                                                      |
| attribute     | attribute_id    | player_attr   | Id of the first player attribute, paired with ```player```.                  |
| compare_mode  | compare_mode    | compare_mode  | How the attribute value will be compared with the other value.               |
| amount        | amount          | u32           | The literal value, the other value for the compare.                          |
| other_player  | other_player    |player_selector| Id of the second player.                                                     |
|other_attribute| other_attribute | player_attr   | Id of the second player attribute, paired with ```other_player```.           |
| use_other_attr| use_other_attr  | bool          | If true, then the value of the attribute named by ```other_attribute``` will be used instead of ```amount```. Otherwise, amount is used.|

# Player Attribute enumeration (player_attr)
This enumeration represents a player attribute. A question mark signifies that the id number has not been verified yet.
## Enumeration
| Name              | Id   | Type             | Description                                                                  |
| ----------------- |------|------------------| -----------------------------------------------------------------------------|
| any_resource      | 0   ?| MultiVar         | Any resource: Expands to a comparison with all resources, combines with logical Or.|
| all_resources     | 1   ?| MultiVar         | All resources: Expands to a comparison with all resources, combines with logical And.|
| stone             | 2   ?| Var              | The amount of stone the player has.                                          |
| gold              | 3   ?| Var              | The amount of gold the player has.                                           |
| wood              | 4   ?| Var              | The amount of wood the player has.                                           |
| food              | 5   ?| Var              | The amount of food the player has.                                           |
| iron              | 6   ?| Var              | The amount of iron the player has.                                           |
| current_population| 7   ?|                  | The current amount of 'population' the player has.                           |
| pop_cap           | 8   ?|                  | The maximum amount of 'population' the player may have at a time.            |
| unit_count        | 9   ?|                  | The actual amount of units the player has.                                   |
| difficulty_level  | 10  ?|                  | *Unknown*                                                                    |
| variable_0        | 11  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_1        | 12  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_2        | 13  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_3        | 14  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_4        | 15  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_5        | 16  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_6        | 17  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_7        | 18  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_8        | 19  ?|                  | User controlled variable: Not used outside of triggers.                      |
| variable_9        | 20  ?|                  | User controlled variable: Not used outside of triggers.                      |
| food_sent         | 21  ?|                  | Food sent by this player via tribute.                                        |
| food_recieved     | 22  ?|                  | Food recieved by this player via tribute.                                    |
| wood_sent         | 23  ?|                  | Wood sent by this player via tribute.                                        |
| wood_recieved     | 24  ?|                  | Wood recieved by this player via tribute.                                    |
| stone_sent        | 25  ?|                  | Stone sent by this player via tribute.                                       |
| stone_recieved    | 26  ?|                  | Stone recieved by this player via tribute.                                   |
| gold_sent         | 27  ?|                  | Gold sent by this player via tribute.                                        |
| gold_recieved     | 28  ?|                  | Gold recieved by this player via tribute.                                    |
| iron_sent         | 29  ?|                  | Iron sent by this player via tribute.                                        |
| iron_recieved     | 30  ?|                  | Iron recieved by this player via tribute.                                    |
| buildings_lost    | 31  ?| Statistic 1      | Buildings lost by this player.                                               |
| buildings_razed   | 32  ?| Statistic 2      | Amount of enemy buildings this player has destroyed.                         |
| units_killed      | 33  ?| Statistic 3      | Amount of enemy units this player has killed.                                |
| units_lost        | 34  ?| Statistic 4      | Units lost by this player.                                                   |
| conversions       | 35  ?| Statistic 5      | Amount of units this player has converted.                                   |
| calamities        | 36  ?| Statistic 6      | Amount of calamities this player has cast.                                   |
| food_collected    | 37  ?| Statistic 7      | Amount of food collected by this player.                                     |
| wood_collected    | 38  ?| Statistic 8      | Amount of wood collected by this player.                                     |
| gold_collected    | 39  ?| Statistic 9      | Amount of gold collected by this player.                                     |
| stone_collected   | 40  ?| Statistic 10     | Amount of stone collected by this player.                                    |
| iron_collected    | 41  ?| Statistic 11     | Amount of iron collected by this player.                                     |
| epoch_reached     | 42  ?| Statistic 12     | The current epoch of the player.                                             |
| army_size         | 43  ?| Statistic 13     | Amount of military units the player has.                                     |
| citizen_count     | 44  ?| Statistic 14     | Amount of citizens the player has.                                           |
| hero_count        | 45  ?| Statistic 15     | Amount of heroes the player has.                                             |
| wonder_count      | 46  ?| Statistic 16     | Amount of wonders the player has.                                            |
| tribute_sent      | 47  ?| Statistic 17     | Total resources sent by this player via tribute.                             |
| tribute_recieved  | 48  ?| Statistic 18     | Total resources recieved by this playre via tribute.                         |
| research_count    | 49  ?| Statistic 19     | How many technologies this player has researched.                            |
| hot_keys_pressed  | 50  ?| Statistic 20     | Hot keys this player has used.                                               |
| mouse_clicks      | 51  ?| Statistic 21     | Amount of times this player has clicked thier mouse.                         |
| research_available| 52  ?| Statistic 22     | *Unknown*                                                                    |
| total_population  | 53  ?| Statistic 23     | Total population of the player (citizens, heroes, army, etc.)                |
| tiles_explored    | 54  ?| Statistic 24     | Amount of tiles this player has explored.                                    |
| stat_unused_1     | 55  ?| Statistic 25     | Unused statistic.                                                            |
| stat_unused_2     | 56   | Statistic 26     | Unused statistic.                                                            |
| stat_unused_3     | 57   | Statistic 27     | Unused statistic.                                                            |
| stat_unused_4     | 58   | Statistic 28     | Unused statistic.                                                            |
| stat_unused_5     | 59   | Statistic 29     | Unused statistic.                                                            |
| stat_unused_6     | 60   | Statistic 30     | Unused statistic.                                                            |

# Player technology condition (condition_player_tech)
Tests if a player has a technology. Returns true if the player has the technology enabled.
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| player        | player          |player_selector| Id of the player to be tested for technology.                                |
| technology    | technology      | u32           | Technology id from dbtechtree.                                               |

# Trigger attribute condition (condition_trigger_attr)
Tests the state of a trigger. *Investiage*
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| trigger       | trigger_id      | u32           | Id of the trigger.                                                           |
| on            | trigger_on      | bool          | Test whether the trigger is in the ON state? *Investigate*                   |
| fired         | trigger_fired   | bool          | Test whether the trigger is in the FIRED state? *Investigate*                |

# Player diplomacy condition (condition_player_diplomacy)
Tests if a player is allies or enemies with another player.
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| player        | player          |player_selector| The first player for testing.                                                |
| other_player  | other_player    |player_selector| The second player for testing.                                               |
| enemies       | enemies         | bool          | Are the players being tested for being allies or enemies?                    |

# Game Attribute condition (condition_game_attribute)
Tests against global game attributes. If multiple attributes are tested against, they are combined with logical And.
## Structure
| Name             | Condition name   | Type          | Description                                                                  |
| ---------------- |------------------|---------------| -----------------------------------------------------------------------------|
| elapsed_time_min | elapsed_time_min | u32           | Minimum value of the elapsed game time in game seconds (inclusive).          |
| elapsed_time_max | elapsed_time_max | u32           | Maximum value of the elapsed game time in game seconds (exclusive).          |
| hour_least       | hour_least       | u32           | Minimum value of the hour (0-24). Represents the range (hour_least..24).     |
| difficulty_level | difficulty_level | u32           | Difficulty level of the game.                                                |
|use_difficulty_level|use_difficulty_level| bool      | Is the difficulty level is used in the comparison?                           |
| use_elapsed_time | use_elapsed_time | bool          | Is the elapsed time (min and max) used in the comparison?                    |
| use_hour_least   | use_hour_least   | bool          | Is the hour least value used in the comparison?                              |

# Chat Message Contains condition (condition_chat_message_contains)
Tests if a chat message contains the specified text. The text is a literal string and is *not* a regex. Note: This condition is only true for the instant the chat message is sent, and therefore when used with "Conditions True For" will likely never work.
## Structure
| Name          | Condition name  | Type          | Description                                                                  |
| ------------- |-----------------|---------------| -----------------------------------------------------------------------------|
| text          | contains        | latin_string  | The literal text to be compared against a chat message.                      |

# Effects
TODO

# Selectors (Objects)
TODO

# Areas
TODO