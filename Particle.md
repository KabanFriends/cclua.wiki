`Particle`s are objects used to register custom particles. You can get a new particle object by calling `particle.new()`.
Upon creating a new particle object, you can edit the following properties before registering the particle.

### `x` : number
- The X coordinate of the top-left point in the `particles.png` texture.
- Assuming `particles.png` is 256x256 pixels, this value responds to the actual pixel coordinates.

### `y` : number
- The Y coordinate of the top-left point in the `particles.png` texture.
- Assuming `particles.png` is 256x256 pixels, this value responds to the actual pixel coordinates.

### `width` : number
- The texture width of this particle.
- Assuming `particles.png` is 256x256 pixels, this value responds to the actual pixel coordinates.

### `height` : number
- The texture height of this particle.
- Assuming `particles.png` is 256x256 pixels, this value responds to the actual pixel coordinates.

### `tintRed` : number
- Red component of the RGB color to tint the particle texture.
- The value must be between 0 and 255.

### `tintBlue` : number
- Blue component of the RGB color to tint the particle texture.
- The value must be between 0 and 255.

### `tintGreen` : number
- Green component of the RGB color to tint the particle texture.
- The value must be between 0 and 255.

### `frameCount` : number
- Determines how many frames of animation will be played over the particle's lifespan (faster life, faster animation).
- Frames are always the same size as each other and are stored left-to-right in `particles.png`.

### `particleCount` : number
- How many particles are spawned every time you use `player.playParticle( ... )`.

### `size` : number
- How large in "pixel" units the particle is. 8 is the size of a player's head. You are allowed to be as precise as half a pixel, therefore the smallest possible size is 0.5.

### `sizeVariation` : number
- How much the particle can randomly vary in size.
- 1 means 100% variation, 0 means 0% variation.


(WIP)