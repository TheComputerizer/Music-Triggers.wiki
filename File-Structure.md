All of the files you need for Music Triggers will be located in your main config directory under the folder called `MusicTriggers`. Within that folder you will have an additional folder and 4 files that end in either `.cfg`, `.txt`, or `.toml` depending on whether you are in 1.12.2 or 1.16+.

It should look like this for 1.16+
```
songs
debug.toml
musictriggers.txt
redirect.txt
registration.txt
transitions.txt
```
and this for 1.12.2
```
songs
debugoptions.cfg
musictriggers.cfg
redirect.txt
registry.cfg
titlecards.cfg
```

The folder called `songs` is a resource pack that gets registered from within the config folder and that is where all your songs will go. For those familiar with resource packs, [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Resource-Packs) is more information regarding what you can do with that information.

The file `debug.toml` or `debugoptions.cfg` is a config file with many debug options outlined more in depth [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Debug).

The file `musictriggers.txt` or `musictriggers.cfg` is the main config file for the mod where you will link your songs to in game triggers. See [here](https://github.com/TheComputerizer/Music-Triggers/wiki/The-Basics) to get started

The file `redirect.txt` is initially an empty file. See [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Redirect) to what its function it

The file `registration.txt` or `registry.cfg` is a file with registration options. See [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Registration) for what those do

The file `transitions.txt` or `titlecards.cfg` is how you create title cards and image cards and link them to in game triggers. See [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Title-Cards-and-Image-Cards) to get started on that