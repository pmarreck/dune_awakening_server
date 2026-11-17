---json
{
  "schema": "dune-guide/v1",
  "title": "Logging out away from home",
  "description": "What happens to your character when you quit outside your base: it stays in the world for a short countdown and can be attacked, about 30 seconds in Hagga Basin and 5 minutes in the Deep Desert.",
  "kind": "tip",
  "section": "tips",
  "tags": ["logout", "log out", "logoff", "log off", "quit", "quit game", "offline", "safe logout", "disconnect", "body stays", "vulnerable"],
  "aliases": ["can I log out anywhere", "does my character stay when I quit", "logout timer", "logoff timer"],
  "related": ["tips/death-and-recovery", "tips/vehicle-safety", "tips/this-server", "tips/base-safety"],
  "game_version": "1.5.x",
  "last_researched": "2026-11-17",
  "confidence": "medium"
}
---

# Logging out away from home

**Quick answer.** You can quit anywhere. Away from a safe spot your character stays in the world for a countdown that the Quit dialog shows, and it can be attacked until the countdown ends: "Your character will remain in the world for {TimeLeft} and is vulnerable to attacks" (game text). The countdown is about 30 seconds in Hagga Basin and about 5 minutes in the Deep Desert (community, DASH self-host project's live server logs, 2026-05; not yet timed on this server). In your base the logout is immediate (same source).

## Quitting in the field

- Pick a quiet spot first: off open sand, away from enemy camps and patrols. The countdown is short in Hagga Basin, so a minute of care is usually enough.
- In the Deep Desert the Quit dialog can add a Coriolis warning: "The Coriolis storm will reach its apex in {TimeLeft}, destroying and reshaping everything within the Deep Desert" (game text). Do not leave anything there you want to keep.
- Before a server restart or patch the game asks you to "find a safe location to log out" (game text).

## Your vehicle

A vehicle left outside your land claim "gradually decay[s] over time, even if [it is] sheltered", unsheltered vehicles take sandstorm damage, and a worm can destroy one parked on sand (game text; see [vehicle safety](vehicle-safety.frontmatter.md)). Park on rock, or put the vehicle in the Vehicle Backup Tool, before you quit.

## This server

- Worms and sandstorms are usually off here (see [this server](this-server.frontmatter.md)), so during the countdown the threats are mostly NPCs.
- The countdown is compiled into the map server. There is no setting for it: zeroing the reconnect grace settings does not remove it (DASH, 2026-05). The only known way to make it zero is to patch the running map server's memory after every start, which this server does not do.
