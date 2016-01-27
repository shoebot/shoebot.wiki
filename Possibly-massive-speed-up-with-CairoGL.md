Intro
=====

Shoebot uses Cairo to render, which by default uses software rendering, which can be slow.

CairoGL uses opengl to render and is potentially much faster.


Challenges
==========

Can be summed up as: make enabled cairo-gl easy to install, then adding the bindings, before the code in Shoebot can be written.


Ubuntu
------

Does not enable gl by default, we will need to build cairo-gl and have a PPA where people can download it.


Cairo-GL-SDL2
--------------

https://github.com/cubicool/cairo-gl-sdl2

Provides C bindings for Cairo-GL and SDL2 to create the opengl context


CairoCFFI
---------

Would need to be extended to work CairoGL, via cairo-gl-sdl2
