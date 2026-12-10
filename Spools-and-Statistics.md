# Spools and Statistics

## Spools (Spoolman)

Plateful uses [Spoolman](https://github.com/Donkie/Spoolman) instead of its own spool list. Set the address, the
default price per kg and the currency under More → Plateful settings → Spools. Without an address, the spool features
are off.

- **Spools with a chip** are created by Plateful as soon as a printer reports them: Bambu RFID (with remaining
  weight) and U1 cards. U1 cards don't report the remaining weight, so new spools are listed under "How much is
  left?" until you confirm the amount once.
- **Spools without a chip** are assigned to a slot on the printer page with "Spool". The assignment applies until
  something else is loaded there.
- **Usage:** after every print from Plateful (cancelled prints proportionally), Plateful books grams and cost. For
  Bambu printers it also books the usage in Spoolman; the U1 does that itself.

The print summary shows the estimated cost and warns you when a spool won't be enough (missing grams and slot).
This never blocks a print: you can start it anyway, the printer pauses when the spool runs out.

## Statistics and history

More → Statistics and history (also from the printer page): for 30 days, 12 months or all time, per printer or in
total. It shows the number of prints, success rate, print time, filament, cost, filament per month, materials with
colors, the most printed models and the history. An entry in the history opens "Print again".

Only prints started from Plateful are counted.
