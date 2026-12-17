# Using IDs in War Pawns custom content

Mod, campaign, scenario, difficulty, step, trigger, patrol and group IDs are author-defined strings. Keep them unique in their relevant scope and stable across updates. Prefer a namespace for mod/scenario/campaign IDs: `my_mod.mission_01`.

## Content IDs

Use the exact **global string ID**, not a numeric index or visible name.

| Field | Example |
| --- | --- |
| nationId | "nation_britain" |
| unitDataId | "unit_uk_cromwell" |
| traitId | "trait_shooting_instructor" |
| actionId | "action_movement" |

Look up IDs in [units](reference/UNITS.md), [traits](reference/TRAITS.md), [unit actions](reference/UNIT_ACTIONS.md) and [enums](reference/ENUMS.md). Unit data IDs do not depend on the owner's nation. The player's default or overridden unit pool controls regular recruitment, not scripted unit spawning.

## Numeric IDs

- playerId: integer defined in the scenario players list.
- ownerPlayerId: the player that owns a unit.
- teamId: integer for a side; players with the same team are allies.
- unitId: runtime numeric ID allocated when a unit spawns. Do not confuse it with unitDataId. Prefer selectors or tracked spawn groups instead of guessing these.

Example: match all living British Cromwells owned by player 0.

```json
{
  "ownerPlayerIds": [0],
  "unitDataIds": ["unit_uk_cromwell"],
  "aliveOnly": true
}
```

Use string enum names for unitTypes (Infantry, Tank, etc.), not old numeric list positions. See [Enums](reference/ENUMS.md).

**Unit actions** are gameplay actions such as action_attack; **scenario actions** are graph actions such as SendCommand, SetFlag or ShowUnitMessagePopup. Their references are separate.

Migrating a numeric-ID scenario? See [MIGRATION_V3.md](MIGRATION_V3.md).
