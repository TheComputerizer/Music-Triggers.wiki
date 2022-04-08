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

## Parameters

**ALL PARAMETER VALUES ARE READ IN AS STRINGS AND MUST BE SURROUNDED BY "QUOTATION MARKS"**