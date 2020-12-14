## Usage

[image.h](https://github.com/ILXL/cpputils/blob/master/graphics/image.h) provides a ``Color`` class and an ``Image`` class. Images can
be loaded from file or created. Users may access and set per-pixel color data. Image can be modified
by manipulating them at the pixel level, as well as by drawing lines, circles, rectangles and text.
Images can be displayed and saved as bitmaps (an uncompressed format).

[image_event.h](https://github.com/ILXL/cpputils/blob/master/graphics/image_event.h) provides a ``MouseEvent`` and a ``MouseEventListener`` interface. Extend the ``MouseEventListener`` interface and implement ``OnMouseEvent``. To begin receiving mouse events, use  ``Image::AddMouseEventListener`` to register for mouse events, and enter the event loop with ``Image::ShowUntilClosed``. Note you will need to use ``Image::Flush`` (and ``cout::flush``) to ensure updates are noted after calling ``Image::ShowUntilClosed``.

## Development

image.cc is backed by [CImg](cimg.eu), an open-source C++ image processing library. To update CImg.h
to the latest, run ``make update_cimg`` in graphics/.

It would be possible to back image.cc with some other implementation, for example Skia or OpenGL.
CImg was chosen because it is relatively light-weight, as all the implementation is contained within
the CImg.h header.

## Writing graphical assignments

### Example graphical assignments from CPSC121-2020F:
* Instructor code handles graphical component:
  * [Graphical pizza order](https://github.com/ilxl-ppr/graphical-pizza-order)
  * [Tic tac toe](https://github.com/ilxl-ppr/tic-tac-toe)
  * [Among Us: Inheritance and Composition](https://github.com/ilxl-ppr/among_us_inheritance)
  * [Clickable button inheritance](https://github.com/ilxl-ppr/clickable_button_inheritance)
  * [Accessible buttons](https://github.com/ilxl-ppr/accessible-buttons)
  * [Maze](https://github.com/ilxl-ppr/maze-files)
* Pixel manipulation
  * [Desaturate image](https://github.com/ilxl-ppr/desaturate-image)
  * [Mirror image](https://github.com/ilxl-ppr/mirror-image)
  * [Friendly robot](https://github.com/ilxl-ppr/robot-class)
  * [Paint project milestone 2: flood fill](https://github.com/CSUF-CPSC121-2020F/starter_paint02)
* Drawing shapes
  * [Hex color swatch generator](https://github.com/ilxl-ppr/hex_color_swatch_generator)
  * [Colorful bubbles](https://github.com/ilxl-ppr/colorful-bubbles)
  * [Sierpinski's Carpet](https://github.com/ilxl-ppr/sierpinskis-carpet)
  * [Breakout with Objects](https://github.com/ilxl-ppr/breakout-objects/)
  * [Paint project milestone 1: pencil and brush](https://github.com/CSUF-CPSC121-2020F/starter_paint01)
* Animation
  * [Progress bar](https://github.com/ilxl-ppr/progress-bar)
  * [Animated rainstorm](https://github.com/ilxl-ppr/raindrops)
* Mouse events
  * [Bouncing bubbles](https://github.com/ilxl-ppr/bubble-bouncers)
  * [Paint project milestone 4](https://github.com/CSUF-CPSC121-2020F/starter_paint04)
  * [Paint project milestone 6](https://github.com/CSUF-CPSC121-2020F/starter_paint06)

### Writing unit tests for graphical programs 
