### Portal Command

Command used for the management of custom portals

Permission node: `interdimensional.command.portal`

Fallback: Permission Level 3

#### Arguments

`/dim portal add <name> <destination> <color> <frame_block> <flat>`

`name`: String - the name of the portal type

`destination`: Identifier - the identifier of the world being linked to

`color`: Color - color of the portal when using a compatible client mod

`frame_block`: BlockState - the block used for the frame of the portal

`flat`: Boolean - controls whether the portal should be horizontal like the end portal

`/dim portal remove <name>`

`name`: String - the name of the portal type being removed