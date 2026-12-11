# Reich Restored

**A Holy Roman Empire overhaul for Europa Universalis V (1.4.x).**

Reich Restored makes the Emperor's job worth having. Imperial Authority grows faster when the Emperor's house rules the Empire, electors can be forced into line, a trade company is funded from the Imperial treasury, and late in the game the Empire can absorb the Teutonic Order, Southern Italy and even France. Renovatio no longer swallows the members. It binds them to the crown as *Reichs Untergeordneter*.

Every object the mod adds uses the `rr_` prefix.

<p align="center">
  <img src="docs/screenshots/unified-empire.jpg" width="80%" alt="The Holy Roman Empire after Renovatio, with all former members as subjects">
</p>

---

## Features

### 1. Stronger Imperial Authority

| | Effect |
|---|---|
| **Princes of the Imperial House (Hausmacht)** | +0.06 IA per month for each HRE member ruled by the Emperor's dynasty (half rate beyond 5 members) |
| **Kaiserliche Hausmacht** | +0.10 political influence per month for each of those members |
| **Electors under the Emperor's control** | +0.05 IA per month for each elector that is the Emperor's country, his subject, or shares his ruler |
| **No vassal penalty** | Electors that are the Emperor's own subjects no longer count as "vassalised electors" |
| **Reichsverteidigung** | HRE members fighting a defensive war against an outside attacker get +25% land morale, +10% discipline and +33% defensiveness |

<p align="center">
  <img src="docs/screenshots/imperial-authority.jpg" width="48%" alt="Imperial Authority breakdown with the Hausmacht and controlled electors lines">
</p>

### 2. Usurp the Throne (casus belli)

The Emperor can attack a secular elector once his spy network against it reaches 75. Winning puts the Emperor's ruler on the elector's throne in a **personal union**, so the electorate counts as under imperial control, and gives +25 IA. Losing costs 10 IA.

<p align="center">
  <img src="docs/screenshots/union.jpg" width="60%" alt="Union formed between Upper Bavaria and Bohemia">
</p>

### 3. Enforce Clerical Support (casus belli)

A war against a spiritual elector (an archbishop) that makes it the Emperor's **vassal**.

### 4. Imperial Trade Company (*Reichshandelskompanie*)

The Emperor gets a trade-company subject. It is always the vassal of whoever is Emperor at the moment: when the crown passes to another house, the company passes with it.

- It is founded like a vanilla trade company, from a real **trade company headquarters** in Nürnberg (or the next free starting city), so it gets all the normal trade company mechanics.
- It starts with trade company buildings in **Munich, Prague, Vienna, Hamburg, Amsterdam, Cologne and Nürnberg**, and its trading regions are South and North Germany.
- It can build **all the normal trade company buildings** (harbor, local venture, foreign influence, governance office and garrison) from the start. It gets the Trade Companies advance that vanilla requires for them.
- Each month it receives the Imperial treasury surplus above **10,000 gold**. It spends it on marketplaces and gravel roads where trade access is weakest, and on new trade company buildings across the Empire.

<p align="center">
  <img src="docs/screenshots/trade-company.jpg" width="45%" alt="The Reichshandelskompanie as a loyal subject of the Emperor">
</p>

### 5. Expansion decisions

Each decision can be taken once. The AI takes them too.

| Decision | Requirement | Result |
|---|---|---|
| **Invite the Teutonic and Livonian Orders** | IA 40; the Teutons have at least **200 opinion** of the Emperor and at least **70 trust** in him | The Orders are invited to join the Empire |
| **Bring Southern Italy into the Empire** | IA 50; the Empire **won Guelphs and Ghibellines** (Ghibelline triumph) | The states of Southern Italy (not the Papal States) join. If the situation ends any other way, the decision disappears |
| **Restore the Empire of Charlemagne** | IA 75, both decisions above | War on France. Victory **shatters France**: its subjects are freed, every country that can be released from French land is released, and all of them join the HRE together with France itself |

<p align="center">
  <img src="docs/screenshots/decision-orders.jpg" width="32%" alt="Invite the Teutonic and Livonian Orders decision with the opinion and trust requirements">
  <img src="docs/screenshots/decision-italy.jpg" width="32%" alt="Bring Southern Italy into the Empire decision with the Guelphs and Ghibellines requirement">
  <img src="docs/screenshots/decision-charlemagne.jpg" width="32%" alt="Restore the Empire of Charlemagne decision">
</p>

<p align="center">
  <img src="docs/screenshots/france-shattered.jpg" width="62%" alt="France shattered into its releasable countries, all inside the Holy Roman Empire">
  <img src="docs/screenshots/normandy-member.jpg" width="35%" alt="Normandy is now a member of the Holy Roman Empire">
</p>

### 6. Reichs Untergeordneter

The final Renovatio reform no longer annexes the members. Every member becomes a **Reichs Untergeordneter** of the Emperor, a new subject type:

- pays 20% of its income to the Emperor;
- always joins the Emperor's defensive wars;
- can't declare war on the Emperor or on other Reichs Untergeordneter;
- can't break free, and can only be annexed slowly (at least 10 years and 100 opinion);
- gets **no loyalty penalty for the combined strength of the Emperor's subjects**, however many of them there are.

<p align="center">
  <img src="docs/screenshots/renovatio-event.jpg" width="42%" alt="Renovatio Imperii Romanorum event">
  <img src="docs/screenshots/reichs-untergeordneter.jpg" width="42%" alt="Austria as a Reichs Untergeordneter of the Holy Roman Empire">
</p>

### AI

The AI uses every mechanic. An AI Emperor builds spy networks against weak secular electors and then claims the Usurp the Throne casus belli. It also claims Enforce Clerical Support against spiritual electors, and takes the expansion decisions.

---

## Install

1. Download this repository (green **Code** button → *Download ZIP*).
2. Copy the `reich_restored` folder into your EU5 mod folder:
   - Windows: `Documents/Paradox Interactive/Europa Universalis V/mod/`
   - Linux (Proton): `~/.local/share/Steam/steamapps/compatdata/3450310/pfx/drive_c/users/steamuser/Documents/Paradox Interactive/Europa Universalis V/mod/`
3. Enable **Reich Restored** in a playset in the EU5 launcher.

Start a new game after installing. The changes don't apply to running campaigns in full.

## Compatibility

Two vanilla files are replaced completely. Every change in them is marked `RR:`.

- `in_game/common/international_organizations/hre.txt`
- `in_game/events/hre.txt` (only event `hre.103` is changed)

Any other mod that changes these files will conflict. Everything else is in new files.

## Known issues

- After Renovatio, vanilla dissolves the HRE organization and some vanilla scripts then log `Event target link 'international_organization' returned an invalid object`. This also happens without the mod.
- Reichs Untergeordneter still get vanilla's **Power Relative to Overlord** loyalty penalty when a single subject is strong compared with the Emperor. The game engine applies it to every subject type, and no subject type setting can turn it off.
- In-game screenshots were taken with `-debug_mode`, which adds the purple debug boxes to tooltips.

## Testing

`tools/test_harness/` contains an automated test that runs every feature against EU5 1.4.10:

1. Copy its `in_game` folder into the mod.
2. Start a new game (as Upper Bavaria or in Observe mode) and let it run to about 20 September 1337.
3. Search `logs/error.log` (or `error.1.log` if the log rotated) for `RR_TEST`.

In the last run every check passed. **Remove the harness before normal play**: it forces Renovatio and starts wars.
