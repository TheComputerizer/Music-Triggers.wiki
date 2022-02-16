Sometimes, you may want to be able to have a song only play while 2 or more triggers are active at the same time. To accomplish this, you must put the desired song in _both_ triggers with an `@` in the beginning. Given our 3 song examples from [The Basics](https://github.com/TheComputerizer/Music-Triggers/wiki/The-Basics), if we want `song3.ogg` to play in the forest only during the day, we can add it to the day trigger like
```
Songs=<
@song3
>
```
and the biome trigger like
```
Songs=<
minecraft:forest,@song3
>
```
Note that this is a very basic example, and you are free to add priority, fade, and time parameters to teh biome trigger after the song name if you so choose.