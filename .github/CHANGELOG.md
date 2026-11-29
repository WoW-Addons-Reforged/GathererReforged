# Changelog

All notable changes to **Gatherer Reforged** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-11-29

### Fixed
- **World Map Opening Performance (`GUI/GatherMapNotes.lua`)**: Coalesced all `WorldMapFrame` / `ScrollContainer` / `EventRegistry` / `MapWise` draw hooks via `Gatherer.MapNotes.ScheduleMapDraw()` (`C_Timer.After(0, ...)`) so opening or resizing the world map triggers a single `MapDraw()` pass instead of 6–10 redundant synchronous redraws, and cached canvas/layer state in `UpdateOverlayLayering()` to skip unchanged 600-pin frame-level loops (Fixes #1).

## [1.1.0] - 2026-11-18

### Added
- **Zone Farm Route Solver & Gathering Session Tracker (`Core/GatherRoutes.lua`, `GUI/GatherRouteSession.lua`, `Core/GatherCommand.lua`, `GathererReforged.toc`)**: Added `/gather route` / `/gather session` to generate optimized zone farm loops (Nearest-Neighbor + 2-Opt) with WorldMap route lines, TomTom/Map waypoint stepping, and a live session tracker (nodes/hr, type breakdown, and looted item counts).

### Fixed
- **Fishing School Recording (`Core/GatherScanner.lua`)**: Fixed `processLoot()` rejecting fishing pool loot because `GetLootSourceInfo(1)` does not return a `GameObject-` GUID for `IsFishingLoot()`, added `lastPoolTip` fallback and `C_Spell.GetSpellInfo` support, preserved `lastPoolTip` across brief unit mouseovers, and expanded German fishing pool keywords (`trümmer`, `elementar`, `schlamm`, `ölig`).
- **Fishing School / Pool Recording & Live Bridge (`Core/GatherScanner.lua`, `Data/GatherNodes.lua`, `Core/GatherIntegrations.lua`)**:
  - Replaced the unconditional `IsFishingLoot()` early return in `processLoot()` so **Fishing Schools / Pools / Wreckage** are recorded with their exact coordinates, primary fish icon, and loot drops, while open-water fishing without a hovered pool continues to be ignored.
  - Added dedicated `FISHING_SPELLS` detection (including empty-target `UNIT_SPELLCAST_SENT` casts and fishing spell icons), `lastPoolTip` / `lastFishingCast` tracking across bobber hover/cast duration, multilingual pool keyword matching, and bobber-name filtering.
  - Added `allowDynamicOpen` support in `Gatherer.Nodes.RegisterDynamicNode` for verified fishing pools and live-bridged `"Fishing"` nodes from GatherMate2 / GatherRadar.
- **Dynamic Addon Version in Tooltip (`Core/GatherMain.lua`)**: Read `Gatherer.Var.Version` directly from `GathererReforged.toc` metadata (`C_AddOns.GetAddOnMetadata` / `GetAddOnMetadata`) instead of a hardcoded `"1.0.4"` string so the LDB tooltip always matches the `.toc` version.

## [1.0.5] - 2026-11-14

### Fixed
- **Packager `Interface-Wrath` / `Interface-Titan` & `Interface-Forever` Headers (`GathererReforged.toc`)**: Moved `38002` to `## Interface-Titan: 38002` and `16001` to `## Interface-Forever: 16001` so `BigWigsMods/packager@v2` validates all flavor `.toc` headers cleanly.

## [1.0.4] - 2026-11-14

### Added
- **Full `OpenMap` Integration (`Core/GatherMap.lua`, `GUI/GatherMapNotes.lua`, `Core/GatherIntegrations.lua`, `GathererReforged.toc`)**:
  - Added `OpenMapAPI.WorldFromMap` / `OpenMapAPI.MapFromWorld` projection in `PlaceIconOnWorldMap` so Gatherer nodes align seamlessly across OpenMap's stitched world view (including adjacent zones outside `[0, 1]`).
  - Added `OpenMapAPI.ArtTopLevel()` layering in `UpdateOverlayLayering` so Gatherer pins always render above OpenMap's stitched terrain art.
  - Registered `OpenMap_StitchedChanged` and `OpenMap_ViewChanged` callbacks plus **OpenMap** Show-menu toggles (`Gatherer Nodes`, `Herbs`, `Mining`, `Treasures`) via `OpenMapAPI.RegisterMenuToggle`.

### Fixed
- **OpenMap & WorldMap Canvas Zoom Pin Scaling (`GUI/GatherMapNotes.lua`)**: Hooked `WorldMapFrame.OnCanvasScaleChanged` in addition to `WorldMapFrame.ScrollContainer.OnCanvasScaleChanged` so map addons that zoom the canvas directly (such as **OpenMap**) trigger pin rescaling instead of leaving WorldMap nodes oversized.
- **Flavor TOC Interface Versions & `no-lib` Metadata (`GathererReforged.toc`, `.pkgmeta`, `Core/GatherMain.lua`)**:
  - Added all missing client interface numbers (`110207, 120000, 120001, 120005` in `## Interface-Retail:`, `16001` in `## Interface-Classic:`, and `38002` in `## Interface-Wrath:`) so generated flavor `.toc` files (`_Mainline.toc`, `_Vanilla.toc`, `_Wrath.toc`, etc.) include every supported client version and no longer trigger WoW's `"Incompatible"` warning.
  - Added `## X-Embeds: Ace3, LibSharedMedia-3.0, LibDBIcon-1.0, LibDataBroker-1.1, LibStub` alongside `## OptionalDeps:` and `#@no-lib-strip@` so both standard embedded packages and `-nolib` packages work seamlessly.

## [1.0.3] - 2026-11-08

### Fixed
- **Preserve `Gatherer.IsSafeString` & `Gatherer.IsSafeValue` (`Core/GatherObjects.lua`, `Core/GatherComm.lua`)**:
  - Preserved `Gatherer.IsSafeString` and `Gatherer.IsSafeValue` from `Core/GatherPolyfills.lua` when `Core/GatherObjects.lua` initializes the `Gatherer` table, and added a self-contained `isSafeStr` guard in `Core/GatherComm.lua`, fixing `GathererReforged/Core/GatherComm.lua:63: attempt to call a nil value`.
  - Normalized hyphens and spaces in `isSelfSender(who)` (`"Shyvin-Shy"` vs `"Shyvin Shy"`) so self-sent node broadcasts are reliably suppressed on realms with multi-word character names.

## [1.0.2] - 2026-11-08

### Fixed
- **Suppress Self-Echoed Node Broadcasts (`Core/GatherComm.lua`, `Core/GatherIntegrations.lua`)**:
  - Recorded outgoing `GathX`, `GRBNode`, `GM2SD`, and `GatherRadar` payloads (`lastSentMessage` / `lastExternalSent`) on send and enhanced `isSelfSender(who)` to strip `-Realm` suffixes (including realms with spaces) and match character surnames (e.g. `"Shyvin Shy"` on WoW Forever where `UnitName("player")` returns `"Shyvin"`), preventing the player's own gathered nodes from being echoed back as received guild/group nodes.

## [1.0.1] - 2026-11-08

### Added
- **Dynamic Price Source Selector**: Added a **Price Source** dropdown under *Integrations & DB* that dynamically lists only currently installed/loaded Auction House addons (**Auctioneer Reforged**, **Auctionator**, **TradeSkillMaster (TSM)**, **OribosExchange**, **RECrystallize**) alongside *Automatic* and *Vendor Sell Price Only*.
- **Enhanced Auctioneer Reforged Support**: Added fallback support for `Auc-Util-Appraiser` (`Appraiser.GetPrice`) and `Informant` (`Informant.GetItem`) vendor prices, and added `Auc-Advanced` and `Informant` to `OptionalDeps`.

### Changed
- Prioritized **Auctioneer Reforged** first when the price source is set to *Automatic*.

### Fixed
- **Accurate Node Recording Only on Interaction (`Core/GatherScanner.lua`)**:
  - Disabled automatic background Minimap radar node saving (`runMinimapRadarScan`) and premature `WorldFrame:OnMouseDown` recording that previously saved nodes while merely hovering, turning the camera, or clicking from a distance.
  - Nodes are now saved **only** when actually gathered (`LOOT_READY` / `LOOT_OPENED` right at the node) or when a right-click within interact range triggers a locked/skill-requirement message (`UI_ERROR_MESSAGE`).
- **Classic & Forever Profession Skill Detection (`Core/GatherUtil.lua`)**:
  - Updated `Gatherer.Util.GetSkills()` to check both modern `GetProfessions()` and Classic `GetNumSkillLines()` / `GetSkillLineInfo()`, preventing Herbalism/Mining from being treated as unlearned on hybrid clients.
- **Node Deduplication & Position Accuracy (`Core/GatherStorage.lua`)**:
  - Increased node merge radius to `20` yards (or `0.006` normalized zone coordinates) and ensured real harvests overwrite any previous unharvested `"REQUIRE"` coordinates instead of averaging with them.
  - Added automatic startup deduplication in `PurgeInvalidDynamicNodes()` to merge existing duplicate node trails in `GatherItems`.
- Fixed missing close button (`UI-StopButton`) and checkbox checkmark (`UI-CheckBox-Check`) icons in `GathererConfigFrame`, `GathererReportFrame`, and `GathererNodeSearchFrame` when running alongside `ElvUI` / `AddOnSkins` or custom UI fonts.
- **ElvUI Ace3 Skin Compatibility (`GUI/GatherReport.lua`, `GUI/GatherAceGUI.lua`)**: Cleared `callbackBackdropColor` and hid `iborder`/`oborder` in `UIStyle.ApplyBox`, hid `checkbg.backdrop` in `styleAceCheckBox`, and enforced left-aligned text on AceGUI `Dropdown` widgets when ElvUI's Ace3 skin is active.

## [1.0.0] - 2026-11-07

### Added
- **Cross-Addon Sharing Bridge**: Live node sharing and synchronization with **Gatherer Reborn** (`GRBNode`), **GatherMate2_Sharing** (`GM2SD`/`GMSD`), **GatherRadar** (`GatherRadar`), and **GatherLite** (`G2G`) across Guild, Party, Raid, and Instance channels.
- **Virtual Minimap Radar Scanner**: Coroutine-based Minimap radar (`Minimap:UpdateMouseoverAtPoint` + `C_TooltipInfo.GetMinimapMouseover`) that automatically detects and records tracked herbs, ores, treasures, and fishing pools from up to ~100 yards away, complete with skill-difficulty border rings and a live-radar glow indicator.
- **1-Click `GatherMate2` & `GatherMate2_Data` Importer**: Direct database import for saved `GatherMate2` / `GatherRadar` nodes and pre-populated Wowhead databases across all expansions (`/gatherer import`).
- **Live Market Values**: Displays current Auction House prices from **Auctionator**, **TradeSkillMaster (TSM)**, **OribosExchange**, **RECrystallize**, and **Auctioneer** in node tooltips and reports.
- **Session & Gold-per-Hour (GPH) Tracker**: Tracks session duration, nodes/hour, loot value, and GPH in the LDB feed, Minimap tooltip, and Report sidebar (`/gatherer session`, `/gatherer reset`).
- **Harvest Cooldown ("Respawn Timer")**: Automatically dims recently harvested nodes on the Minimap and 3D HUD for a configurable respawn duration.
- **Ecosystem Integrations**: Native support for **MapWise**, **Routes**, **FarmHud**, **ElvUI**, **Leatrix Maps**, and **TomTom** / Blizzard waypoints (`Shift+Right-Click` or `Alt+Left-Click` on World Map pins).
- **Modernized UI & Built-in 3D HUD**:
  - Redesigned **Gatherables Report** and **Node Density Search** windows with category tabs, instant search, sortable columns, and waypoint support.
  - Added live **UI Font Size (`10pt – 18pt`)** scaling (`A-` | `13pt` | `A+` header buttons in `GathererConfigFrame`, `GathererReportFrame`, and `GathererNodeSearchFrame`) with automatic button width calculation (`btn:UpdateSize()`) so localized labels never overflow.
  - Integrated **3D Heads-Up Display (HUD)** directly into the main AddOn.
  - **Ace3** options panel (`AceConfig-3.0` / `AceGUI-3.0`), **`LibDBIcon-1.0`**, **`LibDataBroker-1.1`**, and Blizzard **Addon Compartment** support.
- **Multi-Client & Dynamic Node Support**: Native `C_Map` mapping engine and automatic discovery of new herbs, ores, treasures, fishing schools, gas clouds, and archaeology nodes across **Retail (12.x)**, **Classic Progression**, **Classic Era**, and **WoW Forever (16001)**, including recording herbs and ores on click even without Herbalism or Mining learned.

### Changed
- Rebranded and modernized Norganna's classic *Gatherer* as **Gatherer Reforged** under **GPL-3.0** (upgraded from `GPL-2.0-or-later`).
- Migrated all 18 supported languages (`enUS`, `deDE`, `frFR`, `esES`, `esMX`, `itIT`, `ptBR`, `ptPT`, `ruRU`, `koKR`, `zhCN`, `zhTW`, `csCZ`, `daDK`, `elGR`, `nlNL`, `plPL`, `trTR`) to native **`AceLocale-3.0`** files with 100% translation coverage.
- Modernized node icon resolution using built-in FileDataIDs and item icon fallbacks to prevent missing textures across game flavors.

### Fixed
- Resolved WoW 12.x `<secret string>` taint errors during tooltip and world object scanning.
- Added pre-Cataclysm Classic and *WoW Forever* localized node aliases and canonical `PrimaryNames` across all locales (e.g., German `"Kupfervorkommen"`, `"Zinnvorkommen"`, `"Winterbiss"`, `"Pestblüte"`) so localized clients always display native node names instead of English variant aliases, and prioritized built-in `Gatherer.Icons` over `Gatherer_DropRates` in `GetGatherTexture` so treasure chests and barrels always show their container icons instead of random looted item icons.
- Strict `GameObject-` GUID, spell, and tooltip-type validation in the loot and unskilled-click scanners, plus automatic database cleanup/migration after `GatherItems` loads, preventing mob corpses, quest objects, or stale herb tooltips from ever being recorded on ore veins.
- Fixed modern WoW API compatibility across `C_Map`, `C_AddOns`, `C_Minimap`, `C_ChatInfo`, `BackdropTemplate`, and `StaticPopupDialogs`.
- Fixed 3D HUD combat detection, icon trimming, and indoor/instance facing handling.

### Removed
- Removed discontinued legacy libraries (`Astrolabe`, `DongleStub`, `Babylonian`, `!Swatter`, `SlideBar`) and obsolete XML configuration frames.

---

# Legacy Changelog (Gatherer Upstream)

## [7.3.1] - 2017-09-05
- Final upstream release of Norganna's *Gatherer* (Legion Patch 7.3) prior to **Gatherer Reforged** (`1.0.0`).
