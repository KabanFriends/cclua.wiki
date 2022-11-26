A `Player` is an object that holds a ClassiCube player.

### `name`
- Name of the player. Uses the "true name", which does not contain + at the end even if the server is set to use classicube-account-plus.

### `x`
- X coordinate of the player in decimal.

### `y`
- Y coordinate of the player in decimal.

### `z`
- Z coordinate of the player in decimal.

### `px`
- "Precise" X coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `py`
- "Precise" Y coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `pz`
- "Precise" Z coordinate used for /TP -precise. Coordinate in units with 1 block being 32 units.

### `yaw`
- Yaw of the player in decimal.

### `pitch`
- Pitch of the player in decimal.

### `motd`
- The motd currently set for the player.

### `cef`
- A boolean value that is true if the player has [CEF Loader Plugin](https://github.com/SpiralP/classicube-cef-loader-plugin) installed.

### `mobile`
- A boolean value that is true if the player is logged in using mobile version of ClassiCube.

### `web`
- A boolean value that is true if the player is logged in using web browser version of ClassiCube.

### `heldBlock`
- ID of the block that the player is currently holding.

### `message(str)`
- Shows a chat message to the player.

### `cpeMessage(location, message)`
- Shows a CPE message to the player. Available `location` values are:

(WIP)