# Update to 1.6.0.0 (Blood and Ice)

Steam build 27044536 was published 2026-12-01 15:09 UTC; the world still runs 26591491 (1.5.20.x). Funcom's
announcements the same day: "Dune: Awakening - 1.6.0.0 Patch Notes" (11:41 UTC) and "Blood and Ice Free Expansion
Out Now" (13:00 UTC). It is the largest update since launch: a new map, the Polar Sink, with new biomes, a story,
a dungeon and contract chains, plus a new events menu.

The owner asked on 2026-12-01 that the next session handle the update.

## Before applying

- `dune-awakening status --json`: `.characters.online` must be 0. Never stop the world with players online.
- Read the 1.6.0.0 patch notes (Steam news API, app 1172710) for anything that affects self-hosted servers: new
  `UserServerCustomSettings.ini` or `UserEngine.ini` keys, renamed settings, database changes, new services.

## Apply

`dune-awakening update apply` backs up, stops the world, downloads (validated), unpacks, starts the world (which runs
the database migrations) and re-checks. Keep its output in a file under the scratchpad for the length of the run.

Known risks from earlier updates:

- 1.5.20.1 (2026-11-10): the new TextRouter and Director binaries shipped without RUNPATH and the world failed to
  start; `prepare` now sets it (ccf3341). A start failure now emails the owner with the component and its log tail
  (60399cc). A large update can bring other new binaries or libraries: read the failing component's log first.
- The database is renamed for each game version (for example `dune_sb_1_5_20_0`); expect `dune_sb_1_6_0_0`.

## After applying

- `update check --json` reports up to date; `status` shows every component up; compare the server log's error lines
  with the last baseline.
- Worms come back on after every restart. They were off at the players' request: turn them off again with
  `dune-awakening world cvar sandworm.dune.Enabled 0` and read the value back. Storms and the Coriolis stay off
  through the private `UserEngine.ini`; confirm.
- The Polar Sink is a new map. `data/maps.tsv` lists the maps the world can run (ports, memory caps, level paths);
  find the new level path in the unpacked server and add a row, or record why not (`tests/payload/maps-table` checks
  the table against the server's allowed levels, Director's instancing modes and Funcom's world template). Travel
  between maps already works (Arrakeen and Harko Village, verified in game 2026-10-01), so the new map should
  behave the same once it has a row and a partition; the first trip there is its live test.
- Game guide: add 1.6.0.0 to the version table in `docs/game-guide/economy-social-versions.md`, and start Polar Sink
  entries from game text in the new build's strings.
