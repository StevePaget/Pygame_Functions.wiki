===Rotates and scales a sprite relative to its original image===
----
===Syntax:===
<code>transformSprite(yourSpriteName, angle, scale)</code>

Where:

''yourSpriteName'' is an existing sprite object.<br/>
''angle'' is an angle, in degrees, travelling anti-clockwise.
''scale'' is a number representing the new size, relative to the original image. A scale of 1 is the original size. 0.5 is half size. 2 is double, etc.

'''Note''': The angle and scale is based on the ''original'' image, not the most recent angle or current size. Rotations do not add up each time it is called.
