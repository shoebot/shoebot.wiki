Some of the code could be simpler

# Simpler handling of current drawing state

## Stage 1
### basecolor.Color
* Don't pass canvas - makeInstance can just set defaults for all fill, stroke etc.
* Move the tests to proper unit tests.
* See if conversion code can be replaced with builtin python colorsys.


## Stage 2

## Finish testing framework
Before majorly refactoring (or at least merging) shoebot-test needs to be working to find bots that break (unlike last time where some were broken for years - @stu ).

## Convert to a scenegraph, 
* It's a standard pattern that people understand, as oppposed to the drawqueue / sink stuff.
* Easy to build different renderers - json/text (debug), cairo, pyglet (can be based on nodebox-gl)

* Move all of the actual drawing stuff out of BezierCurve + Typeography + Color
  These would just generate entries in the scenegraph (which would support the minimum we need).

* It will be possible to separate the drawing primitives into their own libraries.

* Testing could work by calling shoebot commands then checking the scenegraph (if we implement a debug one).


# Underscores

Shoebot goes a long way to hide state that would not be accessible in nodebox, this probably just makes the code harder to understand.

A lot of these can probably be solved by reorganisation, others might be things that there is no reason to not expose.