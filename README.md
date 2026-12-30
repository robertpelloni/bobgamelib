# bobgamelib

**BDK category library — game libraries.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

The engine seed shelf: platform/windowing, 2D and 3D physics, and game networking — the starting set for the boblibs engine profiles.

## Reference submodules (5)

| Path | Source | Pin |
|---|---|---|
| libs/box2d | https://github.com/erincatto/box2d.git | 1b7aa84014e40caeb90cd80523d08f1473a2ebbc |
| libs/bullet3 | https://github.com/bulletphysics/bullet3.git | d3afe76132fc76b0f9b2359cbaef47a3766e7fbb |
| libs/enet | https://github.com/lsalzman/enet.git | 5a9c537fd464b3c6d3c55e1d3bd47588faf71b42 |
| libs/sdl | https://github.com/libsdl-org/SDL.git | bc7c64216940c5ee76ac3664de43e0b229cefded |
| libs/sfml | https://github.com/SFML/SFML.git | e4bea241d624a882a7c8fb2886d42e89c78b3a3b |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
