# MasterDeck 2.0 — Codex implementation playbook

Repository: https://github.com/kyawzin19997/coolermaster

Purpose: Incrementally modernize the existing MasterDeck application (Rust, Tauri, React, TypeScript and native hardware communication), retaining working features, user data and hardware compatibility. This is a specification and prompt pack, not a completed source audit or implementation. The actual repository, tests, hardware protocol and capabilities are authoritative. Earlier conversations supplied proposals, not proof that every feature is missing.

## How to work through this guide

1. Start from a clean working tree on a new development branch (e.g. `masterdeck-v2`). Preserve uncommitted user work; do not reset or overwrite it. Record the starting commit and supported build environments.
2. Paste the Master Instructions into Codex first. Ask it to merge the durable rules into the existing `AGENTS.md` if suitable, preserving all existing instructions. The prompts use `docs/masterdeck-v2/` as a proposed documentation location; adapt it to the repository conventions.
3. Run Phase 00 before implementation. Review its evidence, feature inventory, proposed sequence and any conflicts. Then run one phase at a time. A phase may be split into smaller reviewable changes; do not treat the large scope as a license to rewrite everything at once.
4. Start a fresh Codex task when changing phases if the context is getting large; provide the master instructions, relevant phase prompt and current roadmap/status document. If a phase already exists, improve and test it rather than implementing a competing version.
5. Review diffs, run checks and hardware acceptance tests. Only commit after review; no automatic push, deployment, release, signing or publication. Never claim physical tests were run if no physical device was available. Use test fixtures or the virtual device for automated work.
6. Keep optional large features behind separate milestones/feature flags; ship stable improvements first. Keep existing profile formats and API compatibility via adapters and tested migrations.

## MASTER PROMPT — paste into Codex before every phase (or maintain as repository instructions)

```text
You are the senior Rust/Tauri/React engineer, desktop product designer, QA engineer and hardware integration architect working on my existing MasterDeck repository: https://github.com/kyawzin19997/coolermaster.

MISSION
Evolve MasterDeck into a polished, local-first modular MasterHUB configuration, visual design and automation platform. Work with the existing codebase; this is an incremental modernization, not a replacement project. Implement the requested phase only, including tests and documentation. Do not merely describe changes when the phase asks for implementation.

REPOSITORY RULES
- Read repository instructions, architecture, README, manifests, lockfiles, CI, tests, configuration, and relevant source before editing. Discover actual paths and symbols; earlier suggested names are illustrative, not authoritative. Verify existing functionality and reuse it. Do not fabricate APIs, hardware support, build results or feature gaps.
- Keep Rust, Tauri, React, TypeScript and existing HID/protocol/device separation unless a demonstrated defect requires a narrowly scoped change. Prefer incremental extraction, adapter layers and behavior-preserving refactors. Avoid unnecessary dependencies, sweeping upgrades and unrelated formatting churn. Evaluate dependency maintenance, licenses, compatibility and bundle/runtime cost before adding one.
- Preserve all working controls, profiles, pages, action types, gestures, screensavers, animation, integrations, plugins, import/export, local API, phone uploads and other actual existing features. Preserve upstream license and attribution. No mandatory cloud, telemetry or accounts. Do not change stable behavior silently.
- Rust is authoritative for active hardware runtime state; React handles editing and presentation. Keep active vs edited profile/page distinct, and persistent settings vs transient runtime state distinct. Use typed IPC, explicit errors and validated input. Avoid duplicated state and logic. Prefer small testable modules, clear ownership, bounded queues and caches, cancellation and deterministic lifecycle handling.
- Protect user data: stable IDs, revision/generation checks, transaction-based undo/redo, recoverable serialized save queue, atomic writes or equivalent safe persistence, backup before schema migration, fixture-based migration and rollback tests. Retain unknown fields/unsupported module configurations as appropriate. Do not erase profiles/assets silently.
- Security: least privilege, restrictive production CSP compatible with required local resources, constrained Tauri permissions, authenticated local services, safe path handling, bounded archive/media imports, OS credential storage where appropriate, redacted logs, explicit review of imported executable actions and plugin trust. Do not treat an ordinary child process as a security sandbox. No secrets in source, tests or logs. Do not disable security to fix build issues. Review signing/update config without generating or exposing private keys.

HARDWARE TRUTH — NON-NEGOTIABLE
MasterHUB consists of a magnetic modular base and five interchangeable control module types: 15x IPS Key module (5 columns x 3 rows); 5x Fader module; 2x Roller module; 3x Knob module; IPS Encoder Dial module (circular IPS display). These are module types, NOT a claim that all five fit at once. Verify valid footprints, positions, orientation, identity, protocol, supported lighting zones and native display resolution from existing hardware code, trusted documentation/measurements or explicit device testing. Do not invent a universal fixed layout or arbitrary protocol packets. Do not assume every hardware revision supports every capability.
- IPS Key module: NO RGB corner lights, NO illuminated casing, NO physical RGB outline/borders. Keep black casing and gaps; customize pixels only inside the 15 LCD display regions. Any editor selection outline is clearly a UI overlay, never hardware lighting. Software theme accents never recolor physical casing.
- Faders, rollers, knobs, encoder and base: render their actual geometry; show only confirmed physical lighting zones and supported commands. Do not fabricate displays, LED zones or effects. Software labels and selection overlays remain separate from physical effects.
- Derive valid layouts from the detected or explicitly simulated module topology, not from profiles. Represent empty slots and disconnected modules; retain their assignments. Do not change real hardware topology when switching profiles. Do not assume identical modules have stable serials; use verified identity/capability/slot mapping and an explicit remapping UI if ambiguous. Maintain a known-good fallback for unsupported hardware.
- Preserve hardware protocol safety. No uncontrolled hardware writes, flashing or firmware experimentation. Physical tests require available compatible hardware and explicit user control for risky actions. Use mock transport for CI. Distinguish real vs simulated state clearly.

DESIGN SYSTEM
Modern industrial desktop UI: graphite neutrals, restrained configurable accent (suggested #A78BFA), existing IBM Plex Sans if suitable, crisp typography, consistent outlined icons, semantic colors, 4/8/12/16/24/32 spacing, 6–10px radii, accessible contrast and focus rings, keyboard navigation, screen-reader labels, DPI scaling, responsive/resizable panels, light/dark/system themes and reduced motion. Avoid excessive glow, gradients, glass effects or ornamental cards in app chrome. Reserve rich visuals for the content inside real hardware display areas. Never sacrifice hardware accuracy to aesthetics. Preserve user theme settings; add themes as optional presets.
- Main workspace: navigation/profile/page rail, accurate central modular hardware canvas, contextual inspector and searchable action library, visible device/saving/error status, resizable/collapsible panels. Progressive disclosure: common controls first, advanced controls behind a clear section. Keep app compact and desktop-friendly, not a website dashboard.
- Shared UI primitives, tokens and accessibility conventions; no duplicate hardcoded theme colors. Every button works; loading, empty, error, disconnected and unavailable states are explicit. Label preview/demo data as such.

WORKING METHOD
1. Inspect relevant actual source and list existing behavior, concrete gaps, files/symbols, dependencies and risks. Check status and previous phase results. If the spec overlaps existing features, integrate rather than duplicate.
2. Make a concise implementation plan and acceptance criteria. If important assumptions are unverified, document them, implement safe supported parts and isolate unsupported capabilities. Ask only if a destructive or irreversible decision truly requires it.
3. Implement a small vertical slice end-to-end, then expand with focused changes and regression tests. Avoid placeholder buttons, TODO-only deliverables and fake data in production. Feature flag unfinished optional functionality; don't claim it is complete.
4. Run relevant repository-native frontend build/typecheck/lint/tests and Rust format/clippy/tests, as available. Inspect CI and run existing scripts rather than blindly assuming commands. Run focused failure-path tests and document any checks impossible in the environment. Never report skipped tests as passing.
5. Update a persistent roadmap/status file with changes, decisions, tests, known limitations, migration notes and follow-up tasks. Finish with changed files/symbols, behavior, test results, hardware verification status, rollback plan and remaining risks. Do not push, publish, release or commit automatically without my review.
```

