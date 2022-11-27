A `Level` is an object that holds the level that the script is running on. It can be accessed from the constant variable `level`.

### `name` : string
- Name of the level.

### `playerCount` : number
- Number of players currently in the level.

### `epochMs` : number
- The number of milliseconds that have passed since the unix epoch time (January 1, 1970).

### `getPlayers()` : table
- Returns the list of [[Player]]s currently in the level.

### `getPlayer(string: name)` : [[Player]]
- Returns a [[Player]] object by their player name. It will return `nil` when the player with the specified name is not in the level.

### `getBlockName(number: id)` : string
- Gets the name of a block by its numerical ID. (e.g. 1 -> "Stone", 2 -> "Grass Block")

### `getBlockId(string: name)` : number
- Gets the numerical ID of a block by its ID.

### `placeBlock(number/string: block, number: x, number: y, number: z)`
- Places a block at the specified coordinate in the level.
- The `block` parameter can be either a number of the block ID, or a string of the block name.

### `getBlockAt(number: x, number: y, number: z)` : number
- Gets the numerical ID of a block at the specified coordinate in the level.
