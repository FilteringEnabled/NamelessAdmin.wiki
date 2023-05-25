# Creating a plugin

Nameless Admin Plugins gives you a better experience for commands due to plugins being mostly community based. Aswell as adding scripts as special commands in NA.

Adding plugins is simple heres an example code that prints "Hello World"

```lua
cmd.add({"COMMANDNAME"}, {"COMMAND_NAME_ON_CMDS", "DESCRIPTION"}, function()
print("Hello World")
end)
```

Simple, right? If you want it to print a specific thing that you type in the command bar you can try this:

```lua
cmd.add({"COMMANDNAME"}, {"COMMAND_NAME_ON_CMDS", "DESCRIPTION"}, function(text)
print(text)
end)
```

As you can see the function() is changed to function(text), text is indicating a space after typing the command name on command bar so if a player types ;commandname zzz, zzz is used as the text and so it prints "zzz"