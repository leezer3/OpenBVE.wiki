This page describes fixed bugs, which may effect the functionality of existing routes and trains.

### Station names containing brackets would not be recognized

_Description:_
A station name containing brackets would cause the station to be ignored.

_Notes:_
This was added to fix several BVE 2 era routes.

### A train starting in collision with a set of buffers would be stuck

_Description:_
If collisions were set to enabled, and the initial position for a train (As set via Station.Stop) placed it in collision with a set of buffers (Placed via the Buffer command), this train would be stuck.

_Notes:_
This has been fixed by checking for collision with buffers at the initial station, and moving the Station.Stop so that the train is 1m clear if this is detected.


### An invalid texture clip region would crash the BVE2 panel parser

_Description:_
Setting a horizontal clip region of 15 pixels on a texture which was only 10 pixels wide caused the legacy BVE2 panel.cfg parser to crash.
This has been changed to return the width of the texture (_i.e._ 10 pixels) and to generate an error message.

### Time values with precision greater than 1 second would not parse

_Description:_
Setting a time value with precision in the milliseconds would fail to parse, as the engine does not support times with a precision greater than 1 second.
This has been changed to discard any precision greater than one second.

### Animated objects not introduced properly when using the free camera

_Description:_
openBVE uses a track follower to calculate when to introduce objects to the renderer.
When in free camera mode, animated objects where being introduced incorrectly based solely upon the position of this track follower, as opposed to adding the appropriate offset for the free-camera position.

_Notes:_
This changes the behavior of the free camera to be consistent with that of the other camera modes.

### Rotation damping should not be applied when changing between external and the cabview, or on first load

_Description:_
Animated objects and panel configuration files allow rotation to be 'damped'.
This was incorrectly being applied when switching between the cab and an external view, and on the first frame of the simulation, and producing visual anomalies such as clock hands spinning into place upon start.

### Horn Behavior

_Description:_
Prior builds of BVE4 and openBVE have somewhat inconsistent behavior when holding down a horn key.
* When holding down a horn key in BVE2, BVE4 and prior versions of openBVE, the sound triggers repeatedly and overlaps.
* The original openBVE developer documentation states that the Primary and Secondary horns should play once, and the music horn should loop whilst the key is held down.
* Depending on the timing of when the music horn key was released, the sound would either stop or loop until the key was pressed again.

_Changes in behaviour:_
* Three-part sounds have been introduced for all horns (Start, loop and end) If either a start or end and a loop sound is defined, all horns will loop.
* Primary and secondary horns without three part sounds defined (legacy) will play **once**
* The music horn loop will start on the first keypress, and stop upon the second keypress.

### Inconsistent Behavior of Fog Placed At Position 0

_Description:_
As it is not possible to build routes with negative track position values, it should be assumed that any fog starting at position zero should be that applied initially, rather than any interpolation being applied from position 0 onwards.

_Changes in Behavior:_
Any fog set at an absolute position of 0 is now assumed to be present before the start of the route, rather than the interpolation effects starting at position 0.


### Default Plugin ATS Sounds

_Description:_
Using the default (no) plugin always overwrote any sound paths defined in the __[ATS]__ section of the sound.cfg file with the default ats.wav etc.

_Changes in Behavior:_
The default ATS sounds are loaded first, and then may be overwritten by sound.cfg entries.

### Behavior of Wall / Dike when set to both sides with a missing object present

_Description:_
When a Wall or Dike was set to be present on both sides of the track (e.g. a Direction value of **0** ), this would be ignored if either of the Left or Right objects were not present.
This behaviour is confusing and inconsistent with BVE.

_Changes in Behavior:_
When an Wall or Dike is declared in this manner, a specific error message highlighting the missing Left / Right object will be generated.
The other, present object will now be displayed.

In a small number of cases, this could potentially cause unexpected objects to appear in routes coded solely using openBVE as a reference. If this is the case, and the route author is no-longer contactable, please open a bug so that this can be special-cased.

### .Rail and .RailEnd commands with an index of zero

