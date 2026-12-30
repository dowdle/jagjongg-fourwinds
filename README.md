<p align="center"><img src="docs/img/title.png" width="640" alt="The title screen of JagJongg: Four Winds"></p>

# JagJongg: Four Winds

Mahjong for four on the **Atari Jaguar**: you against three computer players, with lessons for people who have never played.

**Download:** [Four Winds 1.0](https://github.com/dowdle/jagjongg-fourwinds/releases/tag/v1.0)

- Ten lessons with questions; the last one is a guided hand
- A coach that says what to throw or take, and why
- Three strengths of computer players, three speeds
- Any complete hand wins. Points are not counted yet.
- Controller or Atari ST mouse

| | |
|---|---|
| ![A hand being played](docs/img/hand.png) | ![The game asks whether to take a tile](docs/img/claim.png) |
| ![The list of lessons](docs/img/lessons.png) | ![A question in lesson 1](docs/img/lesson-1.png) |

It is also one of the three games in [OverDrive](https://github.com/dowdle/overdrive). Looking for the solitaire game? That is
[JagJongg](https://github.com/dowdle/jagjongg).

## Play it

Download [`release/fourwinds-1.0.j64`](release/fourwinds-1.0.j64), a cartridge image of 2 MB, and use it with

- a real Jaguar and a flash cartridge such as the GameDrive,
- a MiSTer with the Jaguar core, or
- an emulator.

| | |
|---|---|
| Left, right | choose a tile |
| B | throw it, or yes |
| A | no, or back |
| C | the coach |
| Option, Pause | options |
| 6 | music on and off |
| \* and # together | title screen |

With a mouse, click to choose; the right button is A.

## Build it

You need Python 3 with Pillow and NumPy, and Budfolk's Jaguar tools (<https://atari-jaguar.com/>), unpacked to `sdk/jaguar-tools`, or anywhere
else with the variable `JAGTOOLS` pointing there. The font paths in the scripts are those of Fedora. Then:

    python3 fourwinds/build.py        # makes fourwinds/build/fourwinds.j64

| Folder | |
|---|---|
| `fourwinds/` | the game: `rules.c` has the rules, the computer players and the coach; `lessons.c` the lessons; `main.c` the screens |
| `jagmahjongg/` | the pictures shared with [JagJongg](https://github.com/dowdle/jagjongg) |
| `overdrive/` | the files shared with [OverDrive](https://github.com/dowdle/overdrive), for saving |

## Thanks

- **KMahjongg** by the KDE Games team, for the tiles
- **Budfolk** for the Jaguar compilers, linker and emulator

## How it was made

In December 2026, as a conversation between a person and an AI. **Scott Dowdle** had the ideas, decided on features and look, and play-tested.
**Claude**, an AI by Anthropic, did the programming, pictures, sounds and automatic tests.

## License

GNU General Public License, version 2 or (at your option) any later version; see [COPYING](COPYING). No warranty. This is an unofficial hobby
project, not made, licensed or endorsed by Atari. Atari and Jaguar are trademarks of their owner.
