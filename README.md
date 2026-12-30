# bobsgamelibs

*Renamed from `bobgamelib` on Dec 30, 2026 under Robert's library-name ruling: **boblibs** is the general library, **bobsgamelibs** is the game library, both inside BDK. The old name redirects.*

**BDK category library — game libraries.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 30, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: the wake is partial and ruled item by item.** Dec 29–30, 2026 rulings: the library names are settled (above); the S2 contract layer is AUTHORIZED (Dec 30) and its home is the new `boblibs` repository; the **anim slot is to be built in-house** (Dec 30 — upstream is inspiration/reference, see the ozz-animation row). Combining work beyond what those rulings name has not been run.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

The engine seed shelf: platform/windowing, 2D and 3D physics, and game networking — the starting set for the boblibs engine profiles.

## Reference submodules (11)

| Path | Source | Pin |
|---|---|---|
| libs/box2d | https://github.com/erincatto/box2d.git | 1b7aa84014e40caeb90cd80523d08f1473a2ebbc |
| libs/bullet3 | https://github.com/bulletphysics/bullet3.git | d3afe76132fc76b0f9b2359cbaef47a3766e7fbb |
| libs/enet | https://github.com/lsalzman/enet.git | 5a9c537fd464b3c6d3c55e1d3bd47588faf71b42 |
| libs/sdl | https://github.com/libsdl-org/SDL.git | bc7c64216940c5ee76ac3664de43e0b229cefded |
| libs/sfml | https://github.com/SFML/SFML.git | e4bea241d624a882a7c8fb2886d42e89c78b3a3b |
| `libs/lua` | lua/lua | `febad3d2559631411aaa9916597617ed5a76a185` | script (Lua interpreter) — promoted from ssmp refs, ruling Dec 29, 2026 |
| `libs/sol2` | ThePhD/sol2 | `c1f95a773c6f8f4fde8ca3efe872e7286afe4444` | script (Lua C++ binding) — promoted from ssmp refs, ruling Dec 29, 2026 |
| `libs/flecs` | SanderMertens/flecs | `3f1850fc6fa8e1b94bb79d5822c7307a1f83704e` | ecs — promoted from ssmp refs, ruling Dec 29, 2026 |
| `libs/ozz-animation` | guillaumeblanc/ozz-animation | `744eb9d99f606eda849acb0b1204f7a3dc20bca1` | anim — **reference/inspiration only**: Robert ruled Dec 30, 2026 that the anim slot is built in-house, taking inspiration from upstream; this supersedes the Dec 29 pin-as-provider ruling for this slot. Pin retained as the reference (skeletal animation runtime; MIT, LICENSE.md read at pin time) |
| `libs/recastnavigation` | recastnavigation/recastnavigation | `b4acaf060c35b1358733a6476f511097c87743f8` | nav (Recast + Detour; Zlib) — pinned per census, ruling Dec 29, 2026 |
| `libs/meshoptimizer` | zeux/meshoptimizer | `f2b5da2c1fbc763a63f273c0f26fcf7e99e974ce` | asset.pipeline LOD generation (MIT) — pinned per census, ruling Dec 29, 2026 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
