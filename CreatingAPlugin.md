Nameless Admin Plugins gives you a better experience for commands due to plugins being mostly community based. Aswell as adding scripts as special commands in NA.

Adding plugins is simple heres an example code that prints "Hello World"

```lua
cmd.add({"COMMANDNAME"}, {"COMMAND_NAME_ON_CMDS", "DESCRIPTION"}, function()
print("Hello World")
end)
```