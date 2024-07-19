# Registering ancient tool
`archaeology.register_tool()` registers new tool to clear special sussy node.
Adds an tool in game to brush/clear node to get archaeology item, here is the function to register:
```lua
archaeology.register_tool("mymod:example", { -- Name of our tool
    description = "My Tool", -- In-game name of tool
    texture = {"mymod_tool.png"}, -- Texture of tool
    groups = {tool = 1}, -- Groups of tool
    tool_sound = "mymod_tool", -- Sound, when player uses tool to clear/brush something
    wear_per_use = 500, -- Wear, that adds when player uses tool

    per_use = 1, -- Adds to node meta, when player uses tool
    uses_to_clear = 4, -- How many times, player must use tool
})
```
# Registering new archaeology node
Function, that register new node with archaeology support.
Must to be looks like:
```lua
archaeology.register_sus("mymod:sus_node", { -- Name of sussy node
    description = "Node", -- In-game name of node, but, mod will add to name prefix "Suspicious", and it will be looks like: "Suspicious Node"
    groups = {crumbly = 3, falling_node = 1}, -- Groups of node
    sound = default.node_sound_sand_defaults(), -- Sound of node

    archaeology_tool = "mymod:tool", -- Name of archaeology tool, that can brush/clear node to get ancient item
    archaeology_texture = "default_sand", -- Texture of node & particles, (without ".PNG") which appears when player uses special tool from "archaeology_tool" parameter
})
```
Registers new node that can be brushed/cleared by some archaeology tool!
# Loot for archaeology nodes
Function `archaeology.register_loot()` is for Suspicious nodes loot, which is gives many useful items!
It works like that:
```lua
archaeology.register_loot({
    name="mymod:artefact", -- Your item which will drop (it also can be node or other type of items)
    chance=67, -- Chance in percentages: Will node drop item, or node
})
```
And when Suspicious node will be brushed/cleared by special tool, it will drop one of registered loot in archaeology mod!