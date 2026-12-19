# Frog Pilot 1.0.6

Plan a trip across the sector, compare fuel costs and let your fleet fly from stop to stop. Frog Pilot handles routine jumps, steers around hazards and opens interactions when you arrive.

## Install

1. Close Starsector **0.98.5a-RC10**. Remove any older Frog Pilot folder and extract the release ZIP into `mods`. Check for `mods/FrogPilot/mod_info.json`.
2. Enable **LazyLib 3.0**, **PatchLib 1.1.2**, **StarUILib 1.0.0-alpha.4** and **Frog Pilot**.
3. With **LunaLib 2.1.0**, press **F3** and select Frog Pilot. Without LunaLib, edit `data/config/frog_pilot.json` and reload your save.

## Plan your first trip

Right-click your first destination, then **Ctrl + right-click** each additional stop. The upper-right panel on the campaign screen and map lists your route in travel order. The full route appears on the sector map by default.

Queue systems, planets, stations, gates, jump points, salvage, other fixed objects or coordinates. Moving fleets cannot be queued. The default limit is **10 stops**, including the current one. Set it anywhere from 1 to 15. Lowering the limit keeps existing stops.

| Control | What happens |
| --- | --- |
| Right-click with zero or one stop | Starts a route or replaces the single stop. |
| Right-click with two or more stops | Flies a temporary course and keeps your queue on hold. |
| Ctrl + right-click | Adds a stop at the end. If the queue is empty, an eligible existing course becomes the first stop. |
| Drag a row onto another row | Moves the stop there. Drop outside the list to cancel. |
| Double-click a row | Removes that stop. Removing the first stop changes the destination. |
| Take manual control | Suspends the queue and keeps the route preview visible. |
| **Resume** or **A** on the campaign screen | Returns to the queue. Saved routes always load paused. During a fuel hold, this attempts the current leg anyway. |
| **Clear** → **You Sure?** | The second click empties the queue and cancels the active course. Changing the queue or leaving the panel cancels confirmation. |

## Read the panel

A **green Frog Pilot title** means autopilot is engaged. The count shows stops remaining and capacity, so **3/10** means three stops remain with a limit of ten. **`>`** marks the first queued stop. Numbered rows follow it. The highlighted row while dragging shows where the stop will move.

| Status | Meaning |
| --- | --- |
| Queue empty | No stops remain. The panel collapses. |
| Preparing route / Navigating / To … | The pilot is calculating a route or following a course. |
| Approaching gate, Bifrost or wormhole / In transit | The fleet is approaching or using a connection. It keeps the final destination queued. |
| Paused / Temporary course | The queue is suspended. Resume to return to the first stop. |
| Waiting for interaction / Waiting for campaign | A dialog, menu or battle is holding up travel. |
| Insufficient fuel | The pilot has stopped. Refuel or press **A** to attempt this leg. |
| Low fuel • override active | The fleet is proceeding despite the shortage. Jump costs and safety checks still apply. |
| No route | With automatic skipping off, resume to retry or remove the stop. |

## Read the map

| Indicator | Meaning |
| --- | --- |
| Green arrows | Flying to a destination, including the leg after transit. |
| Orange arrows | Approaching a standard gate or wormhole. |
| Blue arrows | Approaching a Bifrost gate. |
| Red arrows | The next waypoint needs more fuel than you carry. Red takes priority even during an override. |
| Player-color circles / cyan circles | Predicted standard transit / Bifrost transit. |

**Sector route display** controls the extra lines. **2** shows the full queue, **1** shows only the next route and its transit, and **0** leaves the game's course visible. The system map shows local legs between stops that may share one sector position. You can toggle local routes, transit markers and course colors separately.

## Automatic navigation

Frog Pilot steers the fleet between stops, including on ordinary plotted courses.

### Hyperspace and travel abilities

- **Storms and deep hyperspace.** The fleet slows before storm cells or detours if the extra distance is within your limit (15% by default). Once committed to a crossing, it continues through at reduced speed. On long trips it also checks whether going around deep hyperspace would be faster.
- **Slipstreams.** The pilot rides a favorable stream when it saves at least 10% of the trip by default. It chooses an exit and corrects sideways drift. You can disable automatic entry and keep exit assistance.
- **Reverse Polarity.** The pilot reverses an opposing stream when doing so is faster and combat readiness (CR) allows it. Switching inside a stream costs fuel and CR. Without the ability, the fleet avoids the stream or crosses at a gap or weak point.
- **Sustained Burn.** The pilot uses it for long trips and slipstream travel unless a stronger hostile fleet is close. Turn off Sustained Burn or Reverse Polarity yourself to keep that ability off until the target changes.

