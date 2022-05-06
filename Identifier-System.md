The identifier system is a new system used with the new config format. This is a special parameter that is required for triggers that can have multiple different instances. You can check if a trigger needs an identifier over on the [triggers](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers) page.

The parameter is a way of defining "sub triggers" within a single trigger. Essentially, for any trigger that requires an identifier, the trigger will be built as `triggername-identifier` for every instance set. As an example, say you have 2 songs, `song1.ogg` and song2.ogg`. Let's say you want song1 to play during the daytime and song2 to play during the nighttime. However, the day, night, sunset, and sunrise triggers all got combined into a single "time" trigger for 5.0, so you would need multiple different time triggers for this to work. You can do something like this:
```
[song1]
    [song1.trigger]
        name = "time"
        priority = "1"
        start = "day"
        identifier = "daytime"

[song2]
    [song2.trigger]
        name = "time"
        priority = "2"
        start = "night"
        identifier = "n"
```
As you can see, the same trigger was defined twice with 2 different identifiers. This sets them apart as _2 different instances_ of the time trigger and can therefore be used and referred to separately. If you have another song, say `song3.ogg` that you wanted to add to the pool of songs for your night trigger (which would be referred to as "time-n" in this case) you could add it simply like this:
```
[song1]
    [song1.trigger]
        name = "time"
        priority = "1"
        start = "day"
        identifier = "daytime"

[song2]
    [song2.trigger]
        name = "time"
        priority = "2"
        start = "night"
        identifier = "n"

[song3]
    [song3.trigger]
        name = "time"
        identifier = "n"
```

As noted in [the basics](https://github.com/TheComputerizer/Music-Triggers/wiki/The-Basics), all parameters get inherited from the first instance of a trigger. That is, since "time-n" was already defined higher up in the file, we do not need to and in fact should not redefine the parameters within song3. Parameters set from the first instance cannot be overwritten, even if they were not specifically set!

Just remember that if you are confused when trying to reference a trigger-identifier elsewhere, you can always use the debug info to check the names of your playable triggers!