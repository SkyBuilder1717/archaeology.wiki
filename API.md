# Register Tool
_archaeology.register_tool()_ registers new tool to clear special sussy node.
Adds an tool in game to brush/clear node to get archaeology item, here is the function to register:
`archaeology.register_tool("mymod:example", {`
    `description = "My Tool", -- In-game name of tool`
    `texture = {"mymod_tool.png"}, -- Texture of tool`
    `groups = {tool = 1}, -- Groups of tool`
    `tool_sound = "mymod_tool", -- Sound, when player uses tool to clear/brush something`
    `wear_per_use = 500, -- Wear, that adds when player uses tool`

    `per_use = 1, -- Adds to node meta, when player uses tool`
    `uses_to_clear = 4, -- How many times, player must use tool`
`})`
# Register Sus node
Function, that register new node with archaeology support.
Must to be looks like:
`archaeology.register_sus("mymod:sus_node", {`
    `description = "Node", -- In-game name of node, but, mod will add to name prefix "Suspicious", and it will be looks like: "Suspicious Node"`
    `groups = {crumbly = 3, falling_node = 1}, -- Groups of node`
    `sound = default.node_sound_sand_defaults(), -- Sound of node`

    `archaeology_tool = "mymod:tool", -- Name of archaeology tool, that can brush/clear node to get _ancient_ item`
    `archaeology_texture = "default_sand", -- Texture of particles, (without ".PNG") which appears when player uses special tool from "archaeology_tool" parameter`
`})`