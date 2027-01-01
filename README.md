# ESP mod for Crimson Desert

Version 1.4.0, for Crimson Desert 2.07.03 on Steam. Free.

It draws labels over the game: the names of the things around you, so you can find chests, items, people, animals and vehicles. A menu in the game
(Ctrl+Shift+K) chooses what gets a label, how far, and in which colour. At first nothing is ticked, so nothing gets a label.
Crimson Desert is a single-player game, and this mod works only in it.

**Download:** `CrimsonDesertESP-1.4.0-for-game-2.07.03.zip` on the [Releases page](../../releases/latest). Do not use the green "Code" button or
"Source code": they hold only these text pages. Read `README.txt` inside the zip before you install.

## Please read this first

- This is not an official mod. Pearl Abyss, the publisher of Crimson Desert, did not make it or approve it. The game's licence (Article 5)
  forbids unapproved programs that affect how the game runs, and collecting information from the game with other software. This mod may
  count as both. The licence lets Pearl Abyss end your right to play for that. You use the mod at your own risk.
- If Pearl Abyss complains about this mod, at any time, I will take it down myself.
- **The source code is not public, and I will never distribute it.** This repository holds only these text pages, and the finished
  mod is the zip on the Releases page.
- The mod was made with generative AI (Claude, by Anthropic). These pages too.

## Check your download

SHA-256 of `CrimsonDesertESP-1.4.0-for-game-2.07.03.zip`:

```
BABC422E8A923B4A5ABE6B5C09593F9A69C9F14755053C0D959A9B4128ED3CF7
```

The mod file inside it:

```
dxgi.dll  3CD84BF9DAD6FC71EEBC906CDE4DDBD301809B5E2C8EF7059310D887D2B45D03
```

To see the one of your file, open PowerShell, type `Get-FileHash` and a space, drag the zip into the window and press Enter. If the two are
not the same, delete the zip.

## No labels after an update?

Does the corner of the screen say "an older version is still in bin64"? Then the files of version 1.3.0 or older are still there. Close the
game, delete `GameOverlayKit.dll` and `winmm.dll` from bin64, and start the game again. If another mod has put its own `winmm.dll` there, leave
that one. Keep `GameOverlayKit.ini`: it holds your choices.

## How to turn on life bars

1. Press Ctrl+Shift+K and open the Creatures tab. Tick "Creatures on", and tick the creatures you want to see.
2. Tick "Life bars".
3. Open a group below, such as Animals. Each line inside now has a small box between the colour square and the name. That box picks whose life
   bars you see: for wild animals, tick the one on the Wild line.

At first only By faction and Beasts, both under Enemies, have the small box ticked. Only a hurt creature gets a bar, and bosses never get one,
because the game shows their health itself. "Show life bar below" sets how hurt a creature must be. The end of the Look tab has the bar's look.

## Known problems

- After a game update the mod can stop showing some labels, or all of them, until there is a new version of it. The
  bottom right corner of the screen then says that your game is another version.
- Steam's overlay (Shift+Tab) does not open while the mod is installed.
- It does not work with ReShade, or any other mod, installed as dxgi.dll.
- Names in Korean, Japanese, Chinese and Russian show as "?". Tick "Show titles" in the Creatures tab to see at least the group.
- With the game in another language than English, some creatures' names are in the last folder of their list, such as "Other people". The
  search box finds them, but it takes plain letters only: type a part of the name that has no accent.
- The Named NPCs line works only with the game in English.
- In borderless window mode, dragging the menu near the edge of the screen can resize the game's window.
- Tested on Windows 11 only.

## Report a problem

Open an issue here, or write on the mod's Nexus page. The form asks for what is needed. Look at `GameOverlayKit.log` before you post it: it
names the folder where your game is installed, and says when you started the game. If your Windows user name is in it, take it out before you post.

## Contact

Questions or ideas? Add me on Discord: [shinumino](https://discord.com/users/500345507353198612). For a bug, open an issue here, with the log.

## The code of others inside the mod

Dear ImGui, stb, ProggyClean, ProggyForever, Zydis, Zycore and safetyhook. Their licences are in `LICENCES.txt`, here and in the zip.
