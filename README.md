# bobgamelib

**bobgamelib — the game libraries category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/sdl | libsdl-org/SDL | bc7c64216940c5ee76ac3664de43e0b229cefded |
| libs/sfml | SFML/SFML | e4bea241d624a882a7c8fb2886d42e89c78b3a3b |
| libs/box2d | erincatto/box2d | 1b7aa84014e40caeb90cd80523d08f1473a2ebbc |
| libs/bullet3 | bulletphysics/bullet3 | d3afe76132fc76b0f9b2359cbaef47a3766e7fbb |
| libs/enet | lsalzman/enet | 5a9c537fd464b3c6d3c55e1d3bd47588faf71b42 |

raylib already sits in blib (libs/raylib) and is cross-referenced, not duplicated here.