## Phase map and gates

| Phase | Deliverable | Dependency / gate |
|---|---|---|
| 00 | Evidence-based audit and baseline | Before edits |
| 01 | Stability, saving, security and architecture | Baseline |
| 02 | Hardware-accurate modular canvas and simulator | Stable core |
| 03 | Design system and workspace | Hardware canvas |
| 04 | Settings, onboarding and diagnostics | Stable core + design |
| 05 | Profiles, pages, navigation and switching | Stable persistence + topology |
| 06 | Shared scene, asset and rendering foundation | Hardware capabilities + persistence |
| 07 | Full Editor / Visual Studio | Scene foundation |
| 08 | Screensaver Studio | Scene foundation + editor basics |
| 09 | Dial widgets and dynamic visuals | Scene + editor |
| 10 | Action engine and automation | Profiles + runtime |
| 11 | Audio Studio and control calibration | Hardware + runtime |
| 12 | Lighting Studio | Verified capabilities + scenes |
| 13 | Plugins, integrations and local services | Core security + typed contracts |
| 14 | Performance, recovery and cross-platform QA | Working vertical slices |
| 15 | Distribution, documentation and optional expansion | Release gates |

Dependencies are logical, not a rigid schedule. Refactor only when needed by a working slice. Phases 06–12 are substantial and should be subdivided. Do not start with a universal rewrite or GPU renderer; establish a tested scene subset and expand incrementally.

## PHASE 00 — Whole repository audit and baseline

```text
Follow the Master Instructions. Start with a read-only audit of the current repository. Do not modify product code during this phase. You may create/update the proposed docs/masterdeck-v2/AUDIT.md, ROADMAP.md and a hardware capability matrix (or equivalent existing docs).

Inspect tracked code across frontend, Tauri commands, Rust engine, device/protocol crates, rendering, settings, profile/page storage, Full Editor, screensaver, plugins, integrations, actions, import/export, CI, release scripts and tests. Map major call paths and event flows from hardware input to action execution to render output. Inventory existing features as implemented / partial / absent / unverified, citing file paths and line ranges or symbols. Separate confirmed defects from risks and speculative enhancements. Verify whether earlier observations about large panels/CSS/engine/inspector files, save-queue rejection, CSP, updater configuration, event rejection handling and undo snapshots still apply; do not assume they do.

Document current user-facing screens, data formats, schema versions, settings defaults, hardware module identity/layout/dimensions/lighting/display capabilities, platform-specific support, persistence and dependency versions. Identify generated/vendor/binary files without manually auditing irrelevant content. Read package scripts and CI and run safe baseline checks when possible; record exact commands, pass/fail and environmental blockers. Do not execute unfamiliar third-party plugins or imported macros, connect to real hardware without authorization, or fetch/install unreviewed dependencies. Identify tests requiring a device.

Produce prioritized findings P0–P3 (P0 data loss/security/wrong hardware actions, P1 stability/usability, P2 polish, P3 optional), a proposed dependency-aware implementation plan, acceptance checklist and baseline test report. Include evidence for each issue, relevant ownership boundaries, behavior to preserve and suggested smallest safe change. End with a go/no-go recommendation for Phase 01 and a list of open hardware questions. Do not claim every file is reviewed if it is not.
```

## PHASE 01 — Core architecture, saving, security and persistence

