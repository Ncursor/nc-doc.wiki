Dialog is a ModuleScript Object parented under Humanoid. Dialog is used to for storing Dialog's info.

# **Summary**

## Parameter
|Name|Data|Description|Optional|Default|
|----|----|-----------|:--------:|-------|
|Name|string|Display the name of the NPC|✔|NPC's DisplayName|
|Init|string|The initial NPC's line|❌|
|Option|{[OptionEntry](https://github.com/Ncursor/nc-doc/wiki/OptionEntry)}|Conversation options that<br> players can choose from|✔|
|End|string|End options of the conversation|✔|[End]

## Structure
```lua
local Dialog = {}
Dialog.Name = ""
Dialog.Init = ""
Dialog.Option = {{Text = "", Function = function(DialogGUI:Frame) end}}
Dialog.End = ""
return Dialog
```