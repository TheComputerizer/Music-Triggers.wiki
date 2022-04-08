This mod has 3 levels of registration

1 - Music Discs - By default, this mod registers a music disc for every song you put in. For this to work, Both client & server must have the mod, and the server has to have a config with all the songs mentioned. Copying your main config file over to the server works, or you can just dump all the songs in 1 trigger. Clients with different configs may not be able to join the same server in this case. Also note that you should not put the songs themselves in the serverside config. 

2 - Compatibility - If you go into set `registerDiscs` to false, it will not register the music discs or the music recorder. In this case, both the client and the server must have the mod, but the server does not need any config files whatsoever (It will still auto generate blank ones though).

3 - Client-Side Only - The other option in the registration config is `clientsideonly`. If this is set to true, the mod only needs to be on the client, however, a few of the triggers which need information from the server will not work. Music discs are disabled automatically in this case as well.

Here is a list of triggers that will not work with clientsideonly set to true:

1.12.2:
```
mob
structure
```

1.16+:
```
biome
home
mob
raid
snowing
structure
```