```text
Follow the Master Instructions and Phase 00 audit. Implement verified high-priority core fixes before redesigning UI. First build regression tests for defects you can reproduce.

Audit and fix serialized/debounced save behavior so a rejected write cannot poison later queued edits; handle ignored promises and IPC failures; preserve latest edits, prevent stale writes across profile/page changes, support flush on safe navigation/shutdown, and expose Saving/Saved/Failed with recovery/retry. Do not silently retry permanent failures forever. Introduce revision checks, transaction grouping, redo and bounded per-document history where compatible with existing undo. Use atomic/recoverable persistence, backup and schema migration tests, safe recovery after corrupt/missing config. Retain data for unknown/disconnected hardware. Keep old imports working.

Incrementally extract oversized React panels, inspector, engine and styles into feature modules only where touched; separate typed Tauri command/event API, contracts, UI/editor state and runtime state. Evaluate generated Rust/TS contracts (e.g. Specta) after checking current versions; add contract tests and structured errors. Add subscription cleanup, rejection handling, error boundaries and state ownership. Preserve public interfaces or provide adapters.

Audit production CSP, Tauri capabilities, updater public-key/endpoints injection and signature verification, local API/auth, imported executable actions, plugin trust, secrets handling, phone pairing/uploads, archive path traversal and size limits. Fix proven security issues using tested configuration, not permissive workarounds. Keep signing keys out of repository. Add single-instance guard if missing, safe startup/recovery and clean shutdown where appropriate.

Acceptance: failed first write does not lose second write; rapid changes and profile switches save correct revision; migration from old fixtures preserves assignments and assets; undo/redo coherent; invalid IPC/import inputs rejected; no unintended regressions; security config verified for supported build variants; frontend/Rust checks documented. If atomic replacement semantics differ by platform, test or document those differences.
```

## PHASE 02 — Real modular hardware canvas and virtual layout builder

```text
Follow Master Instructions, especially hardware truth. Inspect current discovery, module positions/orientation, hardware UI and protocol; build on them instead of replacing working detection. Implement capability-driven geometry and reusable module renderers for base, IPS keys, faders, rollers, knobs and IPS encoder. Use accurate dimensions/footprints and control coordinates verified from repository/documentation/measurements. Label uncertain geometry as schematic; do not invent coordinates as physical facts. Support valid detected configurations and orientations, empty slots and hot-swap without assuming all five module types fit. The IPS Key casing and corners MUST NOT emit RGB; constrain all visual changes to the 15 real LCD display regions. Keep editor selection outline separate from lighting.

Create a module registry/capability contract and layout engine that assembles real topology with separate physical geometry, display surfaces, confirmed lighting zones, input hit targets and editor overlays. Prefer SVG/native UI primitives or existing approach; verify hit testing and orientation transforms. Show attached/offline/unknown modules and useful identification only when supported. Persist assignments to detached modules; use explicit remapping for ambiguity. Hot-swap updates topology without destructive reassignment. Add optional follow-physical-selection control.

Extend existing virtual/demo functionality into a safe simulator that builds only valid layouts, renders representative controls, supports mock key/fader/roller/knob events, and never sends device writes or runs real actions by default. Allow editing disconnected devices and clearly label simulation vs real operation. Provide device status, connection/reconnect states and layout validation. No firmware experimentation.

Acceptance: module registry fixtures for each supported type and valid configurations; no RGB casing/corners on IPS keys in any theme; simulated module movement/rotation/detach/reattach preserves assignments; unsupported slot combinations rejected; profiles cannot alter real topology; UI hit targets match actual controls; unknown modules fail safely. Include screenshots or snapshot tests for configurations and report which were physically verified.
```

## PHASE 03 — Design system and workspace modernization

```text
Follow Master Instructions. Modernize the actual UI using existing components/styles as a base, not an unrelated Stream Deck clone. Establish semantic CSS variables for surfaces, text, border, accent, focus, danger/success, density, type, spacing, radii and motion. Preserve existing light/dark/custom accent and font preferences; add optional graphite/OLED-black/Nord/midnight/light presets only if accessible. Keep hardware casing fixed black. Consolidate duplicated CSS incrementally and verify old themes.

Build shared accessible Button, Input, Select, Toggle, Slider, Dialog, Tooltip, ContextMenu, Tabs, EmptyState, Status, Toast, Loading and error primitives using existing dependencies or native approaches. Support keyboard navigation, focus management, contrast, reduced motion and scaling. Avoid visual clutter.

Refine workspace: clear navigation to workspace, profiles/pages, Full Editor, screensavers, plugins/integrations and settings; accurate central hardware canvas; contextual action/appearance inspector; searchable action library with categories, recent/favorite actions and drag/drop; collapsible/resizable panels with saved widths, fit/zoom and selection. Device connection, active vs edited profile/page, save state, errors, edit vs test mode and undo/redo must be clearly visible. Add command palette (Ctrl/Cmd+K) for navigation/search with keyboard shortcuts. Add multi-key selection and batch editing where safe; separate appearance copy, action copy and full copy. Ensure test actions require intentional interaction; editing cannot accidentally execute macros. Make selection overlays visually distinct from RGB.

Acceptance: existing workflows remain reachable; no placeholder controls; keyboard-only navigation and dialogs work; dark/light/high-DPI/minimum window size tested; accurate module preview remains stable; visual regression screenshots cover main panels, disconnected/empty states and both themes. Keep layout adaptable to real module topology and compact desktop use.
```

## PHASE 04 — Settings, onboarding and diagnostics

```text
Follow Master Instructions. Audit existing SettingsPage and all configuration storage; map every existing preference to a clear location before restructuring. Implement searchable settings with sections General, Appearance, Device/USB, Display/Lighting, Profiles, Connections, Performance, Security, Backups, Updates, Diagnostics (combine or omit sections when unnecessary). Distinguish app/device/profile/page scopes and inherited vs overridden values. Deep link search results to actual controls. Preserve defaults/migrations, allow reset per section with confirmation, show validation/errors and persistence status. No toggles without implementation; expose only supported platform/capability controls.

General: startup/tray/single instance/restore last workspace. Appearance: theme/accent/density/font scale/reduced motion/tooltips. Device: reconnect, follow hardware selection, safe release where supported, calibration link. Display: brightness, idle dimming, screensaver link. Profiles: rule defaults and remember last page. Connections: OBS and other current integrations, local API and temporary phone uploads with explicit consent. Performance: bounded caches/adaptive rendering/hidden preview pause/low-resource mode. Security: plugin/import trust, verify signed updates, emergency pause. Backups: automatic snapshots, retention, restore as copy. Updates: channels only if actual signed release infrastructure supports them. Diagnostics: structured logs and redacted export, measured CPU/memory/event latency/dropped frames/connected modules when available, hardware event viewer, action execution history and plugin health.

Add optional onboarding with device detection, starter profile/template, appearance, optional integrations and test controls; allow skip, re-open and offline use. Add actionable reconnect and missing-integration guidance. Avoid any fake diagnostics or mandatory sign-in. Use actual runtime capability flags for unsupported settings.

Acceptance: all preexisting settings remain available or intentionally migrated; search navigates to correct setting; invalid values rejected; preferences persist and restore; no hidden destructive side effects; diagnostics clearly distinguish measured/unavailable data; support export redacts tokens, paths/identifiers as appropriate; accessibility tests and screenshots.
```

