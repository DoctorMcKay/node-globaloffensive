# Release Notes

## v2.7.2 - December CS2 protocol sync

- Synced protobufs through GameTracking-CS2 commit `1f0929becf45ae98da160cdc3e62e84745fdeebc`
  (November 17, 2026). Only `base_gcmessages.proto` changed: it adds `CMsgVolatileContainerPricesheet`
  (volatile container price sheet entries); the generated module was regenerated.
- Updated Vitest, Prettier, ESLint, and eslint-config-prettier to their latest patch/minor releases.

Compatibility: no public API changes and no Game Coordinator message ID changes. Live Steam/GC behavior remains unverified.

## v2.7.1 - November CS2 protocol sync

- Synced protobufs through GameTracking-CS2 commit `82e2b9d62cc97f1358c68a220a4a392c9e41c509`
  (November 11, 2026). Only `netmessages.proto` (removed `uncompressed_size`, field 8 reserved) and
  `source2_steam_stats.proto` (new CPU and thread-pool fields) changed; their generated modules were regenerated.
- Updated Vitest to 5.1 and Prettier to 3.10.

Compatibility: no public API changes and no Game Coordinator schema changes. Live Steam/GC behavior remains unverified.


## v2.7.0 - October CS2 protocol refresh and protobufjs 8

- Synced all 44 upstream protobuf files through GameTracking-CS2 commit `b73cfdeb35e48bb20a5e6b2edc8ee3aad14dcf39`
  (October 28, 2026). Upstream marked many legacy item messages `_DEPRECATED` with unchanged numeric IDs and
  removed unused GC definitions, including `steammessages_gc.proto`.
- Upgraded the protobuf runtime to protobufjs 8.8.1 and regenerated all schema modules with protobufjs-cli 2.7.1.
  Canonically encoded messages encode and decode exactly as with protobufjs 7.
- `connectionStatus` and `disconnectedFromGC` keep reporting GC connection statuses missing from the schema,
  which protobufjs 8 would otherwise drop as closed proto2 enum values.
- `download-protos` prunes protos deleted upstream (refusing when upstream lists none), and `generate-protos`
  removes their stale generated modules.
- Updated TypeScript to 7.0, Vitest to 5.0, ESLint, Prettier, and `@types/node`; CI uses checkout v7,
  setup-node v7, and Bun 1.4.4. Packed declarations are compiled with TypeScript 5.9 and 7.0.

Compatibility: no public API changes, and Node.js 14+ runtime support is unchanged. Direct consumers of the
generated protobuf modules lose the definitions upstream removed and get protobufjs 8's stricter decoding of
malformed or non-canonical input; see CHANGELOG.md. Live Steam/GC behavior remains unverified.


## v2.6.0 - Request lifecycle and verification

- Added a reusable fake Steam transport, independent outgoing/incoming wire fixtures,
  and a shared randomized inspect corpus. New tests are no longer hidden by the test-directory ignore rule.
- Centralized request cleanup and same-key serialization; added `cancelPendingRequests()`,
  `dispose()`, and `RequestError` codes with mutation uncertainty. Failed sent keys remain
  quarantined for the client lifetime and are never automatically retried.
- Fixed subscription-after-send races, wrong notification correlation, discarded additional
  profiles, absent wear coerced to zero, duplicate/reordered inventory changes, unsigned
  storage-unit IDs, and malformed nested protobuf/craft payload handling.
- Added schema-generated public response/event types and compile-time consumer examples.
  Corrected Promise overload inference and the numeric `ItemInfo.accountid` declaration.
- Added an explicit [feature support matrix](FEATURE_SUPPORT.md) and a safe, opt-in
  authenticated live runner with individually designated mutations and inventory assertions.
- Added packed consumer CI across Node 14/16/18/20/22/24 and steam-user 4.2.0/4.29.3/5.3.0.

Migration: existing calls remain compatible. Handle request rejections, reconcile uncertain
mutations before any manual retry, and dispose unused clients. Read FEATURE_SUPPORT.md
for quarantine semantics and callback differences. Live Steam/GC behavior remains unverified;
schema-correct sends and offline notifications do not establish server-side feature support.


## v2.5.0 - September CS2 Protocol Refresh

### Added

- Latest pet protocol module and `ackPetEvent(petItemId)` fire-and-forget helper with uint64 validation
- Inspection fields `customnames`, `pet_food_expiration_date`, and `blobdata`, with TypeScript declarations
- New upstream clan tags, encrypted network messages, remote server commands, serialization settings, and network performance metrics

