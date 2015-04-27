**2014-10-21 ~02:00 UTC**

1 Point = 1 Developer for 1 Week

Leif + Alecks + Branden + Kevin= 4 points per week = 14 Points per sprint

Sprint lengths and point values subject to calibration at the end of the first sprint (18th of November)

After user stories are written they will be broken down into tasks by the individual who has accepted the story.

Epic
====

The developer can download the sandbox package, unzip it, open some editor, develop a game that has video, mouse and keyboard support and produce a distributable binary that works on Linux, Windows and Mac (Current OS only)

Story Planning
==============
* **Contributer**:  *Works on pygame2 source code*
* **Developer**:  *Works with pygame2 to produce games*
* **End User**:  *Plays pygame2 games*

Sprint 1 - Week 1 - 4/4 Points
------------------------------
* 1 As a developer I can download a zip file from github that contains a prepackaged virtual environment that enables me to write games for my OS with pygame2.  -Demon_Fox**
    * 1 script to produce the virtual ENV for each target OS from any OS
* 1 As a contributor I can run a script from within pygame2 dev environment that produces a virtualenvironment that I can distribute -AlecksG
* 1 As a developer I can create a pygame1 surface-like object using the API for pygame.display and use the most common display methods (init, set_mode, set_caption, get_caption, update, flip, get_surface, get_init, toggle_fullscreen) -wkmanire
* 1 As a developer, I can create and use objects that follow a pygame1-like API for surface objects with hardware acceleration.  I can use these methods: blit, lock, fill, and all size/rect methods.  And they behave predictably based on pygame1’s behaviors. -bitcraft

Sprint 1 - Week 2 - 4/4 Points
------------------------------
* 1 As a developer, I can query the keyboard directly for its state using the pygame1 API methods (get_focused, get_pressed, get_mods, set_mods, set_repeat, get_repeat, name) 
* 1 As a developer, I can query the mouse directly for its state using the pygame1 API methods (get_pressed, get_pos*, get_rel, set_visible, get_focused, get_cursor?*)
* 1 As a developer,  can load an image from a supported format into a surface-like object using the pygame1 API methods (load, save, tostring, fromstring, frombuffer)
* 1 As a developer I can utilize the pygame1 time API to slow down my game (wait, delay, get_ticks)

Sprint 1 - Week 3 - 4/4 Points
------------------------------
* 1 As a developer I can read the auto-generated documentation that describes how to use the pygame1 API implemented in sprint 1. (make sure readthedocs.org is functioning properly)
* 1 As as contributor I can run a script to produce the auto generated pygame2 documentation
* 1 Spike on cx_freeze for how to use it.
    * package OS dependent binaries
    * specify version of and implementation of python
    * setup.py syntax for setuputils
    * how to embed static resources (images, sound, text files, misc)
* 1 As a developer I can install all of pygame2’s dev dependencies from the request.txt file. (Assess pygame2 dev environment deps and produce requirements.txt)

Sprint 1 - Week 4 - 2/2 Points
------------------------------
* 1 As a developer I can instantiate and use the Clock object from the pygame1 time API
* 1 As a developer, calling methods from the event API does not crash my game. (a whole bunch NOOPs)