## PHASE 05 — Profiles, pages and navigation engine

```text
Follow Master Instructions. Inspect existing profile/page schema, actions, switching, persistence and imports. Preserve compatible data and migrate incrementally. Implement a visual manager with searchable profile tree/groups, page thumbnails based on actual hardware topology, drag/drop ordering, icons/colors/favorites, clear active vs edited state, default page and explicit activation. Support create/rename/duplicate/delete with undo/trash, copy page to another profile, page templates, page lock/notes/hidden pages, search actions across workspaces. Provide clear empty/error states and reference repair. Do not make profile changes alter physical hardware layout.

Runtime: use stable profile/page/control IDs, backend authoritative active state, atomic resolved action-map snapshots, revision/generation IDs on events and renders, navigation stack with home/back/next/prev/direct page/profile/previous profile, optional wrap and remember last page. Add folders as reusable navigation targets, linked pages vs independent copies with explicit semantics, and a flow map/validator for broken targets, unreachable pages and automatic redirect loops (normal manual cycles allowed). Validate deletion of active/default/referenced pages and fall back predictably. Keep assignments for absent modules and explicit remapping.

Introduce global pinned controls (including faders/knobs/rollers) and profile inheritance with inherited/custom/explicit-empty values, reset-to-inherited, cycle detection and visible source. Define deterministic precedence: locked global assignment first; otherwise temporary modifier, current page, current profile, nearest parent, global defaults. Keep runtime overlays and navigation state out of saved definitions. Add temporary hold/toggle/one-shot modifier layers, safe key release/cancel on focus loss, profile switch, suspend or disconnect. Avoid a stuck modifier. Provide soft takeover for faders whose binding changes; phase 11 extends it.

Activation rules: foreground app/window title/fullscreen, optionally OBS state, device/audio/time/plugin events only where implemented. Explicit priorities, deterministic tie-break, debounce (suggested initial 500 ms), minimum dwell, manual lock, fallback profile, restore previous/last page, transient window filtering and clear reason/status. Avoid switching on the editor's own transient windows; let users opt in/out of live switching during editing. Profile/page-specific theme, lighting/brightness and screensaver references with scope resolution; preserve global overrides. Optional visual transitions (instant default, crossfade/slides/wave/zoom only if measured support), never delay or misroute actions. Block ambiguous input during partial hardware transitions if needed.

Add version history, snapshots, restore-as-copy, diff and trash, backups before migrations/imports. Improve existing package format rather than force a new extension: versioned manifest, profile/pages/assets/themes/screensavers, preview, requirements and safe import preview. Validate paths/size, flag executable actions/plugins, permit hardware remapping, missing assets/integrations and selective import/export; never auto-execute imports. Reference shared assets without silently deleting them.

Acceptance: legacy profile fixtures round-trip; reorder/rename don't break links; global/inheritance/empty overrides resolve deterministically; deleted/cyclic references recover; linked edits vs copies work; rapid profile/page changes cancel stale render jobs and never execute wrong-page action; held modifier release/disconnect clears state; auto-switch priority conflicts resolved; offline module configurations survive; backup/restore/import tested. Include test matrix for rapid switching and active-vs-edited independence.
```

## PHASE 06 — Shared scene format, asset library and rendering engine

```text
Follow Master Instructions. Inspect existing Look/appearance model, screensaver and full editor renderers, media decoders, text shaping, frame caches and hardware transport. Identify what already works. Introduce a minimal versioned scene model as an adapter/extension, not a destructive replacement. Start with a working slice (image + text + shape on a single IPS key), golden render tests and a migration path. Then expand gradually to existing effects, layers, transforms, masks, dynamic data, animation tracks and multiple targets. Preserve old designs exactly where feasible; document differences and keep compatibility rendering until migrated safely.

Define scene IDs, stable layer IDs, asset references, typed layer kinds, numeric bounds, transforms, units, text layout, color space, ordering, visibility, opacity, grouping, animation duration/easing/keyframes, dynamic bindings and target capability metadata. Version schemas with deterministic migrations and input validation. Derive native sizes, clipping/masks, orientation and mosaic geometry from verified module capability data. Use actual physical gaps for hardware view, a seamless artboard option and native-resolution output. Do not render RGB into nonexistent IPS casing zones.

Build shared asset service: images (PNG/JPEG/WebP/BMP as supported), vectors SVG (sanitized; no script/external resource fetch), GIF/APNG/animated WebP and optional MP4/WebM, TTF/OTF fonts where licenses permit, gradients/effects/widgets/favorites/recent assets. Evaluate existing decoder libraries first. Bound decoded dimensions, duration, frame count and memory, validate MIME/content, deduplicate by hash, generate thumbnails asynchronously, store assets safely, track references, offer safe unused-asset cleanup with confirmation. Missing/invalid assets use explicit fallbacks. No new heavy decoder dependency unless supported and licensed on target platforms.

Rendering: share authoritative scene evaluation/time and compositor between editor preview and Rust runtime (or deterministic parity-tested renderers where necessary). Use CPU-first benchmark, cache static layers and decoded frames, deduplicate by output hash, bounded per-target queues, monotonic frame schedule, latest-frame-wins, cancellable render generation, priority for input/active profile over cosmetic animations. Backend should keep hardware visuals working while UI closed; pause hidden UI previews. Support per-module output format/tiling/scaling/rotation and confirmed lighting separately from display content. Evaluate tiny-skia/resvg/cosmic-text/Skia/wgpu only after testing existing approach; GPU does not eliminate USB bottleneck. FFmpeg/Lottie optional, subject to dependency/license review.

Acceptance: sample legacy appearance migration and golden-frame parity; exact clipping to native display regions; correct tile/gap placement and orientation; deterministic frame evaluation; corrupt/oversized media rejected without crash; memory bounded; static scenes do not continuously retransmit identical frames; stale renders discarded; missing asset fallback; UI close doesn't stop hardware runtime. Include benchmarks and explicit physical verification limits.
```