### Changed

- Synced all 44 upstream protobuf files through GameTracking-CS2 commit `3fc98e763328f7d1627405b389d1b6b69c5b0e38` (September 25, 2026): eight changed files and one new file
- Regenerated all 44 schema modules and their loader
- Preserved `inspectItem()`'s `customname` field as the last entry in `customnames`, or `null`, matching the previous singular protobuf decoder
- Pinned each protobuf download run to one upstream commit; `PROTO_REF` optionally selects a snapshot

### Compatibility

- Direct consumers of generated protobuf modules must use `customnames` instead of `customname` when encoding inspection data. The public `inspectItem()` API retains its compatibility alias.
- Upstream renamed legacy chat/team-money enum entries with the `_CSGOLegacy` suffix and removed the obsolete weapon-sound `stealth` field.
- Live Steam/GC operations have not been tested; the pet protocol defines no acknowledgement response.

Validation: 185 offline tests and ESLint pass; all 45 generated files reproduce exactly. The packed npm artifact passes a consumer smoke test on Node.js 24.21.0.

---

## v2.4.1 - Dependency Security Refresh

Validation: 171 tests and ESLint pass; all 44 generated files (43 schema modules plus loader) reproduce exactly. The packed package passes offline consumer smoke tests on Node.js 14.21.3 and 24.18.1 with SteamUser 4.29.3 and 5.3.0.

### Changed

- Raised the protobuf runtime minimum to `^7.6.6` and the generator to `^1.3.3` for security fixes; regenerated all 43 static schema modules
- Updated ESLint to `^10.10.0`, Prettier to `^3.9.6`, Vitest to `^4.1.11`, and the development Steam client to `^5.3.0`
- Refreshed the Bun lockfile, including patched transitive tooling dependencies
- Preserved Node.js 14+ runtime support and the existing `steam-user >=4.2.0` peer requirement
- Normalized the npm repository URL

### Tests

- Added offline integration tests using the real SteamUser constructor, outgoing GC payloads, and incoming inspection event dispatch

### Known limitations

- The Steam peer dependency still brings audit findings through `adm-zip` and `steam-appticket`'s protobufjs 6 dependency. This release does not force major-version overrides of those upstream dependencies.
- Live Steam authentication and GC operations were not tested.

---

## v2.4.0 - CS2 Protocol Refresh and Masked Inspect Links

**Release Date:** September 8, 2026

CS2 embedded/masked inspect links now work with `inspectItem()` without contacting the Game Coordinator. The Promise and callback APIs preserve string item IDs, normalize wear and sticker data, and emit the existing inspection events. Legacy S/M links continue to use the GC. Malformed embedded tokens throw synchronously.

Updated `cstrike15_usermessages.proto` and `econ_gcmessages.proto` and regenerated their JavaScript modules. The schemas now include custom HUD clicks and VAC reviewer messages and remove obsolete trading enum entries. Legacy trading constants in `language.js` remain for compatibility.

