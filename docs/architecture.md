# Architecture: how the server pieces connect

Synthesis as of 2026-09-24 22:30 EDT, for the native (no-container) NixOS design. Detailed evidence with file:line citations lives in:

- [research/funcom-appliance-wiring.md](research/funcom-appliance-wiring.md): Funcom's Kubernetes appliance (world template, CRDs, battlegroup.sh)
- [research/dash-compose-wiring.md](research/dash-compose-wiring.md): DASH's proven Docker Compose layout on plain Linux (1.4 builds)
- [research/image-internals.md](research/image-internals.md): contents of each official image
- [research/version-1.5-compatibility.md](research/version-1.5-compatibility.md): 1.5 release timeline, version lock, watch list

Tags: **[F]** read directly from a file or API; **[I]** inference; **[GAP]** something we must build or prove.

## Version (verified)

The downloaded payload (Steam app 4754530, buildid 25486303) is the 1.5 server. The following were re-checked by hand in `unpacked/server`:

- `DefaultGame.ini:9` `ProjectVersion=1.5.3.4`
- image labels `code_branch=Seabass_sb-1.5.3.0`, `db_branch=sb_1_5_3_0`
- `perforce-keywords.json`: stream `//seabass/sb-1.5.3.0/`, CL 2094257, 2026/09/02

Database name: `dune_` plus the payload's stream branch (`dune_sb_1_5_3_0` for the 1.5.3 builds, `dune_sb_1_5_15_0` from build 26051014), schema `dune` [F, image-internals]; carried across versions by `dune-db-setup` (docs/operations.md, "Game database across versions"). DASH's hardcoded `dune_sb_1_4_0_0` is wrong for it.

Client and server must run the exact same build [community evidence: "M52 Outdated Client"]. Funcom publishes both Steam apps together: public branches updated 31 s apart on 2026-09-24 [F, api.steamcmd.net]. Every client patch therefore forces a same-day server update.

Correction: the DASH "post-1.5 schema" note dates from 2026-07-17, before 1.5 [F, GitHub commit e42a8b4]. Our vendor checkout is a single-commit shallow clone, so local `git log` cannot date lines.

## Components

| Component | Official image base | Binary / runtime | Role |
|---|---|---|---|
| Game server (per map) | Ubuntu 24.04 | UE5 Linux shipping binary, needs glibc >= 2.27 and base libs only; libpq linked in | Simulates a map. Talks to Postgres, the game RMQ, other servers over IGW UDP |
| Director | Alpine | self-contained single-file .NET 8.0.8 (musl), needs ICU | Battlegroup brain: travel, map lifecycle, FLS heartbeats and registration, settings pushes. Polls the DB every 5 s |
| TextRouter | Alpine | same .NET form | Chat/text routing; **also the HTTP auth backend for both RabbitMQs** (`/v0/auth/*`) |
| Gateway | Alpine | CPython 3.12 bytecode only; psycopg2, python-dateutil | Public server-list / login-facing gateway; reports the game RMQ's public address |
| db-utils | Alpine | CPython 3.12 scripts + PostgreSQL 17 client tools | `init/update/reset/dump/import`; ~83 base schema files, 922 upgrade patches tracked in `applied_patches` |
| Postgres | Alpine | stock 17.4 plus barman (S3 backup); extensions pgcrypto, pg_trgm in schema `ext` | Database `dune_sb_1_5_3_0`, users `dune` and `postgres` |
| RabbitMQ admin | Alpine | 3.13.7, OTP 26.2.5.16, management + prometheus plugins | Internal service bus, plain AMQP |
| RabbitMQ game | same | same | TLS-only AMQPS 5672, published as TCP 31982; game clients connect here |

