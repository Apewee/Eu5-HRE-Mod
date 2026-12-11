# Reich Restored

A Europa Universalis V mod (game version 1.4.x) that overhauls the Holy Roman Empire. Every object uses the `rr_` prefix.

## Features

1. **Stronger Imperial Authority**
   - +0.05 IA per month for each elector under the Emperor's control (his own country, his subjects, or a country sharing his ruler).
   - +0.06 IA and +0.10 political influence per month ("Kaiserliche Hausmacht") for each HRE member ruled by the Emperor's dynasty. Beyond 5 members the bonus counts at half rate.
   - Electors that are the Emperor's own subjects no longer give the "vassalised electors" penalty.
   - *Reichsverteidigung*: HRE members fighting a defensive war against an outside attacker get +25% land morale, +10% discipline and +33% defensiveness.
2. **Usurp the Throne**: a casus belli against secular electors, available at 75 spy network. Winning puts the Emperor's ruler on the elector's throne in a personal union and raises IA. Losing costs IA.
3. **Enforce Clerical Support**: a casus belli that makes a spiritual elector the Emperor's vassal.
4. **Imperial Trade Company** (*Reichshandelskompanie*): a trade-company subject of the Emperor. Each month it receives the Imperial treasury surplus above 10,000 gold and spends it on marketplaces and roads across the Empire.
5. **Expansion decisions** (in the expansion category, each usable once):
   - Invite the Teutonic and Livonian Orders (IA 40).
   - Bring Southern Italy into the Empire after a Ghibelline victory (IA 50).
   - Restore Charlemagne's empire: war on France, which is broken up into Burgundy, Normandy, Brittany, Aquitaine, Toulouse and Champagne, all joining the HRE (IA 75).
6. **Reichs Untergeordneter**: the final Renovatio reform turns members into this new subject type instead of annexing them.

The AI uses the casus belli and decisions. An AI Emperor builds spy networks against weak secular electors on its own.

## Install

Copy the `reich_restored` folder into
`Documents/Paradox Interactive/Europa Universalis V/mod/`
(on Linux/Proton: `~/.local/share/Steam/steamapps/compatdata/3450310/pfx/drive_c/users/steamuser/Documents/Paradox Interactive/Europa Universalis V/mod/`), then enable it in a playset.

## Overridden vanilla files

These two files replace vanilla files completely. Re-diff them after game patches. Changes are marked `RR:`.
- `in_game/common/international_organizations/hre.txt`
- `in_game/events/hre.txt` (only `hre.103` changed)

Everything else is in new files.

## Testing

`tools/test_harness/` holds an automated test that ran against 1.4.10. To use it, copy its `in_game` folder into the mod, start a new game in Observe mode and let it run to about 20 August 1337. Then search `logs/error.log` (or `error.1.log` if the log rotated) for `RR_TEST`. The last run had every check pass. **Remove the harness before normal play**: it forces Renovatio and starts wars.

After Renovatio, vanilla destroys the HRE organization, and some vanilla scripts then log "Event target link 'international_organization' returned an invalid object". These errors come from vanilla, not from this mod.
