# halcyon-setuptools has moved into the Halcyon repository

halcyon-setuptools held one tool, `hc-database`, which creates the Halcyon grid databases. It is now part of the Halcyon
repository (GitHub `HalcyonGrid/halcyon`) as `tools/Halcyon.Database`, decided in Halcyon's ADR 0018. It keeps the old
command line, with every spelling the old tool accepted, and adds `--upgrade`, which applies the numbered schema upgrade
scripts a database has not had yet. It runs on .NET 11 with MySqlConnector, and ships for Windows and Linux, self-contained,
in the release archives of Halcyon. Do not develop it here any more; this repository should be archived.

Where it is now (Halcyon, branch `master`, tagged `v10.0.0`):

| Here | In Halcyon |
| --- | --- |
| `Source/hc-database/` | `tools/Halcyon.Database/` |
| `Source/hc-database/sql/halcyon-core-base.sql`, `halcyon-rdb-base.sql` | `database/halcyon-core-base.sql`, `database/halcyon-rdb-base.sql`, plus `database/upgrades/` (embedded in the tool) |
| `README.md` | `docs/database.md`, and `docs/setting-up-a-grid.md` for a new grid |
| `hc-database.exe` from the AppVeyor releases | `hc-database` (`hc-database.exe` on Windows) in the Halcyon release archives |

**The schema files here are out of date.** Halcyon's copies have moved on, and its tool brings an older database up to
date. Do not install a grid from the dumps in this repository.

**Moving a grid.** Replace the old `hc-database.exe` with the one from a Halcyon 10.x release and run it with `--upgrade`
for the core database and for each region database. The steps, with exact commands, and what a grid run with a website
toolkit has to change, are in `docs/upgrading.md` in Halcyon.

**This repository stays as it is.** Its history and releases are kept for reference.
