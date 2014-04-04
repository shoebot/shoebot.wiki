This is a bit of a braindump on how a different graphics API could help with livecoding and fix some bugs.

I need to fix it so it makes sense to other people - Stu.



This is a spec pasted from [this issue](https://github.com/shoebot/shoebot/issues/72). It's a set of notes about the design of a livecoding feature, and pointers to try it out on your system.

There's a proof of concept branch `cmdline_reload` already, however to get this in some refactoring should be done to make this clean.

The communication between the IDE (gedit right now) and shoebot is through a pipe + a simple shell, started with -l.

Some shell commands need to be added:
* Shell commands for fullscreen and show/hide vars need adding.
* Main loop needs to be refactored to use events - the shell can just send events to it.

Example events:

* run_frame(when=now)  - start running frame (just runs state) -- returns immediately while bot runs.
* render_current_state(output=default_output) -- start rendering the current state (this might still be being run) - returns immediately, while it renders.

Things this should fix: 
* Bug #1
* non-dynamic bots (without draw) that have vars can just trigger a run_frame, followed by a render.

Rendering will need to be refactored to use this too:

* A renderer will - get the current state, (possibly a list of drawing commands, not the closure based queue of current)
* The renderer will then render all the states from the beginning until the end, if the frame is still running it will wait to receive new commands.

Needs prototyping with unit tests :)



Livecoding would work something like:

    shell gets command with new code
    event to try_code is sent with the code
    existing state is saved
    attempts to run the new code + render
    if successful then the new state is current
    unsuccessful old state is restored
