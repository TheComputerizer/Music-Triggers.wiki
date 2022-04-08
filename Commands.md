Each command will go under a `[command]` block. There are 2 parameters commands can accept, being `literal` and `triggers` Check [the basics](https://github.com/TheComputerizer/Music-Triggers/wiki/The-Basics) if you are unsure of how the TOML format works.

```
literal: The literal command string. You put the entire command here.
(accepts any String value)

triggers: The list of triggers that must be active to execute the command. Remember to format the triggers as how they are seen in the debug info for this to work correctly
(accepts an array of strings)
```