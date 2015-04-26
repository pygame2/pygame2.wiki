**2014-09-30 02:00 UTC**

Review the previous week's progress
-----------------------------------

* rect.py got rekt
* color.py is mostly done
* project structure was refactored and improved
* travis-ci issues were resolved
* such planning. wow
* binary distributions of LibSDL2 created and added to repo (including many dependencies) WIP
* event module started, progress and tests pending display module
* Ideas for a sprite packer and AnimatedSprite classes. Possibly support animated gifs?

Plan a milestone (completed demo game, probably the monkey spanking AKA puncher game)
------------------------------------------------------------------------

1. v0.1.0 - pygame1 compliant monkey puncher
2. v0.5.0 - monkey puncher upgraded with pygame2 features (input abstraction, pytmx?, pyscroll?, resource manager, AnimatedSprite)
3. v1.0.0 - Platakart upgraded to pygame2 with all new modules in use and deployable using deploy script. ****_I mean, come on. if you can make a complete Platakart game then pygame2 must be ready for production._

Decide what to do for the display module vs. Window object implementation
------------------------------------------------------------------------

1. pygame1 video/display API going into compat.py only
2. singleton pattern to try to minimize global state
3. pygame2 display will be Window based, multi monitor support on day 1 yayyy!

Prioritize numpy support
------------------------

* How do we package it?
* At what point do we do this? which milestone?
* License conflicts?
* What about scipi? numpy guys sleep with scipi guys.
* Holding pattern until v0.5.0

Talk about skeleton example project that we'll clone for all of our examples.
------------------------------------------------------------------------

* wkmanire will just handle this. not many ways to set up an example project

where do examples go? Separate repos? Separate repo? Or part of pygame2 source?
------------------------------------------------------------------------

* bumped to next meeting, no clear answer was reached.

**Bitcraft**

1. monkey demo in pysdl2

**AlecksG**

1. monkey demo in pysdl2

**wkmanire**

1. compat.py, display.py, monkey demo in pysdl2
