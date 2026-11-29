## 1.1.2-beta006 / UI 1.1.5-beta006 — 2026-11-29

- Update the Home Assistant Marketplace icon for light and dark themes.

## 1.1.2-beta005 / UI 1.1.5-beta005 — 2026-11-19

- Adopt the current NikaS header: complete UI / installed integration versions, canonical geometry, light/dark refresh surfaces and preserved request feedback.
- Replace the large connection plaque with the approved compact connection and freshness icons beside the controller name. Unknown quality evidence keeps gray question icons; text remains in Diagnostics.
- Move the controller image to the right of the System card, preserving artwork proportions, stable DOM, pressure indication and device controls.
- Add required Chromium coverage for status transitions and responsive composition. Zero pressure alone does not declare winter shutdown; record the separate seasonal-setting requirement in the project knowledge base.

## Repository audit maintenance — 2026-10-17

- Require HERO and refresh/browser regressions through the existing validate gate. Reject failed, skipped, cancelled or missing job results; preserve HACS and Hassfest.
- Product/UI versions and equipment commands are unchanged; target-device acceptance remains separate.

## 1.1.1 / UI 1.1.1

- The title returns to `/home/overview`; preserve automatic Home Assistant theme support from 1.1.0.

## 1.0.7 / UI 1.0.6

- Return the main panel title to `/home/overview` independently of browser navigation history and saved routes.

# Changelog

- `1.1.0` / panel `1.1.0`: automatically inherit the active Home Assistant light or dark theme. Theme the panel background, cards, text, dividers, navigation, diagram and interactive surfaces while preserving the approved geometry and zone artwork. Add static cascade protection and a Chromium regression that switches HA theme variables live without reloading the panel.

- `1.0.6` / panel `1.0.5`: restore bundled default artwork for Zones 1–6 when a browser has no saved image choice. Preserve every explicit browser-local selection, including `Без картинки`, and add a regression that exercises the production artwork state and applied CSS variables. Keep the approved three-row, two-column zone facts and controller behaviour unchanged.

- `1.0.5` / panel `1.0.4`: bind the fixed Header/work viewport/Bottom Tab Bar shell to the actual Home Assistant panel host instead of the browser viewport. Desktop layouts now center the 1280 px work area after the expanded or collapsed HA sidebar without rendering underneath it. Recompose phone zone cards as three rows: zone number; status plus schedule; duration plus start time. Add desktop-browser and mobile-card regressions; controller behaviour is unchanged.

- `1.0.4` / panel `1.0.3`: add a readable schedule line to every card on the Zones screen. Show daily, interval, selected-weekday, odd-day, even-day and disabled-program states directly between duration and start times, using the already decoded DP38 attributes without changing controller writes or the zone detail screen.

- `1.0.3` / panel `1.0.2`: adopt NikaS Specialized Panel UI Standard v2.2 and Navigation Contract v1.2 from canonical revision `4d229f38`. Return only to current House v13, Rooms v11, Actions or Infrastructure routes; lock the title plaque, 26 px Bottom Tab Bar icons, 168×58 connection plaque and 205×205 blue corner to the canonical tokens. Add the lifecycle, connection-decoration, refresh, HACS-publication and engineering companion documents and enforce them with the current validator. Runtime command and irrigation behavior are unchanged; HA/iPhone geometry acceptance remains separate.

- `1.0.2` / panel `1.0.1`: recover the persistent local TinyTuya transport after three consecutive wire errors. Treat `Err`/`Error` replies separately from legitimate empty pushes, validate periodic heartbeats, publish the offline state immediately, and let the coordinator retry with its existing bounded backoff. Valid DPS data clears the failure streak. No controller commands, UI, or laboratory behaviour changed.

- `1.0.1` / panel `1.0.1`: show a green check for 1.4 seconds after a successful HA refresh request, or a red error icon on failure, then restore the arrow. Preserve the result during live updates and clear it when another request starts.

- `1.0.0` / panel `1.0.0`: publish the first stable operational release without changing the accepted screen layout or controller behaviour. Consolidate the active UI 0.7.11 runtime into the single autonomous `irrigation-panel.js` production bundle, retain the complete Diagnostics Laboratory with all existing guards, and allow the HACS publication workflow to create stable semantic-version releases.

- `1.0.0-b006.32` / panel `0.7.11`: add the approved pale-blue corner accent to the first System card, matching the vacuum panel reference. No controls or behaviour changed.

- `1.0.0-b006.31` / panel `0.7.10`: restore unambiguous feedback for the global Header refresh action. Rotate the icon for at least 900 ms, publish busy/disabled ARIA state, block duplicate refresh calls, retain a distinct reduced-motion surface and report unavailable/failed refreshes without inventing success. Add an executable regression check and record the acceptance case proposed for the canonical NikaS Specialized Panel UI Standard v2.2.

