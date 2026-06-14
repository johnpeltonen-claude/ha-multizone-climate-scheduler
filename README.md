# Multizone Climate Scheduler

A Home Assistant custom integration that adds multi-zone thermostat scheduling with named modes (Home/Away/Guest/custom), per-zone time blocks, automatic overrides, and HVAC usage tracking.

Designed for houses with multiple HVAC zones where each zone needs its own schedule, and the whole house switches between modes based on presence detection or manual toggle.

## Features

- **Named modes** — Home, Away, Guest, or custom. One active mode at a time, each defining schedules for all zones.
- **Per-zone scheduling** — Different time blocks per zone per day with heat and cool setpoints.
- **Automatic overrides** — In-the-moment temperature adjustments that auto-expire at the next scheduled transition.
- **HVAC usage logging** — Event-based CSV logs capturing heating/cooling state transitions with temperature context.
- **Usage sensors** — Daily heating and cooling hours per zone as HA sensor entities.
- **Mobile-first dashboard** — Control page for daily use, schedule editor, and usage history.

## Compatibility

Works with any Home Assistant climate entity. Originally designed for Honeywell TH830ZW Z-Wave thermostats but compatible with any thermostat that exposes temperature and HVAC operating state.

## Installation

### HACS (Recommended)

1. Open HACS in Home Assistant
2. Click the three dots menu → Custom repositories
3. Add this repository URL, category: Integration
4. Download "Multizone Climate Scheduler"
5. Restart Home Assistant

### Manual

1. Download the latest release
2. Copy `custom_components/thermostat_manager/` to your HA `custom_components/` directory
3. Restart Home Assistant

## Setup

1. Go to Settings → Devices & Services → Add Integration
2. Search for "Multizone Climate Scheduler"
3. Select your climate entities and map them to zones
4. Configure default modes (Home/Away/Guest created automatically)
5. Set up schedules through the dashboard

## Documentation

See [docs/design.md](docs/design.md) for the full design spec.

## License

MIT
