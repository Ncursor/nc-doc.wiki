Dialog is a ModuleScript Object parented under Humanoid. Dialog is used to for storing Dialog's info.  
In order for it to work the modulescript must be named "Dialog"

# **Summary**
## Parameter
|Name|Data|Description|Optional|Default|
|----|----|-----------|:--------:|-------|
|Layer|number|Represent the current layer<br>on the dialog tree.<br>Typically should be set to 0|✓|0
|Name|[string](string)|Display the name of the NPC|✓|NPC's DisplayName|
|Init|[string](string)|The initial NPC's line|X|
|Options|{[OptionEntry](OptionEntry)}|Conversation options that<br> players can choose from|✓|
|End|[string](string)|End options of the conversation|✓|"[End]"

## Structure
```lua
local Dialog = {}
Dialog.Layer = 0
Dialog.Name = ""
Dialog.Init = ""
Dialog.Options = {{Text = "", Function = function(DialogGUI:Frame) end}}
Dialog.End = ""
return Dialog
```