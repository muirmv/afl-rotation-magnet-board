# AFL Rotation Magnet Board Help

## What this app does

The AFL Rotation Magnet Board helps you set up your team board and manage flexible game-day rotations.

Use the board to place player magnets in their starting positions. Use the rotation builder to choose who rests, who moves, and who takes the ruck at each point in the game.

Your changes are saved automatically in the browser you are using. Use `Save Team` to keep a backup file.

## Quick start

1. Open `index.html` in a browser.
2. Fill in the `Match Details` panel.
3. Drag player magnets around the board to place them.
4. Click a player magnet to edit that player in the `Selected Magnet` panel.
5. Use the `Rotation Plan` list, or `Prev` and `Next`, to choose the active rotation.
6. Use the `Active Rotation` panel to set resting players, player moves, ruck changes, and notes.
7. Use `Rotations Image` to export the sideline rotation chart.

## Using the magnet board

Each player is shown as a magnet on the board. The magnet includes the player name, number, board position, and rotation role.

To move a player, drag their magnet to a new location.

To edit a player, click their magnet and use the `Selected Magnet` panel:

- `Name` changes the player name.
- `No.` changes the jumper number.
- `Group` changes the colour group: Back, Midfield, Forward, Interchange, or Emergency.
- `Board Position` changes the position text shown on the magnet.
- `Rotation Role` is still useful as a label on the magnet, but rotations are now managed by player name.

## Configuring rotations

Rotations are edited in the `Active Rotation` panel.

Choose a rotation by clicking it in the `Rotation Plan` list, or by using `Prev` and `Next`.

The editable fields are:

- `Quarter`: the quarter name, such as `Quarter 1`.
- `Note`: a short note for that quarter.
- `Time`: the time shown for the rotation, such as `5:00`.
- `Rest Window`: how long the rest or rotation period should run.
- `Ruck Player`: the player taking the ruck for this rotation event.
- `Ruck Frequency`: how often that ruck change should happen.
- `Resting Players`: any number of players who should be resting.
- `Player Moves`: any number of player-to-position moves.
- `Notes`: extra coaching notes for that rotation.

### Resting Players

Click `Add Rest` to add a player to the rest group for the active rotation.

You can add one player, four players, or any number that suits the rotation. This allows for straight swaps, larger group rotations, or staggered rests.

### Player Moves

Click `Add Move` to add a player move.

Choose the player, then type the on-field role or position they should move to.

Examples:

```text
Cooper Matthews to Centre
Xavier McCaig to Forward Pocket
Cooper O'Grady to Back Pocket
```

Moves are flexible. A player can move through backs, midfield, forwards, or ruck across the game if that is what you plan.

### Ruck Changes

Use `Ruck Player` to select any player as the rotating ruck.

Use `Ruck Frequency` to explain the pattern, such as:

```text
Every 5 minutes
Q3 only
As needed
Every second rotation
```

The ruck setting is separate from the rest and move rows, so you can record a ruck change without forcing a fixed bench swap.

## Active Rotation panel

The top of the panel shows the selected quarter and time.

The summary shows:

- resting players
- ruck change
- player moves

Magnets that are involved in the active rotation are highlighted on the board.

## Rotation Plan list

The `Rotation Plan` list shows each rotation in order.

Each item shows the time, quarter, resting players, and ruck player if set.

Click any item to make it the active rotation.

If a rotation is missing a player or move destination, it is highlighted so you can check it.

## Buttons

`Add Magnet` adds a new player magnet to the board.

`Save Baseline` saves the current board and rotation plan as the reset point. Use this after you have set up a team the way you want it.

`Save Team` downloads a JSON backup of the board, match details, magnets, and rotation plan.

`Import Team` loads a previously saved JSON backup.

`Reset` returns the board to the saved baseline. If no baseline exists, it returns the board to the built-in default setup.

`Board Image` exports the current magnet board as a PNG image.

`Rotations Image` exports the full rotation plan as a PNG image.

`Help` opens this help guide in a separate browser window or tab.

`Duplicate` copies the currently selected magnet.

`Delete` removes the currently selected magnet.

`Prev` moves to the previous rotation.

`Next` moves to the next rotation.

`Add Rest` adds a resting player row to the active rotation.

`Add Move` adds a player move row to the active rotation.

`Remove` deletes a rest or move row.

## Saving and backups

The app saves changes automatically in your browser.

Browser storage is convenient, but it is not a long-term backup. Use `Save Team` when you want to keep a copy, move the plan to another device, or protect your work before making major edits.

To restore a backup, use `Import Team` and choose the saved JSON file.

## Exporting images

Use `Board Image` when you want a picture of the magnet board.

Use `Rotations Image` when you want a sideline-ready rotation chart.

The rotation export includes each event's rest group, ruck setting, player moves, and notes.

## Common issues

If a rotation is highlighted, check that each move has both a player and a destination.

If a player shows as missing, they may have been deleted from the board after being used in a rotation.

If you want to start again from your prepared setup, use `Reset`. If you want the current setup to become the new reset point, use `Save Baseline` first.

If you are about to make big changes, use `Save Team` first so you have a backup.
