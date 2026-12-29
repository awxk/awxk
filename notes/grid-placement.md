# When should two blocks look like one?

*A sample test plan for a grid-based building game. The blocks and drawings are original examples.*

Two matching column pieces should look continuous when stacked. Each piece still needs its own place in the grid so a player can move or remove it.

![Three states of two column pieces. They join when stacked, separate when placed side by side, and join again after undo.](../assets/column-check.svg)

## Three moves to test

1. **Stack.** Place one piece directly above the other. Hide the cap at the join. Select the top piece and check that the bottom piece stays put.
2. **Move.** Put the top piece in another empty ground cell. Both columns should now have visible caps. Neither should keep a seam or shadow from the old join.
3. **Undo.** Restore the stack. The shared cap should disappear again. Check selection a second time to catch duplicate or stale geometry.

## What to check under load

Keep the camera path, scene, device, and graphics settings fixed. Compare repeated placements in a sparse area and a dense one. Record frame times during the edit as well as after it settles. A still screenshot can show the seam, but it won’t show a hitch while the game updates nearby pieces.

[Back to Nick D.](../README.md)