Funcom runs 35 map server sets. Only `Survival_1` (12Gi limit) and `Overmap` (2Gi) are always on. Director starts the other 33 on demand through Kubernetes [F, funcom-appliance-wiring]. Here `dune-map-scaler` stands in for that (see [Map scaling](#map-scaling)).

## Connection graph

```
players ──UDP 7777──────────────▶ Survival_1 server ──▶ Postgres (dune_sb_1_5_3_0)
players ──TCP 31982 (AMQPS)─────▶ game RabbitMQ ──HTTP auth──▶ TextRouter
players ◀── server list via FLS ◀── Gateway / Director ──HTTPS──▶ Funcom Live Services (FLS token)
Survival_1 ◀──UDP 7888 IGW──▶ other map servers (Overmap etc.)
Director, TextRouter, Gateway, servers ──AMQP──▶ admin RabbitMQ ──HTTP auth──▶ TextRouter
Director, Gateway, db-utils ──▶ Postgres
```

Required external ingress for a one-map world: UDP 7777 and TCP 31982 [F, DASH README; Funcom template]. Each other map adds its own game port, UDP 7776 + its slot (7778–7808) [F, `data/maps.tsv`; the isolated Arrakeen boot bound 7779]. UDP 7888 is internal IGW. It may matter for the server-browser ping [I].

## Where the runtime settings come from

In Kubernetes, the four Funcom operators (v1.7.0) synthesize the per-process settings. None of the images carry them [F]:

- Server command line: `-DatabaseHost/Name/User/Password`, `-PartitionIndex`, `-ServerConnect`, `-ServerName`, plus `-MultiHome`, `-ExternalAddress`, `-IGWBindAddress` and the FLS token/env flags. The templates were recovered from the server-operator binary [F, image-internals]. DASH's `run_server_safe.sh` shows a working 1.4 set.
- The official `run.sh` asks the Kubernetes API for the node's external IP, rewrites those flags, drops to user `dune`, and starts sshd on game port − 1111. None of that applies natively.
- RabbitMQ config and definitions, TLS certs, DB credentials, and the RMQ HTTP auth secret (`openssl rand 64 | base64`).
- World identity `sh-<FLS HostId>-<6 letters>`. The HostId comes from the FLS token JWT [F]. It must stay stable after first registration.

## Native (option B) mapping and gaps

Ranked from least to most risk.

| # | Piece | Native plan | Status |
|---|---|---|---|
| 1 | Postgres | `libexec/dune-postgres`: nixpkgs `postgresql_17` 17.10, loopback-only, scram | **done** 2026-09-24 (tests/integration/postgres) |
| 2 | db-utils | `libexec/dune-db-setup` runs Funcom `updatedb.py --unattended --local-as-remote --no-backup` with python312 + psycopg2 + python-dateutil + debugpy; credentials in a private `DuneSandbox/Config/UserGame.ini` | **done** 2026-09-24: `dune_sb_1_5_3_0`, 921 patches, 123 tables, ~1 s, 13 MB (tests/payload/db-setup) |
| 3 | Gateway | `python312` + psycopg2 + python-dateutil, running Funcom's bytecode | **runs** with exactly 3.12 (bytecode magic); `libexec/dune-gateway` writes this world's id and title to a 0600 `conf.d/gateway.ini` in its private copy (tests/integration/launchers) |
| 4 | TLS for game RMQ | self-signed CA + server cert generated once into secrets/rmq-tls by `dune-rabbitmq init game` | **done** 2026-09-24 |
| 5 | RMQ auth | `libexec/dune-textrouter`: TextRouter natively on 127.0.0.1, `-fls retail`, env mirrors DASH; DB name derived from payload perforce-keywords | **done** 2026-09-24: denies unknown users; authenticates its own minted credentials to the TLS game broker on RabbitMQ 4.2.5 (tests/payload/textrouter-auth). No FLS token needed for this. No DASH shim |
| 6 | RabbitMQ | `libexec/dune-rabbitmq`: nixpkgs rabbitmq-server 4.2.5 (OTP 27), Funcom's config (auth cache → http, game TLS-only verify_none, ephemeral). Fallback: exact 3.13.7 from nixpkgs e0464e47880a | **done** 2026-09-24 (tests/integration/rabbitmq); the game has run on 4.2.5 since the first join ([settled questions](#open-questions-from-before-the-nix-work-settled), 3) |
| 7 | Director, TextRouter | `libexec/dune-dotnet-prepare`: copy, patchelf interpreter to nixpkgs musl, `netcoredeps` symlink to the flake's musl libc/libstdc++/libgcc_s/zlib/ICU 76/OpenSSL 3 (prepare sets RUNPATH `$ORIGIN/netcoredeps`: build 26547981, 2026-11-10, shipped both apps without it, and the world failed to start until prepare set it) | **runs** 2026-09-24: both print their CLI help natively (tests/payload/dotnet-apps). ICU 76 and `libAuthbuffer.so` have run the world under real load since September 2026 |
| 8 | Director without Kubernetes | runs natively (same prepare path as TextRouter); IGWO/Kubernetes client logs an error and continues | **runs to FLS** 2026-09-24: connects to DB (derives `dune_sb_1_5_3_0` itself), mints broker credentials, then stops at `Failed to load FLS Environment Auth Codes` with no token. **Registered** once the operator's token was in place: FLS heartbeats succeed every 30 s with no Kubernetes ([settled questions](#open-questions-from-before-the-nix-work-settled), 1) |
| 9 | Game server | patchelf interpreter to nixpkgs glibc 2.42 `ld-linux-x86-64.so.2` and add-rpath gcc `libgcc_s`; replace `run.sh` with a unit supplying the flags | **links** 2026-09-24: all NEEDED libs resolve (LD_TRACE_LOADED_OBJECTS on a patched copy; binary needs GLIBC ≤ 2.27 symbols). **Runs** with players since September 2026: the 1.5 flag set and the `Saved/` layout are in `libexec/dune-server` (tests/integration/map-servers, tests/integration/launchers); no missing plugin has shown up in play |
| 10 | Map scaling | `dune-map-scaler` starts a map server when Director logs travel demand for it and stops it after `MAP_IDLE_AFTER` with nobody on it; `MAPS_ALWAYS_ON` keeps chosen maps up; `Survival_1` always on | **built** 2026-10-01; live travel verified 2026-10-01 (Arrakeen; Harko Village started on demand, joined 27 s after the request, stopped after 15 min empty); Overmap flight and Deep Desert not yet seen (see [Map scaling](#map-scaling)) |
| 11 | Updates | the watcher detects a new buildid, then: download, re-unpack into a new versioned directory, run the db-utils update, restart units; roll back by switching to the previous directory and restoring the pre-update DB dump | **built**: `dune-awakening update check` (every 3 hours, one notice per new build) and `update apply` (refuses with players online, backs up first, keeps the previous images as `<image>.prev`, mails a notice when it leaves the world down); the DB migration is one-way, so the pre-update backup is the database rollback |

Proprietary files stay in `~/.local/share/dune_awakening_server/` (payload, `unpacked/`). The flake references them by path at runtime and never copies them into the Nix store or Git.

## Map scaling

Decided 2026-10-01 after travel to Arrakeen hung on "Connecting to Arrakeen" (2026-10-01 00:11 EDT). Operator steps and settings are in [operations.md](operations.md#maps).

**What was missing [F].** The world database held one partition (`Survival_1`, dimension 0), and only that map server ran. The traveling player's map server logged `Travel was initiated without specifying Destination.Location or Destination.Dimension, so the target partition id cannot be set. Continuing travel.` and, 98 s later, `RequestTravelInternal: Bgd Travel Failed! Error:5`. Director logged nothing about the request: no `Received travel request` line for `SH_Arrakeen` and no queue for it. Funcom's appliance writes all 35 partitions at world creation (world template `worldPartitions`) and runs Survival_1 and Overmap; Kubernetes starts the others when Director asks.

**How Funcom scales [F, research/funcom-appliance-wiring.md §1.2, §7.6; Director strings].** Every non-default set has `replicas: 0` and `dedicatedScaling: true`; Director (KubernetesClient embedded; strings `Download IGWO server set scales`, `ServerSetScale`, `PowerOffPartition`) patches `ServerSetScale` resources and the operator turns them into pods. Without Kubernetes, Director logs `Missing required environment variable for IGWO` at start and continues; its scale requests have nowhere to go. A map server finds its partition itself: `-PartitionIndex` is only a preference, and `load_world_partition(map, server_id, dimension, preferred_id)` assigns any partition of that map whose current owner is not in `active_server_ids` (servers holding a database connection). The server then reports itself in `farm_state` (game and IGW address, ready, alive, players), which Director and Gateway read. So nothing has to register a new server with Director: the server does it.

**Design.** One map server per map, each namespaced: run directory `runtime/server-<map>/` (pid, console log, `Saved/`, HOME), systemd scope `dune-server-<world>-<map>`, memory cap, and fixed ports from Funcom's slot (game 7776 + slot, IGW 7887 + slot), as Funcom's "next port in sequence" scheme and DASH's all-maps layout do. Survival_1 keeps its exact launch line. Level paths come from the server's own allowed list (`DefaultGame.ini` `m_AllowedAutomatedCommandLineLevels`); `tests/payload/maps-table` checks `data/maps.tsv` against that list, Director's `[InstancingModes]` and Funcom's world template. Demand comes from Director's log, as DASH's production autoscaler reads it (`admin/admin_panel.py` `parse_director_travel_demand`): `Received travel request for N player(s) to MAP` (written at once) and `Processing travel queue for [ClassicalInstancing group] MAP (… num N)` (Director summarizes repeats once a minute). Presence comes from `farm_state.connected_players` of servers in `active_server_ids`. On-demand was chosen over always-on because it costs nothing until someone travels, and an isolated Arrakeen boot was ready in about 10 s, well inside Director's 300 s travel-request lifetime. `MAPS_ALWAYS_ON` is the fallback if live travel shows that Director does not wait for a starting server.

**Verified (isolated stack: own PostgreSQL, brokers and TextRouter on free ports, no FLS token, loopback address, 2026-10-01).** `dune-server` with `DUNE_MAP=SH_Arrakeen` loaded `/Game/Dune/Maps/SocialHubs/Arrakeen/SH_Arrakeen.SH_Arrakeen` in 0.8 s, bound UDP 7779 and 7890, took ServerStatus port 10001 when 10000 was busy, claimed its partition (`farm_state` ready and alive, game port 7779) and became farm leader about 10 s after launch, at about 0.9 GiB (scope `MemoryCurrent`). `dune-server stop` ended it in 2 s; a restart got a new server id and claimed the same partition (the old `farm_state` row stays, marked alive, but leaves `active_server_ids`). The real `dune-map-scaler`, fed a `Received travel request … SH_Arrakeen` line, started it through `dune-world-partitions` and `dune-server`, counted its players with `psql` and stopped it 61 s later with `MAP_IDLE_AFTER=60`.

**Verified live (2026-10-01).** A player traveled from Hagga Basin to Arrakeen (then always-on) at 13:24 EDT and to Harko Village on demand at 14:12 EDT: Director logged the request, the scaler started the map in 4 s, it was READY 17 s after the request and the player joined at 27 s; the scaler stopped both maps after 900 s with nobody on them (map scaler log; `MAPS_ALWAYS_ON` was then removed). So Director queues the player while the server starts, and clients reach the other maps' game ports.

**Inferred, not yet seen live [I].** That the Overmap is what an ornithopter flight out of Hagga Basin uses (no trip has started it yet), and that the Deep Desert behaves like the other on-demand maps. The three `CB_Arrakis_*` rooms are not served (no level path is known).

## Open questions from before the Nix work (settled)

These six were open before the native build was written (2026-09-24). Each is now answered by the running world; the last check was on build 26547981 (1.5.20.1), 2026-11-11.

1. **Does Director start and register with FLS with no Kubernetes API, on 1.5?** Yes [F]. It logs `Missing required environment variable for IGWO` at start and carries on, and its FLS calls succeed: `Battlegroups_SendBattlegroupHeartbeat` and `Battlegroups_DeclareBattlegroupUpdates` return "Request successful" about every 30 s (Director log, 2026-11-11). The world is registered and players join it (readiness.md).
2. **Does TextRouter's HTTP auth work for both brokers without DASH's shim?** Yes [F]. Both brokers authenticate through TextRouter's `/v0/auth/*` (`auth_backends` cache, then `auth_http`; the game broker tries its internal database first, for the GM bridge's own account): `libexec/dune-rabbitmq`, tests/payload/textrouter-auth, and every player session since.
3. **Does the game's AMQP usage survive RabbitMQ 4.x?** Yes [F]. The game broker runs RabbitMQ 4.2.5 (its own log), and chat, whispers and server commands go through it in play. The 3.13.7 fallback was never needed.
4. **The exact 1.5 server command line and env.** Settled in `libexec/dune-server` (`dune-server argv` prints it; the private values go into 0600 `Saved/Config/LinuxServer` ini overrides, never argv), pinned by tests/integration/map-servers, tests/integration/server-config and tests/integration/launchers.
5. **The db-utils entry point and arguments.** Funcom's `updatedb.py --unattended --local-as-remote --no-backup`, run by `libexec/dune-db-setup` (tests/payload/db-setup). The same call has since migrated the world across builds, with the database renamed to each new stream branch (operations.md, "Game database across versions").
6. **Is `Overmap` required for a Hagga Basin login?** No [F]. The Overmap is an on-demand map here and is normally down, and players log in to Hagga Basin regardless (`status --json` shows it down while the map server logs `Join succeeded`, 2026-11-11).

Live travel to another map was verified on 2026-10-01 (Arrakeen, and Harko Village started on demand): [Map scaling](#map-scaling), "Verified live". Not yet seen live: a flight through the Overmap and the Deep Desert.

## First join test: LAN client

The first join test uses a game client on another machine on the same physical LAN as the server host (for example, a server at 192.0.2.10). It can use `-ExternalAddress` set to the server's LAN IP, with no public ingress and no router change. It still needs the host firewall to allow UDP 7777 and TCP 31982 from the LAN only. That is a host change for the host administrator. The server still lists through FLS, so outbound HTTPS to Funcom and the token are still required [I: DASH has LAN-reflection tooling for the case where a public address is advertised and LAN clients must hairpin; advertising the LAN IP avoids that for the test].

## Build log

- 2026-09-24 22:20 EDT: the Postgres and schema steps pass. Funcom's tool connected as `dune` and reported server version 170010. Partition presets available: `basic_battlegroup`, `basic_survival_1`, `development_battlegroup`, `editor_default_1x1`, `full_battlegroup`, `igw_test_small_2x1`, `igw_test_small_2x2`, `igw_training`. `basic_survival_1` looks like the right one for a one-map world [I]; it is not applied yet. Funcom's `funcomdb/app.py` imports `debugpy` unconditionally, so debugpy is a hard dependency.
- Test tiers: `./test` runs everything, including `tests/payload/*`, which needs the local proprietary payload. The Nix check runs `./test --hermetic`, which excludes only the payload tier.
- 2026-09-24 22:50 EDT: TextRouter and Director run natively. Their CLIs show TextRouter requires `--RMQGameHostname`/`--RMQGamePort`, and both accept `--RMQAdminHostname`/`--RMQAdminPort` (Director), `--RMQCredentials user:pass`, `-fls <env>` and `-uselocalfls`. Config comes from `router_config.ini` / `director_config.ini` in the working directory.
- RabbitMQ: `-detached` launches died right after startup under RabbitMQ 4.2.5, so `libexec/dune-rabbitmq` runs the node in the foreground under `setsid` (systemd will run it in the foreground too) and polls `rabbitmq-diagnostics ping` for up to 60 s before `await_startup`.
- 2026-09-24 23:00 EDT: TextRouter observations. It connects to `dune_sb_1_5_3_0` and to the game broker via AMQPS, and serves `/v0/auth/*`. RabbitMQ 4.2.5 accepted its connection. Unknown users get `deny` ("Token is Malformed"). It logs an IGWO error looking for a Kubernetes API at port 6443 with empty host and battlegroup name, then continues. **It logs credentials at INFO**: its minted broker passwords and built-in `bob`/`guest` passwords. Its log is created 0600 and must never be shared. `-uselocalfls` fails (developer "scratch" environment); `-fls retail` works. It does not need the FLS token to start.
- 2026-09-24 23:00 EDT: Director probe, with no token and no Kubernetes. It logs `Failed to parse instancing mode PolarCap_1 Dimension` and `CB_Dungeon_TheFacility ClassicalInstancing`, both non-fatal ini entries its enum does not know. It logs the IGWO/Kubernetes error and continues, connects to the DB, and generates `bgd.<world>.<id>.game/.admin` broker credentials. It then fails at FLS init because the token is absent. It fails locally before any call to Funcom. Its default log level is debug, and it **logs the DB password and minted credentials**, so its log must also be created 0600.
- 2026-09-24 23:05 EDT: game server `DuneSandboxServer-Linux-Shipping` (388 MB) needs only libpthread, libdl, libm, librt, libc, ld-linux and libgcc_s. All resolve against nixpkgs glibc 2.42 after an interpreter patch plus `--add-rpath` for gcc's lib. The original stays untouched; this was checked on a copy.
- 2026-09-24 23:50 EDT: launchers for every piece exist: `libexec/dune-director`, `libexec/dune-gateway`, `libexec/dune-server` and `bin/dune-awakening` (up, down, status in dependency order). Notes:
  - `libexec/dune-world-partitions` creates only Survival_1 dimension 0 with Funcom's `add_partition_unique` and prints its `partition_id`, which becomes `-PartitionIndex`. The fresh schema has no partitions, and Funcom's `basic_survival_1` preset would create four dimensions.
  - Director and Gateway take world overrides from a `conf.d/` directory beside their config, which both binaries search besides `/etc/app/conf.d`. So nothing is written to `/etc`.
  - The game server runs from a symlink farm of the payload tree. Only the binary is copied and patched. `Saved/` is persistent and outside the farm. The FLS token, DB password and join password go into 0600 `Saved/Config/LinuxServer/{Engine,Game}.ini` overrides, not argv [I: Unreal's saved-config hierarchy should apply them; to be verified at first boot]. The server runs under `systemd-run --user --scope` with `MemoryMax=20G` and `MemorySwapMax=0`.
  - `libexec/dune-unpack` replaces the ad-hoc unpack helper. It handles plain and gzip layers and OCI whiteouts. It was verified byte-identical (`diff -rq`) against the helper's trees for the TextRouter and Gateway images.
- 2026-09-25 00:30 EDT: intermittent test failures traced to two root causes, each reproduced before it was fixed:
  - **Funcom parses RabbitMQ ports as Int16.** TextRouter and Director use `StartWebservice(String, Int16 gamePort, …)` and print their usage text for any port above 32767. The tests drew ports from 20000–39999. It reproduced in 7 of 25 runs, and 0 of 25 after the fix. The launchers now refuse such ports with an explicit message. Production 31982 is within the limit, but that makes 31982 close to the maximum usable RabbitMQ port.
  - **Ephemeral-range port collisions.** The tests now pick port blocks with `tests/lib/ports.bash` (20000–32767, checked free with `ss`). The RabbitMQ test then passed 25 of 25.
