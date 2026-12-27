# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.4.3] - 2026-12-27

### Added
- End city chests now have a 15% chance to drop Mending books
- Seasonal challenge advancements now give an I.O.U. upon completion
- "Happy Holidays!" advancement for completing every other winter advancement

### Changed
- Lootr containers are now unbreakable

## [4.4.2] - 2026-12-21

### Changed
- Replaced parrot with chicken in "The Twelve Days of Christmas" advancement, as parrots refused to breed in captivity.

## [4.4.1] - 2026-12-20

### Fixed
- Most winter advancement progress now persists between sessions (relogs & deaths)

### Changed
- Substitute Santa no longer has to be completed in one play session
  - "Sorry, Snow!" -Colonel
- Replaced polar bear with snow fox in "Santa Baby" advancement to account for global warming

## [4.4.0] - 2026-12-19

### Added
- Stonecutter unpacking recipe for netherwart block
- Dye conversion recipes between netherwart and warped wart blocks
- Custom death drops for Alexa, Addy, Peii, and Me (Colonel)
- Stonecutter recipe for hay block -> straw bed
- Winter 2026 advancements pack until February
- Reusable straw beds (like comforts sleeping bags)

### Changed
- Chunk forceload limit in claims is now 64 (previously 10)
- Smooth sandstone can be instamined with efficiency 5
- Moved the luckperms data folder out of mods and into config
  - "so much better" -Syfe

## [4.3.0] - 2026-11-25

### Added
- Recipe viewer option in the installer: EMI (default), REI or JEI.
- Logs can now be crafted directly into sticks
- Small vanilla flowers can now be duplicated using bonemeal, similar to tall flowers
    - Also includes lilypads and eyeblossoms (26.1+).
    - Excludes torchflower, wither rose, and golden dandelion.
- Brown dye can now be crafted from orange dye and black dye
- Green dye can now be crafted from yellow dye and blue dye
- Black dye can now be crafted from coal / charcoal
- Rose bush can now be crafted from 4 poppy
- Peony can now be crafted from 4 pink tulip
- Lilac can now be crafted from 4 allium
- Sunflower can now be crafted from 4 dandelion
- Concrete can now be crafted from 8 powdered concrete and a water bucket
- Mud can now be crafted from 8 dirt and a water bucket
- Coarse dirt can now be turned into normal dirt in a stonecutter
- Wool can now be turned into string in a stonecutter

### Fixed
- Saving a schematic containing a copper pipe no longer crashes the game
- Fallingtree now accepts previously non-accepted trees

### Changed
- Disabled a lag compensation setting to fix spear charging
- Disabled spawn protection
- Mastercutter recipes are now handled directly in Clover
- Updated fallingtree behavior to be nicer

## [4.2.0] - 2026-11-20

### Added
- Staff can now go off duty in-game with `/lp user <name> parent add offduty`, and back on duty with `parent remove offduty`.
- Hey Wiki, this mod is useful for finding the Minecraft Wiki page for anything in game easier (can be helpful when looking at game mechanics).

### Changed
- Streams reflowing waterways will no longer push players/mobs/boats
- Streams reflowing wands are now disabled
- Increased falling tree max block count
- Poplar signs and trapdoors fixed (patched upstream from drops backport)
- Wool slabs when placed together now drop two slabs instead of one (patched upstream from drops backport)

### Removed
- Moved Dyn Lights to an optional as a number of players have found that they have stutters when using the mod.

## [4.1.0] - 2026-11-13

### Added
- Fancymenu title screen
- Nether and end blocking

### Changed
- Players are now hidden from squaremap web viewer

## [4.0.4] - 2026-11-13

### Added
- Builders option in the installer: Litematica, Syncmatica (share schematics on the server) and Axiom.
- Redstoners option in the installer: MiniHUD, Litematica and Syncmatica.
- Tweakeroo as its own optional toggle in the installer.
- New installs also list the auth server (`auth.clovercraftsmp.com`), used to link a Discord account to a Minecraft account.
- The installer now preselects sensible options on first launch: Standard graphics, no LODs, Xaero's Minimap, and no creator, builder or redstone tools.

### Changed
- High contrast block outline is now off by default for new installs.

### Fixed
- Surveyor and Clover now properly generates structures and loot

## [4.0.3] - 2026-11-11

### Added
- Hoofprint is now available as a map option.
- Chunksmith pregenerates the world and sends its LOD data to players using Voxy or Distant Horizons, so distant terrain shows without exploring it first.
- MixinTrace Reborn, which lists the mixins involved in a crash report.
- Redstone Tweaks resource pack.
- New installs have the CloverCraft server in their server list.
- Issue forms for suggesting mods and reporting problems.
- Contributor tooling: `mise run setup` for first-time setup, and `mise run mod:add` to add a mod with its side, flavor and changelog entry.
- A bot that fixes TOML formatting and `index.toml` on pull requests, so configs can be edited straight from GitHub.
- `ci:check` now catches typos in `unsup.toml` and an out-of-date offduty group.
- `mise run motd:generate` builds the server list MOTDs from `config/MiniMOTD/quotes.txt`, centred to the pixel and checked to fit.

### Removed
- Chunky, replaced by Chunksmith (`/chunky` still works as an alias).

### Changed
- Reworked server permissions. Essential Commands and Open Parties and Claims now follow LuckPerms ranks.
- The `offduty` rank now removes all staff, community rep and developer powers.
- Players are sorted in the tab list by rank.
- Production deploys back up the server before publishing the new pack, so a failed backup no longer leaves players on a newer pack than the server.

## [4.0.2] - 2026-11-11

### Changed
- Updated some server configs

## [4.0.1-beta.03] - 2026-11-10

### Added
- Added `CONTRIBUTING.md` and basic project documentation.
- Basic QOL mods and performance mods.
- Tag production releases, pushing a `vX.Y.Z` tag builds the client pack, boots a ci server on the tagged commit, takes a backup of prod, deploys the `prod` branch, then publishes releases.
- CI now fails on more edge cases.
- Releases refuse to run with an empty `[Unreleased]` changelog, use it as the release notes, then move it under the new version on `main` automatically.
- Crash Assistant now ships with a generated `modlist.json`, so crash reports accurately show which mods a player added, removed or changed compared to the pack.
- Discord notifications: staff get pinged when staging or prod is deployed or restarted (and when a deploy or release fails), and players get a release announcement with the changelog and download links.

### Changed
- Swapped to Packwiz from Pakku for modpack management.
- `mise run build:clients` takes an explicit channel and directory, a stripped version like `4.0.0` no longer points clients at the local server.
- Reworked all workflows
- Deploys now push with `--force-with-lease` and keep the server's `unsup.ini` in sync.
- Pre-release backups stay on the Pterodactyl panel instead of also being downloaded into CI, and the deploy now waits for the backup to actually complete.
- Client artifacts no longer include the version in their filename (`unsup-prod.mrpack`, `prism-unsup-prod.zip`, `modpack-prod.mrpack`), so release downloads have stable names.
