Along with 5.0 came the new fade system. It is explained a bit on the triggers page, but I will go more in depth here.

Fade in 5.0 now affects the current trigger that it is set for, rather than the previous trigger, which means there will no longer be any issues when going to/from no songs playing. Additionally, it has been split into `fade_in` and `fade_out` parameters, each which can be defined separately per trigger. They are tick based, meaning the number you set is the amount of ticks that the song playing will be faded for.

In addition, there is now a specific fade in/out for music linking in particular. The fades for the base song have to be specific by the default triggers, but fades for the linked songs will be specified within each linked song block

Finally, if a trigger is fading out and it gets reactivated, it will now "reverse fade" back to the normal volume.