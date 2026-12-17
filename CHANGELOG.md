# Changelog

All notable changes to MultiBox are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is generated: every merge to `main` is released automatically, and the release job
adds its version section here from the [`changelog/`](changelog/README.md) entries and
announcements that went into it. Don't edit it by hand; see [AGENTS.md](AGENTS.md).

## [1.3.3] - 2026-12-17

### Pull requests

- deps: Bump System.Speech from 10.0.15 to 11.0.1 (#29)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.3.2...v1.3.3

## [1.3.2] - 2026-12-17

### Pull requests

- deps: Bump the nuget-minor-and-patch group with 2 updates (#28)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.3.1...v1.3.2

## [1.3.1] - 2026-12-12

### Pull requests

- deps: Bump the nuget-minor-and-patch group with 4 updates (#27)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.3.0...v1.3.1

## [1.3.0] - 2026-11-14

### What's new

- **Logged-off clients stay on the dashboard.** Logging a character off without closing the client no longer makes it disappear from MultiBox. The client gets a Character select card after your character cards, with its live preview: click it to bring that client to the front and log in again. When a character logs back in, the card turns back into that character's own card. Character select cards don't count towards CARDS, so a full squad never pushes them onto a tab of their own. (#24)

### Changes

- [Logged-off clients stay on the dashboard](https://github.com/apettey/multi-box/blob/f2ddce9739d59183dc0d7c81f6654dceb719a859/changelog/2026-11-14-logged-off-clients/README.md): A client you log off without closing stays on the grid as a Character select card you can click to bring forward

### Pull requests

- Keep logged-off clients on the dashboard as Character select cards (#24)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.2.0...v1.3.0

## [1.2.0] - 2026-11-03

### What's new

- **Keyboard shortcuts in settings sync.** Settings sync can now give your other accounts the same keyboard shortcuts. Open SYNC LAYOUT in the header, tick Also copy account settings and choose the account to copy from. The whole account file is copied, so camera settings, chat channel lists and saved overview profiles go along too. It only runs while every EVE client is closed, and backs up the files first. Resolution, monitor, graphics and audio are never copied. With automatic sync on, shortcuts you change on any account but the source are overwritten when the last client closes, so change them on the source account. (#23)

### Changes

- [Keyboard shortcuts in settings sync](https://github.com/apettey/multi-box/blob/f70e74790c02416a13e145f9ec5374441d14671e/changelog/2026-11-03-account-settings-sync/README.md): Settings sync can now copy your keyboard shortcuts to your other accounts, along with camera settings, chat channels and saved overview profiles

### Pull requests

- Sync keyboard shortcuts by copying account settings (#23)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.1.1...v1.2.0

## [1.1.1] - 2026-10-19

### Pull requests

- deps: Bump the nuget-minor-and-patch group with 2 updates (#20)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.1.0...v1.1.1

## [1.1.0] - 2026-10-19

### What's new

- **Sync each profile within itself.** Settings sync can now keep a different layout per launcher profile. Open SYNC LAYOUT in the header, tick your other profiles under Also apply to, and choose "Sync each one within itself": every character in each profile gets your main character's layout from that same profile. Profiles your main character has never logged in with are skipped and named, and everything is backed up first. (#21)

### Changes

- [Sync each profile within itself](https://github.com/apettey/multi-box/blob/1e02fc318efe1227544aec02bee8a7d6bf3ea6a2/changelog/2026-10-19-settings-sync-within-profiles/README.md): Settings sync can keep a different layout per launcher profile: "Sync each one within itself" syncs every ticked profile from your main character's own copy there

### Pull requests

- Settings sync: sync each launcher profile within itself (#21)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.0.6...v1.1.0

## [1.0.6] - 2026-10-18

### Changes

- [Pin the shared release actions](https://github.com/apettey/multi-box/blob/378655e2f52784550e28e9f18e50b46e02580b0c/changelog/2026-10-18-pin-shared-actions/README.md): Internal: release and CI use the shared eve-contracts actions pinned to a commit, updated by Dependabot PRs, instead of `@main`

### Pull requests

- Pin the shared eve-contracts actions to a commit SHA (#19)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.0.5...v1.0.6

## [1.0.5] - 2026-10-18

### Changes

- [Shared release versioning](https://github.com/apettey/multi-box/blob/b1f095cd11706423b0ff0ade2ce1bc4699f5ce89/changelog/2026-10-18-shared-versioning/README.md): Internal: versioning, release notes and CHANGELOG.md now come from the release code shared with the other apps; same rules, nothing changes for players

### Pull requests

- Release versioning: use the shared actions from apettey/eve-contracts (#18)

**Full diff:** https://github.com/apettey/multi-box/compare/v1.0.4...v1.0.5

## [1.0.4] - 2026-10-18

### Changes

- [Ship-change process](https://github.com/apettey/multi-box/blob/main/changelog/2026-10-18-ship-change-process/README.md): Internal: every merge to main is now released automatically; one process for tests, screenshots, release log and review

### Pull requests

- deps: Bump the nuget-minor-and-patch group with 3 updates (#15)
- Settings sync: give every client the same EVE layout (#16)
- Ship-change process: one way to build, review and release every change (#17)

### Earlier, unversioned changes

#### Added

- **Settings sync (⧉ SYNC LAYOUT).** Copies one character's EVE settings — window positions,
  chat windows, overview — over your other characters, so every client opens with the same
  layout. Pick the profile and the source character, untick any alt that keeps its own
  layout, and sync. **Fleets split across launcher profiles are covered too:** tick other
  profiles under *Also apply to* and the source layout is copied into each of them, including
  over the source character's own copy there. The profile picker lists every profile with its
  character count and when it was last written, most recent first, so the one the launcher is
  actually using is at the top. EVE reads these files at login and writes them back at logout, so a sync
  is refused while any client is open, including one sitting at character select. Optionally
  it runs **by itself once the last client closes**, which puts the files in place before the
  next launch without MultiBox having to launch anything. Every sync first zips the profile's
  character files to `%APPDATA%\MultiBox\settings-backups`, and **RESTORE LAST BACKUP** puts
  back every profile that sync touched. Account-wide files (`core_user_*.dat`, graphics and audio) are not touched yet.
- **Fleet Command dashboard.** The tile dashboard is replaced by the full Fleet Command
  layout: a header carrying fleet-wide incoming damage, reps, neut pressure and an EWAR alert
  count; a character grid that reflows from 1 to 10 cards; and a 440px unified comms panel.
  Cards can be dragged to reorder, and the order is remembered.
- **Live client thumbnails in every card.** Each card shows its client, drawn by the Windows
  compositor through the DWM thumbnail API — the same mechanism eve-o-preview uses. Clicking
  a thumbnail brings that client to the foreground.
- **Fast Screen Switcher (cycle groups).** Up to five groups, each with forward and backward
  global hotkeys and an ordered member list. A hotkey raises the next member's client,
  wrapping at the end and skipping clients that are not running. Configured from the
  ⇄ CYCLE GROUPS window, and importable from an existing `EVE-O Preview.json`, including its
  tie-breaking rules for members sharing a position. Membership shows on each card as
  `G1·3` tags.
- **Per-character combat log** on every card, colour-coded by what happened: heavy hits,
  chip damage, reps, cap, neuts and EWAR.
- **Dual sparklines** behind the incoming-damage figure — incoming damage in red against reps
  received in green, on a shared vertical scale so the two can be compared — plus
  `▲ EXCEEDS REPS` and `● REPS HOLDING` state tags.
- **EWAR badges naming the aggressor**, as `SCRAM Ares "Vint-1"`. Webs flash rather than
  merely colouring, being the effect you can least afford to miss.
- **Spoken web warnings.** A new web is announced as "Web detected. *character*", naming the
  pilot, which a tone cannot do across ten clients. Toggleable.
- **Cap transfer tracking** (`CAP XFER`). See *Known limitations* below.
- **Squad tabs** for fleets larger than ten characters.
- **Channel filter chips** in the comms panel: `ALL · CORP · ALLIANCE · LOCAL` pinned first,
  every other channel alphabetically after them.
- Fleet roles per character (`DPS`, `LOGI`, `CMD`, `EWAR`) shown as a chip on each card, set
  through `CharacterRoles` in the config.
- **Cards only for characters whose client is open.** A card per log file meant every alt that
  undocked today kept a slot for the rest of the session, because log files outlive the
  client. The header reports how many known characters are currently closed. Toggle it with
  **Open only** if you want the old behaviour.
- **A cards-per-squad slider** in the header, 1 to 20. Squads are consecutive slices of the
  character order, so lowering it moves the overflow onto the next squad tab.
- **A character ordering window** (**≡ ORDER**) for fleets too large to arrange by dragging
  cards: move characters up and down, see which squad each will land in, and sort every open
  client to the top in one action.
- **A CLEAR button on the unified comms panel.** Empties the view only — the session keeps its
  history and nothing on disk is touched.
- **FOLLOW on the comms panel**, keeping the newest message in view as it arrives. Scrolling
  away turns it off so you can read back without the panel dragging you forward; scrolling
  back to the top turns it on again.
- **Chat older than thirty minutes is dropped** from the panel and from the dedup history
  behind it. Configurable with `ChatRetentionMinutes`; zero keeps everything up to the
  scrollback limit.
- **The comms panel collapses.** `»` in its header hides it to a 26px spine on the right; the
  spine brings it back. The 440px goes to the cards, and because the panel's column is Auto
  the grid simply re-measures and re-picks its shape — nothing had to be told about comms.
  With three cards and the panel hidden the previews reach roughly six times their old area.
  Remembered as `ShowComms`.
- **TOP THREAT on every card: what is hitting that character hardest.** Incoming damage is now
  split by who is dealing it, over the same rolling window as the headline figure, and the
  worst offender is named on the card with its share of the damage. Players are identified by
  hull and pilot (`Ares "Vint-1"`), NPCs by their own name. Hovering lists the top three, so a
  single battleship is never mistaken for a swarm of frigates — the total reads the same for
  both, and they call for opposite decisions.
- `AGENTS.md` and this changelog.

#### Changed

- **Upgraded from .NET 8 to .NET 10** (`net10.0`, `net10.0-windows`). The self-contained
  build no longer requires a runtime install; the framework-dependent build now needs the
  .NET 10 Desktop Runtime.
- The dashboard opens centred on a single monitor rather than at a fixed position, and
  remembers where it was left.
- The comms panel is populated from the session's existing history at startup instead of
  filling only as new lines arrive.
- **The card grid now fits the space it is given.** It picks the column count whose cells come
  out nearest square for the area available, rather than following a fixed formula, so two
  cards sit side by side on a wide monitor and stack on a tall one. The old rule always
  stacked them, leaving a 1440p monitor almost entirely empty. It also stopped assuming two
  rows, which was simply wrong past ten cards; twenty now lay out 5x4.
- **Client previews grow with the card.** The preview was capped at 440px wide, so a two-card
  squad showed a small thumbnail marooned in an otherwise empty card. It now takes a share of
  whatever the fixed rows leave, staying 16:9, bounded by width or by height depending on
  which runs out first.
- **The comms panel is virtualised and scrolls by pixel.** It previously measured every row in
  the scrollback at once, which is what made scrolling stutter as the backlog grew. Rows are
  now realised only as they come into view, and scrolling moves by pixel rather than by row so
  wrapped messages of different heights do not jump.
- **The preview row is sized to the preview.** It previously took a fixed share of the card's
  leftover height, which is only right while height is the binding constraint. Once a card was
  wide enough for width to bind first — most of the time with few cards, and always with the
  comms panel hidden — the row stayed at its share while the preview took only what 16:9
  allowed, and the difference sat as dead space above and below it. The row is now exactly as
  tall as the preview, capped at the card's own height so it cannot crowd out the numbers,
  and the log takes everything left. The preview is roughly three times its old area with the
  comms panel open.
- **The per-character combat log flows into columns.** A card is several times wider than a
  log line, so a single column left most of the card empty and showed about a dozen rows where
  the same area holds four times as many. Rows now run top to bottom and then into the next
  column, so a wide card fills with history instead of whitespace.

#### Fixed

- **The self-contained build crashed a few seconds after launch, without ever showing a
  window.** WPF's native libraries cannot be loaded from inside a single-file bundle, and
  without `IncludeNativeLibrariesForSelfExtract` they were neither bundled for extraction nor
  written next to the executable, so the app died with `DllNotFoundException` in
  `SetWindowLongPtrWndProc`.
- **The Cycle Groups window failed to open**, because its XAML referenced a converter defined
  later in the same resource dictionary and `StaticResource` cannot resolve forward
  references.
- **A cycle group resumed mid-ring after you had used a different group.** Cycling group 1 to
  its second member, switching to group 2, then pressing group 1 again continued from the
  third member instead of starting over. Position is now remembered only for the group used
  last, so returning to a group restarts it — the same keypress no longer lands on a
  different client depending on history you cannot see.
- **Pressing a group's backward hotkey first landed one short of the end** of the ring rather
  than on its last member.
- **The DPS, reps, cap and neut counters read zero during a fight** while the per-character
  combat log filled normally. EVE buffers its gamelog and flushes it in bursts, so a line can
  arrive well after the moment it describes. The rolling windows were anchored to
  `DateTime.UtcNow`, so whenever that flush lag exceeded the ten-second stat window every
  sample was discarded the instant it arrived. Windows and EWAR hold times are now read on
  the log's own clock, carried forward by however long we have been waiting, which keeps them
  aligned with the data and still lets the readings decay once the shooting stops.

  Measured against a live fight: 148 events arrived with a median lag of **27.9 seconds**
  (27.5 to 28.2), and **all 148** were already older than both the ten-second stat window and
  the twelve-second EWAR hold by the time they could be read.

#### Security

- **MultiBox now writes into EVE's settings folder**, for settings sync — the first time it
  writes any file it does not own. The boundary is narrow and enforced: only
  `core_char_<id>.dat` files, copied whole and never parsed or edited, only while no EVE
  window is open, only over files that already exist, and always after a backup. A new
  `EulaComplianceTests` check makes file writes an allow-list by source file, so no other
  code can start writing to disk unnoticed. No native calls were added. See
  [docs/EULA-COMPLIANCE.md](docs/EULA-COMPLIANCE.md).
- The native API surface grew from six calls to twelve, each a deliberate, documented
  decision recorded in [docs/EULA-COMPLIANCE.md](docs/EULA-COMPLIANCE.md):
  - `DwmRegisterThumbnail`, `DwmUpdateThumbnailProperties`, `DwmUnregisterThumbnail`,
    `DwmQueryThumbnailSourceSize` — the compositor draws the previews and returns no pixel
    data to this process, so displaying a client is still not reading one.
  - `SetForegroundWindow`, `ShowWindow`, `IsIconic` — raise the single client whose thumbnail
    or hotkey was used. This is the first capability in the project that acts on a game
    window rather than observing one, and it matches eve-o-preview's long-standing
    behaviour.
  - `RegisterHotKey`, `UnregisterHotKey` — reserve specific key combinations for the
    switcher. Unlike a keyboard hook these observe nothing else, which is why
    `SetWindowsHookEx` remains banned.
- Every input-synthesis and memory-access API remains prohibited and enforced by
  `EulaComplianceTests`. Input broadcasting is still impossible.

#### Known limitations

- `CAP XFER` is **unverified against a captured log**. No file in `samples/` contains a
  capacitor transfer, because nobody in the recorded session flew a transmitter. The pattern
  is written from EVE's log format documentation and accepts both of the client's spellings;
  every other pattern in the parser is derived from a real log.
- **TOP THREAT only counts damage the log attributes.** Every damage line names its source, so
  in practice this is all of it; damage that arrived unattributed would still be in the
  headline figure but is deliberately not blamed on an invented "unknown" attacker, which
  would otherwise top the list.
- Webs, target painters, sensor dampeners and tracking disruptors are still undetectable:
  EVE writes no game-log line when they are applied. The web *alert* fires only for a web the
  log actually reports.

## [1.0.3] - 2026-09-24

### Added

- **The header shows which version you are running**, e.g. `v1.0.3`, next to the title.
- **An update-ready chip.** Once an update has downloaded, a green `⬆ vX.Y.Z READY ·
  RESTART` chip appears beside the version; clicking it restarts straight into the new
  version. Left alone, the update still installs when MultiBox closes, as before.

### Changed

- **Updates are checked hourly instead of every six hours**, after the first check 30 seconds
  from launch, so a release reaches a long-running session sooner.

## [1.0.2] - 2026-09-24

### Changed

- **Dependency updates.** Voice alerts now use System.Speech 10.0.12, the .NET 10 build of
  Windows' speech engine (was 9.0.0); nothing changes in how alerts sound. The test tooling
  moves to current releases — xunit 2.9.3, xunit.runner.visualstudio 4.0.0,
  Microsoft.NET.Test.Sdk 18.10.1 and coverlet.collector 10.0.1 — none of which ship in the
  app.

## [1.0.1] - 2026-09-24

### Fixed

- **A running client that had written no log this session never got a card.** Cards were
  built only from gamelogs dated since yesterday, so a client with logging switched off — or
  simply no fresh gamelog yet — was invisible even with its window open. Every running
  `EVE - <name>` window now gets a card, a preview and click-to-focus straight away; its
  character id comes from any older log on disk, and its numbers start once a log appears.

## [0.1.0] - 2026-08-28

### Added

- Initial release: log discovery and tailing, combat and chat parsing, cross-client
  deduplication, per-character DPS/reps/neut statistics, EWAR state tracking with audio
  alerts, a unified read-only chat view, the `multibox-replay` console diagnostics tool
  (`doctor`, `replay`, `chat`), and an EULA compliance audit enforced by tests.
