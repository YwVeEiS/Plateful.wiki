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

The print summary shows the estimated cost, split into filament and electricity ("≈ 0.84 € (0.61 € filament +
0.23 € electricity)"), and warns you when a spool won't be enough (missing grams and slot).
This never blocks a print: you can start it anyway, the printer pauses when the spool runs out.

## Statistics and history

More → Statistics and history (also from the printer page): for 30 days, 12 months or all time, per printer or in
total. It shows the number of prints, success rate, print time, filament, cost (filament + electricity), cost per
month stacked by filament and electricity, materials with colors, a line per printer (success rate, average cost per
print, kWh), the most printed models and the history with the cost split per print. An entry in the history opens
"Print again", the light bulb next to it the [[Print Failed Help]].

Finished prints rated "Something went wrong" don't count as a success and are marked in the history.

Only prints started from Plateful are counted.

## Electricity cost

Electricity is an estimate: power of the printer × print time × price per kWh. Cancelled prints count with their real
duration, the print summary uses the planned time.

- **Price per kWh:** More → Plateful settings → Electricity (default 0.35).
- **Power while printing (W):** in the printer settings (gear on the printer page). Leave it empty for the model's
  default: Bambu P1S 110 W, X1C 120 W, Snapmaker U1 130 W, Prusa MK4/CORE One 90 W, others 120 W (average while
  printing PLA).

Nothing is stored: when you change the price or the power, the statistics recalculate older prints too.
