```
      _   _ ____
     | | | |  _ \ ___   __ _ _   _  ___
     | | | | |_) / _ \ / _` | | | |/ _ \
     | |_| |  _ < (_) | (_| | |_| |  __/
      \___/|_| \_\___/ \__, |\__,_|\___|
                       |___/
   o()xxxx[{:::::::::::::::::::::::::::::>

   ------------------        -------------
   |.......=........|        |...........|
   |..?.......@.....+########+.....%.....|
   |.........B..*...|        |......L....|
   ------------------        -------------

              UltraRogue 1.0.7
        by Herb Chong, February 2005

     based on Advanced Rogue (1984-1985)
      by Michael Morgan and Ken Dalka,
   Super-Rogue (1984) by Robert D. Kindelberger,
      and Rogue (1980-1981) by Michael Toy,
        Ken Arnold and Glenn Wichman
```

UltraRogue is a dungeon game in the line of Rogue, written by Herb
Chong. You choose one of ten character classes, from fighter to ninja,
and go down through fifty levels of rooms, mazes and throne rooms, past
trading posts and monsters that cast spells and summon others, to bring
back the Amulet of Yendor and the other artifacts.

This is UltraRogue 1.0.7, released February 14, 2005: Herb's 1.06
with the fixes made since.

What is different from 1.06:

- Keys are read through the curses windows, and ^L redraws the screen
  as ^R does.
- At the trading post, buying something resets the blessed or cursed
  choice for the next purchase, selling no longer crashes, and the
  post's heading is redrawn after each screen.
- Saved characters are kept in the home directory and numbered 1 to 10
  everywhere.
- Interrupt is handled, backspace and delete both erase, the screen is
  put back after an inventory, and a list of several pages no longer
  clears the screen.
- Asked to choose an item, the game lists the kinds there are to choose
  from and says when there are none.
- The tombstone waits for Return.
- The source comes with Herb's change log (history.txt) and a manual
  page (urogue.6).
