WIP

(5.0 specific information)

The page contains a comprehensive list of all triggers, along with a short descriptions of what they are, which versions of the game you can find them in, and all parameters that they can accept. Any parameter with a * after it is required for that trigger to function correctly

The priority system(link soon)

The identifier system(link soon)

## Menu

Versions: `All`

Description: `Plays in the main menu. This cannot be combined with any other trigger`

Parameters: `none`


## Generic

Versions: `All`

Description: `Plays when no other trigger can be played. This cannot be combined with any other trigger` 

Parameters: `fade, delay`
```
fade: The number of ticks it takes the song from the previous trigger to fade out
(Accepts any positive integer value)

delay: The number of ticks of silence after one song ends before the next one from the pool is played
(Accepts any positive integer value)
```


## Difficulty

Versions: `All`

Description: `Plays when the world is on the correct difficulty` 

Parameters: `priority, fade, level*, time, delay, identifier*, is_instantiated, time_switch`
```
priority: The priority number.
(Accepts any integer value at or above -100)

fade: The number of ticks it takes the song from the previous trigger to fade out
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

identifier: A unique string to identify an instance of a trigger
(Accepts any string value)

is_instantiated: If true, the song which uses the instance of the trigger will not be added to the trigger
(Accepts true/false)

time_switch: If true, the time parameter will only be in effect when the trigger is active and playing
(Accepts true/false)
```