Upstream protobuf snapshot: [GameTracking-CS2 fd04856](https://github.com/SteamTracking/GameTracking-CS2/commit/fd04856b8668f11cb31ed2b22574607dd9c365e0), August 24, 2026. Masked inspect wire format is based on [DoctorMcKay/node-globaloffensive's decoder](https://github.com/DoctorMcKay/node-globaloffensive/commit/97e098f30321133c95bd114335a23bca469fe815).

The Bun lockfile now matches the dependency ranges already declared in the package manifest. Validation: 169 tests pass, ESLint passes, all 43 upstream schema hashes match the pinned snapshot, and the packed npm artifact passes a consumer smoke test. No live Steam account or GC operations were used for validation.

---

## v2.3.1 - Latest Protobuf Sync

**Release Date:** July 2026

### Summary

This release syncs protobuf definitions with the latest upstream GameTracking-CS2 versions and keeps GC message ID mappings current.

### Changes

- Updated 13 upstream `.proto` files from GameTracking-CS2
- Regenerated all `protobufs/generated/*.js` modules
- Added `SetClanId` (9229) and `VolatileShopSubscribe` (9228) to `language.js`
- New upstream fields include `cheating_penalty_level`, `clan_id` on `CSOPersonaDataPublic`, and `CMsgGCCStrike15_v2_SetClanId`

### Technical Details

- All changes are backward compatible for existing consumers
- Package version bumped from `2.3.0` to `2.3.1` for npm publishing

---

## v2.3.0 - Latest Protobufs, Commendations & Crate Field Support

**Release Date:** June 2026

### Summary

This release updates protobuf definitions to the latest upstream GameTracking-CS2 versions and adds public API coverage for newly supported CS2 message fields.

### New Features

- Added `commendPlayer(accountId, commendation, matchId, tokens)` for `CMsgGCCStrike15_v2_ClientCommendPlayer`
- Added optional `volatileLimit` support to `openCrate()`
- Added `steammessages_gc.proto` and generated `protobufs/generated/steammessages_gc.js`
- Added public `helloGC()` wrapper for the documented manual GC hello/retry flow

### Changes

- Updated and regenerated protobuf definitions from GameTracking-CS2
- Made `scripts/generate-protos.js` deterministic by sorting proto files and removing timestamp-only loader changes
- Added focused tests for `openCrate()` and `commendPlayer()` payload generation
- Updated README, examples, detailed documentation, release notes, and TypeScript declarations to match the current public API
- Cleaned up lint warnings in `inspectItem()`

### Technical Details

- All changes are backward compatible for existing consumers
- Package version bumped from `2.2.4` to `2.3.0` for npm publishing

---

## v2.2.4 - Proto Update Script & Latest Protobuf Definitions

**Release Date:** March 2026

### Summary

This release adds an automated protobuf download script and updates all protobuf definitions to the latest upstream GameTracking-CS2 versions.

### New Features

#### Proto Update Script

- Added `scripts/download-protos.js` to automatically fetch latest `.proto` files from SteamDatabase/GameTracking-CS2
- Added npm scripts: `download-protos`, `generate-protos`, and `update-protos` (runs both)
- Enables one-command protobuf updates via `npm run update-protos`

#### New Protobuf Definitions

- Added `source2_steam_stats.proto` with Steam stats message definitions
- Added `cs_usercmd.proto` / `usercmd.proto` with user command definitions

### Changes

#### Updated Protobuf Definitions

- Updated `netmessages.proto` with new network message fields
- Updated `enums_clientserver.proto` with new enum values
- Updated `uifontfile_format.proto`, `usermessages.proto`, `demo.proto` with latest upstream changes
- Updated `base_gcmessages.proto` and `cstrike15_gcmessages.proto` with new fields
- Removed outdated `steammessages_base.proto` (no longer in upstream)

#### Regenerated JS Files

- All `protobufs/generated/*.js` files regenerated from updated `.proto` sources

#### Housekeeping

- Removed outdated internal documentation files
- Updated dev dependencies (`eslint`, `prettier`, `vitest`, `protobufjs-cli`)
- Added `bun.lock`

### Technical Details

- All changes are non-breaking for existing consumers
- 100% backward compatible
- Proto files now match latest GameTracking-CS2 upstream

---

## v2.2.3 - Code Quality, TypeScript Definitions & Developer Tooling

**Release Date:** March 2026

### Summary

This release focuses on developer experience and code maintainability. It introduces TypeScript type definitions, extracts magic numbers into named constants, adds ESLint + Prettier for consistent formatting, and sets up Vitest for testing.

### New Features

#### TypeScript Type Definitions

- Added comprehensive `types/index.d.ts` with full type definitions for all public APIs
- Typed all methods, events, enums, and item structures
- Enables IntelliSense and compile-time type checking for TypeScript projects

#### Named Constants

- Added `constants.js` extracting all magic numbers into descriptive named constants
- Covers Steam/App IDs, GC connection parameters, operation timeouts, shared object types, item definition indices, and attribute definition indices
- Improves code readability and maintainability

### Improvements

#### Developer Tooling

- Added ESLint configuration (`eslint.config.js`) with Prettier integration
- Added Prettier configuration (`.prettierrc`, `.prettierignore`)
- Added Vitest configuration (`vitest.config.mjs`) for unit testing
- Added `lint`, `lint:fix`, `format`, and `test` npm scripts

#### Code Formatting

- Standardized code formatting across all source files using Prettier
- Improved readability in `index.js`, `handlers.js`, `enums.js`, `language.js`, and `scripts/generate-protos.js`

### Technical Details

- All changes are additive and non-breaking
- 100% backward compatible
- Published `files` list updated to include `constants.js` and `types/`

---

## v2.2.0 - Crate Opening & Item Customization Operations

**Release Date:** December 19, 2024

### Summary

This release adds comprehensive support for crate opening and item customization operations, including sticker extraction/encapsulation, patch management, and keychain operations.

### New Features

#### Crate Opening

- Added `openCrate()` method to open crates using keys
- Full Promise and callback API support
- Configurable timeout (`_crateTimeout`, default: 30000ms)

#### Sticker Operations

- Added `extractSticker()` method to extract stickers from items
- Added `encapsulateSticker()` method to encapsulate stickers
- Configurable timeout (`_stickerTimeout`, default: 10000ms)

#### Patch Operations

- Added `applyPatch()` method to apply patches to items
- Added `removePatch()` method to remove patches from items
- Configurable timeout (`_stickerTimeout`, default: 10000ms)

#### Keychain Operations

- Added `applyKeychain()` method to apply keychains to items
- Added `removeKeychain()` method to remove keychains from items
- Configurable timeout (`_stickerTimeout`, default: 10000ms)

### Technical Details

- All operations use `CMsgGCItemCustomizationNotification` protobuf message
- Automatic event handling via `ItemCustomizationNotification`
- Full error handling and validation
- 100% backward compatible

### Documentation

- Updated EXAMPLES.md with comprehensive examples
- Updated DETAILED_DOCUMENTATION.md with complete API reference
- Updated README.md with quick start examples

---

## v2.1.0 - Missing Message IDs & Notification Types

**Release Date:** December 19, 2024

### Summary

This release adds missing message IDs and notification types, preparing the library for future feature implementations.

### Changes

#### Added Missing Message IDs to language.js

From EGCItemMsg (7 new IDs):

- Dev_SchemaReservationRequest: 2004
- RecurringSubscriptionStatus: 2530
- AdjustEquipSlotsManual: 2531
- AdjustEquipSlotsShuffle: 2532
- OpenCrate: 2534
- AcknowledgeRentalExpiration: 2535
- VolatileItemLoadContents: 2536

From ECsgoGCMsg (11 new IDs):

- BetaEnrollment: 9217
- SetPlayerLeaderboardSafeName: 9218
- ClientRedeemFreeReward: 9219
- ClientNetworkConfig: 9220
- GC2ClientNotifyXPShop: 9221
- Client2GcAckXPShopTracks: 9222
- MatchmakingGC2ClientSearchStats: 9223
- PremierSeasonSummary: 9224
- RequestRecurringMissionSchedule: 9225
- RecurringMissionSchema: 9226
- VolatileItemClaimReward: 9227

#### Added Missing Notification Types to enums.js

New ItemCustomizationNotification types (10 added):

- ExtractSticker: 1054
- EncapsulateSticker: 1055
- RemovePatch: 1089
- ApplyPatch: 1090
- ApplyKeychain: 1091
- RemoveKeychain: 1092
- ClientRedeemMissionReward: 9209
- ClientRedeemFreeReward: 9219
- XpShopUseTicket: 9221
- XpShopAckTracks: 9222

### Impact

- Backward Compatible: All changes are additive, no breaking changes
- Future Ready: Message IDs are now available for implementing new features
- Complete Coverage: All known CS2 message IDs from latest protobuf definitions are included

---

## v2.0.1 - Initial Fork Release

**Release Date:** December 2024

### Summary

Initial release of the node-cs2 fork with updated protobuf definitions and bug fixes.

### Changes

- Updated to latest GameTracking-CS2 protobuf definitions
- Fixed missing `highlight_reel` field in stickers, keychains, and variations
- Fixed missing `wrapped_sticker` field in sticker data
- Added support for `variations` array
- Enhanced error handling with try-catch blocks
- Added field validation for critical data
- Code deduplication with reusable helper functions
- Promise-based API support for async methods
- Configurable timeouts for all async operations

### Bug Fixes

- Fixed missing `highlight_reel` field extraction
- Fixed missing `wrapped_sticker` field extraction
- Fixed protobuf decoding errors not being caught
- Fixed missing field validation causing runtime errors

### Improvements

- Added Promise support to `inspectItem()`, `getCasketContents()`, `requestPlayersProfile()`
- Added configurable timeouts: `_inspectTimeout`, `_casketTimeout`, `_profileTimeout`
- Improved error handling throughout the codebase
- Better code maintainability with helper functions