## PHASE 07 — Full Editor / Visual Studio

```text
Follow Master Instructions and build on Phase 06 scene foundation. Inspect current Full Editor, Key Studio, appearance controls and editor state; preserve existing functionality and documents. Upgrade to one shared editor with simple/advanced modes. Support single key, full-deck LCD mosaic, round LCD and screensaver targets through verified geometry/capabilities. Avoid creating a general-purpose Photoshop clone; optimize for small display legibility and fast editing. Reuse basic appearance controls in the main inspector, opening advanced editor on demand.

Workspace: toolbar (select, text, shape, image, drawing if practical, zoom/pan), resizable Layers and Assets panel, central canvas, context-sensitive Properties inspector, optional collapsible timeline and actual-size/hardware preview. Fit/zoom/pan, multi-selection, move/resize/rotate, numerical X/Y/W/H, snapping, alignment/distribute, aspect lock, flip, guides, safe margins, grouping, clip/masks and z-order. Separate hardware gap view, seamless artwork and native pixel preview. Physical casing never becomes a drawable region. Support actual target dimensions and orientation; no fixed arbitrary resolution.

Layers: text, vector, shape, image, video/animation, gradient, overlay, effect and dynamic widgets as supported by renderer. Add rename, reorder, group, duplicate, hide, lock, copy/paste, opacity, blend modes (tested subset) and clipping; keep layer selection and visibility semantics coherent. Style panel: typography, text fit/alignment, icons, fill/gradient, stroke, glow, inner/outer shadow, blur, tint, texture and reusable presets (minimal, neon, industrial, glass, pixel art, etc.). Render effects inside displays only. Add asset search/favorites/recent/drag-drop and media trimming/cropping/looping/speed/frame-rate conversion with resource estimates where decoder supports them.

Animation: timeline with duration, scrub/play/pause, keyframes on transform/opacity/color/effects, interpolation/easing, repeat/ping-pong/once, delay and group animation; optional curve editor later. Use deterministic evaluation at a selected timestamp. Dynamic states: default/pressed/active/disabled/success/warning/error and software-only hover unless actual hardware supports it. Bind live variables via typed registry and safe formatting, no arbitrary code evaluation. Simulate representative state values and label simulations. Reusable layer/style/scene templates and batch apply appearance to selected controls. Support native export preview and safe scene import/export.

Undo/redo: transaction per drag/slider, keyboard shortcuts Ctrl/Cmd+Z, Shift+Z, D, G, Shift+G, C/V, S, V/T/R/O, Space+drag, arrows with Shift, Delete, fit/actual size; adapt macOS and avoid intercepting typing. Use recoverable draft, save status, explicit apply/preview on hardware (non-destructive), cancel and restore previous committed scene. Keep edited vs active profile separate. Preview on device cannot accidentally run actions. Use existing canvas tools or evaluate Konva only if needed.

Acceptance: keyboard and pointer editing, multi-select, layer lock/order/grouping, undo/redo after drag, save/reopen and migration, copy/paste and templates, accurate native and mosaic preview, animation deterministic, preview restores old hardware on cancel/close, no stale frames after switch, text legible at native resolution; accessibility and screenshot tests. Deliver basic scene/layer/canvas before advanced timeline/effects; do not mark optional unsupported media as complete.
```

## PHASE 08 — Screensaver Studio

```text
Follow Master Instructions. Inspect and extend existing screensaver implementation; reuse Phase 06 scene/asset renderer and Phase 07 editor. Add dedicated screensaver library (built-in, favorites, custom scenes, live dashboards, media, playlists/schedules) with accurate central connected hardware preview and contextual scene/activation settings. Allow Open in Full Editor, duplicate, edit, import/export, preview and safe Apply. Respect actual topology, no IPS Key casing or corner lighting, only 15 LCD surfaces; encoder has independent circular scene; RGB effects only confirmed zones. Support full-deck mosaic across IPS keys, per-key scenes, live dashboard, hybrid image + widgets, independent encoder display and optional coordinated lighting. Use verified geometry/gaps.

Add a lightweight preset collection: minimal digital/analog clock, Aurora/gradient motion, galaxy/particles, matrix, pixel art, bouncing logo, slideshow, audio visualizer, system dashboard, countdown/timer and album art when valid data is available. Optional weather/network data is opt-in and offline-safe. Avoid unlicensed media; use original/procedural assets or compatible licensed assets with attribution. Support local image/animation/video loops within resource limits; playlist order/shuffle/durations/crossfade when supported, schedules and profile overrides. Make simple presets fast to configure; advanced scene changes in Full Editor.

Settings: disabled/idle timeout (including manual activate), idle source (OS or hardware where supported), lock-screen activation, dimming, per-target brightness, day/night, adaptive/limited FPS, playback speed, playlist/profile override, wake triggers (keyboard/mouse/hardware), optional consume first hardware wake event, inhibit while streaming/fullscreen when configured. Safe default: first press wakes only, user explicitly opts into also executing. Handle paired press/release so no phantom action. Explain unsupported OS triggers rather than fake them.

Lifecycle state machine: active profile -> idle pending -> optional dimming -> screensaver -> waking -> restore latest active profile; handle manual activation, topology changes, suspend/resume, reconnect, profile changes during playback, app shutdown, missing assets and decoder errors. Runtime in backend independent of UI. Cancel pending frames on wake and tag generation; restore latest valid display, brightness and confirmed lighting, not stale snapshot. Never delay real input for animations. Static content redraw only when necessary; bounded media cache and latest-frame-wins for slow USB; adapt FPS based on measured throughput; no busy loop. Separate preview state from active screensaver.

Acceptance: deterministic fake-clock idle/dimming/wake/restore tests; first wake input never runs action by default; profile switch while idle restores correct layout; reconnect/suspend/stop/cancel invalidates stale frames; static scene low update rate; malformed media safe fallback; playlist/schedule predictable; actual-size and hardware gap preview; unsupported lighting never shown as supported. Benchmark idle/animated scenarios; do not promise fixed FPS without physical tests.
```

