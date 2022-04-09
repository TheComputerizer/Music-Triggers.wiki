Defining common things like fade & delay for each trigger can be kind of tedious, so there is a built in `universal` block to help with that. The parameters it accepts are `fade_in`, `fade_out`, and `delay`. These will get applied to all triggers that do not already have those values set. See the [triggers](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers) and the [fade](https://github.com/TheComputerizer/Music-Triggers/wiki/Fade) pages for what the parameters actually do.

Here is an example of what the universal block could look like:
```
[universal]
    fade_in = "100"
    fade_out = "100"
    delay = "200"
```
Note that you do not have to set all of the parameters. You can pick and choose which ones to use if you have a universal block.