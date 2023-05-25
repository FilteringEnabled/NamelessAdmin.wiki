# Getting a player for a plugin

You can use the getPlr() function to do so, their name could also be shortened, heres a plugin example

```lua
Players = game:GetService("Players")
local getPlr = function(Name)
	if Name:lower() == "random" then
		return Players:GetPlayers()[math.random(#Players:GetPlayers())]
	else
		Name = Name:lower():gsub("%s", "")
		for _, x in next, Players:GetPlayers() do
			if x.Name:lower():match(Name) then
				return x
			elseif x.DisplayName:lower():match("^" .. Name) then
				return x
			end
		end
	end
end

cmd.add({"COMMANDNAME"}, {"COMMAND_NAME_ON_CMDS", "DESCRIPTION"}, function(PLR)
local Player = getPlr(PLR) -- Gets a player using the custom function and using the function(PLR) to type the shortened name
local PlayerName = getPlr(PLR).Name -- Gets a player's name
print(PlayerName) -- prints the player's name
end)
```