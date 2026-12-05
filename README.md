# NeptunCore (ein Plugin, ein Quellcode)

Baut **eine** JAR: `target/NeptunCore.jar` (GitHub: Actions -> Build NeptunCore -> Artifacts).

Module (alle in `plugins/NeptunCore/config.yml` ein-/ausschaltbar, Neustart noetig):
neptun, worth, ah, trade, social, unknownkiller, minisk, chatitem, messages (/nm), whitelist (/ncw),
access, book, chat, crates, guard, tab, simpleverse, worlds, **clans**, **pets**, **pvp**, **koth**.

## Welten (SimpleVerse)
Jede Welt hat einen eigenen Ordner: `plugins/NeptunCore/simpleverse/worlds/<name>/`.
Der Ordnername ist der Weltname und damit der Name fuer `/sv <name>`.

1. Ordner anlegen, z.B. `pvp`, und die Map hineinkopieren (level.dat, region, data, datapacks, ...).
2. Konsole: `/mv scan` (oder Server neu starten). Die Welt wird importiert und geladen.
3. `/sv pvp`

Nether/End: Ordner `<welt>_nether` bzw. `<welt>_the_end` (oder `<welt>_end`) nennen. Sie gehoeren dann
automatisch zu `<welt>`: gleicher Chat, gleiches Inventar/OP/Gamemode, gleiche Tab-Liste.
Das neue Paper-26-Format (`dimensions/minecraft/overworld|the_nether|the_end`) wird erkannt.
Pro Welt liegt dort auch eine `tab.yml` (eigene Tab-Liste und Seitenleiste).

## Tab
`plugins/NeptunCore/tab/config.yml`: Gruppen (LuckPerms, Berechtigung `group.<name>`), Prefix, Sortierung,
Header/Footer, Seitenleiste. Pro Welt: `simpleverse/worlds/<welt>/tab.yml`. `/ntab reload`, `/ntab board`.

## PvP
`/duel <Spieler>`, `/duel accept|deny`, `/party create|invite|accept|leave|kick|disband|duel`, Admin: `/pvpadmin`.
Nach einem Kill: echter Tod, nichts droppt, Inventar von allen Beteiligten leer, nach 5 s Teleport zum Spawn,
danach Map-Reset. Bereiche: `/pvpadmin pos1`, `pos2`, `area create <name>`, `area spawn1|spawn2 <name>`, `setspawn`.
Wo die Regel ohne Duell gilt: `pvp/config.yml` -> `scope.everywhere.worlds` (`*` = alle Welten).

## KOTH
`/koth menu` (alles per Menue), `/koth create <name>`, Belohnungen und feste Startzeiten (`/koth schedule`).
Ort festlegen ohne Wand, mit Koordinaten und Weltname:
- `/koth world <koth> <welt>`  verbindet den KOTH mit einer Welt per Name, z.B. `/koth world hill pvp`
- `/koth coords <koth> <x1> <y1> <z1> <x2> <y2> <z2> [welt]`  setzt den Bereich, z.B. `/koth coords hill 0 60 0 10 70 10 pvp`
- Alternativ mit Wand: `/koth wand`, dann `/koth setregion <koth>`
Platzhalter fuer Tab/Sidebar: `%koth_<name>_status%`, `%koth_<name>_time%`, `%koth_<name>_next%`.

## Hinweise
- `worlds` ist standardmaessig AUS (ueberschneidet sich mit `simpleverse`).
- Alte Einzel-JARs muessen entfernt werden.
- Gebaut gegen Paper 1.21.x API, laeuft auf neueren Paper-Versionen.
