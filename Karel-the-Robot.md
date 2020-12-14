## Overview 

Karel lives in a two-dimensional grid where (1, 1) is at the bottom left corner. Karel has a position and an orientation in the grid (north, east, south or west).

Each square of the grid may contain one or more beepers, or no beepers at all. Karel has a bag of beepers which may be empty or may contain many or even infinite beepers.

Karel can move one cell and turn left. Karel can put down a beeper or pick up a beeper. In addition, Karel is able to check state of the area around themselves.

Cells may be separated by walls. Karel cannot move through walls or off the edge of the world.

Karel has four actions:

```cpp
void Move();
void TurnLeft();
void PutBeeper();
void PickBeeper();
```

Karel has several booleans for getting robot state:
```cpp
bool FrontIsClear();
bool FrontIsBlocked();
bool LeftIsClear();
bool LeftIsBlocked();
bool RightIsClear();
bool RightIsBlocked();
bool HasBeepersInBag();
bool NoBeepersInBag();
bool BeepersPresent();
bool NoBeepersPresent();
bool FacingNorth();
bool NotFacingNorth();
bool FacingEast();
bool NotFacingEast();
bool FacingSouth();
bool NotFacingSouth();
bool FacingWest();
bool NotFacingWest();
```

``robot.h`` provides a Karel the Robot implementation in C++. This is functional programming: simply ``#include "cpputils/karel/karel.h"`` and call the Karel functions in the global namespace.

## Example program

```cpp
#include "cpputils/karel/karel.h"

void TurnRight() {
  TurnLeft();
  TurnLeft();
  TurnLeft();
}

void KarelProgram() {
  while(FrontIsClear()) {
    Move();
  }
  TurnRight();
  Move();
  TurnLeft();
  Move();
  PickBeeper();
  TurnLeft();
  TurnLeft();
  while(FrontIsClear()) {
    Move();
  }
  TurnRight();
  Move();
  TurnRight();
}

int main() {
  LoadWorld("worlds/CollectNewspaperKarel.w");
  KarelProgram();
  Finish();
  return 0;
}
```

## Accessibility 

Karel is an animated graphical program, so some a11y features are available to make it useful to more students: 
See https://github.com/ILXL/cpputils/wiki/Karel-Accessibility

## Building

Compile (from the directory containing cpputils) with:

``clang++ -std=c++17 test.cc cpputils/karel/karel.cc cpputils/karel/src/robot.cc cpputils/graphics/image.cc -o main -lm -lX11 -lpthread``

A few more flags are needed in Mac.

## For instructors

Instructors should call ``LoadWorld`` before student code and ``Finish`` after.

```cpp
void LoadWorld(std::string filename);
void Finish();
```

For example,

```cpp 
int main() {
  // LoadWorld should always be the first Karel function called or the Robot instance will initialize with a default world.
  LoadWorld("worlds/karel.w");

  // Optional: Configure a11y here.
  // EnableCSVOutput();

  // Execute student code. Recommend that KarelProgram is in a file 
  // program.h/program.cc which can be #included by unit tests for separate testing.
  // Unit tests for Karel do not work on main().
  KarelProgram();
  Finish();
}
```

### World files

Same as Stanford 106A. 
* `Dimension` must be the first line, and is width x height. `Dimension` is required.
* `Wall` specifies a single with the cell and the side of the cell that has that wall, i.e. `(3, 2) west` means there is a wall on the west side of cell x = 3, y = 2. You can have more than one wall in a cell, but each must be on its own row.
* `Beeper` specifies one or more beepers with the cell and the beeper count, i.e. `(4, 2) 3` means three beepers at x = 4, y = 2.
* `Speed` is a multiplier, speeds near 0 are extremely slow and speeds can be much greater than 1.
* `Karel` specifies the starting position and orientation of Karel.

`CollectNewspaperKarel.w`:

```
Dimension: (7, 5)
Wall: (3, 2) west
Wall: (3, 2) south
Wall: (3, 3) west
Wall: (3, 4) west
Wall: (3, 5) south
Wall: (4, 2) south
Wall: (4, 5) south
Wall: (5, 2) south
Wall: (5, 5) south
Wall: (6, 2) west
Wall: (6, 4) west
Beeper: (6, 3) 1
Karel: (3, 4) east
Speed: 1.00
```

### Unit testing

See ``src/test/karel_unittest.cc``

Must get robot instance with enable animations set to false -- so unittest shouldn't run over code that does Setup -- must set up at the beginning of each test instead.

TODO(katie)