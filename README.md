# TWR: Eastern Europe Update

Submod scaffold for Hearts of Iron IV and Thousand Week Reich.

Required parent mod:

- Thousand Week Reich, Steam Workshop `remote_file_id="2204739234"`

## Structure

- `common/decisions/` - decisions and decision categories.
- `common/ideas/` - national spirits, advisors, and idea definitions.
- `common/national_focus/` - focus trees.
- `common/scripted_effects/` - reusable scripted effects.
- `common/scripted_triggers/` - reusable scripted triggers.
- `events/` - event files.
- `history/countries/` - country history overrides or additions.
- `history/states/` - state history overrides or additions.
- `localisation/english/` - localisation files.
- `gfx/interface/` - icons and UI graphics.
- `interface/` - sprite definitions and GUI overrides.

## Notes

Keep overrides narrow when possible. Add `replace_path` entries to `descriptor.mod` only when a whole vanilla or TWR folder must be replaced.

## Imported TWR Content

Imported from:

`C:\Program Files (x86)\Steam\steamapps\workshop\content\394360\2204739234`

Scope:

- Reichskommissariat Ostland (`ROS`)
- Reichskommissariat Ukraine (`RUK`)
- Reichskommissariat Moskowien (`RMO`)
- Reichskommissariat Kaukasien (`RKA`)
- Reichskommissariat Gotenland (`RGO`)

The import preserves original TWR relative paths for country history, state history, events, decisions, ideas, focus trees, localisation, scripted helpers, Moskowien GUI files, flags, portraits, and related interface assets.

Additional state history was imported for all source states whose starting `owner` or `controller` is one of the eastern RK or Russia-region tags:

`BRY`, `FTK`, `KAZ`, `KRA`, `NOV`, `RGO`, `RKA`, `RMO`, `ROS`, `RUK`, `RUS`, `SOV`, `TCC`, `TRA`, `TRK`, `TRV`, `UZB`.

## Skeleton Overrides

Dedicated RK focus, decision, event, and Moskowien GUI files are intentionally reduced to skeleton override stubs. This keeps the original TWR file paths present so the parent mod content is suppressed, while leaving shared/global TWR systems intact for safer development.
