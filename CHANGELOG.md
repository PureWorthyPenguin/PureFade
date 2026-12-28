# Changelog

## v1.1.2
- **Controller Forever Compatibility (Zero-Config):** Automatically detects **Controller Forever** and leaves all `ControllerForever*` frames untouched while yielding `Gamepad Action Bars` (`GamepadMainActionBarFrame`), `Gamepad Reticle` (`GamepadReticle`), and any active Controller Forever Cast Bar or Keyboard Mode hidden Blizzard bars so Controller Forever's own visibility engine (*Layout Opacity*, *Show on Press*, *Hide While Mounted/Resting*) works natively alongside PureFade.
- **Controller Forever Settings & Picker Guard:** Added a **Controller Forever (Detected)** compatibility card on the **Addons** page (visible only when Controller Forever is loaded; ON by default), `Managed by CF` status hints on yielded rows in **Elements**, `/purefade why` yield reporting, and Visual Frame Picker detection so CF buttons aren't accidentally added as custom frames.

## v1.1.1
- **Fixed Combat `UNIT_AURA` Secret-Table Lua Errors:** Guarded nested `UNIT_AURA` payload tables (`addedAuras`, `updatedAuraInstanceIDs`, `removedAuraInstanceIDs`) and `isFullUpdate` against WoW Forever (`16001`) secret tables and secret booleans using `canaccesstable` / `issecrettable` / `issecretvalue`, eliminating `attempt to get length of a secret table value` errors during combat (e.g. popping Blood Fury, procs, or receiving combat debuffs).
- **Broader Secret-Table Hardening:** Added a shared `IsReadableTable` helper and hardened Blizzard table reads across quest snapshots, tracking/debuff/expiring-buff scans, aura hover detection, and mouse-focus lookups so secret aura slots never throw or cut buff scans short.

## v1.1.0
- **Hold to Peek All UI Keybind:** Added a native Blizzard keybinding under *Options → Keybindings → PureFade* (`Hold to Peek All UI`) to temporarily reveal all faded UI while held, plus a **Set Keybind** shortcut button under *General* that jumps straight to it and highlights the row.
- **Edit Mode Auto-Pause & Cutscene / `Alt+Z` Respect:** Automatically restores all faded UI to 100% while Blizzard Edit Mode is open and short-circuits fading during cutscenes or `Alt+Z`.
- **Per-Element Faded Opacity:** Override the global faded opacity (`Use Global` or `0%–50%`) per element or custom-rules addon directly inside its **Triggers** dropdown.
- **Hover Reveal Delay & Camera-Drag Guard:** Added an optional **Hover Reveal Delay** slider (`0.00s–0.50s`, default `Instant`) to prevent accidental cursor sweeps from flashing bars, suppressed hover triggers while rotating the camera (`IsMouselooking()`), and hid tooltips for still-faded elements (`< 20%` alpha, including XP/Reputation bars and dimmed buffs).
- **`In Vehicle` Trigger:** Added a new Context trigger (`In Vehicle`), enabled by default for **Action Bar 1 (Main)** and **Action Bar Art**.
- **Active Profile Header Badge:** Added a live `Profile: <name>` indicator beside the title on General, Elements, Groups, and Addons pages.
- **Expanded 3rd-Party Addon Support:** Added zero-CPU built-in support for **Dominos** (per-bar), **Recount**, and **Skada**.
- **Minimap Button Spacing:** Adjusted PureFade's default Minimap button angle to **`173°`** for even spacing alongside PureFish (`192°`) and PureGrid (`211°`).

## v1.0.6
- **Optional Minimap Button & Toggleable Addon Compartment:** Added a zero-dependency orbiting Minimap button (hidden by default; Left-Click to Pause/Resume, Right-Click for Settings, Drag to move, Lock, and Reset Position) plus a **Show Addon Compartment Button** toggle under *General → Minimap Button & Addon Compartment*.
- **Pure-Suite Minimap Discovery:** Generalized **Minimap Addon Buttons** discovery to automatically include `Pure*MinimapButton` frames alongside `LibDBIcon10_*`.

## v1.0.5
- **Fixed Hunter Pet Happiness (`Pet Not Happy`):** Reads WoW Forever's `PetFrameHappiness:GetHappinessStats()` API so **Pet Frame** reliably stays visible whenever your hunter pet is Content (yellow) or Unhappy (red).

## v1.0.4
- **Exact Vital Thresholds on WoW Forever:** Implemented Blizzard's native `LuaCurve` API (`UnitHealthPercent` / `UnitPowerPercent`) for **Player Health**, **Player Power**, and **Pet Health** so Health % and Power % sliders work accurately even with WoW Forever secret values — ignoring minor buff casts above threshold, eliminating Pet Frame pulsing between regen ticks, preventing HP/Mana dual-regen handoff blinks, and preserving smooth fade-out from Hover, Combat, and Enemy Target.
- **Fixed False Quest Peek on Zone Change:** Walking across a zone border no longer triggers a false Quest Tracker / Questie peek from automatic zone-filtered `QUEST_WATCH_LIST_CHANGED` refreshes (manual track/untrack and real objective progress still peek normally).
- **Default Profile:** Set **Target of Target** to **Always** by default (matching Target Frame, Focus Frame, and Focus Target).

