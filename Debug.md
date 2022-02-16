# Debug Config
Within this file, you will see 5 options.
```
ShowDebugInfo
ShowJustCurSong
SilenceIsBad
enableRedirect
blockedmods
```

`ShowDebugInfo` is a boolean. When true, this will print out useful lines of debug information to the top left of your screen including the `currently playing song`, the `current list of playable events`, the `current list of blocked mod ids` (more information below), the `current biome` that the player is in, the `current dimension` that the player is in, the `current structure` that the structure that the player is in, the `total light` at the player's location, the `block light` at the player's location, the `current gui name`, and the `mob name` from the closest attackable mob that the player is pointing to. This information can be used for any trigger which may need the biome/dimension/structure/mob/etc name or resource location.

`ShowJustCurSong` is a boolean. When true and given that `ShowDebugInfo` is also true, the debug info will _only_ show the name of the current playing song and not any of the other usual information.

`SilenceIsBad` is a boolean. Normally, this mod silences all non record music from the mods of the blocked mod ids. Vanilla music is silenced by edfault. This option will allow vanilla and blocked music to be able to play when there is no active music playing from Music Triggers.

`enableRedirect` is a boolean. This is depreciated and does not do anything at the moment.

`blockedmods` is an array of mod ids. Any mod with its mod id specified here will have its music silenced by default. This is useful when you want to override the music of a custom dimension. An example of a mod id is `twilightforest`