Use in [Dialog["Option"]](https://github.com/Ncursor/nc-doc/wiki/Dialog#parameter), there is a maximum of 3 entries per dialog. Optionally, an OptionEntry can be indexed with a number(the number is the same the option number)

# Summary
## Parameter
|Name|Data|Description|Optional|Default|
|----|----|-----------|:------:|-------|
|Text|string|the text displayed on the option's button|❌|
|Function|function(DialogGUI)|The function that runs when the option is chose|❌|
## Structure
```lua
Dialog.Option = {[1] = {Text = "Hi!", Function = function(DialogGUI:Frame) end}}
```
