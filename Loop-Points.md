## Loop Points

Loop points allow you to define certain sections of songs by the millisecond and specify a number of times that section gets looped before the song is allowed to proceed. Here is an example of a loop point for a song:
```
[song1]
    [song1.trigger]
        name = "generic"
    [song1.loop]
        amount = "1"
        min = "5000"
        max = "10000"
```
When the song hits 10 seconds for the first time, it will loop back to 5 seconds. Here is an additional example for looping a [linked](https://github.com/TheComputerizer/Music-Triggers/wiki/Music-Linking) song:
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
        [song2.link.loop]
            amount = "2"
            min = "0"
            max = "3000"
```
This one will play the first 3 seconds of the linked song twice before being able to advance. Note that once again, you can specify multiple loop points by using double brackets.

## Parameters

These are the possible loop point parameters, "amount", "min", "max"
```
amount: The number of times the loop will run before allowing the song to continue
(Accepts any positive integer)

min: The time in milliseconds that the song will reset to when the max time is reached
(Accepts any positive integer)

max: The time in milliseconds that the song has to pass for the loop to run
(Accepts any positive integer)
```

## Cool Use Cases

It _is_ possible to set a min loop value higher than a max. This allows you to skip a section of a song, rather than looping over it. This can be used to start a song at a specified point, rather than starting it from the beginning by setting a max value of 0 and a min value of wherever you want the song to start at. An in depth use case of this can be seen with the [complex example](https://github.com/TheComputerizer/Music-Triggers/wiki/A-Complex-Example).