## The TOML format

The new format can be a little bit confusing, so let me explain how it works.

First off, if you are used to the old format from 4.1 and earlier, just forget about it. The new config introduces _song blocks_. The basic format follows the pattern of song -> information & triggers -> trigger information. But what does that mean? Let's say we have a song called `song1.ogg` and we want to assign it to the "menu" trigger. Here is how that would look in the new format
```
[song1]
    [song1.trigger]
        name = "menu"
```
A few things you might notice right away, like the song name being first, or the actual name of the trigger coming after the line `song1.trigger`.

Now what if we _really_ like song1 and we want to reuse it for multiple triggers? Well that would look something like this
```
[[song1]]
    [song1.trigger]
        name = "menu"

[[song1]]
    [song1.trigger]
        name = "generic"
```
Notice the double brackets. These are needed when you specify a table with the same name twice. In this case, the table is a song block, so every instance of `song1` would have those double brackets. Also note that the number of brackets does not keep increasing with the amount of times used. Single brackets are for single use and double brackets are for multiple usages.

## Parameters and Trigger Combinations

**ALL PARAMETER VALUES ARE READ IN AS STRINGS AND MUST BE SURROUNDED BY "QUOTATION MARKS"**

One big difference with the new TOML format is that there is no need to use a redirect file when combining multiple triggers together. Let's say we want to combine a day `time` trigger with an overworld `dimension` trigger, because it would be weird if there was daytime music playing in the nether or the end. Take a look at this example
```
[song1]
    [[song1.trigger]]
        name = "time"
        priority = "2"
        start = "day"
        identifier = "daytime"
    [[song1.trigger]]
        name = "dimension"
        priority = "1"
        resource_name = "overworld"
        identifier = "overworld"
```
There is quite a bit to take in here. First, notice the double brackets. Once again, these are used whenever the same table is reused within a block. If I were to specify another `song1` block with a different trigger, I would _not_ need those double brackets. Next, as you can see, each trigger has 4 parameters that are getting set. There is first the `name`, which is the name of the trigger and required for every trigger. Next up is the `priority`. Priority is a strictly numerical value in which if there are multiple triggers which can play at once, the one with the highest number priority will always get played if there are any available songs for it to play. The next line is different for each of the triggers. The time trigger has `start`, and the dimension trigger has `resource_name`. This is due to the fact that each trigger has a different set of parameters which it can take on, and that you do not have to define every possible parameter for a trigger for it to work. You should only use the ones you need. Finally, there is the `identifier` parameter. This is a unique parameter that you can learn more about [here](https://github.com/TheComputerizer/Music-Triggers/wiki/Identifier-System).

[Here](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers) is a list of every single trigger and the parameters each can take on

Note that if you add more than 1 song to a trigger, only the first song block that contains the trigger can set the parameters for that trigger. In the case of the config, the "first" song block means the one highest up that appears first within the file as you are scrolling down. Also regarding adding multiple songs to the same trigger. Here is what that would look like
```
[song1]
    [song1.trigger]
        name = "generic"
        fade_in = "200"
        fade_out = "100"

[song2]
    [song2.trigger]
        name = "generic"
```
In this case, the generic trigger will fade in for 200 ticks when it gets activated, fade out for 100 ticks when it is no longer active, and be able to play both `song1` and `song2` when active

## Advanced Functionality

There is a lot more this mod has to offer than simply playing songs based on triggers. It also provides advanced functionality for manipulating the music as you please. Here are some important points to go over:

* [Song Parameters](https://github.com/TheComputerizer/Music-Triggers/wiki/Song-Parameters)
* [Universal Parameters](https://github.com/TheComputerizer/Music-Triggers/wiki/Universal-Parameters)
* [Music Linking](https://github.com/TheComputerizer/Music-Triggers/wiki/Music-Linking)
* [Music Discs](https://github.com/TheComputerizer/Music-Triggers/wiki/Music-Discs)
* [Loop Points](https://github.com/TheComputerizer/Music-Triggers/wiki/Loop-Points)
* [A Complex Example](https://github.com/TheComputerizer/Music-Triggers/wiki/A-Complex-Example)
* [In-Game GUI](https://github.com/TheComputerizer/Music-Triggers/wiki/The-GUI)

## Issues & Support

If you have an issue or are confused about something, don't hesitate to let me know! You can do so by [submitting an issue](https://github.com/TheComputerizer/Music-Triggers/issues) if you notice something not working correctly, or joining the [Discord server](https://discord.gg/FZHXFYp8fc) as I am very active there. Even if I am not online, there will almost certainly be someone willing to help you out in setting things up