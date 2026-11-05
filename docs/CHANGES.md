## v3.7.8 - 2026-11-05

- Releases are now built with our own packager and published to CurseForge, Wago and GitHub (and WoWInterface where a listing exists).
- No gameplay changes.

# Non-beta Candidate: [v3.7.7](changelogs/3.7.7.md)

Retail 12.1.5 / Interface `120105`; client testing and publication pending.

# v3.7.6 - 2026-09-29

## Changes
- Added the `AGENTS.md` framework-build and interface-versioning directives; the Retail TOC interface is refreshed to the live `120100`.

# v3.7.5 - 2026-08-08

## Changes
- **Full RGX-Framework migration**: Gutted and rebuilt core on RGX-Framework
  - Events → `RGX:RegisterEvent`
  - Timers → `RGX:After` / `RGX:Every`
  - Slash commands → `RGX:RegisterSlashCommand`
  - Minimap button → `RGXMinimap:Create()`
  - Database → `RGX:NewDatabase()`
  - Modular file structure: core, events, commands, minimap, teleport, utils, localization
- Removed manual frame, C_Timer, SLASH_ boilerplate (~600 lines removed)

# v3.7.4 - 2026-08-07

## Changes
- TOC bump: Now retail-only (Interface 120007). Removed Cata/MoP/Retail-era interface entries.

# v3.7.3 - 2026-06-30

## Changes

- Updated for WoW Retail 12.0.7 (Interface 120007).

# v3.7.2 - 2026-04-29

## Changes
- Minimap tooltip: "Teleport Helper" subtitle moved to its own line under the title for cleaner layout.
