# Getting a player for a plugin

You can use the getPlr() function to do so, their name could also be shortened, heres a plugin example

```lua
cmd.add({"COMMANDNAME"}, {"COMMAND_NAME_ON_CMDS", "DESCRIPTION"}, function(PLR)
local Player = getPlr(PLR) -- Gets a player using the custom function and using the function(PLR) to type the shortened name
local PlayerName = getPlr(PLR).Name -- Gets a player's name
print(PlayerName) -- prints the player's name
end)
```