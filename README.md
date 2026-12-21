# Cosmo Blue – A Space Odor Mystery

Cosmo Blue is a Commodore 64-inspired isometric adventure built in Godot with GDScript. You can buy the official release on Steam.

[Official Steam release](https://store.steampowered.com/app/4244430/Cosmo_Blue_A_Space_Odor_Mystery/)

Despite the game being _inspired_ by the good old Commodore breadbin, it did not run on a C64 ever (after all, we're using "high-res" graphics here at 320x200 while the C64 supports half of it at 160x200! :-)). This changed in 2026 when I started an AI-assisted port back to the retro machine - and what can I say? It works! You can find the C64 version here:

[Cosmo Blue C64 Version](https://github.com/Krumelur/CosmoBlue-C64)

I’m sharing the full game so other Godot developers can see how the rooms, puzzles, and interactions fit together, borrow ideas, or just see the hacks that go into making an indie game. :-)


See [Differences from the Steam release](#differences-from-the-steam-release) for the asset changes.

## What you can do with Cosmo Blue

Feel free to dig through the source, use it in a demo, borrow any ideas you find useful, or use my artwork in your own game. Change as much as you like and share or sell your own version. The [licenses](#license) explain the terms for my code and artwork, and the [third-party notices](THIRD_PARTY_NOTICES.md) cover the material I got from others.

Please don’t take the game as it is and re-release it under your own name. If you use something from Cosmo Blue, I’d love a mention in your game’s credits and a short email to [rene.ruppert@gmail.com](mailto:rene.ruppert@gmail.com). I’d be curious to see what you make with it. These are personal requests. The licenses set the requirements.

## From the C64 to Cosmo Blue

My first computer was a Commodore 64, which arrived in 1986 when I was about ten years old. I spent hours with it, but I really started programming on a PC XT with CGA graphics that my grandfather gave me for Christmas. I started with BASIC, learned Turbo Pascal at school, and wrote small games in the early 1990s. Seeing 256 colors on VGA for the first time felt like a huge leap.

I kept coming back to the chunky pixels of the games I grew up with. After tinkering with Godot, I started building an isometric adventure around 2020 that felt like it could have existed on the C64. Five years later, I finished it in December 2025.

## The game's story

After a wild night out with the crew of Orbital Station E-17, you wake up at home craving coffee. Something you brought home has gone missing, and your quiet Saturday turns into a race to contain an increasingly smelly emergency before the crew returns on Monday.

![Isometric room aboard Orbital Station E-17](media/orbital-station.png)

## Run the game in Godot

1. Clone or download this repository.
2. In the [Godot](https://godotengine.org/download/) Project Manager, choose **Import** and select `Godot/project.godot`. Use **Godot 4.7**. The project was checked with 4.7.2.
3. Wait for the first import to finish, then click **Run Project** in the Godot editor.

The Source Edition is at version **1.2.0** and is available in English and German. With nothing selected, click or tap an object to walk over and look at it; click an open doorway to go through. To use something, select the hand or an inventory item before clicking the target. A double-click uses an object when nothing is selected. Right-click cancels a selected action, and you can choose a new target while walking. Point at an inventory item to preview its name; a yellow outline marks the selection.

Clicks in dialogue only reveal or advance text. They do not trigger actions in the room. The minigames explain their own controls. If you get stuck, see the spoiler-filled walkthrough in [English](Godot/Walkthrough_en.md) or [German](Godot/Walkthrough_de.md).

Public Source Edition changes are recorded in the [1.1.5](release-notes/v1.1.5.md) and [1.2.0](release-notes/v1.2.0.md) release notes.

## Explore the project

I’ve left comments throughout the code to explain why I did things a certain way, especially where there’s a workaround that might look odd at first.

- [`Godot/scenes/ingame_main/`](Godot/scenes/ingame_main/) contains room transitions, object interactions, and the HUD.
- [`Godot/scenes/rooms/`](Godot/scenes/rooms/) contains the station, its puzzles, and the minigames.
- [`Godot/translations.csv`](Godot/translations.csv) contains the English and German game text.

## Differences from the Steam release

- Jerrick uses a single still pose from the openly licensed Cats Rework sprite sheet. His puzzle and interactions work the same way.
- The original music track is omitted from the intro and the areas that used it. Sound effects with restricted or unclear terms were replaced with short synth cues or silence. The original C64 disk-drive recording is included.
- Cozette replaces Pikzel in the interface and end credits. The intro uses its original Cyber Time font. The GitHub project uses its own save directory and runs directly in Godot.

## Screenshots

These screenshots are from the original release.

<img src="media/moon-cave.png" width="48%" alt="A moon cave with a retro computer terminal"> <img src="media/asteroid-flight.png" width="48%" alt="A shuttle dodges asteroids in a flight minigame">

## License

The game code by René Ruppert is available under the [MIT License](LICENSE). Original creative assets by René Ruppert are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [third-party notices](THIRD_PARTY_NOTICES.md) for individual credits and license terms for bundled third-party material.
