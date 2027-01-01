# What changed

## 1.4.0, for Crimson Desert 2.07.03

- The mod is one file now, `dxgi.dll`. Copy it into the game's bin64 folder and play. There is no folder to drag onto a helper program any more, not
  after a big Windows update either.
- A hurt creature can have a small life bar under its name. Turn on "Life bars" in the Creatures tab, and tick the small box of each line that
  should have them, such as Animals > Wild. At first only Enemies > By faction and Enemies > Beasts have it ticked. Bosses never get one, because
  the game shows their health itself.
- "Show life bar below" sets how hurt a creature must be. The Look tab has the bar's colour, its thickness, and percent or health points beside it.
- Nexus's security scan cleared this version. It had held every older version.
- ReShade: the mod and ReShade cannot be used together when ReShade is installed as `dxgi.dll`, because both need that file name. Older versions did
  not work with it either.

To update from an older version: close the game, delete `winmm.dll` and `GameOverlayKit.dll` from bin64, then copy `dxgi.dll` there. Your choices are
kept. If you forget the two old files, the mod shows no labels, only a line in the corner of the screen that names them.

## 1.3.0, for Crimson Desert 2.07.03

- The long lists of the Creatures tab stand in folders with plain names, such as "Goods merchants" or "Wolves, foxes and hyenas", sorted by the
  game's own encyclopedia. Named NPCs is in folders too. Companions and Your mount can be opened.
- Objects stand in 22 folders on the Items tab, each name checked one by one. Each folder has its own colour, and the labels wear it.
  If you had changed the Objects colour, every folder starts in that colour: click a folder's square, then Default, for its own.
- Furniture has its own line under Others, in the game's five groups. Provision stands in folders by where a piece is worn.
- What you change in the menu is not lost any more when another program holds the settings file: the mod keeps trying while the
  game runs, until it is saved.
- The backup search no longer takes the mod's own notes for an object, which showed a label on nothing. It is used only when the game's own list fails or is turned off.
- After the game starts, the names on the Creatures tab can come some seconds later than before.

To update from an older version: close the game and copy the new winmm.dll and GameOverlayKit.dll over the old ones. Your ticks are kept.

## 1.2.0, for Crimson Desert 2.07.03

- When your pet goes away, for example when you get on your horse, its label goes too. Before, the label stayed where the pet had stood.
- Labels show the name alone: "Bandit", not "Enemy: Bandit". The colour says the group. Dead creatures and your own mount keep their title. To
  have all titles back, tick "Show titles" in the Creatures tab.
- New line in the Creatures tab: Named NPCs. It labels people and bosses with a name of their own, not every "Merchant" or "Bandit". It works
  only with the game in English.
- The lists in the menu are in order from A to Z.

To update from an older version: close the game and copy the new winmm.dll and GameOverlayKit.dll over the old ones. Your choices are kept.

## 1.1.0, for Crimson Desert 2.07.03

- After a game update the screen says so: "This mod is for game version 2.07.03, and yours is another: some labels can be missing." Before, it
  still said "ESP mod is working".
- README.txt warns about install step 3: drop bin64 right on gok_finder.exe. Dropped beside it, Windows can move the folder out of the game.
- The log says which version of the mod wrote it, and its messages say what to do in words that fit the zip.

To update from 1.0.0: close the game and copy the new winmm.dll and GameOverlayKit.dll over the old ones. Your choices are kept.

## 1.0.0, for Crimson Desert 2.07.03

The first version.

- Labels with the names of objects, items, people, animals and vehicles around you, up to 1 km away.
- A menu in the game (Ctrl+Shift+K): what gets a label, how far, how many, and in which colour. A search box finds a kind by its name.
- Extras that are off at first: distances, stack counts, labels that follow moving things, arrows to things outside your view, and fainter
  labels far away.
- Your choices are kept in GameOverlayKit.ini, in the game's bin64 folder.
