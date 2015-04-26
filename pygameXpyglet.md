What is pyglet now?

Target Platforms are:

	Windows XP - 8.1
	Apple OSX 64-bit only, 10.6 - 10.10
	Linux, varies

Target OS layers (all implemented with ctypes interfaces to host os)

* OS windowing library
* OpenGL context
* Basic OS event capturing and scheduling: mix of ctypes bindings to OS and python stdlib
* Keyboard and mouse interface
* Sketchy Joystick handling
* Sketchy Tablet (touch?) interfaces.  Could be OSX only.
* Some sound and image loading (mostly OS X)

Target ‘lib’ type things (works on top of "target OS layers"):

* Python based image loaders: png, bmp, animated gif, jpg(?) and device specific images (dds)
* Event-oriented, pub/sub-like through subclassing and python decorators
* 	No documented (or supported) hooks into the event queue :(
* Sound and music playback through AVlib (more on this later)
* "Image" for raw data, “Textures” for GPU textures (varies)
* Some boilerplate type code for efficient use of OpenGL 
* Sprite/Group primitives
* Lots of math for vertex transformations, but kinda spread out everywhere

WTF is AVBin?

* Small wrapper around LibAV made for pyglet only
* Supports loading and playback of some sounds, music and compressed video

Testing?

* The pyglet testing framework is an awkward collection of small tests that verify behaviour
* Unit testing, what is that?
* Very awkward to use, as it requires lots of command line switches and odd names to remember
* Not automatic!  (mostly.  some tests implement a regression test type behavior but no real reports)

Building the OS layers:

* Pyglet has its own custom code for extracting information from header files
* The info is then made into the ctypes lib and manually cleaned up
* Then using the pure ctypes def, various parts of the pyglet framework is built up

In conclusion, Pyglet is:

* Old OpenGL ctypes binding that works on the target platforms
* Event-oriented framework with few documented interfaces to target platforms
* Somewhat like SDL for python, but hides lots of the details
* Kinda difficult to develop for

Where is Pyglet going?

Short answer, nowhere.

Community seems to have moved on, signs of life are minimal

	Current maintainer doesn’t seem interested in modern OSS norms

Leif’s Evaluation:

* Mobile killed it
* It had too much magic for noobs to really understand
* Where a person can read a SDL tutorial (there are many) and translate it to pygame, you can’t do that with pyglet (unless you count the opengl binding)

Do we think it can be revived?

Honest question.  Let’s pow-wow that a second

What are we getting into?

* Needs a new API that is friendly to pygame/sdl types who like to micromanage everything
* Needs more tests and a user friendly way to run and automate them
* Needs word of mouth to get people interested
* Eventually, the OpenGL layer needs to be reworked into OpenGL ES
* Needs a book and blog.  I’m serious.

My musings:

* Keep it all [imagine me waving my hands around] ‘kinda like pygame but better and also like SDL2’
* Lets just copy the SDL2 API, more or less
* Build the pyglet ‘app’ framework (its great.) on the new SDL-ified framework