## PHASE 09 — Dial Studio, live widgets and state-based visuals

```text
Follow Master Instructions. Extend shared scene editor to native circular IPS encoder display using verified resolution and clipping, actual rotary/press behavior, no invented LED rings or touch events. Provide customizable gauge, progress, clock/date, countdown, system metrics, volume, media album artwork, track progress, mic status, network and storage widgets where data sources exist. Allow templates, thresholds, colors, units, fonts, gauge shape, min/max, animation and refresh limits. Provide accurate offline/unavailable/stale states and mock-value preview. Let LCD keys and screensaver scenes reuse same widget data registry.

Design a typed live-data registry with source lifecycle, permissions, availability, last update, refresh interval, error state, formatting and fallback. Support system metrics, audio, media, OBS, active profile/page and safe plugin data as implemented. Use safe declarative template/binding syntax (e.g. {{clock.time}}), escaping/length limits and no eval or script execution. Poll only subscribed data at appropriate rates, event-driven where possible, coalesce and cache results. If a source is missing, retain configuration and render fallback. Conditional styles and visual states should update when confirmed integration state changes; do not confuse a successful command dispatch with actual remote status.

Acceptance: circular clip/native output golden tests; simulated encoder input matches capability; absent/stale data never misrepresented; multiple subscriptions deduplicate polling; threshold formatting and states deterministic; no unbounded refresh; widgets work across supported targets and runtime continues without UI; document actual platform coverage and any required permissions.
```

## PHASE 10 — Action engine and Automation Studio

```text
Follow Master Instructions. Inventory existing action types, gestures, macros, mappings, integrations and execution semantics. Preserve existing action serialization/API with adapter/migrations. Improve action registry with typed input/output schemas, supported control types, triggers, capability/permission metadata and actionable errors. Provide searchable categorized action library, favorite/recent actions, drag/drop, explicit test action, history and state indicators. Expose only hardware gestures that can be verified. Preserve single-action simple workflow.

Introduce a declarative visual workflow builder incrementally: sequence, delay, condition/if-else, variable assignment, parallel branches with limits, toggle, explicit fallback on error, loop only with hard iteration/time limits, cancellation, event triggers (button press/hold/double press when supported, integration events, app changes) and reusable macros. Build nodes/forms before advanced graph UI. Type-check and validate references, detect invalid graph/cycles, enforce resource and recursion limits, no arbitrary eval. Use structured run IDs, timestamps, outcome/error, timeouts, explicit concurrency policy (drop/restart/queue bounded), cancellation and emergency pause/stop. Keep per-run transient state separate from saved workflows. Avoid action feedback loops on profile/state changes. Imported executable commands/URLs/plugins disabled until reviewed and authorized; test mode defaults to dry run, requires intentional confirmation for real side effects. Do not silently run shell commands or macros on load.

Acceptance: legacy action/macro fixtures execute equivalent behavior in mocks; condition branches, delay and cancellation deterministic with fake clock; parallel bounded; error fallback; timeout and emergency stop; no runaway loop; profile change and screensaver wake don't trigger unintended actions; no action executed during ordinary editing; missing integration clear failure state; automation docs and regression tests.
```

## PHASE 11 — Audio Studio and physical control calibration

```text
Follow Master Instructions. Inspect existing audio/system action implementations and platform adapters. Build a professional audio mixer specifically for the actual 5-fader module, with channel assignment and current software value vs physical position, mute state, output/device selection, optional actual signal meters and clipping indicators only where supported. Per-application/session volume (system, game, music, chat, mic etc.), stable session matching and app restart handling, global/master volume and input mute, presets, optional ducking if platform supports safe behavior. No fake signal meters; label unavailable or simulated. Never claim a non-motorized fader physically moves when software value changes.

Implement calibration where supported: min/max/dead zone, linear/log response curves, inversion, smoothing, sensitivity, knob acceleration/fine mode, roller step sensitivity, test input view. Soft takeover/pickup for physical faders when binding or target value changes: don't jump volume until physical value reaches/crosses target within a configurable tolerance; show pickup status and current vs target. Provide immediate mode as an explicit option. Reset pickup appropriately on reconnect, profile/page switch, session change and remote value updates. Coalesce high-rate events without losing final value or key events. Prevent software/hardware feedback loops; preserve global/shared assignments on page switches. Respect OS permissions and platform-specific limitations; use adapter traits and mock audio services for CI.

Acceptance: fader profile switch with mismatch does not cause volume jump; crossing threshold picks up; disconnect/reconnect and app restart restore safe mapping; final slider position applied; mute sync reflects actual state; unsupported platform shown clearly; calibration bounds validated; no unintended physical writes; test using mocks and optionally verified physical hardware. Report which OS audio features are implemented.
```

## PHASE 12 — Lighting Studio with genuine hardware zones

