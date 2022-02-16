### Song Files
All song files go in the songs folder (from the [File Structure](https://github.com/TheComputerizer/Music-Triggers/wiki/File-Structure) page) under `songs/assets/musictriggers/sounds/music`

These songs _must_ be proper ogg files and cannot simply be renamed from other formats. An improperly converted file will _not_ play and might make it sound like all of your in game sounds are getting cut off! Using Audactiy or some other type of ffmpeg conversion will almost guarantee a proper conversion for your files.


### Linking Songs to triggers
The most basic way to get a song to play in game is to find a trigger that does not require special parameters and put it under the songs for that trigger. For example, if you have 3 song files in the proper location like
```
song1.ogg
song2.ogg
song3.ogg
```
you can add them to a trigger like so
```
Songs=<
song1
song2
song3
>
```


### Special Triggers
Certain songs have extra information and examples above their song blocks. These are special triggers that require additional parameters to function properly. For example, if you look at the biome trigger within the config, you are greeted with this large block of text
```
Biome
		Priority [min: -99, max: 2147483647 default: 1160]
		Priority Value=1160

		Songs Per Biome [Format: "BiomeResourceName,SongName,(Optional)Priority:[min: -99, max: 2147483647 ],(Optional)Fade Time:[in ticks, default: 0],(Optional)Biome Time[default: 20]"]
		Note: You only have to set the priority per biome name for 1 song
		Example: minecraft:swampland,(songname),11111
		Additional Note: You can also specify multiple biomes at once through regexing! You can use this feature for both mod ids and biome names
		Example 2: minecraft,(songname),11111 (all minecraft biomes will have (songname))
		Example 3: forest,(songname),11111 (all biomes with "forest" in the name will have (songname))
		Final Note: The biome time will allow the trigger to persist after leaving the specified biome for that amount of time
		Full Scale Example: swamp,(songname),11111,50,30
		Songs=<
		>
```

Lets break this down line by line.

First off, you have the `Format` line. What this means, is that instead of just putting the songname in the `Songs` block, you need some additional parameters like what is shown. In this case, we have `Format: "BiomeResourceName,SongName,(Optional)Priority:[min: -99, max: 2147483647 ],(Optional)Fade Time:[in ticks, default: 0],(Optional)Biome Time[default: 20]"`. `BiomeResourceName` is the resource location name of the biome you wish to apply the song to. This can be obtained easily through the debug info. More information on that can be found [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Debug). `(songname)` is the name of your song. In the case of the 3 songs mentioned above, lets use `song2.ogg`. This means that our songname is just `song2`. `Priority` is a priority integer. `Fade` is a fade integer. `Biome Time` is another integer, explained further in the final note below. Note that anything denoted with `(Optional)` in the Format line does _not_ need to be included

Given the songname of `song2`, a very basic working example of a song you want to play in the forest would be `minecraft:forest,song2`

The next line is a `Note` that mentions the priority. To further explain this, each separate biome you specify counts as a separate trigger internally within the code. The `Note` is saying that when you are adding 2 or more songs to the same biome(trigger), you only need to specify the priority for that on one of those lines and it will be applied. If 2 separate priorities are specified for the same biome/trigger, it will take the latest/lowest down.

Next, we have an `Example` line that adds on a priority in addition to the biome name and song name. Please note that all the `Example` lines are just examples and not the only way you can configure it. You do not have to match the priorty number of `11111` or include it at all

The `Additional Note` line mentions regexing. What this means is that instead of specifying the entire resource location of `minecraft:forest`, you can just put `forest` and any biome with the word `forest` in it will be included and applied.

The next 2 `Example` lines go more in to depth with actual examples using both the regexing and the optional priority parameter.

The `Final Note` explains what the biome time is, and if you are confused by the wording, it is the number of ticks in which the trigger for that biome will still be active after leaving the biome. This is useful if you are travelling along the edge of a biome which may cause you to switch in between biomes often causing the music to switch as well.

The `Full Scale Example` is an example that takes everything explained into account and shows you how to use everything together.


### Trigger List
See [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers) for a comprehensive list of triggers and how they get activated.


### Intermediate Features

[Priority](https://github.com/TheComputerizer/Music-Triggers/wiki/Priority)

[Fade](https://github.com/TheComputerizer/Music-Triggers/wiki/Fade)

[Trigger Combinations](https://github.com/TheComputerizer/Music-Triggers/wiki/Combining-Multiple-Triggers)

### Advanced Features

[Transitions](https://github.com/TheComputerizer/Music-Triggers/wiki/Title-Cards-&-Image-Cards)

[Redirect](https://github.com/TheComputerizer/Music-Triggers/wiki/Title-Cards-&-Image-Cards)

[Pitch & Music Linking](https://github.com/TheComputerizer/Music-Triggers/wiki/Pitch-&-Music-Linking)