_Description:_
It was possible to call the .Rail and .RailEnd commands with a index of zero. As the position of Rail0 is used as a fixed reference for the game-word to be built around, neither of these should be possible to call.

_Changes in Behavior:_
Using either of these commands with an index of zero will now produce an error message.
If you have been using the .Rail command to change the RailType for Rail0, this should be changed to the .RailType command.

### L & R now accepted as valid Wall / Dike directions

_Description:_
openBVE previously rejected **L** and **R** as invalid directions for Walls and Dikes.
These commands were valid in BVE1 & BVE2 only, and BVE4 ignored any command using them.
As openBVE maps an invalid wall / dike direction to 0 (e.g. both sides of the track), this led to the objects appearing on both sides of the track.

_Changes in Behaviour:_
**L** and **R** are now accepted as (undocumented) available directions.
On affected routes, walls should now appear on the correct sides, as opposed to on both sides of the track.

### A FreeObject must contain a minimum of two arguments

_Description:_
It was previously possible to do the following:
```
2000, .freeobj
```
This placed FreeObject 0 on Rail 0 at track position 2000.
Similarly, the following also worked:
```
2000, .freeobj 1
```
This placed Freeobject 0 on the rail specified by the first argument at track position 2000.

_Changes in Behaviour:_
FreeObjects must be placed with both the desired Rail and the ObjectIndex you wish to place declared. 
This matches the behaviour of BVE2 / BVE4, and is considerably more logical.

### Lighting behaviour with a defined daytime and nighttime texture

_Description:_
With the old (openGL 1.2) renderer, a polygon with both a daytime and a nighttime texture defined was rendered without ambient lighting- e.g.
```
[MeshBuilder]
Vertex -1,0,0
Vertex -1,1,0
Vertex 1,1,0
Vertex 1,0,0
Face 0,1,1,2

[Texture]
Load texture.png, texture.png
Coordinates 0,0,0
Coordinates 1,1,0
Coordinates 2,1,1
Coordinates 3,0,1
```
With the new renderer active, ambient lighting will be applied.

**NOTE:** If BVETSHacks are active, this behaviour will be preserved.
If you wish to produce approximately the same effect, please set the material to emit pure white, e.g:
```
[MeshBuilder]
Vertex -1,0,0
Vertex -1,1,0
Vertex 1,1,0
Vertex 1,0,0
Face 0,1,1,2
EmissiveColor 255,255,255

[Texture]
Load texture.png
Coordinates 0,0,0
Coordinates 1,1,0
Coordinates 2,1,1
Coordinates 3,0,1
```

A third-party tool is also available to batch apply this 'fix' to all existing objects:
https://www.zbx1425.cn/nautilus/daynightfix.html

See also the commments in the following issue:
https://github.com/leezer3/OpenBVE/issues/480#issuecomment-626623040

### Electric Brake Delay

OpenBVE prior to 1.8.2.3 did not implement the ElectricBrake delay variables.
Unfortunately, the corresponding variable positions in **train.dat** were subsequently used to implement the delay for the LocoBrake feature.

Care should therefore be taken when manually editing the **train.dat** file, which now functions as follows, dependant on the version string:
1. **BVE1220** and **BVE2000** versions - Parameters 5 and 6 in the _#DELAY_ section control the ElectricBrake delay settings.
2. **OPENBVE17250** and below versions - Parameters 5 and 6 in the  _#DELAY_ section control the LocoBrake delay settings.
3. **OPENBVE18230** and above versions - Parameters 5 and 6 in the  _#DELAY_ section control the ElectricBrake delay settings. Parameters 7 and 8 in the _#DELAY_ section control the LocoBrake delay settings.

### Station Stop Selection

Previously, a stop set to AllCars would override a stop containing the specific number of cars in a train.
If no matching stop was found, the first stop with a greater number of cars was used, no matter if there was a better (closer) candidate further on.

