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
| seconds_true       | u32                       | How many seconds have the conditions been true for?                          |
| id                 | u32                       | Unique id of this trigger.                                                   |
| conditions         | array\<condition_binding\>| List of links to conditions.                                                 |
| effects            | array\<effect_binding\>   | List of links to effects.                                                    |

# Chaining
When a chain of conditions such as ```AlwaysTrue And NOT(AlwaysTrue) Or AlwaysTrue``` is evaluated, its is represented in the C language as (true & !true) | true.
All elements connected with And are grouped together, then the groups are separated with Or, and finally End signals the end of the chain.
## Chain Types (chain_type)
A u32 representing the following enumeration:
## Enumeration
| Name          | Id            | Description                                                                                                                                  |
| ------------- |---------------| -------------------------------------------------------------------------------------------------------------------------------------------- |
| End           | 0             | Highest priority - terminates the chain.                                                                                                     |
| And           | 1             | Second priority - Conditions are grouped and results of evaluation is combined with bitwise AND. For effects, evaluates them in order.       |
| Or            | 2             | Last priority - results of evaluating groups is combined with bitwise OR. For effects, selects one group of effects to be evaluated randomly.|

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
A player selector is an enumeration to select players.
## Enumeration
| Name          | Id            | Description                                                                  |
| ------------- |---------------| -----------------------------------------------------------------------------|
|               | 0             |                                                                              |
|               | 1             |                                                                              |
|               | 2             |                                                                              |
|               | 3             |                                                                              |
|               | 4             |                                                                              |
|               | 5             |                                                                              |
|               | 6             |                                                                              |
| One player    | 6+player_id   | Selects a single player, with a non-zero player id.                          |

# Compare modes (compare_mode)
A compare mode specifies how two values will be compared.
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
This enumeration represents a player attribute.
## Enumeration
| Name              | Id *unverified*| Description                                                                  |
| ----------------- |---------------| -----------------------------------------------------------------------------|
| any_resource      | 0             | Any resource: Expands to a comparison with all resources, combines with bitwise Or.
| all_resources     | 1             | All resources: Expands to a comparison with all resources, combines with bitwise And.
| stone             | 2             | The amount of stone the player has.                                          |
| gold              | 3             | The amount of gold the player has.                                           |
| wood              | 4             | The amount of wood the player has.                                           |
| food              | 5             | The amount of food the player has.                                           |
| iron              | 6             | The amount of iron the player has.                                           |
| current_population| 7             | The current amount of 'population' the player has.                           |
| pop_cap           | 8             | The maximum amount of 'population' the player may have at a time.            |
| unit_count        | 9             | The actual amount of units the player has.                                   |
| difficulty_level  | 10            | *Unknown*                                                                    |
| variable_0        | 11            | User controlled variable: Not used outside of triggers.                      |
| variable_1        | 12            | User controlled variable: Not used outside of triggers.                      |
| variable_2        | 13            | User controlled variable: Not used outside of triggers.                      |
| variable_3        | 14            | User controlled variable: Not used outside of triggers.                      |
| variable_4        | 15            | User controlled variable: Not used outside of triggers.                      |
| variable_5        | 16            | User controlled variable: Not used outside of triggers.                      |
| variable_6        | 17            | User controlled variable: Not used outside of triggers.                      |
| variable_7        | 18            | User controlled variable: Not used outside of triggers.                      |
| variable_8        | 19            | User controlled variable: Not used outside of triggers.                      |
| variable_9        | 20            | User controlled variable: Not used outside of triggers.                      |
| food_sent         | 21            | Food sent by this player via tribute.                                        |
| food_recieved     | 22            | Food recieved by this player via tribute.                                    |
| wood_sent         | 23            | Wood sent by this player via tribute.                                        |
| wood_recieved     | 24            | Wood recieved by this player via tribute.                                    |
| stone_sent        | 25            | Stone sent by this player via tribute.                                       |
| stone_recieved    | 26            | Stone recieved by this player via tribute.                                   |
| gold_sent         | 27            | Gold sent by this player via tribute.                                        |
| gold_recieved     | 28            | Gold recieved by this player via tribute.                                    |
| iron_sent         | 29            | Iron sent by this player via tribute.                                        |
| iron_recieved     | 30            | Iron recieved by this player via tribute.                                    |
| buildings_lost    | 31            | Buildings lost by this player.                                               |
| buildings_razed   | 32            | Amount of enemy buildings this player has destroyed.                         |
| units_killed      | 33            | Amount of enemy units this player has killed.                                |
| units_lost        | 34            | Units lost by this player.                                                   |
| conversions       | 35            | Amount of units this player has converted.                                   |
| calamities        | 36            |                                                                              |
| food (duplicate?) | 37            | *Apparent duplicate of food*                                                 |
| wood (duplicate?) | 38            | *Apparent duplicate of wood*                                                 |
| gold (duplicate?) | 39            | *Apparent duplicate of gold*                                                 |
| stone (duplicate?)| 40            | *Apparent duplicate of stone*                                                |
| iron (duplicate?) | 41            | *Apparent duplicate of iron*                                                 |
| epoch_reached     | 42            | The current epoch of the player.                                             |
| army_size         | 43            |                                                                              |
| citizen_count     | 44            |                                                                              |
| hero_count        | 45            |                                                                              |
| wonder_count      | 46            |                                                                              |
| tribute_sent      | 47            | Total resources sent by this player via tribute.                             |
| tribute_recieved  | 48            | Total resources recieved by this playre via tribute.                         |
| research_count    | 49            |                                                                              |
| hot_keys          | 50            | Hot keys this player has used.                                               |
| mouse_clicks      | 51            |                                                                              |
| stat_unused_0     | 52            | Unused statistic.                                                            |
| stat_unused_1     | 53            | Unused statistic.                                                            |
| tiles_explored    | 54            | Amount of tiles this player has explored.                                    |
| stat_unused_2     | 55            | Unused statistic.                                                            |
| stat_unused_3     | 56            | Unused statistic.                                                            |
| stat_unused_4     | 57            | Unused statistic.                                                            |
| stat_unused_5     | 58            | Unused statistic.                                                            |
| stat_unused_6     | 59            | Unused statistic.                                                            |
| stat_unused_7     | 60            | Unused statistic.                                                            |