- `1.0.0-b006.30` / panel `0.7.09`: bind Skip Current to a confirmed uninterrupted manual session created by this integration. Require fresh DP44/101/107/108 evidence, verify the current zone and session intent immediately before writing, and revoke old plans on completion, mode/queue changes, connection gaps or uncertain commands. Preserve the accepted neutral controller card from UI 0.7.08. Add backend, Home Assistant adapter and production UI regressions; remove automatic GitHub Release creation in favour of the agreed main/HACS path. Physical acceptance of the new guard remains pending.

- `1.0.0-b006.29` / panel `0.7.08`: remove the normal green fill and border from the controller card, preserving the pressure indicator and warning/alarm colours through incremental updates. Record confirmed rain-sensor behaviour and the native-app indication audit.

- `1.0.0-b006.28` / panel `0.7.07`: enable Odd/Even repetition in the normal zone editor after successful field tests of both modes. Use Russian mode names and interval-only anchor dates; preserve six positional starts and flags. Require valid positive-duration parity programs, a fresh all-zone preflight, one transport dispatch, and exact all-zone read-back. Record the verified field evidence.

- `1.0.0-b006.27` / panel `0.7.06`: add an isolated Zone 7 Odd/Even diagnostic probe using the native APK command format. Read-only preparation produces a two-minute immutable plan; execution checks all eight zones again, sends once, and requires exact full read-back. Uncertain dispatch or mismatches stop further parity probes. The panel exports both tests and all-zone snapshots as JSON. Production Odd/Even editing remains blocked pending physical validation.

- `1.0.0-b005.82` / panel `0.6.62`: move explanatory copy from the top of Zones and Manual to compact footnotes below their zone lists. Use the free System workspace for a wide artwork-backed active/next-zone status card, return operation mode to the compact grid, and anchor the white Settings action as the final row immediately above the Bottom Tab Bar.
- `1.0.0-b005.81` / panel `0.6.61`: let Settings, Zones and Manual expand the native work canvas to their real content height so the central viewport scrolls reliably while Header and Bottom Tab Bar remain fixed. Replace the cramped Manual play action with a full-width text-only `Старт полива` button below the instructions.
- `1.0.0-b005.80` / panel `0.6.60`: restore native vertical scrolling on System Settings, Zones and Manual after the move to variable physical-zone counts; keep the Program zone selector pinned to the top of its scrolling workspace; move the System settings action closer to the bottom tab bar; fit complete zone artwork into Settings thumbnails without cropping it.
- `1.0.0-b005.79` / panel `0.6.59`: replace the native artwork dialog with a panel-owned overlay that remains stable while Home Assistant telemetry patches the view, preventing the picker from disappearing and leaving the page inert. Add a gear action above the System tab bar and a dedicated Settings screen for browser-local physical-zone visibility, per-zone artwork, controller mode/rain details and confirmed seasonal correction. Zones, Program and Manual now show only the selected physical zones; the existing eight-slot DP45 encoder makes Zones 7 and 8 available to the same confirmed Manual queue contract. The System workspace shows the active zone or, while idle, the next physical zone due by schedule.

- `1.0.0-b005.78` / panel `0.6.58`: move the approved compact layout into the production panel. Rename the first workspace to `Система`, remove the redundant `Состояние контроллера` heading, place the controller image beside the standard connection badge and put system readiness below them across the full card. Keep Zones free of controller/connection duplication, retain per-zone switches in Manual, and let a tap on the Program zone image choose a bundled preset or a neutral gray `Без картинки` state. Artwork choices are browser-local and never write controller data.

- `1.0.0-b005.77` / panel `0.6.57`: replace the unsafe 160-byte DP38 experiment with the controller's actual per-station wire contract. Read reports identify Zone 8 with byte `08`, while a write selects it with the one-hot mask `80`; the guarded test now sends exactly one 20-byte block (40 uppercase ASCII-HEX characters) changing only anchor day `04 → 05`. A fresh read-only 8/8 baseline, Auto/ON idle state and a separate control snapshot remain mandatory, with no retry or rollback. The full-frame path is removed because DP38 is limited to separate station operations and the 320-character payload exceeded the declared 255-character datapoint limit.

- `1.0.0-b005.76` / panel `0.6.56`: simplify Program into a direct per-zone workspace. Add a compact 1–8 zone switcher immediately below the Header, remove the redundant General/Zone subtab split and selected-zone explanation card, restore the standard refresh action, and keep the complete decoded read-only form for every selected zone.

- `1.0.0-b005.75` / panel `0.6.55`: add one guarded full-frame DP38 transport experiment based on the completed physical before/after proof. It requires a fresh exact zones 1–8 baseline with Zone 8 at `2026-09-04`, preserves every baseline byte except Zone 8 byte 18 (`04 → 05`), and sends exactly one ordered 160-byte frame as 320 uppercase ASCII-HEX characters. There is no retry or automatic rollback; success is reported only after a separate control snapshot confirms Zones 1–7 unchanged and the exact Zone 8 target.

All notable project changes are recorded here.

## [Unreleased]

### Changed

