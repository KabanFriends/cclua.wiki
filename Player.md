A `Player` is an object that holds a ClassiCube player.

### `name` : string
- Name of the player. Uses the "true name", which does not contain + at the end even if the server is set to use classicube-account-plus.

### `x` : number
- X coordinate of the player in decimal.

### `y` : number
- Y coordinate of the player in decimal.

### `z` : number
- Z coordinate of the player in decimal.

### `px` : number
- "Precise" X coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `py` : number
- "Precise" Y coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `pz` : number
- "Precise" Z coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `yaw` : number
- Yaw of the player in decimal.

### `pitch` : number
- Pitch of the player in decimal.

### `motd` : string
- The motd currently set for the player.

### `cef` : boolean
- A boolean value that is true if the player has [CEF Loader Plugin](https://github.com/SpiralP/classicube-cef-loader-plugin) installed.

### `mobile` : boolean
- A boolean value that is true if the player is logged in using mobile version of ClassiCube.

### `web` : boolean
- A boolean value that is true if the player is logged in using web browser version of ClassiCube.

### `heldBlock` : number
- ID of the block that the player is currently holding.

### `message(string: content)`
- Shows a chat message to the player.

### `cpeMessage(string: location, string: message)`
- Shows a CPE message to the player. Has a text lengths limit of 64 characters.<br>
Available values for `location`:
`announce`
`bigAnnounce`
`smallAnnounce`
`top1`
`top2`
`top3`
`bottom1`
`bottom2`
`bottom3`
`chat` (default)

TODO: add image for cpe message locations

### `kill(string: message)`
- Kills the player and broadcasts a death message to everyone in the same level.

### `command(string: cmd)`
- Makes the player execute a command. Some commands are blocked to be used in this function.

### `tempBlock(number/string: block, number: x, number: y, number: z)`
- Displays a block at the specified coordinate to the player. This will not affect the level itself, and other players cannot see the block.

### `tempChunk(number: x1, number: y1, number: z1, number: `