This page contains a comprehensive list of all triggers, along with a short descriptions of what they are, which versions of the game you can find them in, and all parameters that they can accept. Any parameter with a * after it is required for that trigger to function correctly

All `resource_name` parameters (with the exception of the one in the gamestage trigger) can be lists separated by `;`. Elements on the list will be treated as a logical OR, meaning the parameter would pass when anything on the list can trigger it.

[The Identifier System](https://github.com/TheComputerizer/Music-Triggers/wiki/Identifier-System)

## Menu

Versions: `All`

Description: `Plays in the main menu. This cannot be combined with any other trigger`

Parameters: `none`


## Generic

Versions: `All`

Description: `Plays when no other trigger can be played. This cannot be combined with any other trigger` 

Parameters: `fade_in, fade_out, delay`
```
fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)
```


## Difficulty

Versions: `All`

Description: `Plays when the world is on the correct difficulty` 

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The difficulty level
0 = peaceful
1 = easy
2 = normal
3 = hard
4 = hardcore

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Time

Versions: `All`

Description: `Plays when the time of day is in the specified range` 

Parameters: `priority, fade_in, fade_out, time, delay, operator, start*, identifier*, phase, end, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

start: When the trigger should activate. Note that the string values automatically set the end to the correct place.
(Accepts day, night, sunset, sunrise, or any number 0-24)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

phase: moon phase
0 = any phase
1 - full moon
2 - waning gibbous
3 - third quarter
4 - waning crescent
5 - new moon
6 - waxing crescent
7 - first quarter
8 - waxing gibbous

end: When the trigger should stop being active.
(Accepts any number 0-24)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Light

Versions: `All`

Description: `Plays when the light level is under the specified amount` 

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, sky_light, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The light level to check for
(Accepts any integer value between 1-15)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

skylight: If false, the trigger will not take skylight into account
(Accepts true/false)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Height

Versions: `All`

Description: `Plays when the player is under the specified y level and there is no sky above` 

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, is_underground, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The y level to check for
(Accepts any integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_underground: If false, the trigger will check if the player is above the specified y level and the sky restriction is removed
(Accepts true/false)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Raining

Versions: `All`

Description: `Plays when it is raining` 

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Storming

Versions: `All`

Description: `Plays when it is thundering` 

Parameters: `priority, fade_in, fade_out time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Snowing

Versions: `All`

Description: `Plays when it is snowing at the player's position` 

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## LowHP

Versions: `All`

Description: `Plays when the player's health falls below the specified percentage` 

Parameters: `priority, fade_in, fade_out, level, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The percentage of health to check for
(Accepts any integer value between 0-100)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Dead

Versions: `All`

Description: `Plays when the player is dead` 

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Creative

Versions: `All`

Description: `Plays when the player's gamemode is set to creative` 

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Spectator

Versions: `All`

Description: `Plays when the player's gamemode is set to spectator`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Riding

Versions: `All`

Description: `Plays when the player is riding an entity. Allows particular mobs to be specified`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name or id of the mob that should be ridden. Do not include this if you want the trigger to work with any mob.
(Accepts any string value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Pet

Versions: `All`

Description: `Plays when there is a player owned entity within 16 blocks of the player's position`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Underwater

Versions: `All`

Description: `Plays when the player is underwater`

Parameters: `priority, fade_in, fade_out, time, delay, start, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

start: The number of ticks the player has to be underwater for the trigger to activate
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Elytra

Versions: `All`

Description: `Plays when the player is flying on an elytra`

Parameters: `priority, fade_in, fade_out, time, delay, operator, start, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

start: The number of ticks the player needs to be flying for before the trigger can activate
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Fishing

Versions: `All`

Description: `Plays when the player is fishing`

Parameters: `priority, fade_in, fade_out, time, delay, operator, start, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

start: The number of ticks the player needs to be fishing for before the trigger can activate
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Drowning

Versions: `All`

Description: `Plays when the player's air is below the threshold`

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

level: The amount of air the player needs to be under
(Accepts any integer value between 1-300)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Home

Versions: `All`

Description: `Plays when the player is within the specified range of their respawn location`

Parameters: `priority, fade_in, fade_out, time, delay, operator, detection_range, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

detection_range: The max distance from the respawn position that the trigger will be active for. The default value is 16
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Dimension

Versions: `All`

Description: `Plays when the player is in the correct dimension`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The id of the dimension. This can be regexed in 1.16+ where dimension ids are strings.
(Accepts any integer value for 1.12.2 or any string value for 1.16+)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Biome

Versions: `All`

Description: `Plays when the player is in the correct biome`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name, identifier*, biome_category, rain_type, biome_temperature, biome_cold, biome_rainfall, biome_rainfall_higher, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The id of the biome. This can be regexed.
(Accepts any string value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

biome_category: The category that the biome must belong to.
(Below are the category names from the 1.18 source code)
"none"
"taiga"
"extreme_hills"
"jungle"
"mesa"
"plains"
"savanna"
"icy"
"the_end"
"beach"
"forest"
"ocean"
"desert"
"river"
"swamp"
"mushroom"
"nether"
"underground"
"mountain"

rain_type: The type of precipitation the biome provides
(Accepts none, rain, or snow)

biome_temperature: The temperature of the biome must be greater than or equal to this value
(Accepts any float value)

biome_cold: If this is true, biome_temperature will check if the temperature is less than or equal to value set
(Accepts true/false)

biome_rainfall: The downfall of the biome must be greater than this value
(Accepts any float value)

biome_rainfall_higher: If this is false, biome_rainfall will check if the downfall of the biome is less than the value set
(Accepts true/false)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```
*Only one of `resource_name`, `biome_category`, `rain_type`, `biome_temperature`, or `biome_rainfall` needs to be set. The ones that are not set will automatically pass.


## Structure

Versions: `All`

Description: `Plays when the player is in the bounding box of the correct structure`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The id of the structure.
(Accepts any string value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Mob

Versions: `All`

Description: `Plays when there are enough mobs in range that meet the parameters set. This trigger can also be used for bosses and hordes`

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, resource_name*, identifier*, detection range, mob_targetting, horde_targetting_percentage, health, horde_health_percentage, victory, victory_id, infernal, victory_timeout, mob_nbt, mob_champion, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The number of number that need to meet the set parameters for the trigger to activate
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name or id of the mob.
(Accepts any string value)
Special Case: If resource_name is set to MOB it will be count any hostile mob.
     If this is a list, the first element must be MOB and any others listed will be blacklisted from activating the trigger
Special Case #2: If resource_name is set to BOSS the trigger will check if there is a boss bar visible on the screen.
     Only the health, horde_health_percentage, victory, and victory_id parameters will be checked for mobs in this case.
     If this is a list, the first element must be BOSS and any others listed will be treated the same as any other resource_name list

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

detection_range: The range in which to check for mobs. The default is 16.
(Accepts any positive integer value)

mob_targetting: If true, the mob must be targeting the player.
(Accepts true/false)

horde_targetting_percentage: The percentage of the level set of mobs that need to be targeting the player for the trigger to activate
(Accepts any integer value between 0-100)

health: The health percentage of the mob must be at or below the value set
(Accepts any integer value between 0-100)

horde_health_percentage: The percentage of the level set of mobs that need to have the correct health percentage for the trigger to activate
(Accepts any integer value between 0-100)

victory: If true, when the mobs that activated this are killed, the victory trigger will be activated.
(Accepts true/false)

victory_id: The ID of the victory trigger to activate.
(Accepts any integer value)

infernal: REQUIRES THE MOD INFERNAL MOBS TO BE INSTALLED. The mob must have an infernal name matching the one set 
(Accepts any string value)

victory_timeout: The number of ticks after the trigger is no longer activate to check if the mobs that triggered it were killed.
(Accepts any positive integer value)

mob_nbt: The nbt data of the mob must contain the set key
(Accepts any string value)

mob_champion: REQUIRES THE MOD CHAMPIONS TO BE INSTALLED. The mob must have a champion name matching the one set
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Victory

Versions: `All`

Description: `Plays after a mob or pvp trigger after all opponents have been killed`

Parameters: `priority, fade_in, fade_out, time*, delay, operator, identifier*, victory_id*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

victory_id: The integer id of the trigger.
(Accepts any integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Gui

Versions: `All`

Description: `Plays when the correct gui screen is active`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name of the gui to activate the trigger. This can be regexed.
(Accepts any String value)
Special Case: If resource_name is set to CREDITS, it will play during the credits after you beat the ender dragon.

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Effect

Versions: `All`

Description: `Plays when the player has the correct effect active`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name of the effect to activate the trigger. This can be regexed.
(Accepts any String value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Zones

Versions: `All`

Description: `Plays when the player is within the bounds of the set coordinates`

Parameters: `priority, fade_in, fade_out, time, delay, operator, zone*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

zone: The coordinate bounds the player must be in for the trigger to be active.
The zone parameter should be formatted as follows within the config file, where 0 can be replaced by your desired coordinates. Alternatively, just use the in game gui to set it.
[song.trigger.zone]
     x_min = "0"
     y_min = "0"
     z_min = "0"
     x_max = "0"
     y_max = "0"
     z_max = "0"

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## PVP

Versions: `All`

Description: `Plays when the player is fighting with another player`

Parameters: `priority, fade_in, fade_out, time, delay, operator, identifier*, victory_id, victory_timeout, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

victory_id: The ID of the victory trigger to activate.
(Accepts any integer value)

victory_timeout: The number of ticks after the trigger is no longer activate to check if the player that triggered it was killed.
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Advancement

Versions: `All`

Description: `Plays when the player gets an advancement. Can be set to specific advancements`

Parameters: `priority, fade_in, fade_out, time*, delay, advancement, operator, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

advancement: The name of the the advancement required to activate the trigger. This can be regexed. Leave blank for it to activate for any advancement
(Accepts any string value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Statistic

Versions: `All`

Description: `Plays when the specified stat is higher than the specified level`

Parameters: `priority, level*, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

level: The number that the stat must be above
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name of the desired stat. Can be regexed
(Accepts any String value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```


## Raid

Versions: `1.16+`

Description: `Plays when during a raid`

Parameters: `priority, fade_in, fade_out, level, time, delay, operator, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

level: The wave of the raid that must be reached before the trigger gets activated
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Gamestage

Requires: [Gamestages](https://www.curseforge.com/minecraft/mc-mods/game-stages)

Versions: `1.12.2, 1.16.5`

Description: `Plays when a gamestage is active`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, whitelist, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name of the stage that must be active for the trigger to activate
(Accepts any string value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

whitelist: If false, the stage defined must not be active
(Accepts true/false)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Bloodmoon

Requires: [Bloodmoon](https://www.curseforge.com/minecraft/mc-mods/bloodmoon), [Nyx](https://www.curseforge.com/minecraft/mc-mods/nyx), or [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials)

Versions: `1.12.2, 1.16.5, 1.18.1(forge)`

Description: `Plays during a bloodmoon`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Harvestmoon

Requires: [Nyx](https://www.curseforge.com/minecraft/mc-mods/nyx) or [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials)

Versions: `1.12.2, 1.16.5, 1.18.1(forge)`

Description: `Plays during a harvestmoon`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Fallingstars

Requires: [Nyx](https://www.curseforge.com/minecraft/mc-mods/nyx)

Versions: `1.12.2`

Description: `Plays when stars are falling more frequently`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Bluemoon

Requires: [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials)

Versions: `1.16.5, 1.18.1(forge)`

Description: `Plays during a bluemoon`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Moon

Requires: [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials)

Versions: `1.16.5, 1.18.1(forge)`

Description: `Plays during a custom moon`

Parameters: `priority, fade_in, fade_out, time, delay, operator, resource_name*, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

resource_name: The name of the moon that must be active for the trigger to activate
(Accepts any string value)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Rainintensity

Requires: [Dynamic Surroundings](https://www.curseforge.com/minecraft/mc-mods/dynamic-surroundings)

Versions: `1.12.2, 1.16.5`

Description: `Plays during a rain intensity is above a certain point`

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The intensity of the rain must be greater than this value for the trigger to be active
(Accepts any integer value between 0-100)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Season

Requires: [Serene Seasons](https://www.curseforge.com/minecraft/mc-mods/serene-seasons)

Versions: `1.12.2, 1.16.5, 1.18.1(forge)`

Description: `Plays during a certain season`

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The current season that needs to be active
0 = Spring
1 = Summer
2 = Autumn
3 = Winter

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Tornado

Requires: [Weather, Storms & Tornadoes](https://www.curseforge.com/minecraft/mc-mods/weather-storms-tornadoes)

Versions: `1.12.2`

Description: `Plays during a tornado`

Parameters: `priority, fade_in, fade_out, level*, time, delay, operator, identifier*, detection_range*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

level: The intensity level the tornado must be at or above
(Accepts any integer value between 1-5)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

detection_range: The block range that the tornado must be within for the trigger to activate
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Hurricane

Requires: [Weather, Storms & Tornadoes](https://www.curseforge.com/minecraft/mc-mods/weather-storms-tornadoes)

Versions: `1.12.2`

Description: `Plays during a hurricane`

Parameters: `priority, fade_in, fade_out, time, delay, operator, detection_range*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

detection_range: The block range that the hurricane must be within for the trigger to activate
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Sandstorm

Requires: [Weather, Storms & Tornadoes](https://www.curseforge.com/minecraft/mc-mods/weather-storms-tornadoes)

Versions: `1.12.2`

Description: `Plays during a sandstorm`

Parameters: `priority, fade_in, fade_out, time, delay, operator, detection_range*, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

detection_range: The block range that the sandstorm must be within for the trigger to activate
(Accepts any positive integer value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Acidrain

Requires: [Better Weather](https://www.curseforge.com/minecraft/mc-mods/better-weather)

Versions: `1.16.5`

Description: `Plays during acid rain`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Blizzard

Requires: [Better Weather](https://www.curseforge.com/minecraft/mc-mods/better-weather)

Versions: `1.16.5`

Description: `Plays during a blizzard`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Cloudy

Requires: [Better Weather](https://www.curseforge.com/minecraft/mc-mods/better-weather)

Versions: `1.16.5`

Description: `Plays when it is cloudy`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```

## Lightrain

Requires: [Better Weather](https://www.curseforge.com/minecraft/mc-mods/better-weather)

Versions: `1.16.5`

Description: `Plays during a light rain`

Parameters: `priority, fade_in, fade_out, time, delay, operator, is_instantiated, time_switch, remove_inactive_playable`
```
priority: The priority number.
(Accepts any integer value)

fade_in: The number of ticks it takes the trigger to fade in
(Accepts any positive integer value)

fade_out: The number of ticks it takes the trigger to fade out when it is no longer active
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)

time: The number of ticks the trigger will still be allowed to play after it is not active anymore
(Accepts any positive integer value)

operator: A logical operator to determine how the trigger should get checked
(Accepts and/not/instantiated)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)

remove_inactive_playable: If true, this trigger will get removed from the trigger mappings if it is playable but inactive
(Accepts true/false)
```