## v1.0.3
- **UI Layout Preset (Groups Page):** Added a 1-click **UI Layout** selector (**Blizzard Default UI** vs. **Separated Menu & Bags (Custom UI)**) to switch Micro Menu & Bags Bar between the unified Blizzard bottom bar and a dedicated Hover-Only corner group (works automatically with Edit Mode and Bartender4).
- **Action Bars Group Sync:** Switched the **Action Bars** default group to **Sync: Hover + Triggers** and cleared standalone Combat/Target triggers from **Micro Menu** and **Bags Bar** so they reveal cleanly with the Blizzard bottom bar and become hover-only as soon as unlinked.
- **Default Profile Polish:**
  - Set **Power Not Full** threshold to `< 90%` by default so casting a buff or two won't reveal the Player Frame.
  - Set **Focus Frame** and **Focus Target** to **Always** by default (matching Target Frame).
  - Widened the group sync button on the **Groups** page so `Sync: Hover + Triggers` displays without truncation.

## v1.0.2
- Enabled **In Combat** and **Enemy Targeted** triggers by default for **Micro Menu** and **Bags Bar** on the Default profile.

## v1.0.1
- **Copy-on-Write Profiles:** Edit any setting immediately while on **Default** — your first change automatically forks into **Custom** while keeping **Default** pristine. Switching back to **Default** and editing starts fresh from **Default**.
- **Redesigned Profiles & Groups Pages:** Switched to clean native WoW dropdowns (`Active Profile`, `Login Behavior`) and popup dialogs for Create, Rename, Delete, Export, and Import — removing always-visible text boxes. Renamed group "Members" to **Elements**, added group **Rename**, and improved card spacing.
- **Dead / Ghost Fade & Ghost Debuff Filter:** Added **Suppress automatic triggers while Dead / Ghost** (enabled by default) and filtered out the **Ghost** debuff (`spellId 8326`) from *Has Any Debuff*, keeping corpse runs clean and hover-only while preserving chat peeks and Always Show elements.
- **TomTom Split:** Split TomTom into independent **TomTom Crazy Arrow** (Always Show by default) and **TomTom Coordinates** (Follow: Minimap).
- **Elements Visual Frame Picker:** Replaced the manual `/fstack` text box on the **Elements** page with the 1-click **Pick Frame on Screen** button plus an optional **Add by Name** popup.
- **UI & Quality-of-Life Polish:**
  - Swapped Addon Compartment clicks: **Left-Click** to Pause/Resume, **Right-Click** to Open Settings.
  - Disabled the **Show When (Triggers)** button whenever **Always** is checked (saved triggers are preserved if unchecked).
  - Tuned Default profile defaults: **Quest Peek** `6s`, **Minimap Ping Peek** `5s`, and **Reveal Bags Bar when Bags are open** off by default.

## v1.0.0
- Initial public release of **PureFade** for World of Warcraft Forever (`16001`).
- Zero-dependency, combat-safe UI fading engine with smooth fade-in, separate Combat Fade-In Duration, fade-out, hover hold, and configurable Mouseover Buffer reach.
- Comprehensive built-in Blizzard UI coverage: Action Bars, Unit Frames (including Personal Resource Display), Group & PvP, Minimap (with smooth 3D arrow/dot scaling and indoor redraw fix), Buffs & Debuffs (independent elements with in-place single-buff peek), Cast Bar, Quest Tracker, Cooldown Manager, Damage Meter, Chat (with zero-dip active-tab message peek), and Gamepad frames.
- Smart Triggers across **Core** (In Combat + Fade-Out Delay, Living Enemy Targeted, Friendly Targeted), **Vitals** (Health/Power/Pet Health thresholds, Hunter Pet Happiness, Debuff active, Short/Expiring Buffs), **Context** (Group, Instance, City/Resting, Open World, Casting, Mounted, Flight Path), **Minimap** (Tracking Active, Unread Mail, Indoors, Minimap Ping), and **Peek** (New Chat Message, Buff Changed, Quest Progress/Change).
- Automatic QoL reveals for Spellbook, Cursor Dragging, Bags Open, and Chat Typing.
- Element **Groups** with Hover-Only or Full Trigger Sync.
- Built-in 3rd-party addon support (**Bartender4** granular per-bar control, **Questie**, **Details!**, **RXPGuides**, **TomTom**, **MinimapButtonButton**, **Titan Panel**, **RareScanner**, **HealBot**, **BigWigs**, **DBM**) plus a 1-click **Visual Frame Picker** for any custom frame.
- Native `Options → AddOns → PureFade` UI with universal Search, read-only immutable **Default** profile, and **Profile Export / Import (`PF1:...`)**.
