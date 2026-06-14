# Thermostat Manager — Design Spec

**Date:** 2026-06-07
**Status:** Draft
**Repo:** New standalone repo (separate from Franklin)

## Context

3-story house with one Honeywell TH830ZW Z-Wave thermostat per floor (upstairs/bedroom, main floor/living area, basement/offices+guest room). Each zone has its own HVAC controlled by a Honeywell HZ432 control board with gas furnace and electric heat pump.

Currently integrated with a legacy Elan/Nice system that is locked and inaccessible. Migrating to Home Assistant, which already runs Z-Wave JS for other devices.

Two users: John (technical) and Amy (non-technical). Primary interface is mobile (phone).

## Goals

1. Automatically switch to "away" mode via HA presence detection
2. Run schedules for all 3 zones with per-zone, per-day time blocks
3. Non-technical user can adjust heating/cooling presets through a mobile-friendly UI
4. Per-zone time blocks with different temperatures at different times of day
5. In-the-moment temperature adjustments that auto-expire
6. Guest override capability for the basement zone
7. Thermostats continue to work if Home Assistant fails (backup schedule on device)

## Architecture

Hybrid approach: thin custom HA integration + Lovelace dashboard + HA automations.

### Three Layers

**Physical layer:** 3 TH830ZW thermostats with backup schedules programmed directly on each device. Connected to HA via Z-Wave JS, which exposes standard `climate.*` entities. Each thermostat keeps a sensible default schedule in its firmware as a safety net — if HA goes down, the thermostat runs its own schedule independently.

**Custom integration (`thermostat_manager`):** Manages modes, schedules, overrides, and usage tracking. Sends `climate.set_temperature` and `climate.set_hvac_mode` commands to the real Z-Wave climate entities. No proxy entities — talks directly to the real thermostat entities.

**HA native layer:** Automations for presence-based mode switching and notifications. Lovelace dashboard for daily control and schedule editing.

### Z-Wave Capabilities (TH830ZW)

| Command Class | Capability |
|---|---|
| THERMOSTAT_SETPOINT | Set target temperature remotely |
| THERMOSTAT_MODE | Switch between Heat, Cool, Auto, Off, Emergency Heat |
| THERMOSTAT_FAN_MODE | Set fan to On, Auto, or Circulate |
| THERMOSTAT_OPERATING_STATE | Reports if system is actively heating/cooling/idle |
| MULTILEVEL_SENSOR | Reports current temperature |

The TH830ZW does NOT support the CLIMATE_CONTROL_SCHEDULE command class. Schedules cannot be pushed to the thermostat over Z-Wave — they can only be programmed on the device's touchscreen. This is why HA manages scheduling by sending setpoint commands, with the on-device schedule serving as a backup.

### Backup Schedule Strategy

Both HA and the thermostat's internal schedule run simultaneously. When HA is running, its commands override whatever the thermostat would have done (HA polls every 30 seconds). The on-device backup schedule should roughly match the "Home" mode schedule so temperature blips during the brief override gap are minimal. If HA goes down, the thermostat's own schedule takes over automatically.

## Data Model

### Modes

House-wide named profiles. One active mode at a time. Each mode defines which schedule runs on each zone.

```yaml
modes:
  home:
    upstairs: "upstairs_home"
    main_floor: "main_floor_home"
    basement: "basement_home"
  away:
    upstairs: "all_zones_away"
    main_floor: "all_zones_away"
    basement: "all_zones_away"
  guest:
    upstairs: "upstairs_home"
    main_floor: "main_floor_home"
    basement: "basement_guest"
```

Schedules can be shared across modes (e.g., `all_zones_away` used by all 3 zones in Away mode). Modes are user-definable — Home, Away, and Guest are defaults but users can create additional modes.

### Schedules

Named collections of daily time blocks. Each block specifies a time, heat setpoint, and cool setpoint (Fahrenheit).

