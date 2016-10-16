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
| Name          | Id            | Expression   |                                                                     |
| ------------- |---------------| ------------ |-------------------------------------------------------------------- |
| Less          | 0             | ```a < b```  |                                                                     |
| LessOrEqual   | 1             | ```a <= b``` |                                                                     |
| Equal         | 2             | ```a == b``` |                                                                     |
| GreaterOrEqual| 3             | ```a >= b``` |                                                                     |
| Greater       | 4             | ```a > b```  |                                                                     |

# Condition (condition)
| Name              | Type          | Description                                                                  |
| ----------------- |---------------| -----------------------------------------------------------------------------|
| name              | latin_string  | Name of the condition.                                                       |
| desc              | latin_string  | Description of the condition.                                                |
| contains          | latin_string  | String to be compared against chat messages.                                 |
| type              | u32           | Enumeration representing the type of the condition.                          |
| exists_id         | u32           | Id of a selector, used for the "selector exists" condition type.             |
| player            |player_selector| Selector for players.                                                        |
| attribute_id      | player_attrib |                                                                              |
| compare_mode      | compare_mode  |                                                                              |
| amount            |               |                                                                              |
| other_player      |               |                                                                              |
| other_attribute_id|               |                                                                              |
| technology        |               |                                                                              |
| trigger_id        |               |                                                                              |
| trigger_on        |               |                                                                              |
| trigger_fired     |               |                                                                              |
| use_other_player  |               |                                                                              |
| elapsed_time_min  |               |                                                                              |
| elapsed_time_max  |               |                                                                              |
| hour_least        |               |                                                                              |
| use_difficulty    |               |                                                                              |
| use_elapsed_time  |               |                                                                              |
| use_hour_least    |               |                                                                              |
| difficulty_level  |               |                                                                              |
| enemies           |               |                                                                              |
| unknown_0         |               |                                                                              |
| unknown_1         |               |                                                                              |
| unknown_2         |               |                                                                              |
| id                |               |                                                                              |