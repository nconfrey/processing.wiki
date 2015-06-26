> **This page is a DRAFT.** Contents will change!

***

> This document summarizes major changes in Processing between versions 2.0 and 3.0. If you are updating code from 1.x to 2.x, please instead reference [Changes in 2.0](https://github.com/processing/processing/wiki/Changes).

***

This used to work, and now it doesn't.
--------------------------------------

The Processing Language changes as the software evolves. Some of the most important changes are presented on this page. For each release, read the [revisions.txt](https://github.com/processing/processing/blob/master/build/shared/revisions.txt) file (included with the download) to see what's changed since the release before it. This is where you go if your code stops working in the most recent release, or if you want to know if your favorite bug has been fixed. If you don't want to download first, you can read the most recent version [here](https://github.com/processing/processing/blob/master/build/shared/revisions.txt).



Changes in Processing 3.0
-------------------------

### The Big Stuff

-   **New editor** - The main editor window now includes:
   - 

-   **High-res display support** – New methods `pixelDensity()` and `displayDensity()` make it easier to create sketches that will run nicely on high-res ("Retina") displays. It sounds so simple when I put it like that, but this is a really big deal.

-   **PApplet is gone** – PApplet is no longer the base class name, so any sketches that reference it will need to be updated.







### New

- `fullScreen()` method makes it much easier to run sketches in, well, full-screen mode.

- The PVector class now supports chaining methods.

- SVG export library.

- New `settings()` method that is called secretly by the preprocessor. This won't affect 99% of people, but if you are one of the 1%, you should know that `settings()`, in turn, now calls `size()`.

- Updated application icons.



### Changed

- `smooth()` and `noSmooth()` can only be used in `setup()`, and only once per sketch.

### Removed

- x


### Known Issues and What's Coming

- x