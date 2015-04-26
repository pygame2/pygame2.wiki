**2014-09-23 02:00 UTC**

## Dev Environment

* virtualenvwrapper
* virtualenv
* nose
* nose-cov
* pypy3 2.3.1
* SDL2 (latest)
* (pysdl2, pygame2-cffi, pysdl2-cffi, pygame-cffi) undecided
* All commits go to the develop branch
* All commits should reasonably be committed with unit tests
* Unit tests can be failing in develop, but they should cover the code that is added

`    def test_some_foo(self):`
        `"""Make sure that the foo can bar the waz"""`
        `call_some_function()`
        `raise NotImplementedError()  # Do this if you’re not ready to test the function/class whatever yet`

## Documentation

* sphynx (documentation)
* Auto-docs for public members (functions, constants, classes)
* All modules must have a sphynx compliant header
* We need to pick a license and apply that to all of the source files (I think sphynx can do this for us maybe)

## Continuous Integration

* travis-ci for both develop and release branches

## Distribution Model

### pygame2

Single archive file which can be expanded into the FS, added to the path and then immediately consumed by the developer -- bundled with static libs

### games built with pygame2

One of:

1. An archive that can be extracted that has a "rungame.something" in it that you can double click

2. An actual OS targeted binary that can just be executed by the OS

## Testing Goals

* 100% test coverage of all public facing interfaces

* random coverage of any example code, if any coverage at all

## Target Platforms

* Debian Linux x86-64
* Windows (7.1, 8.whocares) 32-bit and 64-bit for now
* MacOS X Large Feline

## Project/Community Website

* Issue tracking on github
* curated list of well known game dev modules
* github/bitbucket project listing (no hosting the code like pygame.org does)
* project blog
* not half-brained tutorial section (some kind of progressive teaching system for pygame2)
* WiKi that addresses common gaming problems (collision detection, point to point movement, pathing, etc… with examples that use pygame)
* Tutorials tied to versions of pygame2
* Documentation Hosting (API)
* Up to date How-To-Hack instructions for working from each target platform. This is how to work on pygame2, not how to make things with it

## Short and Mid-Term Goals

Focus on maintaining compatibility with pygame

**Bitcraft**

1. Study virtualenvwrapper
2. Study standard lib unittest library
3. Get pygame2 nosetests running

**AlecksG**

1. Start translation of color module to pygame2 (with tests please)

**wkmanire**

1. Complete rect implementation
2. Figure out how to produce pygame2 dev archive

**ItsMeLenny**

1. **Make funny jokes about pygame2**

