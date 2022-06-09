The phrase "music linking" in this case means that you have 2 or more songs playing for 2 or more different events and it will switch between them keeping the place in all of the songs. Essentially, all of the linked songs are actually playing at once, but you will only be able to hear the one you want to. For example, you can do something like making a day song, and then having that day song get slightly lower pitch when you go underground, or if you have a boss with multiple phases, you can use music linking to seamlessly transition between them.

First off when using music linking, you must specify the default trigger, or in the case of trigger combinations, all of the default triggers. In this case, default just means the base trigger(s) that are needed for the song block to play, next you can specify some extra parameters for the base song and then the linking blocks afterwards. Here is a short example of music linking in use
```
[song1]
    [song1.trigger]
        name = "creative"
        priority = "2"

[song2]
    [song2.trigger]
        name = "dimension"
        priority = "1"
        resource_name = "overworld"
        identifier = "ow"
    [song2.link]
        default = [ "dimension-ow" ]
        fade_in = "40"
        fade_out = "60"
        [song2.link.trigger]
            song = "song3"
            fade_in = "40"
            fade_out = "20"
            name = [ "creative" ]
```

In this case, when the overworld dimension trigger is playing and the creative trigger gets activated, the song gets switched over to song3 and song2 will not be reset. 

These are the parameters that can be attached to the default song: `default`, `fade_in`, `fade_out`. Default is required for the original song to not be reset while `fade_in` and `fade_out` are optional.

```
default: The list of triggers attached to the default song
(Accepts an array of strings)

fade_in: The number ticks it takes the base song to fade in
(Accepts any positive integer)

fade_out: The number ticks it takes the base song to fade out when a linked song is activated
(Accepts any positive integer)
```

These are the parameters that can be attached to a linked song: `song`, `pitch`, `volume`, `fade_in`, `fade_out`, `triggers`. Song and triggers are required

```
song: The name of the song to play when activated
(Accepts any string)

pitch: Can be used to change the pitch of the linked song
(Accepts any decimal value between 0.5 and 1.5)

volume: Can be used to change the volume of the linked song
(Accepts any decimal value between 0 and 1)

fade_in: The number ticks it takes the linked song to fade in
(Accepts any positive integer)

fade_out: The number ticks it takes the linked song to fade out
(Accepts any positive integer)

triggers: The list of triggers that must be active for the linked song to activate
(Accepts an array of strings)
```

Note that just like with songs and triggers, you can specify multiple linked song blocks by using double brackets.