### Hazards and escape

- **Stars, black holes and coronas.** The pilot skirts hazards. For a destination inside a corona, it follows the edge to a short approach and switches off Sustained Burn before entering. A course to the star or black hole itself ends outside the hazard.
- **Asteroids and hostiles.** The fleet slows in asteroid belts and fields or goes around when faster. It steers around stronger hostile fleets that can detect you and passes weaker fleets.
- **Getting stuck.** After four seconds without enough progress against a corona, black hole or pulsar beam, the pilot starts by switching off Sustained Burn. If still stuck, it can use Emergency Burn when every ship has enough CR. A persistent pulsar trap can trigger Transverse Jump at normal cost. The pilot respects Go Dark.

### Jumps and manual control

- **Routine jumps** use the game's normal fuel and jump pay rules. Hostile exits, unstable points, multiple exits, low fuel and special interactions can still require confirmation. A course ending at the arrival jump point won't send you straight back.
- **Pulsar beams.** If a beam covers the far side of a jump point, gravity well or wormhole, the fleet can wait up to ten in-game days for it to pass before proceeding.
- **Transponder.** During queued travel, automatic control turns it off in hyperspace and on for system entry. You still get a warning if activation could reveal hostile actions.
- **Taking control.** Hold a mouse button or the slow-movement key to interrupt steering. After a manual Transverse Jump, the fleet can wait with its course intact. Press **A** to resume.

## Routes and arrivals

Frog Pilot compares direct travel with nearby eligible gate pairs and linked wormholes. It counts the fuel needed to reach the entrance, make the transit and fly from the exit to the destination. Ties favor direct flight. The pilot checks nearby pairs, so it can miss a cheaper pair farther away.

- **Standard gates** connect to other scanned, active standard gates. The pilot protects mission interactions and avoids gates in pulsar systems by default.
- **Bifrost gates** connect within their own network. Transit costs no fuel, but the pilot checks access, supply and cooldowns.
- **Wormholes** require a Wormhole Scanner and a stable, linked route. Intermediate jumps and transits use no extra waypoint slots.

A system-only stop completes on entry. At a planet, station, wreck or other interactable destination, the waypoint completes when its dialog opens. Travel resumes after you close it. Coordinates and objects without dialogs advance automatically. The pilot skips missing or unreachable stops by default and keeps stops when fuel is low.

## Customize your pilot

In **Targets**, choose which objects receive assisted steering. Planets, colonies, stars, stations, warning beacons, abyss objects, jump points, gates and systems are enabled by default. Salvage and fleets use the game's steering by default. You can queue fixed salvage even with its steering assistance off. General star and corona avoidance can still apply to disabled categories.

Adjust detour limits, slipstream savings, hazard margins, ability use, jump behavior, automatic interactions, queue capacity and route displays in settings. Enable **Debug log** for navigation details in `starsector.log`.

## Optional mod support

| Mod | What Frog Pilot uses |
| --- | --- |
| Auto Colonies | **Home** plots a course to your capital or its replacement. The key is configurable. |
| SEEKER | Enhanced Sustained Burn and Enhanced Emergency Burn. Asteroid slowdown is skipped while enhanced impact protection is active. |
| Random Assortment of Things | Abyssal Burn and storm slowdown in the Abyssal Depths. Settlement Gate Beacons can serve as exits. |
| Industrial Evolution | Avoidance of hostile minefields, incoming meteors and predicted mortar impacts. |
| AoTD Vaults of Knowledge | Bifrost routing with a Bifrost Control Center and eligible gates in active sections. |

## Optional test command

With Console Commands installed, `ActivateAllGates` unlocks and scans standard gates and reports available Bifrost entrances. **Use a disposable save.** Standard gate changes persist if you save. AoTD still controls Bifrost access and cooldowns.

## Credits

Based on Auto-er Pilot by Mjolniar
