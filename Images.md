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
