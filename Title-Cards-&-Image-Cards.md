If you have not read through [the basics](https://github.com/TheComputerizer/Music-Triggers/wiki/The-Basics) page, I would recommend doing that first before reading this.

## Title Cards

Title cards are blocks of text that appear when a trigger or multiple triggers activate. For example
```
[title]
    triggers = [ "zones-under" ]
    title = [ "title1" "title2" "title3" "title4" ]
    subtitle = [ "subtitle test1" "subtitle test2" ]
    title_color = "gray"
    subtitle_color = "red"
```

Multiple title cards can be specified with double brackets.

The accepted title card parameters are: `title`, `subtitle`, `triggers`, `title_color`, `subtitle_color`, `play_once`, `vague`
```
title: A list of titles to show. If there is more than 1 title in the list one will be randomly chosen
(Accepts an array of strings)

subtitle: A list of subtitles to show. If there is more than 1 subtitle in the list one will be randomly chosen
(Accepts an array of strings)

triggers: A list of triggers that must be active for the title to show.
(Accepts an array of strings)

title_color: The color of the rendered title text
(Accepts any of the 16 Minecraft colors)

subtitle_color: The color of the rendered subtitle text
(Accepts any of the 16 Minecraft colors)

play_once: If this is set to true, the title card will only play once until the game is restarted or the config is reloaded
(Accepts true/false)

vague: If this is set to true, the title card will play when the triggers are on the playable list but are not necessarily actively playing
(Accepts true/false)
```

## Image Cards

Image cards are images that appear when a trigger or multiple triggers activate. For example
```
[image]
    name  = "moon"
    scale_x = "200"
    scale_y = "200"
    time = "1000"
    triggers = [ "time-night" ]
```
Static images must be png images, but you can also have animated image cards. Here is an example of that
```
[image]
    name  = "animated_moon"
    scale_x = "200"
    scale_y = "200"
    time = "1000"
    triggers = [ "time-night" ]
    [image.animation]
        delay = "10"
```
Animated images can be gifs, mp4s, or a png with an accompanying png.mcmeta file. However, animated images are simply the source media broken into individual frames with the original quality kept, so use them with caution!

Multiple image cards can be specified with double brackets.

The accepted image card parameters are: `name`, `vertical`, `horizontal`, `scale_x`, `scale_y`, `time`, `fade_in`, `fade_out`, `triggers`, `play_once`, `vague`, `delay`, `split`, `frames_skipped`
```
name: The name of the png/gif/mp4 file without the extension
(Accepts any string value)

vertical: The vertical translation of the image on the screen
(Accepts any integer value)

horizontal: The horizontal translation of the image on the screen
(Accepts any integer value)

scale_x: The percentage scale of image width
(Accepts any positive integer value)

scale_y: The percentage scale of image height
(Accepts any positive integer value)

time: The number of image ticks the image card will be shown for. Image cards are ticked 50 times per second
(Accepts any positive integer value)

fade_in: How quickly the image will fade in. Higher numbers make the fade quicker
(Accepts any positive integer value)

fade_out: How quickly the image will fade out. Higher numbers make the fade quicker
(Accepts any positive integer value)

triggers: A list of triggers that must be active for the image to show.
(Accepts an array of strings)

play_once: If this is set to true, the image card will only play once until the game is restarted or the config is reloaded
(Accepts true/false)

vague: If this is set to true, the image card will play when the triggers are on the playable list but are not necessarily actively playing
(Accepts true/false)

-- Animated Image Cards Only --

delay: The number of image ticks in between each frame
(Accepts any positive integer value)

split: Only applies to images with attached png.mcmeta files. The pixel height of each individual frame
(Accepts any positive integer value)

frames_skipped: Only applies to mp4 files. The number of frames to skip when breaking down an mp4 file. Setting this under 3 is not a generally not a good idea
(Accepts any positive integer value)
```