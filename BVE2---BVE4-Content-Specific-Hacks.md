This page describes the hacks which are applied to specific BVE2 / BVE4 content, in order to maintain backwards compatibility.

These may be disabled by unchecking 'Enable hacks for buggy content' on the second page of options if you are experiencing difficulties which you believe may be related.
(If disabling this option helps, please file a bug!)

## BVE4 Trams from Martin Finken
The values supplied in the Panel2.cfg with these trains produces a broken initial panel zoom.
This is detected, and the zoom reset to something sensible.

## Minobu Route: Missing Background Textures
The Minobu Route uses __Track.Background__ declarations in the following format:

```texture. background(0) minobu\Back_Mt6.bmp```

This is detected during pre-processing, and the invalid space removed.

## Chinese Routes (Various, including HK Metro etc.) : Train sounds not assigned correctly
Similar to the above, various Chinese routes use invalid spacing within the __Train__ declarations.

This is detected during pre-processing, and the invalid space removed.

## Campbelltown - Campden & Kurrajong Routes: Broken Object Positioning
Comments in these routes are being mis-interpreted as pitch values for objects.
(Note: BVE2 did not support pitch for objects at all)

Pitch for all objects in these routefiles is reset to zero.
