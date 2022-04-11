Here is an in depth example written by `Sirom#0219` from the [Discord server](https://discord.gg/FZHXFYp8fc) utilizing [music linking](https://github.com/TheComputerizer/Music-Triggers/wiki/Music-Linking), [loop points](https://github.com/TheComputerizer/Music-Triggers/wiki/Loop-Points), and the [mob trigger](https://github.com/TheComputerizer/Music-Triggers/wiki/Triggers#mob) to have different parts of a song play for different phases of the Ender Dragon fight
```
#An example of a bosssong with multiple sections, using loops in one song (smt like dark souls does).
#made by Sirom#0219

#################################
#	Trigger blocker		#
#################################
#by regex'ing to a wierd string of characters it will search for biomes with that string, but since there are none it will never play.
#will keep unwanted trigger instances from playing.

[[bosssong]]
	[[bosssong.trigger]]
		name = "biome"
		resource_name = "abcdefghijklmnopqrstuvwxyz"
		identifier = "blocker"

#would play when the current biome you are in has abcdefghijklmnopqrstuvwxyz in the name

#################################
#	Song Sections		#
#################################
#Instantiating mob triggers, for every section, with different health values, so that they can later be referenced by music linking
#Songs chosen here dont matter, since we only care about the: mob trigger instance.
#Sections only have to be instantiated  here, if there are 2 or more sections are wanted, since the first section one will be taken care of in the "actual trigger"
#Adding the "trigger blocker" will keep the triggers from ever going off on their own.

###########
#Section 2#
###########
[[bosssong]]
	[[bosssong.trigger]]
		name = "mob"
		level = "1"
		resource_name = "Ender Dragon"
		detection_range = "2000"
		identifier = "BS2"
		priority = "2"
		health = "70"
		victory_true = "true"
		victory_id = "8055"
	[[bosssong.trigger]]
		name = "biome"
		identifier = "blocker"

#Section 2 Will play when the health of the mob is below 70%

###########
#Section 3#
###########
[[bosssong]]
	[[bosssong.trigger]]
		name = "mob"
		level = "1"
		resource_name = "Ender Dragon"
		detection_range = "2000"
		identifier = "BS3"
		priority = "3"
		health = "50"
		victory_true = "true"
		victory_id = "8055"
	[[bosssong.trigger]]
		name = "biome"
		identifier = "blocker"

#Section 3 Will play when the health of the mob is below 50%

###########
#Section 4#
###########
[[bosssong]]
	[[bosssong.trigger]]
		name = "mob"
		level = "1"
		resource_name = "Ender Dragon"
		detection_range = "2000"
		identifier = "BS4"
		priority = "4"
		health = "20"
		victory_true = "true"
		victory_id = "8055"
	[[bosssong.trigger]]
		name = "biome"
		identifier = "blocker"

#Section 4 Will play when the health of the mob is below 20%

#################################
#	Song Outro		#
#################################
#Instantiading a victory trigger, so that it can later be referenced by music linking.
#Songs chosen here dont matter, since we only care about the: victory trigger instance.
#Adding the "trigger blocker" will keep the triggers from ever going off on their own.

[[bosssong]]
	[[bosssong.trigger]]
		name = "victory"
		priority = "5"
		identifier = "BOut"
		victory_id = "8055"
	[[bosssong.trigger]]
		name = "biome"
		identifier = "blocker"

#The outro will play when the mob is killed and the trigger activating it had 8055 as victory id

#################################
#	Actual Trigger		#
#################################
#The bosssong.loop will work as the first phase.
#the intro is definied by the bosssong.loop's min value

[[bosssong]]
	[[bosssong.trigger]]
		name = "mob"
		level = "1"
		resource_name = "Ender Dragon"
		detection_range = "2000"
		identifier = "BSong"
		priority = "1"
		victory_true = "true"
		victory_id = "8055"
	[bosssong.link]
		default = ["mob-BSong"]
		[[bosssong.link.trigger]]
			song = "bosssong"
			name = ["mob-BS2"]
			[[bosssong.link.trigger.loop]]
				amount = "1"
				min = "97464"
				max = "0"
			[[bosssong.link.trigger.loop]]
				amount = "9999"
				min = "97464"
				max = "143662"
		[[bosssong.link.trigger]]
			song = "bosssong"
			name = ["mob-BS3"]
			[[bosssong.link.trigger.loop]]
				amount = "1"
				min = "143662"
				max = "0"
			[[bosssong.link.trigger.loop]]
				amount = "9999"
				min = "143662"
				max = "238371"
		[[bosssong.link.trigger]]
			song = "bosssong"
			name = ["mob-BS4"]
			[[bosssong.link.trigger.loop]]
				amount = "1"
				min = "238317"
				max = "0"
			[[bosssong.link.trigger.loop]]
				amount = "9999"
				min = "238317"
				max = "300883"
		[[bosssong.link.trigger]]
			song = "bosssong"
			name = ["victory-BOut"]
			[[bosssong.link.trigger.loop]]
				amount = "1"
				min = "300659"
				max = "0"
			[[bosssong.link.trigger.loop]]
				amount = "9999"
				min = "300659"
				max = "307508"
	[[bosssong.loop]]
		amount = "9999"
		min = "16618"
		max = "97464"
```