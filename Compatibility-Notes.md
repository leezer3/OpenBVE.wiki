## Routefile Changes:
_Note: These commands will not work with prior versions of OpenBVE, and whilst routefiles which use them will load, they may produce error messages or other unexpected behaviour._


**Route.LoadingScreen(_FileName.png_)** 

This option allows route developers to add a custom loading screen image. **_FileName.png_** should represent a .bmp, .png or .ace image, with a path relative to the routefile directory.

## Plugin Interface Changes:


_Note: Plugins compiled for this version of OpenBVE will not work on prior versions of OpenBVE._

**data.CurrentCurveRadius**

Returns the current curve radius in meters at Car 0's location.

**data.CurrentCant** 

Returns the cant value at Car 0's location.

**data.CurrentPitch**

Returns the pitch value at Car 0's location.