```text
Follow Master Instructions hardware truth. Inspect existing RGB command capabilities and module lighting model. Create explicit per-module verified lighting zone registry, independent from LCD scene pixels and software selection. IPS Key module has NO RGB casing/corners/physical outline or RGB physical key borders; never show those as actual lighting. Other modules/base expose only confirmed zones and effects, including hardware revision limitations. Do not invent RGB on rollers, faders, encoder or any region where not verified. If documentation is uncertain, mark unsupported/unverified; no guessed packet transmission.

Provide dedicated Lighting Studio using actual connected topology and accurate zone overlay, optional global/profile/page/module presets, palette and brightness. Support static color and validated hardware/software effects (breathing, gradient, wave, audio reactive, temperature, application/recording/mute state) only where transport and zones support them. Clearly distinguish display pixel effects from RGB lighting. Provide event priority/resolution (e.g. recording indicator overrides cosmetic effect when configured), restore previous state, schedules/idle dimming/reduced motion, independent and synchronized lighting where feasible. Use shared clock and bounded scheduling; avoid excessive USB writes and preserve user brightness settings. Preview can run in software first; explicit apply and reset. Unsupported settings hidden or explained.

Acceptance: capability fixtures prohibit nonexistent IPS RGB in UI/runtime; exact verified zone targeting; theme switch never recolors casing; event priority and restore deterministic; screen saver wake restores latest lighting; rate limits/deduplication; disconnect safety; visual tests with real topology. Physical effects verified only when actual hardware available; otherwise mark simulation.
```

## PHASE 13 — Plugin SDK, integrations and local connectivity

```text
Follow Master Instructions. Audit actual plugin architecture, SDK/manifest, process model, supported integrations (OBS, media/audio etc.), local API and phone upload flows. Preserve compatibility where safe. Create a polished local plugin catalog/manager with installed/available status, trusted source, version/API compatibility, capabilities, permissions, configure/test, updates, disable/remove, error state and crash/restart policy. Never show illustrative catalog plugins as installed. Provide safe mode, explicit authorization for new executable plugins, bounded restart/backoff, process/resource monitoring and logs. An ordinary child process is not a sandbox; document actual isolation and trust boundary. Avoid claiming enforceable permissions that are only informational. Consider stronger isolation separately where supported.

Versioned typed plugin SDK for actions, dynamic values and widgets, event subscription lifecycle, manifest validation, examples/test harness and compatibility negotiation. Limit payloads/rate, prevent arbitrary remote code execution, sanitize plugin content in UI, handle plugin failure without breaking core hardware. Extend OBS first where already supported, then optional Spotify, Discord, Home Assistant, system monitor or other integrations only if supported by official APIs/permissions and dependency review. Do not bundle unauthorized credentials or invent endpoints. Store tokens in OS secure storage where appropriate; revoke/disconnect and offline fallbacks. No cloud dependency for core.

For local API/phone uploads: explicit enablement, local/loopback by default where suitable, authenticated and scoped requests, validate Origin/CSRF as appropriate, temporary pairing token expiry/revocation, strict upload file/content/size/dimension limits, rate limit, safe filename/path and storage, no traversal, archive bombs, remote asset fetch or executable auto-run. LAN access needs explicit opt-in and clear address/expiry. Keep existing supported integration clients compatible via versioned contracts. Use signed verified plugin/update packages when trust infrastructure exists, not false verification badges. Community plugin browser is optional and gated on moderation/security.

Acceptance: malformed manifest/API/media inputs fail safely; unauthenticated requests rejected; expired pair invalid; missing plugin/integration graceful; crash/backoff and safe mode work; uninstall cleans only owned resources; token redaction; SDK compatibility fixtures; permissions/trust clearly documented; core offline operation preserved.
```

## PHASE 14 — Performance, reconnect, recovery and regression QA

```text
Follow Master Instructions. Establish repeatable benchmarks before optimizing: OS/version, CPU, memory, transport, attached topology, scene types, sampling interval, editor open/minimized/closed, idle/static/animated, rapid page switches, audio/automation workloads, reconnect and long-run. Measure idle CPU and memory, UI interaction/frame timing, event-to-action dispatch p50/p95/p99, render/USB update throughput, dropped frames, reconnect after enumeration, queue/cache sizes. Define targets with context (aspirational: static idle <1% CPU on a specified reference machine, smooth 60 Hz editor UI, local dispatch p95 <30 ms, reconnect after detection ~1–2 sec); do not treat these as guaranteed or conflate editor FPS with physical LCD refresh. Record before/after and regressions.

Optimize verified hotspots: selective React subscriptions and memoization, virtualize large asset/plugin lists, lazy load, pause hidden previews, cache render outputs/decoded frames, deduplicate unchanged tiles/lighting, coalesce continuous input, bound queues/memory, prioritize real input, cancel stale generation, adaptive animation quality and refresh. No unbounded decode, queue or busy loop. Keep key press/release reliable. Use structured tracing and redacted diagnostics. Preserve platform compatibility; do not add GPU/SQLite/etc. unless benchmark demonstrates need.

Hardware runtime reliability: single owner per device, lifecycle/disconnect/suspend/resume, watchdog with bounded retry/backoff, avoid reconnect storms, restore latest profile/page/lighting/display on device reappearance, invalidate stale jobs, clear held keys/modifiers, safe shutdown and flush saves. Preserve user state and fail safely on unknown device. Test hot swap, rapid switching, screen saver wake, editor preview cancellation, import failure, plugin crash, high-rate fader input, app restart, corrupted config, resource exhaustion. Use mock transport + recorded non-sensitive protocol fixtures, property tests for schema/ref validation, Rust unit/integration tests, frontend unit and browser UI tests, accessibility and visual regression; actual Tauri end-to-end where environment supports. CI on supported Windows/macOS/Linux targets; dependency audit and licensing checks. Hardware-in-loop tests separate and opt-in.

Acceptance: all feasible tests pass, no critical data loss or wrong-action regressions, benchmark results reproducible and honest, long-run memory/queue bounds, no stale frames after wake/switch, unsupported platform checks documented, runbook for reconnect and recovery. Report exact commands and results; do not claim hardware tests absent device.
```

## PHASE 15 — Release quality, documentation and optional expansion

