This page describes the available options in the openBVE menu.

### Interpolation
* Mode: Selects the mode of interpolation to be used, in order from worst to best.
* Level of anisotropic filtering: Selects the level of anisotropic filtering to be applied to the final game image. Note: This will be replaced by the maximum level your system supports, if lower.
* Transparency: Selects how transparencies will appear when rendered in-game, from worst to best.

### Other
* Timetable mode: Selects what the Show Timetable key combination will display:
  1. None- No timetable is displayed.
  2. Default- The route's custom timetable (If applicable) is shown first, followed by an auto-generated timetable.
  3. Auto-generated timetable- Only the auto-generated timetable will be shown.
  4. Prefer custom- If the route contains a custom timetable, this will be show. Otherwise, the auto-generated timetable will be shown.

### Distance effects
* Viewing distance: Sets the distance at which objects are loaded into view by the renderer.
* Motion blur: Enables or disables motion blur effects.

### Sounds
* Number of allowed sounds: Sets the maximum number of sound sources which may be playing at any one time.

### Detail of simulation
* Toppling: Enables or disables the toppling of trains, for example by taking a curve at high-speed.
* Collisions: If this option is disabled, trains will pass through one-another, rather than colliding.
* Derailments: Enables or disables derailments caused by the above.
* Enable loading sway: If this option is enabled, the train will sway on boarding
* Enable black box: The game will produce a black-box log for each run, which may be reviewed for details of power and brake applications etc.

### Advanced options
* Load in advance: This option loads all textures used by a route into memory upon initial loading. May not be used in conjunction with 'Unload unused textures'
* Unload unused textures: This option unloads a texture ~20s after it is last accessed by the renderer, and should only be enabled if you experience crashes with an OutOfMemoryException message.
* Enable the new render: This option will enable the new OpenGL 3.0 render, which are usually faster.
* Accelerated time factor: This option allows you to select the factor which will be applied when enabling time acceleration. (e.g. With an acceleration factor of 5, one 'real' minute will equal five in-game minutes)