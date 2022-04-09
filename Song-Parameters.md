## Parameters

There are a few song-specific parameters you can set that will only be applied to the current song, rather than the entire trigger. These parameters are `pitch`, `volume`, `chance`, `play_once`, and `must_finish`

```
pitch: Can be used to change the pitch of the song
(Accepts any decimal value between 0.5 and 1.5)

volume: Can be used to change the volume of the song
(Accepts any decimal value between 0 and 1)

chance: A weighted chance value for the song to play within the song pool for a trigger. Default: 100
Note that even if you change the chance for a song to play, the mod will still never play the same song twice in a row for the same trigger
(Accepts any positive integer value)

play_once: Allows for specifying various different levels of having the song only play once
1 = The song can only play once within a trigger until the trigger gets changed, but resets when there are no more songs to play
2 = The song can only play once within a trigger until the trigger gets changed. Does not get reset if there are no more songs to play
3 = A song can only play once before it gets erased from the trigger mapping. Does not erase the song from the config file or GUI

must_finish: The song must finish playing before the trigger is able to change
(Accepts true/false)
```

## Toml Formatting

The parameters can be set for a song like so:
```
[song1]
    pitch = "0.75"
    volume = "0.95"
    chance = "200"
    play_once = "1"
    [song1.trigger]
        ...
```
Note that you do not have to use all the parameters as is the case with normal trigger based parameters. You can pick and choose which ones you want to use.

## The Advanced Functionality of play_once

If you have read through the [triggers](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers) page, you may be wondering what the use case for `is_instantiated` or the `instantiated` operator would be in relation to the rest of the config file, so let me throw some theoretical use cases at you. 

First off, since trigger parameters are defined by the first instance of a trigger within the config file, if the song that is assigned to has `play_once = "3"` and gets played. That means the first instance is no longer the first instance. This means that in this specific case, you would be able to reassign the trigger parameters based on what you have to the second instance of the trigger. Of course you can chain this as many times as you want to keep changing parameters as songs play, but keep in mind there is no absolute guarantee that the song for the first instance will always play first in the trigger

Second, the trigger parameter `is_instantiated` means that the trigger you set has to be both _instantiated_ and _active_ for the song to be able to play. Instantiated in terms of the config means that there has to be at least 1 song defining the trigger above where `is_instantiated` is called because a trigger cannot activate if there are no songs attached to it. The `instantiated` operator works similarly, but the trigger does _not_ have to be active, it just has to exist somewhere above in the config file. To give an example of this in practice, it could be used to play different overworld music after the Ender Dragon has been defeated.