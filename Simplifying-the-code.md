Some of the code could be simpler

# Simpler handling of current drawing state

## basecolor.Color
* Don't pass canvas - makeInstance can just set defaults for all fill, stroke etc.
* Move the tests to proper unit tests.
* See if conversion code can be replaced with builtin python colorsys.

## BezierCurve
* Don't pass canvas - makeInstance can just set defaults for all fill, stroke etc.


## Reconsider keeping state in closures
This seemed a good idea at the time(TM) but it doesn't make the code understandable.
If Color, beziercurve etc can be simplified as above, then it will be easier to redesign the graphics API.


# Underscores

Shoebot goes a long way to hide state that would not be accessible in nodebox, this probably just makes the code harder to understand.

