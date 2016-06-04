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