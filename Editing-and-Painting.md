# Editing and Painting

## Editing

"Edit" above the 3D view shows the whole plate. Tap an object and drag it to move it. Plateful only slices after you
tap "Done".

- **Rotate** around X, Y and Z in steps of 15° and 90°. **Lay on face:** then tap the face that should be at the
  bottom.
- **Size** in % or as width/depth/height in mm, optionally without keeping the aspect ratio.
- **Arrange:** position X/Y, copy, arrange (all objects in rows in the middle), **Center** (the object or all objects
  to the middle of the bed), delete.
- **Many copies:** "Number of copies" and "Distribute" place the object on the plate as often as it fits (up to 100).
  The rest go onto more plates, which are printed one after another.
- **Reset** restores the position from the file. If something sticks out over the plate, "Done" is disabled.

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