- `1.0.0-b005.74` / panel `0.6.54`: correct the full DP38 snapshot precondition after hardware testing proved that zones can only be opened on the physical controller while it is ON. The read-only baseline/control capture now requires `Auto` plus idle DP107/DP108 state, rechecks the same state after collection, and instructs the operator to browse zones 1–8 without editing. All DP38 schedule writers remain emergency-disabled.
- `1.0.0-b005.73` / panel `0.6.53`: add a strictly read-only full DP38 baseline/control snapshot for zones 1–8 with persistent baseline storage and exact per-byte comparison. The diagnostic action requires local transport, controller `OFF`, idle DP107/DP108 state, and never calls a DP38 writer. Rebuild Program around the agreed `Общие параметры` / `Параметры зон` subtabs: controller-wide values stay in the first section, while the second reuses the complete decoded read-only form for the zone selected in the header. The header swaps its title/refresh controls for a compact zone selector/current-zone status only in that context, and the central work area may scroll vertically while both outer bars remain fixed.
- `1.0.0-b005.72` / panel `0.6.52`: rebuild the Zone 1–6 detail form around the complete decoded program state. It now shows base duration, all six numbered start slots (including empty or invalid values), an explicit daily/interval/weekly/odd/even cycle presentation with selected weekdays, cycle anchor date, global seasonal correction, a locally calculated next scheduled start, and per-zone rain handling. Remove duplicated status/rain rows, eliminate the artificial empty card height, and anchor each square zone image in a fixed filled hero tile. The form remains read-only and every DP38 write stays emergency-disabled.
- `1.0.0-b005.71` / panel `0.6.51`: emergency-disable and unregister the fixed Zone 8 anchor-date write after hardware read-back proved that the single DP38 block was not station-isolated: Zone 8 remained unchanged while Zone 4 was reset to zero minutes/no starts, changed from daily interval to weekly mask `127`, and received the test date `2026-09-02`. Diagnostics retains the decoded Zone 8 editor and raw all-zone observer as strictly read-only tools. The UI removes the write action, and the shared single-block writer now refuses every call before transport dispatch.
- `1.0.0-b005.70` / panel `0.6.50`: make the Zone 8 Diagnostics editor a factual decoder of the latest repeated valid raw DP38 response, including duration, all six start slots, cycle mode/value, anchor date and rain flag. Generic schedule writes and recovery remain disabled. Add one fixed, explicitly confirmed Zone 8 transport experiment that can change only the approved baseline anchor day `2026-09-03 → 2026-09-02` after local `OFF`/idle safety checks and two exact preflight reads. It sends one uppercase ASCII-HEX write only, then performs repeated read-back; mismatch never causes a retry or automatic rollback.
- `1.0.0-b005.69` / panel `0.6.49`: emergency-disable and unregister the guarded DP38 recovery after the controller acknowledged one write without changing Zone 8, indicating that DP38 station assignment may follow an internal rotating slot rather than the transmitted station byte. The read-only observer now continues until it has seen all Zones 1–8 and a repeated Zone 8 block (within the existing 24-request/12-second bound), labels every raw block against the exact saved backup for that station, and exposes whether the full round was completed. No DP38 write service is available in this release.
- `1.0.0-b005.68` / panel `0.6.48`: keep the raw DP38 collector running until Zone 8 itself has been returned identically at least twice (or the bounded 24-request/12-second limit is reached). Sequential one-zone controller replies no longer stop the recovery pre-check merely because six other unique zone blocks arrived first. No DP38 write is sent unless the exact approved damaged Zone 8 block is repeated.
- `1.0.0-b005.67` / panel `0.6.47`: add a single-purpose guarded recovery for Zone 8. It requires local transport, fresh DP101/107/108 confirming physical `OFF` and no watering, and at least two identical raw reads matching the exact observed damaged block `08EFEFEFEFEFEFFF8A9FDFEFFBFF007F1A090311`. Only then it writes the exact known backup `0800FFFFFFFFFFFFFFFFFFFFFFFF007F16010111` once and requires repeated exact read-back. Zones 1–6 remain blocked, generic DP38 writes remain disabled, and no automatic rollback is attempted after a mismatch. The diagnostic label now correctly identifies an invalid 20-byte station-8 reply as a damaged Zone 8 block.
- `1.0.0-b005.66` / panel `0.6.46`: replace the Zone-8-only filter with a strictly read-only raw DP38 observer. It keeps the existing persistent local socket, records every returned valid or invalid 20-byte block from any station, displays the observed DP set and request/response counts, and falls back to a clearly labelled cached Zone 8 block when no fresh DP38 arrives. No DP38 write is sent and all schedule write/restore paths remain disabled.
- `1.0.0-b005.65` / panel `0.6.45`: keep every valid read-only DP38 response for Zone 8 and expose each unique 40-character HEX block, count and decoded schedule fields. Alternating controller replies are now reported as observations instead of being discarded as a failed double-read; no DP38 write is sent and all schedule write/restore paths remain disabled.
- `1.0.0-b005.64` / panel `0.6.44`: replace the unattainable eight-zone DP38 comparison with a strictly read-only Zone 8 inspection. It requires two identical fresh valid Zone 8 blocks plus DP101/107/108 with physical `OFF` and no watering, then exposes the exact 40-character HEX block and refreshed decoded fields. It sends no DP38 write, does not toggle any bit and leaves all schedule write/restore paths disabled.
- `1.0.0-b005.63` / panel `0.6.43`: make the protected Zone 8 probe actively collect the controller's one-station-at-a-time DP38 reports using repeated status queries and TinyTuya's read-only `updatedps([38])` refresh request. No DP38 write is permitted until fresh reports for all eight zones and DP101/107/108 have been received; an incomplete round still stops before the first write and now reports the observed zones and request count.
- `1.0.0-b005.62` / panel `0.6.42`: add an explicit control probe for the physically unused Zone 8 using DP38's documented 40-character uppercase ASCII HEX transport. The probe requires a fresh local report of DP101/107/108 and all eight DP38 blocks, physical `OFF`, and no active or queued watering; it tests an exact no-change write, toggles only Zone 8 rain-follow bit 0, compares Zones 1–7 byte-for-byte after each step, and restores the exact original Zone 8 block in `finally`. Generic schedule editing and production-zone recovery remain disabled.
- `1.0.0-b005.61` / panel `0.6.41`: emergency-disable every DP38 write and the Zone 8 restore action after hardware testing exposed invalid production schedules. Root cause: DP38 `normal_time` is a String DP requiring a 40-character ASCII HEX station block, while the laboratory sent the Base64 encoding used by RAW DP45. The corrected HEX encoder remains hardware-write-disabled pending a Zone 8 round-trip test and eight-zone comparison.
- `1.0.0-b005.59`: prefixes the integration/HACS name with `NikaS` and
  republishes the approved local brand icon.
