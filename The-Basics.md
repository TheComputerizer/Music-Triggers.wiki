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


### Priority
The priority system dictates which trigger will actually get played when there are multiple currently playable triggers. More information on that can be found [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Priority).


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
		plains,genericday7,1111222,100
		>
```

Lets break this down line by line.

First off, you have the `Format` line. What this means, is that instead of just putting the songname in the `Songs` block, you need some additional parameters like what is shown. In this case, we have `Format: "BiomeResourceName,SongName,(Optional)Priority:[min: -99, max: 2147483647 ],(Optional)Fade Time:[in ticks, default: 0],(Optional)Biome Time[default: 20]"`. `BiomeResourceName` is the resource location name of the biome you wish to apply the song to. This can be obtained easily through the debug info. More information on that can be found here.