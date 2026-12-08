# HO-SC-8W for Home Assistant

> Published prerelease: [**1.1.2-beta006**](https://github.com/NikaSir/ha-ho-sc-8w/releases/tag/1.1.2-beta006) / UI **1.1.5-beta006**. Current NikaS header, compact independent connection/freshness icons, and controller artwork on the right. Installation and device acceptance are tracked separately.

<p align="center">
  <img src="custom_components/nikas_ho_sc_8w/brand/icon.png" width="128" height="128" alt="HO-SC-8W Irrigation icon">
</p>

Custom Home Assistant integration for the **INKBIRD / HiOazo HO-SC-8W** irrigation controller.

## Status

The header shows `UI v1.1.5-beta006 / <installed integration version>` on one line. The installed version comes from Home Assistant's integration metadata; missing metadata is shown as `—`. The refresh arrow is black on white in the light theme and white on a neutral dark surface in the dark theme, with existing busy/success/error feedback.

The System card uses compact connection and freshness icons beside `HO-SC-8W`, with the controller image on the right. Connection uses confirmed transport/online evidence; freshness uses the integration's explicit online/failure flags, independently of HA's connection. Missing quality evidence stays unknown. Text explanations remain in Diagnostics.

Zero irrigation pressure means **Нет давления**. It does not establish winter shutdown. A confirmed seasonal-disable reason is needed for **Выключен на зиму**; this update does not infer it from pressure, date or controller OFF. See the [project knowledge base](docs/IRRIGATION_PROJECT_KNOWLEDGE_BASE.md).

The panel title opens `/home/overview`, independent of opening source or saved browser state.

UI **1.1.1** / integration **1.1.1** automatically follows the active Home Assistant light or dark theme. Panel, card, text, divider, navigation and control surfaces update live from Home Assistant theme variables while the approved geometry and zone photographs stay unchanged.

UI **1.0.5** / integration **1.0.6** restores the bundled default pictures for Zones 1–6 when a browser has no saved artwork choice. An explicit per-zone selection, including `Без картинки`, remains authoritative. Zone facts retain the compact three-row, two-column layout introduced in UI 1.0.4; controller commands and the detailed zone screen are unchanged.

UI **1.0.4** / integration **1.0.5** binds the fixed-chrome panel shell to the actual Home Assistant content host. On desktop the expanded or collapsed sidebar resizes the available panel area naturally; the centered 1280 px work area and Bottom Tab Bar no longer extend underneath it. On phones, zone facts use three compact rows: zone number; status plus schedule; duration plus start time. Controller commands and the detailed zone screen are unchanged.

UI **1.0.3** / integration **1.0.4** shows each zone's decoded schedule directly in its card: daily, interval, selected weekdays, odd/even days or a disabled program. The line sits between duration and start times; controller commands and the detailed zone screen are unchanged.

UI **1.0.2** / integration **1.0.3** adopts the canonical NikaS UI Standard v2.2 and Navigation Contract v1.2. It uses the current House v13 and Rooms v11 return routes and locks the title, Bottom Tab Bar, connection plaque and blue corner to the reviewed geometry. Irrigation commands and controller behavior are unchanged.

UI **1.0.1** / integration **1.0.2** adds a green check for 1.4 seconds after a successful HA refresh request, a red error icon on failure, and then restores the arrow. The result confirms the HA request, not independent device telemetry. Integration 1.0.2 also restores local transport after repeated TinyTuya wire errors.

The repository contains the standalone Home Assistant integration under the stable domain `nikas_ho_sc_8w` and an integration-owned irrigation panel.

The current runtime separates the production editor from diagnostic field probes. Schedule telemetry is decoded from the HO-SC-8W DP model; no frontend code writes raw Tuya DPs.

UI **1.0.0** / integration **1.0.0** is the first stable operational release. It preserves the accepted UI 0.7.11 layout and controls, including the pale-blue first-card accent, verified schedule editing, guarded manual watering, refresh feedback and controller read-back. The complete Laboratory remains available under Diagnostics as an isolated engineering workspace with its existing confirmations, preconditions and write lockouts.

UI **0.7.10** / integration **1.0.0-b006.31** makes the global refresh action visibly busy for at least one 900 ms rotation, blocks duplicate activation, exposes `aria-busy`, preserves a distinct reduced-motion state and reports refresh failure. The executable product guard also supplies the acceptance case proposed for NikaS Specialized Panel UI Standard v2.2.

UI **0.7.09** / integration **1.0.0-b006.30** binds Skip Current to a confirmed manual queue started by this integration. Fresh controller state is mandatory; Auto mode, an old queue, an observed completion or a connection gap revoke permission. The panel passes the confirmed zone and session token so a stale confirmation cannot skip a different queue. It also preserves the neutral controller card accepted in UI 0.7.08. See [manual session safety and verification limits](docs/HO_SC_8W_MANUAL_SESSION_SAFETY.md).

UI **0.7.08** / integration **1.0.0-b006.29** keeps the controller card neutral in normal operation, while pressure retains its green indication and warning/alarm colours remain unchanged.

UI **0.7.07** / integration **1.0.0-b006.28** enabled **Odd/Even days** in the normal zone editor after both modes passed a physical Zone 7 test with exact all-eight-zone read-back. The repeat selector uses Russian labels; the interval anchor date is shown only for interval schedules. Every confirmed edit reads all eight zones, sends the selected zone once, and checks all eight again. See the [field results](docs/HO_SC_8W_ODD_EVEN_FIELD_RESULTS_2026-09-07.md) and [APK evidence](docs/HO_SC_8W_ODD_EVEN_APK_EVIDENCE_2026-09-07.md).

## Installation with HACS

Add this repository as a custom **Integration** repository in HACS:

`NikaSir/ha-ho-sc-8w`

Choose the published version in HACS:

- Stable channel: [`1.1.1`](https://github.com/NikaSir/ha-ho-sc-8w/releases/tag/1.1.1).
- Beta channel: enable prerelease versions and select [`1.1.2-beta006`](https://github.com/NikaSir/ha-ho-sc-8w/releases/tag/1.1.2-beta006). Follow the [beta acceptance steps](docs/RELEASES.md#beta-acceptance-in-home-assistant) to verify the installed integration and panel versions.

HACS installs:

```text
custom_components/nikas_ho_sc_8w/
```

Restart Home Assistant after installation or update.

## Integration-owned panel

Stable route:

```text
/dashboard-irrigation
```

Sidebar title: **Автополив**
Primary UX target: **iPhone Pro Max · portrait · one-handed use**.  
Current panel version: **1.1.5-beta006**.

The panel follows **NikaS Specialized Panel UI Standard v2.2** and **NikaS Panel Navigation Contract v1.2**:

The normative declaration, companion contracts and production entrypoint are checked together in CI. Browser behavior and HA/iPhone acceptance remain separate evidence.

- compact symmetric Header with the native Home Assistant `☰` menu;
- viewport-centered title and one global refresh action;
- full-width edge-attached non-floating Bottom Tab Bar;
- iOS Safe Area handling and bottom clearance;
- one autonomous work canvas; Header and Bottom Tab Bar stay at native scale;
- native vertical scrolling with x/y fixed at zero at 100%, focal-point pinch in the 75–200% range, and axis-clamped one-pointer pan only above 100%;
- two-finger double tap resets the work canvas to 100%; 97–103% snaps to 100%;
- scale and position persist locally without nesting wrappers during HA updates.
- Home Assistant telemetry patches existing nodes; Header, viewport, scroll position and Bottom Tab Bar are not reconstructed and do not flicker.
- previously opened work views are retained in a lazy DOM cache and reattached on return instead of being rebuilt.
- meaningful interface copy stays in the 12–25 px range; only a redundant schematic wiring caption uses 10 px.
- compact independent connection/freshness icons follow the approved NikaS scheme; the former large connection plaque is disabled by the user's decision of 19.11.2026.
- seasonal correction uses a native fixed-value selector from −90% through +100% in 10% increments; the explicit Apply, confirmation and DP103 read-back contract remains unchanged.

### Information architecture v0.4

The user-facing application model is domain-oriented rather than protocol-oriented:

- **Система** — compact controller readiness, standard connection badge, active/next zone, rain, pressure and seasonal values, plus a gear action opening the settings workspace;
- **Зоны** — only the browser-selected physical zones 1–8, with a complete read-only program drill-down: base duration, all six start slots, cycle mode/value and weekly days, cycle start date, seasonal adjustment, calculated next start and rain handling;
- **Программа** — direct switching between the selected physical zones below the Header and the complete decoded read-only automatic program for the selected zone;
- **Ручной** — confirmed manual queue for the selected physical zones 1–8 with an independent 1–120 minute duration per zone;
- **Диагн.** — integration health and the retained Laboratory: decoded Zone 8 state, full read-only snapshots of zones 1–8 and one guarded Zone 8 mask-write test. Generic DP38 schedule writes remain disabled.

The only enabled DP38 schedule write is a fixed field experiment based on the controller's separate read/write selectors. A read report starts with the plain zone number (`08` for Zone 8), while a write starts with a one-hot bitmask (`80` for Zone 8). The experiment requires a fresh exact baseline for all eight zones with Zone 8 at `2026-09-04`, sends one 20-byte block as 40 uppercase ASCII-HEX characters, and changes only byte 18 from `04` to `05`. It sends once, never retries or rolls back, and remains unverified until a new full control snapshot confirms Zones 1–7 unchanged and Zone 8 exactly at `2026-09-05`.

The primary Bottom Tab Bar is:

```text
Система · Зоны · Программа · Ручной · Диагн.
```

The `Программа` tab shows decoded DP38 facts for the zones selected in `Система → Настройки`. Edit a zone from `Зоны → зона`: duration, six positional start slots, weekly/interval/odd/even repetition, interval anchor date, rain rule and program enable flag. A draft is sent only after Apply and confirmation. A fresh complete 1–8 snapshot precedes the one-zone masked write, followed by an exact all-zone comparison. Uncertain writes or mismatches stop further production schedule writes for the API session; there is no automatic retry or rollback. The isolated Zone 7 parity diagnostic and its JSON export remain available for reviewing field tests. Historical Zone 8 recovery is disabled.

### Full-field Overview v0.4.3

The Overview is tuned specifically for **iPhone Pro Max portrait** and now uses the previously unused vertical field above the fixed Bottom Tab Bar. The hero, global status row, next-watering card and especially zones 1–6 are enlarged proportionally.

Acceptance target:

- zones **1–6 remain visible on the initial Overview without vertical scrolling**;
- the large dead area before the Bottom Tab Bar is removed;
- touch targets become larger rather than compressing content;
- no horizontal clipping is introduced;
- Bottom Tab Bar remains fixed and iOS-safe.

### Correct hydraulic and electrical topology v0.5.3

The primary status diagram keeps two systems visually and semantically separate:

- blue water path: incoming mainline → pressure-control boundary → manifold → valves 1–6 → zones 1–6;
- grey electrical path: HO-SC-8W controller → six valve actuators;
- grey sensor path: rain sensor → HO-SC-8W controller.

Water never enters or exits the controller in the diagram. Every valve is placed directly above its matching zone, and all valve-to-zone connections are vertical. Mainline pressure is read from the Home Assistant entity whose friendly name is `Датчик давления полив`; missing or unavailable data is never presented as healthy.

### Compact mobile status composition v0.5.4

The iPhone layout restores the accepted compact first-screen composition. The header, system diagram, KPI row, core nodes and current-mode controls use reduced mobile geometry; the six valve centers remain aligned with the six zone cards, and the corrected hydraulic/electrical topology is unchanged.

### Approved visual composition and HA themes

The status screen keeps the approved light render as its geometric source of truth: the full-width realistic manifold, physical controller and rain-sensor presentation, photographic zone thumbnails and larger diagram field are unchanged. Its surfaces, text, borders and controls now inherit Home Assistant theme variables, so switching HA between light and dark updates the panel live without a separate panel toggle or reload.

### Undistorted equipment and live pressure v0.5.6

The approved schematic now keeps one proportional canvas at every viewport width, preventing the controller, rain sensor and manifold from being compressed vertically on wide screens. Embedded equipment and zone imagery is pre-scaled with high-quality interpolation for cleaner Retina rendering. The mainline gauge and node card resolve `Датчик давления полив` by its Home Assistant friendly name and display its live state and unit.

### Left-side mainline entry v0.5.7

The incoming water path now runs from the pressure gauge vertically upward and then horizontally into the left end of the manifold. The previous bottom run and right-side riser are removed, including the old blue branch embedded in the manifold image. Pressure lookup keeps the exact `Датчик давления полив` friendly-name match and adds a conservative pressure-plus-irrigation token fallback.

### Actual HO-SC-8W controller and readable type v0.5.8

The schematic now uses the real wide turquoise INKBIRD / HiOazo HO-SC-8W enclosure with its LCD, eight-zone marking and Wi-Fi-capable product identity instead of the incorrect tall white cabinet. Its proportions are preserved with `contain` rendering. Current v2.2 typography keeps meaningful mobile copy at 12 px or larger; only the redundant control-wire caption may use 10 px.

### Shared-axis irrigation schematic v0.6.0

- the production schematic is built as one six-column responsive grid;
- every column contains the same zone number, valve visual, vertical water branch and zone card;
- the controller-to-valve bus is electrical only, and the rain sensor connects only to the controller;
- incoming water enters the manifold from the left and never passes through the controller;
- the status page follows the approved S8 OMNI hierarchy: summary, primary actions and factual status cards;
- irrigation pressure remains text-only and is resolved from `sensor.nikas_h2000_pro_voda_na_poliv_2`.

### Confirmed irrigation pressure and full-width manifold v0.5.9

The pressure readout is bound first to the confirmed Home Assistant entity `sensor.nikas_h2000_pro_voda_na_poliv_2`. It is presented as text only (`Давление полива: 2,90 bar`) with two decimal places; the obsolete gauge pictogram is removed. The manifold, all six valve-state overlays, vertical valve-to-zone branches and zone cards now share the full diagram width and the same measured valve centers.

### Self-contained production frontend v0.4.3

The production panel follows the mandatory NikaS specialized-panel frontend delivery standard:

```text
Home Assistant
      ↓
/nikas-ho-sc-8w/irrigation-panel.js?v=1.1.5-beta006
      ↓
<nikas-ho-sc-8w-panel>
```

`irrigation-panel.js` is the only project-owned JavaScript bundle required at runtime. It does not import previous UI versions. Raster illustrations are separate optimized files under `frontend/assets/`, are served by the integration itself, and use independent query-string cache busting. The bundle contains no Base64 images and does not fetch image assets from external servers.

This build uses a stable production filename plus query-string cache busting. Correct panel loading must not depend on a warm browser cache. `main` is the canonical source branch. HACS delivery uses [published GitHub releases](docs/RELEASES.md).

## Safety boundary

- Zones 1–8 can be marked as physically connected in the browser-local System settings; the panel displays only that selection.
- Zone 8 schedule writes remain reserved for controlled diagnostic tests; normal read-only display and the verified DP45 manual queue may use Zone 8 when it is marked as physically connected.
- `unknown` and `unavailable` are unreliable states, never normal/off.
- The frontend must never construct or send raw Tuya DP payloads.
- Every controller write follows local draft → explicit action → confirmation → integration-owned command → factual read-back.
- Header and Bottom Tab Bar elements never execute device actions.
- Long press on factual Home Assistant entity-backed controls opens standard Home Assistant more-info.
- Manual watering writes only after confirmed queue start/stop/Auto actions and verifies DP101/107/108.
- Seasonal correction is edited only in `Система → Настройки` with explicit apply, confirmation and controller read-back; the compact Program workspace remains read-only.

## Device scope

This repository is dedicated to **HO-SC-8W**. Other INKBIRD/IIC controller models are not part of this integration unless explicitly added and independently verified in the future.

## Repository layout

```text
custom_components/
  nikas_ho_sc_8w/
    __init__.py
    manifest.json
    config_flow.py
    api.py
    coordinator.py
    schedule_cache.py
    sensor.py
    frontend.py
    frontend/
      irrigation-panel.js
    translations/
      en.json
      ru.json
docs/
hacs.json
```

## Repository policy

- Default branch: `main`.
- Secrets, Local Keys, tokens, account credentials and private device data must never be committed.
- Releases must be traceable to source commits.
- Production write behavior must be explicitly tested before promotion.
- Specialized production frontend must be self-contained and must not depend on historical UI modules at runtime.
- Shared contribution/security/frontend standards are inherited from `NikaSir/.github` unless overridden here by an explicit architecture decision.

## License and third-party attribution

Repository code is distributed under the MIT license. Third-party attribution inherited from earlier MIT-licensed work is preserved in `THIRD_PARTY_NOTICES.md` where applicable.
