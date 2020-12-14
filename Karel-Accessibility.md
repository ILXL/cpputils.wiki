# Accessibility

Karel is a graphical program and therefore needs a few accessibility features to make it useful to all students.

## Export to CSV

If you would like to view Karel's world in a spreadsheet instead of an image (which may be helpful for screen-reader users), add the following line to ``main.cc`` between ``LoadWorld`` and ``KarelProgram``:

```cpp
EnableCSVOutput();
```

This will generate a file, ``karel.csv``, which is a representation of Karel's world in spreadsheet form. Karel will wait for you to enter any character on the command line to take the next action, and each time it takes an action it will update ``karel.csv``. There is a key within the spreadsheet explaining how to interpret it.

// TODO: Example CSV in table form.

## Control animation rate

If you would like control over the rate at which Karel executes you can add the following line to ``main.cc`` between ``LoadWorld`` and ``KarelProgram``:

```cpp
EnablePromptBeforeAction();
```

This will cause Karel to wait for you to enter any character in the command line before taking the next action.
