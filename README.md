# ESP mod for Crimson Desert

Version 1.2.0, for Crimson Desert 2.07.03 on Steam. Free.

It draws labels over the game: the names of the things around you, so you can find chests, items, people, animals and vehicles. A menu in the game
(Ctrl+Shift+K) chooses what gets a label, how far, and in which colour. At first nothing is ticked, so nothing gets a label.
Crimson Desert is a single-player game, and this mod works only in it.

**Download:** `CrimsonDesertESP-1.2.0-for-game-2.07.03.zip` on the [Releases page](../../releases/latest). Do not use the green "Code" button or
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

SHA-256 of `CrimsonDesertESP-1.2.0-for-game-2.07.03.zip`:

```
D5083E936B4FA7BCA7D114743FDD647954EB4A330989B7DEBE8D5964ED693DF2
```

The files inside it:

```
winmm.dll           8955D16FAEE891FE8083392ADC619C02CAE97EFD2168DA09EF46B004F74151C9
GameOverlayKit.dll  D24C15901A6571A39914D6B6E0E9C12784765367974CBDA174F35FEAC23B35EE
gok_finder.exe      5B46E081352AB744FBBF57060078276193D934F8970277B55A13C353F5BB0B20
```

To see the one of your file, open PowerShell, type `Get-FileHash` and a space, drag the zip into the window and press Enter. If the two are
not the same, delete the zip.

## Known problems

- After a game update the mod can stop showing some labels, or all of them, until there is a new version of it. The
  bottom right corner of the screen then says that your game is another version.
- After a big Windows update, drag the bin64 folder onto `gok_finder.exe` again. Keep that file.
- Steam's overlay (Shift+Tab) does not open while the mod is installed.
- It does not work with ReShade, or any other mod, installed as dxgi.dll, or with another mod that uses a file named winmm.dll.
- Names in Korean, Japanese, Chinese and Russian show as "?". Tick "Show titles" in the Creatures tab to see at least the group.
- The menu's folders for objects and creatures are made from English words. With the game in another language most of those names are in one
  leftover folder. The search box finds them, but it takes plain letters only: type a part of the name that has no accent.
- The Named NPCs line works only with the game in English.
- In borderless window mode, dragging the menu near the edge of the screen can resize the game's window.
- Tested on Windows 11 only.

## Report a problem

Open an issue here, or write on the mod's Nexus page. The form asks for what is needed. Look at `GameOverlayKit.log` before you post it: it
names the folder where your game is installed. If your Windows user name is in it, take it out before you post.

## Contact

Questions or ideas? Add me on Discord: [shinumino](https://discord.com/users/500345507353198612). For a bug, open an issue here, with the log.

## The code of others inside the mod

Dear ImGui, stb, ProggyClean, ProggyForever, Zydis, Zycore and safetyhook. Their licences are in `LICENCES.txt`, here and in the zip.