- `1.0.0-b005.60` / panel `0.6.40`: bind the Zone 8 laboratory draft and action handlers from the first rendered view as well as from `connectedCallback`, preventing an entered start time from reverting when focus moves to another field.

- `1.0.0-b005.58` / panel `0.6.39`: add a Zone 8 laboratory program card under Diagnostics. It displays the decoded 20-byte DP38 block and exposes one-field-at-a-time edits only for the physically unused Zone 8.
- `1.0.0-b005.58` / panel `0.6.39`: guard every Zone 8 write with a complete eight-zone cache, a fresh controller-sourced Zone 8 block and an idle controller; preserve an exact persistent pre-test backup, require DP38 read-back equality and provide explicit restoration. Zones 1–7 and DP45 are never written by this path.

- `1.0.0-b005.48` / panel `0.6.30`: adopt the approved user-facing name `Автополив` in the panel Header, Home Assistant sidebar and panel/navigation metadata while retaining `HO-SC-8W` as the physical controller model.
- `1.0.0-b005.48` / panel `0.6.30`: lock the panel host to the viewport, keep Header and Bottom Tab Bar outside the only scroll owner, and prevent native work-area gestures from chaining into Home Assistant at the top and bottom boundaries.
- `1.0.0-b005.48` / panel `0.6.30`: preserve the field-confirmed seasonal adjustment and corrected local manual-start protocol from b005.47 without changing controller writes.

- `1.0.0-b005.47` / panel `0.6.29`: fix physical IIC-800 local manual starts. DP101 now enters and confirms `Manual` before DP45, and requested durations are encoded in DP45 bytes 2–17 as required by the controller. The fail-safe `OFF` remains active only when the corrected start is not confirmed by DP101/107/108.

- `1.0.0-b005.46` / panel `0.6.29`: require a complete, finite and non-future source-route hand-off before the Header return plaque can consume it; orphaned route/timestamp values now fail closed to the saved/configured safe route.
- `1.0.0-b005.46` / panel `0.6.29`: adopt NikaS UI Standard v1.9 data-truth, autonomous-bundle and version-coherence guards without changing the integration-owned confirmed watering command contract.

- `1.0.0-b005.46` / panel `0.6.28`: keep seasonal adjustment display-only on the first page and move its confirmed editor to the `Сезон` tile on `Программа`; the DP103 validation, confirmation and read-back contract is unchanged.
- `1.0.0-b005.46` / panel `0.6.28`: render duration and every start time on separate lines for all six zone cards, using the readable bold time treatment previously shown only for Zone 6.
- `1.0.0-b005.46` / panel `0.6.28`: rebuild the panel against rule set 1.17 and the NikaS v1.8 fixed-chrome, stable-DOM and responsive 1280×800 reference geometry.

- `1.0.0-b005.45` / panel `0.6.27`: add a validated manual-watering queue for production zones 1–6 with independent 1–120 minute durations, one confirmed start action, confirmed stop/Auto actions and DP101/107/108 read-back.
- `1.0.0-b005.45` / panel `0.6.27`: make seasonal adjustment writable through an explicit `Применить` action only; validate the −90%…100% range and 10% step, require confirmation and verify DP103 after the write.
- `1.0.0-b005.45` / panel `0.6.27`: enforce the shared write contract in both the frontend and integration: local draft → explicit action → user confirmation → integration-owned command → factual controller read-back. The frontend never constructs or sends raw Tuya payloads.

