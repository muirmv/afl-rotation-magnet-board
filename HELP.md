# AFL Rotation Magnet Board Help

## What this app does

The AFL Rotation Magnet Board helps you set up your team board and manage planned rotations during a game.

Use the board to place player magnets in their starting positions. Use the rotation panel to choose which rotation is active, see which players should be on the bench, and edit the rotation plan.

Your changes are saved automatically in the browser you are using. Use `Save Team` to keep a backup file.

## Quick start

1. Open `index.html` in a browser.
2. Fill in the `Match Details` panel.
3. Drag player magnets around the board to place them.
4. Click a player magnet to edit that player in the `Selected Magnet` panel.
5. Use the `Rotation Plan` list, or `Prev` and `Next`, to choose the active rotation.
6. Check the `Active Rotation` panel to see the bench players and position moves.
7. Use `Rotations Image` to export the sideline rotation chart.

## Using the magnet board

Each player is shown as a magnet on the board. The magnet includes the player name, number, board position, and rotation role.

To move a player, drag their magnet to a new location.

To edit a player, click their magnet and use the `Selected Magnet` panel:

- `Name` changes the player name.
- `No.` changes the jumper number.
- `Group` changes the colour group: Back, Midfield, Forward, Interchange, or Emergency.
- `Board Position` changes the position text shown on the magnet.
- `Rotation Role` connects the player to the rotation plan.

The `Rotation Role` is important. The rotation plan uses role names such as `Wing Rotator`, `Back Rotator`, `Forward Rotator`, `FP/Second Ruck`, and `Mid/Fwd Rotator`. The app then finds the player who has that role.

If a bench role has no matching player, the active rotation will show `Unassigned`.

## Configuring rotations

Rotations are edited in the `Active Rotation` panel.

Choose a rotation by clicking it in the `Rotation Plan` list, or by using `Prev` and `Next`.

The editable fields are:

- `Quarter`: the quarter name, such as `Quarter 1`.
- `Note`: a short note for that quarter.
- `Time`: the time shown for the rotation, such as `5:00`.
- `Bench Roles`: the rotation roles that should be on the bench for this rotation.
- `Position Moves`: the move instructions for this rotation.

### Bench Roles

Enter role names separated by commas.

Example:

```text
Wing Rotator, Forward Rotator, Mid/Fwd Rotator, Back Rotator
```

Use rotation role names, not player names. The app will match each role to the player assigned to that role in the `Selected Magnet` panel.

If you rename or change a player's `Rotation Role`, update any matching `Bench Roles` and `Position Moves` text so the plan still lines up.

### Position Moves

Use simple move instructions that explain what should happen at that rotation.

Example:

```text
Back Rotator to BP. Wing Rotator to Wing. Mid/Fwd Rotator to Centre. Forward Rotator to FP.
```

For every rotation after `Quarter 1 0:00`, the app expects exactly 4 position moves. It counts moves by splitting the text at full stops, semicolons, or new lines.

If the move count is not 4, the rotation will be highlighted and the status will show something like `Move count 3/4`.

## Active Rotation panel

The top of the panel shows the selected quarter and time.

The bench list shows each bench role and the player currently assigned to that role.

The text fields below the bench list are editable. Changes are saved automatically and update the rotation list, active bench, board highlights, and image export.

Magnets that are part of the active rotation are highlighted on the board.

## Rotation Plan list

The `Rotation Plan` list shows each rotation in order.

Each item shows:

- the rotation time
- the quarter name
- the players who should be on the bench

Click any item to make it the active rotation.

If a rotation has the wrong number of position moves, it is highlighted so you can check it.

## Buttons

`Add Magnet` adds a new player magnet to the board.

`Save Baseline` saves the current board and rotation plan as the reset point. Use this after you have set up a team the way you want it.

`Save Team` downloads a JSON backup of the board, match details, magnets, and rotation plan.

`Import Team` loads a previously saved JSON backup.

`Reset` returns the board to the saved baseline. If no baseline exists, it returns the board to the built-in default setup.

`Board Image` exports the current magnet board as a PNG image.

`Rotations Image` exports the full rotation plan as a PNG image. The export uses player names in place of rotation role names where possible.

`Help` opens this help guide in a separate browser window or tab.

`Duplicate` copies the currently selected magnet.

`Delete` removes the currently selected magnet.

`Prev` moves to the previous rotation.

`Next` moves to the next rotation.

## Saving and backups

The app saves changes automatically in your browser.

Browser storage is convenient, but it is not a long-term backup. Use `Save Team` when you want to keep a copy, move the plan to another device, or protect your work before making major edits.

To restore a backup, use `Import Team` and choose the saved JSON file.

## Exporting images

Use `Board Image` when you want a picture of the magnet board.

Use `Rotations Image` when you want a sideline-ready rotation chart.

Before exporting the rotations image, check that the status says `Rotation plan ready`. If the app reports move-count issues, fix those rotations first.

## Common issues

If a bench player shows as `Unassigned`, check that the bench role text exactly matches a player's `Rotation Role`.

If the rotation export will not run, check the active rotation status. The app requires each rotation after `Quarter 1 0:00` to have exactly 4 moves.

If you want to start again from your prepared setup, use `Reset`. If you want the current setup to become the new reset point, use `Save Baseline` first.

If you are about to make big changes, use `Save Team` first so you have a backup.