```yaml
schedules:
  upstairs_home:
    monday:
      - time: "06:00", heat: 68, cool: 73
      - time: "09:00", heat: 64, cool: 78
      - time: "18:00", heat: 68, cool: 73
      - time: "21:00", heat: 64, cool: 70
    tuesday: ...
  basement_home:
    monday:
      - time: "07:30", heat: 68, cool: 73
      - time: "22:00", heat: 64, cool: 76
    tuesday: ...
  all_zones_away:
    monday:
      - time: "00:00", heat: 60, cool: 80
    tuesday: ...  # (same energy-saving temps all day)
  basement_guest:
    monday:
      - time: "07:00", heat: 68, cool: 73
      - time: "22:00", heat: 66, cool: 74
    tuesday: ...
```

The thermostat runs in auto mode (heat/cool) with both setpoints active per block.

### Overrides

Per-zone temporary temperature adjustments. An override holds until the next scheduled transition, then auto-expires and the schedule resumes.

```yaml
overrides:
  upstairs:
    heat: 72
    cool: 75
    expires_at: "2026-06-07T21:00:00"
```

Stored separately from schedules in `thermostat_manager.state` to keep schedule data clean.

### Usage Event Log

Append-only CSV event log capturing HVAC state transitions with temperature context.

```
date,time,zone,state,current_temp,target_temp
2026-06-07,06:02:15,upstairs,heating,65.5,68
2026-06-07,06:34:48,upstairs,idle,68.0,68
2026-06-07,06:45:12,main_floor,heating,66.2,68
2026-06-07,07:10:33,main_floor,idle,68.1,68
```

- One row per HVAC state transition (idle → heating, heating → idle, idle → cooling, etc.)
- Includes current temperature and target setpoint at moment of transition
- Monthly file rotation: `thermostat_manager/logs/YYYY-MM.csv`
- 12-month retention, older files auto-deleted
- Enables analysis of: run duration, peak load times, duty cycles, system efficiency

## Persistence

Two separate HA `Store` instances:

- **`thermostat_manager.schedules`** — modes, named schedules, zone-to-schedule mappings. Configuration data, changes infrequently.
- **`thermostat_manager.state`** — active mode, current overrides, active override timestamps. Runtime state, changes frequently.

Usage event logs stored as CSV files in `thermostat_manager/logs/` within HA's config directory.

Usage sensor data (daily heating/cooling hour aggregates) persisted via HA `Store` to survive restarts.

## Integration Services

### Mode Management

| Service | Parameters | Description |
|---|---|---|
| `thermostat_manager.set_mode` | `mode: string` | Switch active house-wide mode |
| `thermostat_manager.create_mode` | `mode: string, mappings: dict` | Define a new mode with zone-to-schedule mappings |
| `thermostat_manager.delete_mode` | `mode: string` | Remove a custom mode |

### Schedule Management

| Service | Parameters | Description |
|---|---|---|
| `thermostat_manager.set_schedule` | `schedule: string, day: string, events: list` | Create or update time blocks for a day within a named schedule |
| `thermostat_manager.delete_schedule` | `schedule: string` | Remove a named schedule |
| `thermostat_manager.copy_day` | `schedule: string, from_day: string, to_day: string` | Copy time blocks from one day to another within a schedule |

### Overrides

| Service | Parameters | Description |
|---|---|---|
| `thermostat_manager.set_override` | `zone: string, heat: float, cool: float` | Set per-zone temp override; auto-expires at next scheduled transition |
| `thermostat_manager.clear_override` | `zone: string` | Cancel an active override |

### Usage

| Service | Parameters | Description |
|---|---|---|
| `thermostat_manager.export_usage` | `zone: string, days: int (default 30)` | Export CSV usage data for a zone and date range |

## Entities

The integration creates these HA entities (no proxy climate entities):

| Entity | Type | Description |
|---|---|---|
| `select.thermostat_manager_mode` | Select | Current active mode (Home/Away/Guest/custom) |
| `sensor.thermostat_manager_upstairs_heating_hours` | Sensor | Daily heating hours for upstairs zone |
| `sensor.thermostat_manager_upstairs_cooling_hours` | Sensor | Daily cooling hours for upstairs zone |
| `sensor.thermostat_manager_main_floor_heating_hours` | Sensor | Daily heating hours for main floor zone |
| `sensor.thermostat_manager_main_floor_cooling_hours` | Sensor | Daily cooling hours for main floor zone |
| `sensor.thermostat_manager_basement_heating_hours` | Sensor | Daily heating hours for basement zone |
| `sensor.thermostat_manager_basement_cooling_hours` | Sensor | Daily cooling hours for basement zone |
| `sensor.thermostat_manager_upstairs_status` | Sensor | Zone status: scheduled temp, override active, next transition |
| `sensor.thermostat_manager_main_floor_status` | Sensor | Zone status for main floor |
| `sensor.thermostat_manager_basement_status` | Sensor | Zone status for basement |