- `1.0.0-b005.44` / panel `0.6.26`: render zone artwork at its complete intrinsic aspect ratio on the Zones list and zone-detail screens; secondary thumbnails now use centered `contain` sizing instead of exposing a 62×62 fragment of the original 512×512 background.
- `1.0.0-b005.44` / panel `0.6.26`: derive secondary zone-asset cache keys from the single UI version constant so the artwork and production bundle cannot drift to different browser-cache revisions.

- `1.0.0-b005.43` / panel `0.6.25`: replace the low-resolution landscape crops with sharp square zone thumbnails designed for 62 px cards: lawn sprinkler for zones 1–3, explicit flowers for zone 4, shrub drip irrigation for zone 5 and a close greenhouse for zone 6.
- `1.0.0-b005.43` / panel `0.6.25`: replace the ambiguous muted folded umbrella with a recognizable open outline umbrella when rain accounting is disabled; reserve the help-circle outline for missing data.

- `1.0.0-b005.42` / panel `0.6.24`: remove the hard-coded `UI v0.6.22` from the late Header override, derive every visible version from one bundle constant and synchronize an already-mounted stable Header without rebuilding its DOM.
- `1.0.0-b005.42` / panel `0.6.24`: add a repository guard that rejects any future hard-coded semantic version inside Header markup.

- `1.0.0-b005.41` / panel `0.6.23`: complete the accepted phone target with supported rain-accounting icons for all three states, including an explicit muted unknown indicator for zone 6.
- `1.0.0-b005.41` / panel `0.6.23`: make idle topology links neutral while retaining blue active and orange queued emphasis; compact single-start zone rows, keep every multi-start time explicit and add bottom scroll clearance above the fixed navigation.

- `1.0.0-b005.40` / panel `0.6.22`: render every DP38 start time explicitly across Program, Zones and zone detail; replace the `first +N` abbreviation with wrapping time chips that support all six schedule slots.
- `1.0.0-b005.40` / panel `0.6.22`: label the status summary as the first configured start rather than an unverified next event, and reserve three fixed zone-indicator columns so missing rain data remains visible.

- `1.0.0-b005.39` / panel `0.6.21`: remove the photorealistic valve row and black manifold from the status screen; retain a compact controller-to-six-zone topology with numbered nodes, thin links and live active/queued colour states.
- `1.0.0-b005.39` / panel `0.6.21`: keep the rain-accounting indicator visible for every production zone, including missing data; give the centered parent-return title a visible plaque treatment.
- `1.0.0-b005.39` / panel `0.6.21`: replace developer-facing Program and Manual copy, move DP38 cache detail back to Diagnostics, and report manual control as unavailable until a verified command path exists.

- `1.0.0-b005.38` / panel `0.6.20`: consolidate the approved mobile UI into the single production `irrigation-panel.js` bundle, remove the runtime patch import and synchronize panel metadata and automated guards.
- `1.0.0-b005.38` / panel `0.6.20`: restore the accepted zone scenes (1–3 lawn, 4 flowerbed, 5 shrubs, 6 greenhouse), remove decorative glyph overlays, keep all three factual zone indicators visible and expand the zone detail view.
- `1.0.0-b005.38` / panel `0.6.20`: make the centered Header title a return plaque, remove the redundant product subtitle and report DP102 only as rain-sensor participation (`Учитывается / Не учитывается`) without claiming the unexposed wet-contact state.

- `1.0.0-b005.31` / panel `0.6.13`: complete the v1.6 stable-rendering contract with a lazy DOM cache for work views. Returning to a visited tab or zone subtree reattaches and point-patches the same node instead of rebuilding it; Header, viewport, canvas and Bottom Tab Bar remain mounted. Add HACS/Hassfest validation and declare config-entry-only setup explicitly.

- `1.0.0-b005.30` / panel `0.6.12`: align with NikaS Specialized Panel UI Standard v1.6 — mount Header, one zoom viewport and Bottom Tab Bar once, point-patch live telemetry, and preserve scroll/gesture state without tab or screen flicker.
- `1.0.0-b005.30` / panel `0.6.12`: use 23/14 px Header typography (21/13 narrow), enforce the 12–25 px meaningful-copy range, retain only the existing factual transport badge, and replace the redundant controller value `Онлайн` with `Локально`.

- `1.0.0-b005.29` / panel `0.6.11`: implement NIKAS Specialized Panel UI Standard v1.5 — native vertical scrolling with fixed origin at 100%, scale-gated axis-clamped pan above 100%, UPS Header plaques and 28 px Bottom Tab icons; tab changes return to top.

