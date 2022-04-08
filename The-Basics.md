## The TOML format

The new format can be a little bit confusing, so let me explain how it works.

First off, if you are used to the old format from 4.1 and earlier, just forget about it. The new config introduces _song blocks_. The basic format follows the pattern of song -> information & triggers -> trigger information. But what does that mean? Let's say we have a song called `song1.ogg` and we want to assign it to the "menu" trigger. Here is how that would look in the new format
```
[song1]
    [song1.trigger]
        name = "menu"
```