# Editing and Painting

## Editing

"Edit" above the 3D view shows the whole plate. Tap an object and drag it to move it, or pick it from the list at the
top of the panel ("All objects" means nothing is selected). Plateful only slices after you tap "Done".

Always in view at the top: **undo** and **redo** (up to 50 steps), **Copy**, **Lay flat** (then tap the face that
should be at the bottom) and **Delete** for the selected object.

- **Rotate:** turn on the plate, tilt forward/back or tilt sideways, in steps of 15° and 90°. Without a selection it
  applies to all objects.
- **Size** in % or as width/depth/height in mm, optionally without keeping the aspect ratio.
- **Position:** X/Y of the selected object, **Auto arrange** (all objects in rows in the middle) and **Center** (all
  objects together to the middle of the bed).
- **Copies:** "Number of copies" and "Distribute" place the selected object on the plate as often as it fits (up to
  100). The rest go onto more plates, which are printed one after another.
- **Reset all** restores the position from the file. If something sticks out over the plate, "Done" is disabled.

In 3MF projects with several plates, only the selected plate is edited.

## Cutting

Edit → Cut splits the selected object horizontally (rotate it first for an angled cut). Plateful closes the cut faces
and places the upper part next to it, upside down. The result is saved to the library as a new 3MF "… cut". Paint
and project settings are lost.

## Parts and height ranges

Edit → Parts:

- **Modifier** (yellow): its own infill, walls or a different filament inside a box, cylinder or sphere.
- **Negative part** (red): is cut out.
- **Text:** raised (nice in a second filament) or engraved.
- **Height ranges:** a different layer height, infill or filament only between two heights.

## Painting

"Paint" paints directly on the model (STL, OBJ, 3MF):

- **Color:** the color swatches are the tools or AMS slots. A new color becomes a new filament (up to 16).
- **Supports:** enforce (green) or block (red). If supports are off, Plateful only supports the green areas.
- **Seam:** enforce (blue) or block (orange).

Tools: brush (0.5 to 20 mm), fill (up to edges sharper than 30°), eraser, undo and "clear all". Dragging on the model
paints, dragging next to it rotates the view. Existing paint from Bambu Studio or Orca is kept.

## Mixed colors

Under "Colors", "+ Mixed color" creates a color from two filaments (Snapmaker Orca "Color Mixing"). The two
alternate layer by layer, and you can set the ratio (5–95 %). You can give a mixed color to the whole model, or to a
part or a height range in the editor under "Parts". Up to 8 mixed colors.