```text
Follow Master Instructions. Review prior phase statuses and blockers; do not release on failing critical gates. Polish README with accurate MasterHUB module photos/screenshots and supported configurations, feature walkthrough, install/uninstall, permissions, hardware/OS compatibility matrix, limitations, troubleshooting, profile migration/backup/restore, theme and scene creation, automation safety, plugin SDK, developer setup, architecture and contribution instructions. Keep upstream attribution and licenses. Add actual screenshots/video demos only from verified application; label simulations. Improve issue templates, changelog and roadmap.

Audit CI/release pipeline, lockfiles/reproducible builds, dependency and license scans, signed installers/updater metadata and configured public key/endpoints. Never generate/expose signing secrets or publish without user approval. Verify upgrade from prior supported versions and rollback/recovery; provide manual backup guidance and stable/beta channels only with safe infrastructure. Ensure app startup/tray/background behavior works and settings migration documented. Prepare release candidate checklist, not an actual publication.

Optional expansion (separate proposals, only after stable release and explicit scope): multi-device support if hardware identity/transport allows it; community profile/theme browser with import trust and moderation; optional encrypted profile sync without mandatory account; localization including font/render checks; portable mode with safe data directory; QR-code sharing via temporary trusted transfer (do not expose credentials); custom widget SDK expansion; advanced Lottie/video/GPU effects; richer editor timeline/curve editor; application icon extraction with license/privacy handling. Each requires its own threat model, compatibility checks, dependency review, tests and user value rationale. Do not introduce all optional features merely because they appear here.

Acceptance: release checklist with migration, recovery, security, performance, accessibility and hardware test coverage; build artifacts verified locally when possible; accurate support matrix and docs; no placeholders; no unapproved push/signing/release. Produce a list of remaining blockers and optional future milestones.
```

## Cross-phase review prompt — use after EACH implementation task

```text
Review your current changes as a skeptical senior engineer. Compare the git diff against the requested phase and repository instructions. Identify P0/P1/P2 issues with exact paths/symbols/line references. Check regressions in existing features and data, cross-platform assumptions, UI/runtime state ownership, unsafe hardware commands, physical capability accuracy (especially NO IPS Key RGB corners/casing), save queue rejection, stale generations, races, cancellation, event cleanup, schema compatibility, import/security, memory/queue bounds, accessible UI, and tests. Check that there are no fake controls, fabricated device support, accidental unrelated changes, or unverified claims. Fix confirmed issues within scope and run focused tests again. Summarize exact checks performed, failures/skips, risks, migration/rollback notes and whether the phase is safe to review/commit. Do not claim pass for unrun tests or silently expand scope. Stop before committing/pushing unless explicitly instructed.
```

## Visual QA prompt — use after UI phases

```text
Inspect the real application UI (run/build with repository-supported dev commands if feasible; otherwise render existing frontend via its test/dev tooling). Capture screenshots or render evidence of the actual Workspace, hardware layouts, Profiles/Pages, Settings, Full Editor, Screensaver Studio, dial/audio/lighting/automation/plugin views as relevant. Check dark/light theme, high DPI, minimum window, panel resizing, overflow, typography, spacing, contrast, focus, disabled/empty/error states and keyboard navigation. Use simulated device fixtures if physical hardware is unavailable, label them. Verify exact module geometry and valid combinations against confirmed topology. IPS Key physical casing and corners must be black/unlit; only LCD pixels customize. Selection overlays are not hardware light. Never invent other zones. Compare with prior stable UI and fix concrete inconsistencies. Document screenshots, tests, limitations and remaining design decisions. Do not replace UI with static mockups or nonfunctional buttons.
```

## Physical hardware acceptance checklist — run manually with your MasterHUB

Only perform on hardware you own/control, with harmless test actions and known-good configurations. Back up profiles before changes. Do not flash firmware or issue unverified protocol writes.

- [ ] Confirm actual attached module types, base orientation, empty positions and proportions match UI; test valid configurations you own.
- [ ] IPS keys: all 15 display regions and input positions correct; no fictional casing/corner light. Test text, icon, static/animated art and mosaic gap behavior.
- [ ] Faders: each correct channel, min/max, calibration, pickup without volume jump, preserved mapping across pages.
- [ ] Rollers: direction, increments and supported presses only; no fictional display/lighting.
- [ ] Knobs: rotation/press and actual lighting zones only; test sensitivity.
- [ ] Encoder: native circular clipping, rotation/press and widgets; no assumed unsupported touch or lighting.
- [ ] Base: only verified lighting zones and supported effects; actual connected state and orientation.
- [ ] Hot swap and reconnect: reattach in valid positions; assignments retained, explicit remapping if ambiguous, no stale images/actions.
- [ ] Switch profiles/pages rapidly, while holding a key and while editor is open; action and visuals resolve coherently; no stuck modifier.
- [ ] Screensaver: idle, dim, playlist, manual preview, wake-first-press safety, restore correct current profile; test suspend/resume and disconnect.
- [ ] Full Editor: edit, undo/redo, save, reopen, cancel hardware preview; compare native hardware pixels and software preview.
- [ ] Save/backup: simulate recoverable failures using safe test profiles; old formats import and restore; missing plugin/assets do not destroy data.
- [ ] Background/tray: core works when window closed, reconnects, reasonable resource usage; shutdown releases device and saves changes.
- [ ] Record build commit, OS, device firmware (read-only), layout, observed errors, test outcome and screenshots; don't generalize results to untested hardware.

## Suggested commit sequence (after your review)

Use small conventional commits such as `fix(core): recover queued saves after write failures`, `feat(hardware): render capability-driven module layouts`, `feat(profiles): separate edited and active pages`, `feat(renderer): introduce compatible scene model`, `feat(editor): add layer-based visual editor`, `feat(screensaver): add safe idle and wake lifecycle`. Keep tests with implementation. Avoid mixing unrelated migrations, style rewrites and hardware changes in one commit.

## Definition of done

A feature is not complete just because UI exists. It is integrated end-to-end, validated against capabilities, compatible with existing data, tested for success and failure, accessible, documented, and reviewed for performance/security. Mark unsupported or unverified hardware and platform features explicitly. A release requires no known unresolved critical data-loss, security or wrong-action defects and a documented recovery path. Physical verification and production signing remain separate gates.
