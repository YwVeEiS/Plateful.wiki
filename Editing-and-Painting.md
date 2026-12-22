# Editing and Painting

## Quick edit

The quick bar above the 3D view has the most common edits. Size, Rotate, Lay flat and Copies open a small panel, and
tapping the button again closes it. **More …** opens the full editor (below) on the matching tab. Center and Orient
act right away with one tap. On a phone the six buttons sit in two rows of three, on a wider screen in one row.

- **Size:** presets 50 · 75 · 100 · 150 · 200 %, or width/depth/height in mm. With the lock on, the size changes
  evenly.
- **Rotate:** ±90° around each axis. Smaller steps of 15° are under "More …".
- **Lay flat:** tap the face that should rest on the plate.
- **Copies:** enter how many pieces you need in total and tap "Arrange". If they don't fit on one plate, the rest go
  onto more plates, which are printed one after another.
- **Center:** moves all objects together to the middle of the bed, gaps stay. If they are already there, a short
  note says so.
- **Orient:** Orient automatically (see below).

A single object starts in the middle of the bed when the file opens, also a 3MF that was placed off-centre. Several
objects keep their arrangement, and Plateful never moves an object back after you moved it yourself. A 3MF project
with several plates stays as it is. One undo reverts the centring.

If the model is bigger than the bed, Plateful says so right when the file opens and offers **Fit to bed**. This
shrinks the model until it fits and puts it in the middle. One undo reverts it.

In a 3MF project with several plates, a note says before the first change that only this plate is printed after
editing.

**Keyboard (desktop):** R rotates 90° on the plate (Shift+R the other way), S opens Size, L opens Lay flat,
C centers, O orients automatically, Ctrl/⌘+D copies, Del deletes the selected object, Ctrl/⌘+Z undoes, Ctrl/⌘+Y or Ctrl/⌘+Shift+Z redoes. The shortcuts
don't fire while you are typing in a field.

## Orient automatically

**Orient automatically** ("Orient" in the quick bar, and in the full editor) lays the model down so it prints
with as little support as possible and stands safely. It works on the selected object, or on every object one by one
when nothing is selected. A short note says what it did, for example "Overhangs 12 cm² → 0 cm²", or "Already
oriented well" if nothing is better. One undo reverts it, like any other edit.

How it decides: Plateful tries the six main directions, the biggest flat faces and the faces of the biggest overhangs.
It rates each one by the overhang that would need support, whether the part stands safely (the centre of mass must
sit well inside the area that touches the bed, so tall thin parts are laid down), the height (a little, for print
time) and how big the face on the bed is. The calculation runs in the background and stops after 1.5 seconds with
the best result so far, so large models don't freeze the phone. Objects that would overlap after turning are arranged
anew.

The result can look worse than intended, for example with the nice top facing down. Then undo it or lay it flat by
hand.

## Editing

"Edit" above the 3D view shows the whole plate. Tap an object and drag it to move it, or pick it from the list at the
top of the panel ("All objects" means nothing is selected). Plateful only slices after you tap "Done".

Always in view at the top: **undo** and **redo** (up to 50 steps), **Copy**, **Lay flat** (then tap the face that
should be at the bottom), **Delete** for the selected object and **Orient automatically**.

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
- **Reinforce holes:** one button finds round holes of 2–25 mm (vertical and horizontal, through or blind, teardrops
  and hex nut traps included) and puts a modifier ring around each: 6 walls and 100 % infill, ring width half the
  diameter (3–6 mm). Good for screws and heat-set inserts. The rings are normal modifiers you can change or remove;
  pressing again adds no duplicates.
- **Layer height → Adapt layer height:** fine layers on flat slopes and curves, coarse ones on steep walls (like Orca's
  "Adaptive" plus "Smooth"). A slider goes from quality to speed; a chart shows the layer height over the object's
  height and the layer count. Height ranges with their own layer height keep it. With a prime tower all objects share
  one profile. "Reset" turns it off.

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