- `1.0.0-b005.28` / panel `0.6.10`: reduce the approved rain-sensor illustration to exactly 50% of its previous rendered size and move its label alongside the smaller body. Controller, wiring, manifold, zones and transform-canvas scaling are unchanged.
- `1.0.0-b005.28` / panel `0.6.10`: restore the original HACS delivery model through the custom repository's `main` branch; stop creating automatic GitHub Releases when the integration manifest changes.
- `1.0.0-b005.27` / panel `0.6.9`: ship the final approved rain-sensor cutout instead of the oversized diagonal-bracket revision. The new local WebP uses a compact vertical warm-white body, clear ventilation slots, a short rear aluminum plate and no dangling cable.
- `1.0.0-b005.27` / panel `0.6.9`: preserve the accepted controller/valve/zone geometry and v1.3 transform-canvas scaling; only the versioned rain-sensor asset and cache key change.
- `1.0.0-b005.26` / panel `0.6.8`: replace the iOS-unstable CSS `zoom` implementation with one idempotent Pointer Events transform canvas. Header, native HA menu, refresh action and Bottom Tab Bar remain at native scale while the work area supports focal-point pinch and pan.
- `1.0.0-b005.26` / panel `0.6.8`: align with NikaS Zoom v1.3 — 75–200% range, 100% default, per-client/per-view persistence, 97–103% snap and two-finger double-tap reset with a temporary `Масштаб 100%` confirmation; remove permanent zoom controls.
- `1.0.0-b005.25` / panel `0.6.7`: align the zoom percentage control with the shared specialized-panel standard: pressing the current percentage now resets the content to 100%, while the persisted initial/default scale remains 75%.
- `1.0.0-b005.24` / panel `0.6.6`: move the live irrigation-pressure value from beneath the zone cards into the connection-status stack below `Локально`, preventing the value from being clipped or covered at any zone-card height.
- `1.0.0-b005.24` / panel `0.6.6`: add content-only panel zoom with a persisted 75% default, on-screen minus/reset/plus controls, two-finger pinch centered on the touch midpoint and horizontal panning when enlarged; keep the Header and Bottom Tab Bar fixed at native size.
- `1.0.0-b005.23` / panel `0.6.5`: replace the generic clamp-style rain detector with an original unbranded asset informed by the Hunter Rain-Clik construction: warm matte polycarbonate, prominent vertical vents, an adjustable upper section and a restrained aluminum extension bracket.
- `1.0.0-b005.23` / panel `0.6.5`: retain a truly transparent local WebP and all dynamic interface layers; no Hunter photograph, branding, labels or external image URL is embedded in the HACS integration.
- `1.0.0-b005.23` / panel `0.6.5`: publish versioned HACS-ready GitHub releases directly from the integration manifest after validated changes reach `main`.
- `1.0.0-b005.22` / panel `0.6.4`: replace the incorrect metallic cylindrical rain sensor with an accurate off-white slotted plastic detector, articulated clamp and short cable reconstructed from the supplied product reference.
- `1.0.0-b005.22` / panel `0.6.4`: enlarge the real sensor without crossing the valve control bus and terminate the orthogonal controller cable at the detector lead instead of inside the label.
- `1.0.0-b005.21` / panel `0.6.3`: replace the blurred 204×285 opaque rain-sensor thumbnail with an optimized 420×577 transparent WebP derived from the high-resolution source.
- `1.0.0-b005.21` / panel `0.6.3`: preserve the sensor's natural proportions, move its label clear of the body and route the grey cable to the lower sensor terminal without a visible gap.
- `1.0.0-b005.20` / panel `0.6.2`: replace the incorrect opaque manual-valve thumbnails with a transparent high-resolution irrigation solenoid-valve cutout; the repeated valve elements now reveal one continuous black manifold rail.
- `1.0.0-b005.20` / panel `0.6.2`: reconnect the grey control drops and blue hydraulic branches to every valve, move the control-wire caption clear of channels 4–6, increase zone-card content space and reduce the mobile schematic height without breaking the shared 1–6 axes.
- `1.0.0-b005.19` / panel `0.6.1`: move every production illustration out of the JavaScript bundle into `custom_components/nikas_ho_sc_8w/frontend/assets/`; serve them through the integration-owned `/nikas-ho-sc-8w/` static route with query-string cache busting.
- `1.0.0-b005.19` / panel `0.6.1`: add a machine-readable asset manifest and CI checks that reject missing files, inline Base64 images and externally hosted image URLs while preserving the approved six-column valve-to-zone geometry and live Home Assistant data layers.
- `1.0.0-b005.18` / panel `0.6.0`: rebuild the status schematic as one responsive six-column grid. Each column now owns its valve number, valve image, vertical water branch and matching zone card, so valves 1–6 cannot drift away from zones 1–6 at any mobile width.
- `1.0.0-b005.18` / panel `0.6.0`: replace the fragile full-manifold background/SVG coordinate mix with repeated isolated valve visuals over one CSS manifold rail; keep the blue hydraulic inlet on the left, the grey controller-to-valve bus, and the rain sensor connected only to the controller.
- `1.0.0-b005.18` / panel `0.6.0`: adopt the approved S8 OMNI hierarchy below the hero — program/mode/telemetry summary, three primary actions and four factual status cards — while retaining text-only irrigation pressure from `sensor.nikas_h2000_pro_voda_na_poliv_2` and diagnostics-only Zone 8.
- `1.0.0-b005.17` / panel `0.5.9`: bind irrigation pressure to the confirmed Home Assistant entity `sensor.nikas_h2000_pro_voda_na_poliv_2`, render the value as text-only `Давление полива: 2,90 bar`, and retain conservative fallback discovery for compatible `Вода на полив` sensors measured in bar.
- `1.0.0-b005.17` / panel `0.5.9`: remove the obsolete pressure-gauge pictogram and stretch the manifold, six valve overlays, strict vertical valve-to-zone branches and six zone cards across the diagram's usable width with shared measured centers.
- `1.0.0-b005.16` / panel `0.5.8`: replace the incorrect tall white controller crop with an accurate wide turquoise INKBIRD / HiOazo HO-SC-8W front product cutout reconstructed from the supplied reference, including the LCD and eight-zone identity; preserve its natural proportions and reconnect the rain/control wires orthogonally.
- `1.0.0-b005.16` / panel `0.5.8`: enforce an 11 px mobile copy floor equal to the `Локально` badge and expand zone, KPI, core-node, mode and navigation geometry so secondary labels no longer collapse into unreadable microtype.
- `1.0.0-b005.15` / panel `0.5.7`: reroute incoming water from the pressure gauge vertically upward and into the left end of the manifold with strict orthogonal segments; remove the bottom traverse, right riser and baked-in right blue branch.
- `1.0.0-b005.15` / panel `0.5.7`: retain exact `Датчик давления полив` lookup and add a conservative pressure-plus-irrigation entity-name fallback for Home Assistant installations whose generated friendly name differs.
- `1.0.0-b005.14` / panel `0.5.6`: preserve one approved diagram aspect ratio across mobile and wide screens so the controller, rain sensor and manifold are no longer vertically compressed.
- `1.0.0-b005.14` / panel `0.5.6`: replace the small embedded JPEG crops with cleaned 3× WebP assets for sharper high-density rendering without increasing the production bundle footprint materially.
- `1.0.0-b005.14` / panel `0.5.6`: resolve the Home Assistant entity named `Датчик давления полив`, show its live state and unit on the incoming mainline and core-node card, and keep missing/unavailable readings fail-closed.
- `1.0.0-b005.13` / panel `0.5.5`: restore the approved light status render as the visual source of truth: full-width realistic manifold, physical controller and rain sensor, photographic zone thumbnails, larger diagram field and the original white-card hierarchy.
- `1.0.0-b005.13` / panel `0.5.5`: isolate the approved light palette from Home Assistant dark-theme text variables, preventing white-on-white and faded status content; a separate dark treatment is deferred until it can preserve the approved geometry.
- `1.0.0-b005.13` / panel `0.5.5`: retain the verified schematic topology and strict one-to-one vertical valve-to-zone routing while replacing the unrelated compact card composition.
- `1.0.0-b005.12` / panel `0.5.4`: restore the accepted compact iPhone status composition after the v0.5.3 topology update enlarged the diagram and exposed legacy mobile geometry.
- `1.0.0-b005.12` / panel `0.5.4`: align the exact centers of valves 1–6 with zone cards 1–6, reduce first-screen cards and navigation geometry, and retain the corrected separated water and electrical paths.
- `1.0.0-b005.11` / panel `0.5.3`: correct the system schematic topology. Water now follows only `incoming mainline → manifold → valve → zone`; the controller is connected to all six valve actuators by a separate grey control-wire bus, and the rain sensor is wired only to the controller.
- `1.0.0-b005.11` / panel `0.5.3`: place zones 1–6 in one row directly below valves 1–6 and use strict vertical one-to-one water paths without curves, crossings or side branches.
- `1.0.0-b005.11` / panel `0.5.3`: add a pressure-gauge presentation on the incoming mainline while preserving fail-closed truthfulness: the UI continues to show `Нет датчика` until a verified pressure entity exists.
- `1.0.0-b005.10` / panel `0.5.2`: align the production status screen with the approved irrigation render: `Состояние системы` hero, controller → six-valve manifold → zones 1–6 visualization, four factual KPI tiles, `Основные узлы`, `Текущий режим`, and the fixed five-tab navigation.
- `1.0.0-b005.10` / panel `0.5.2`: replace the integration-owned drawer with the native Home Assistant sidebar trigger. The upper-left `mdi:menu` control emits `hass-toggle-menu`; the upper-right control remains factual `homeassistant.update_entity` refresh.
- `1.0.0-b005.10` / panel `0.5.2`: preserve fail-closed semantics while matching the design. The mainline remains `Нет датчика`, Zone 8 remains diagnostics-only, Pause remains unavailable without a verified action API, and no raw DP38/DP45 write is introduced.
- `1.0.0-b005.9` / panel `0.5.1`: replace the Header Back control with a real panel menu and add a factual forced-refresh action on the right; the menu exposes the five panel sections and an explicit return to `/dashboard-actions`.
- `1.0.0-b005.9` / panel `0.5.1`: polish the primary status screen toward the approved visual render — larger controller/manifold composition, pictorial CSS zone thumbnails, separate next-watering card, tighter mainline/rain placement and removal of the redundant current-mode block from the status page.
- `1.0.0-b005.9` / panel `0.5.1`: preserve the factual boundary: mainline stays `Нет датчика`, Zone 8 stays diagnostics-only, `unknown/unavailable` are never healthy, and no raw DP38/DP45 write or unverified control action is introduced.
- `1.0.0-b005.8` / panel `0.5.0`: redesign the primary irrigation surface around a dynamic system-state visualization inspired by the shared NikaS ZONT / S8 OMNI application language. The panel now shows controller → six-valve manifold → zones 1–6, with active and queued paths derived from factual Home Assistant telemetry.
- `1.0.0-b005.8` / panel `0.5.0`: move primary navigation to `Состояние · Зоны · Программа · Ручной · Диагн.` and add dedicated production-zone and read-only DP38 program views.
- `1.0.0-b005.8` / panel `0.5.0`: keep the visualization fail-closed — the mainline / master-valve tile explicitly says `Нет датчика` because no verified source exists; Zone 8 remains diagnostics-only; no raw DP38/DP45 write or unverified control action is introduced.
- `1.0.0-b005.7` / panel `0.4.4`: align the irrigation shell with NikaS Integration Panel Template v1.0 — icon-only Back, symmetric 52/52 px Header slots (48/48 narrow), centered title and unchanged fixed Bottom Tab Bar.
- `1.0.0-b005.7` / panel `0.4.4`: UI-only standardization; controller logic, DP handling and write safety are unchanged.
- `1.0.0-b005.6` / panel `0.4.3`: expand the iPhone Pro Max Overview vertically to use the full field above the fixed Bottom Tab Bar while keeping zones 1–6 visible without first-screen scrolling.
- `1.0.0-b005.6` / panel `0.4.3`: enlarge Overview hero/status/next-watering and zone cards proportionally; controller behavior, DP handling and write safety are unchanged.
- `1.0.0-b005.5` / panel `0.4.2`: harden specialized-panel loading to the mandatory NikaS frontend release standard. Home Assistant now registers one stable `irrigation-panel.js` production bundle with query-string cache busting; the bundle contains the complete panel implementation and has no runtime imports of previous UI versions.
- `1.0.0-b005.5` / panel `0.4.2`: remove the production runtime dependency chain `v041 → v040 → v033 → v032 → v03`; historical frontend versions remain available through Git history rather than browser loading.
- `1.0.0-b005.5` / panel `0.4.2`: keep the v0.4 information architecture (`Обзор · Ручной · Настройки · Диагн.`) and enlarge the fixed Bottom Tab Bar targets/icons while preserving the compact one-screen Overview target for zones 1–6.
- `1.0.0-b005.4` / panel `0.4.1`: compact Overview for iPhone Pro Max portrait so zones 1–6 fit on the initial screen together with current/next irrigation status.
- `1.0.0-b005.3` / panel `0.4.0`: move to the domain-oriented information architecture — Overview, Manual, Settings and Diagnostics; zone configuration becomes a drill-down and complete program verification becomes a read-only Diagnostics drill-down.
- `1.0.0-b005.2` / panel `0.3.3`: align Header geometry with NikaS Integration Dashboard UI Standard v1.2 — viewport-centered title, no decorative Header icon, explicit Back.
- `1.0.0-b005.1` / panel `0.3.2`: align the irrigation application shell with Home Assistant NikaS specialized-panel UI standard — the primary Tab Bar is full-width, edge-attached to the viewport bottom, non-floating and iOS-safe.
- `1.0.0-b005` / panel `0.3.1`: finalize the Home Assistant NikaS specialized-panel application shell. Header Back explicitly navigates to `/dashboard-actions` and Home Assistant panel registration opts into safe-area handling.
- Renamed the GitHub repository from `ha-inkbird-irrigation` to `ha-ho-sc-8w` to match the supported HO-SC-8W scope.
- Kept the existing Home Assistant integration domain unchanged pending a separate compatibility-reviewed migration decision.

### Added

- Dynamic irrigation schematic with truthful controller, valve-channel, zone, rain-setting and mainline-source semantics.
- Five-tab mobile-first irrigation navigation matching the approved system-state render direction.
- CI release checks for JavaScript syntax, exactly one production frontend bundle, and rejection of historical-version runtime imports.
- Machine-readable panel metadata for the stable `/dashboard-irrigation` route, parent `/dashboard-actions`, current information architecture and self-contained frontend-bundle contract.
- Initial GitHub repository bootstrap and project boundary documentation.

> Historical integration/frontend versions are preserved in Git history; current production artifacts do not depend on them at runtime.