_Changes in behaviour:_
1. If the number of cars is found, this should now be used wherever the stop point is located.
2. If the number of cars is **not** found:
    - When an all-car stop is present, this will be used unconditionally, wherever it is located.
    - If an all-car stop is not present, the stop list will be searched to find the closest number of cars **above** that of the player train. This stop point will be used,

_Notes:_
In a small number of cases, this could possibly cause developer placed stop point hint objects (signs, marks on the track etc.) to be inconsistant with the on-screen stop point overlay.
The on-screen overlay should be used in this case.

### Flange / Run Loop & Restart Behaviour
Previously, when the flange or run sounds changed, the original sound was stopped. When the sound was next called, playback restarted from the beginning.
With longer sound samples, this may produce unwanted behaviour.

_Changes in behaviour:_
The loop for run and flange sounds is now paused when the sound changes.
When the sound restarts, it does so from the previous playback position.

_Notes:_
This now matches the behaviour of BVE4 / BVE5.

### Negative Speed Limits
Previously, a negative value encountered in a speed limit would set the limit to unlimited, with no error reported.

This has been changed to retain the previous limit, and add an error message to the log.

### RouteLimit Animated Instruction
Previously, the **RouteLimit** animated instruction returned **double.MaxValue** when no limit was set.

However, combining **double.MaxValue** with most other mathematical operators (addition, multiplication, division etc.) results in exceptions being generated by the underlying C# runtime. Function scripts have no real exception handling capabilities, and this is undesirable.

The behaviour of **RouteLimit** has therefore been changed to return -1 when no limit is set.

### Behaviour of brakes at very low speeds
Previously, below 0.01km/h brake deceleration was clamped to that provided by gravity.

This however failed to take into account the case where the train was on level track, and the brakes were applied at a very low speed (~0.05km/h)
In this case, our original deceleration might take us to just below the 0.01km/h figure, and the brakes are no longer effective, leaving the train fractionally moving.

This has been changed to *only* perform this deceleration clamping when the track is not level, and should have no practical effect on existing content.

### Fog Distance
The OpenBVE documentation previously stated the following:
```
For the fog calculations, the background image is assumed to be at 600 meters distance from the camera, regardless of the actual viewing distance.
```
Due to a bug, this behaviour did not actually work as intended, and the background image was always assumed to be at the viewing distance from the camera.

As using a fixed, non-controllable distance is undesirable, the existing behavior has been retained, and a new option has been added to Dynamic Backgrounds:
**FogDistance**

### Panel.cfg Transparency
In trains using a **Panel.cfg** file, the transparent area of the main panel image is applied as a mask across any other elements present.

This behaviour was not implemented in versions of OpenBVE below v1.13.0.0
It has been added, but is only active when Hacks are enabled.

### RW Format
Version 1.14.1.0 makes a potentially significant change to the handling of the RW file format.

This format was native to BVE1 / BVE2, and not supported by BVE4. When it was originally implemented in OpenBVE, the semi-colon character was assumed to be a valid argument separator in addition to the comma for this format. 

However, testing in BVE2 shows that the semi-colon character is actually treated as a comment separator, discarding any content on a line after this.

Changes have been made as follows:
* The semi-colon is no longer treated as an argument separator.
* When hacks are active (on by default), any content on a line after a semi-colon is discarded.
* If hacks are not active, any content in an expression after a semi-colon is discarded.

This change may significantly affect a large number of routefiles. As the RW format is essentially undocumented in OpenBVE, and was specifically stated as not recommended in the documentation, this should hopefully not affect any content written for OpenBVE.
The not recommended note has also been removed from the documentation.

### Car Frontal Area Calculation
Version 1.14.1.1 makes a small change in the calculation of car frontal areas.

The documentation originally stated that the calculation was as follows:
```
0.6 * WidthOfACar * HeightOfACar
```

However, this was only true for cars using the default width and height values.

For cars using non-default width and height values, the calculation was actually:
```
0.65 * WidthOfACar * HeightOfACar
```

This has been standardised to use second calculation in all cases, and will have the practical effect of a ~10% increase in wind-resistance for the case where width and / or height is not set in the train.dat