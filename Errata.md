This page describes fixed bugs, which may effect the functionality of existing routes and trains.

### An animated object with a missing state would not load in openBVE or Route Viewer

_Description:_
Due to a misplaced loop control statement, an animated object with a missing state would not load in openBVE or Route Viewer.

_Notes:_
In rare cases, this may cause objects to appear unexpectedly. Please remove the object in question if this happens. 

### Station names containing brackets would not be recognised

_Description:_
A station name containing brackets would cause the station to be ignored.

_Notes:_
This was added to fix several BVE 2 era routes.