# Minecraft TP Client

A small client for teleporting to and tracking coordinates on a Minecraft server, packaged as a
LibreKitten project file (`MC TP client spooky.lb`).

## Using it

The client is a LibreKitten project, not a plain script, so it needs the LibreKitten editor:

1. Open <https://librekitten.org/editor.html>.
2. Choose **File → Load from your computer**.
3. Pick `MC TP client spooky.lb`.
4. Run it from the editor.

## What it does

- Teleports you to a saved set of coordinates.
- Tracks and reports another player's coordinates.

## Notes

- `.lb` is a zip archive containing `project.json` and assets — that's why it looks like binary
  data in a text editor. Don't try to edit it by hand; open it in LibreKitten.
- Only the compiled project is checked in. There's no readable source in this repo yet, so the
  code isn't reviewable or patchable here. Exporting the project as source would be the next
  improvement.
