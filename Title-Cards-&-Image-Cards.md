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