Real thermostat entities (`climate.upstairs`, `climate.main_floor`, `climate.basement`) remain as-is from Z-Wave JS.

## Dashboard

Three-page Lovelace dashboard. Mobile-first design (primary interface is phone).

### Control Page (daily driver)

Amy's home screen. Shows:
- **Mode switcher** — horizontal pill buttons (Home/Away/Guest), green highlight on active mode
- **3 zone cards** side by side (stacking on mobile), each showing:
  - Zone name and description (e.g., "Upstairs — Bedroom")
  - Current temperature (large number)
  - Heat/Cool setpoint adjusters with +/- buttons (tapping creates an override)
  - Current HVAC state indicator (Idle/Heating/Cooling with color dot)
  - Next scheduled transition (e.g., "Next: 9:00 PM → 64/70")
  - Override indicator when active (gold border, "Override until 10:00 PM")

### Schedules Page

Accessed from Control page. Mobile-optimized editor:
- **Mode selector** — pill buttons to choose which mode's schedules to edit
- **Zone selector** — pill buttons for zone (Upstairs/Main/Basement)
- **Day selector** — single-letter pill buttons (M/T/W/Th/F/Sa/Su)
- **Time block cards** — stacked vertically, each card contains:
  - Top row: tappable time button (opens native time picker) + Delete button
  - Bottom row: Heat and Cool setpoint adjusters with +/- buttons (32px touch targets)
- **Delete confirmation** — tapping Delete shows a confirmation dialog before removing a block
- **Add block** button at bottom to create new time blocks
- **Copy to days** button to duplicate a day's blocks to other days

### Usage Page

For John's analysis. Shows:
- Daily heating/cooling hours per zone (bar charts or simple tables)
- Recent event log entries
- Export button for CSV download

## Config Flow (Initial Setup)

When adding the integration through HA's UI:

1. **Zone mapping** — user selects which existing `climate.*` entities correspond to which zones (upstairs, main_floor, basement). Zone names and descriptions are user-configurable.
2. **Default mode creation** — integration creates Home, Away, and Guest modes with empty schedules. User populates schedules after setup via the dashboard.
3. **Temperature unit** — auto-detected from HA's configured unit system.

Options flow allows reconfiguring zone mappings and adding/removing zones after initial setup.

## HA Automations (user-configured, not part of integration)

- **Presence → mode switching:** Existing home/away detection calls `thermostat_manager.set_mode`. The integration provides the service; the user wires up the trigger.
- **Guest toggle:** Dashboard button or automation calls `thermostat_manager.set_mode` with "Guest".
- **Notifications (optional):** Alert on mode changes, zone unreachable, etc.

## Known Limitations (V1)

- **Schedule editor UI is the most complex piece** — building a custom Lovelace panel with the time block editor requires JavaScript/TypeScript (lit-element). This is the highest-effort part of the project.
- **No multi-user conflict resolution** — if two people adjust at the same time, last write wins. Acceptable for a household.
- **Celsius/Fahrenheit** — the integration should detect HA's configured unit system and use it consistently. Defaults and examples in this spec use Fahrenheit.
- **Brief temperature blips** possible when the thermostat's internal schedule fires moments before HA overrides it. Mitigated by keeping backup schedules roughly aligned.
- **Usage data lost on catastrophic HA failure** (SD card corruption, etc.). Mitigated by the CSV files being on disk (recoverable if filesystem is intact).
- **Z-Wave hardware reliability** — the TH830ZW has a known issue with the Z-Wave circuit board connected by four thin pins that can become loose. If Z-Wave connectivity drops, the thermostat runs its backup schedule but HA loses control until reconnected.

## Out of Scope (V1)

- Comfort profiles / temperature offset sliders (V2 consideration)
- Learning/adaptive scheduling
- Energy cost tracking
- Integration with weather forecasts
- Multi-user access controls
- Push notifications to phone (can be added via HA companion app automations independently)
