# Troubleshooting

For problems with the printed part itself (strings, warping, gaps …) use the [[Print Failed Help]].

| Problem | Cause and fix |
|---|---|
| Page doesn't load | Is the `plateful-webapp` container running? Over a domain: does the DNS entry point to the server or reverse proxy? From outside: is the VPN on? |
| Printers aren't found | Both containers need `network_mode: host`. Docker Desktop on macOS/Windows doesn't support it fully. Enter the printer by IP address. |
| Bambu printer "unreachable" | Is LAN mode with developer mode on? Is the access code still current? The P1S only accepts a few MQTT connections: Bambu Studio, the phone app or a dev backend can use them up. |
| Bambu printer doesn't accept jobs | In cloud mode it rejects them; LAN mode is required. |
| "The printer reports an error" when starting on a Bambu after a cancelled or failed print | The printer stays in FAILED until the next print. Fixed after v0.1.0: Plateful treats a cancelled print as idle and lets a new print start. Update to the latest version. |
| "Sending to the printer did not work" on an X1C (job error `426 Failure reading network stream`) | Fixed after v0.1.0: Plateful now ends the FTPS upload with a TLS close_notify. Update to the latest version. |
| Objects from another printer aren't centered | Orca shifts projects made for other beds by half the size difference. Use Edit → Arrange → Center. |
| "Something went wrong" when slicing on the device | Restart the app. Switching to "On the server" under More always works. |
| Empty layer preview | Slice again. |
| Slicing fails | The log is in `plateful-data/slices/<id>/`. "Profile missing": check the Orca profiles in the image. |
| "Preparing didn't work" for one plate of a project, `Exit -11` in the slice log | Orca crashed on another plate of the project (seen with Bambu Studio 2.4 projects). Since v0.1.2-7 Plateful then slices the wanted plate alone, so the other plates still work. A plate that crashes on its own can't be sliced with this Orca version; open the project in Orca or Bambu Studio and fix that plate there. Objects sunk below the bed (Bambu Studio) crash this Orca version; since v0.1.2-13 Plateful flattens the part below the bed before slicing, as Bambu Studio prints it. |
| A Bambu Studio project takes many times longer and needs far more filament than in Bambu Studio, with a prime tower although the plate has one colour | Up to v0.1.2-8 Plateful printed supports set to "default" in filament 1, which meant a filament change and a purge on every layer. Fixed in v0.1.2-9: slice the plate again. |
| A Bambu printer (seen on the X1C) warns that the file was sliced for another printer and waits for a confirmation | Up to v0.1.2-14 the print file named no printer model (for plates other than the first). Fixed in v0.1.2-15: slice again; files sliced before still show the warning. |
| A Bambu printer starts another plate than the one chosen | v0.1.2-7 to v0.1.2-18 put the G-code of every plate into the print file. Fixed in v0.1.2-19: slice again. |
| An X1 pauses right at the start: the nozzle setting doesn't match the slicing file (0500803C) | Up to v0.1.2-20 the print file didn't describe the nozzle. Fixed in v0.1.2-21: slice again. If it still shows, check the nozzle type and diameter set on the printer. |
| Printer shows only "Paused" | The printer card shows why: the printer's message (Klipper) or the Bambu HMS code, with an explanation and "What to do?" and a link to the Bambu wiki. The Bambu texts need a current backend image. |
| Bambu error 0300-8009: heatbed temperature malfunction | A printer fault, not the file: turn the printer off and on again; if it stays, check the heatbed cable. |
| "Settings from the file" prints with the wrong material (e.g. PETG temperatures for PLA) | Up to v0.1.3-5 the file's filament profiles were kept even when another material was chosen. Fixed in v0.1.3-6: slice again. |
| A job shows as done right after starting (Bambu) | Up to v0.1.3-7 Plateful took the printer's FINISH from the previous print for the new job. Fixed in v0.1.3-8. |
| No "Objects" button while printing | Only shown with two or more objects. Klipper needs "label objects" in the profile; for Bambu the print has to come from Plateful (the outlines come from its slice). |
| Android app shows no notifications | Allow notifications for Plateful (Android settings → Apps → Plateful). Open the app once while printing: only then the fast check starts; otherwise it checks only every 15 minutes. Needs v0.1.3-10 on the server and in the app. |
| New version doesn't show up | Did `docker compose pull` fetch a new image? Recreate the containers with `docker compose up -d`. Open apps reload on their own. |
| Failure detection test fails | The ML API fetches the image from Plateful itself (port 8321 on the LAN). A reverse proxy with an access list often blocks requests from the Docker network. Check the address and token. |
| MakerWorld download doesn't work | The token under More → Accounts has expired. Enter a new one. |
| Own profile prints differently than expected | In the profile editor, choose the printer under "Values for": it shows the base and whether a substitute profile is used (see [[Profiles]]). |
| Android app can't be updated | The new APK was signed with a different key or has a lower version code. Uninstall first (this deletes the local data) or build with the same keystore and a higher `PLATEFUL_VERSION_CODE`. |
| Mac app "is damaged" or won't open | The app is not notarized: System Settings → Privacy & Security → Open Anyway, or `xattr -dr com.apple.quarantine /Applications/Plateful.app`. |
