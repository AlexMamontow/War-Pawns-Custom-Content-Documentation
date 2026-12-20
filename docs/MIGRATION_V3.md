# Migrating existing mods to scenario format v3

A scenario authored for the old numeric-ID format will not load unchanged in the new version. Make a backup before editing. **Only .scenario uses formatVersion 3; manifest.json and .campaign remain 1.** Keep the original mod ID, scenario IDs, campaign ID and Workshop ID when updating an existing published item.

## Already using v3?

Keep your current format versions. Search your mod folder for `trait_air_defense` and replace it with `trait_loose_formation`. Check officer choices, fallback traits, unit overrides and trait changes inside command payloads. If both IDs are in the same list, keep a single copy of the new ID. Loading an old save does not rewrite your mod files.

| Current ID | What changed |
| --- | --- |
| `trait_loose_formation` | Loose formation grants your units +2 Power when defending against artillery. |
| `trait_armor_cooperation` | Same ID. Allied tanks within one hex gain +1 Power when attacking. |
| `action_fortify_position`, `action_fortify_position_inf` | Both are displayed as **Place sandbags**. Keep the original action IDs. |
| `action_order_attack`, `action_order_defense` | The labels are **Order: attack** and **Order: defend**. The IDs are unchanged. |

Reopen **Workshop → Mods**, check validation and start a new game to test your changes. For an existing Workshop item, keep its `workshopId`.

## Required changes for older scenario formats

| Old scenario format | Current format |
| --- | --- |
| scenario formatVersion 1 | formatVersion 3 |
| nationId: 3 (USA) | nationId: "nation_usa" |
| nationId: 0 (Germany) | nationId: "nation_germany" |
| nationId: 1 (USSR) | nationId: "nation_ussr" |
| nationId: 2 (Britain) | nationId: "nation_britain" |
| numeric per-nation unitDataId | globally unique unit ID, e.g. "unit_usa_riflemen" |
| numeric trait/action arrays | string IDs from the current trait/action catalogs |
| LocalHuman | Human |
| officerNameKey and rules.initialMatchRank | required per-player officer object (rank, nameKey or name) |
| commandedUnitNameKey | formation object (type, number, nameKey or name) |
| nation-wide recruitment entries | per-player entries using playerId |
| allowOfficer | removed; define officerUnitDataId and unit pool separately |
| numeric UnitType indices | unitTypes enum names (recommended) or current flags from ENUMS.md |

Old numeric indices cannot be interpreted without the old content order and nation; do not merely convert numbers to strings. Look up the actual unit/trait/action in the current lists. The current configured nations are Germany, USSR, Great Britain and USA.

Example current player:

```json
{
  "playerId": 0,
  "teamId": 0,
  "nationId": "nation_usa",
  "controlType": "Human",
  "aiMode": "Regular",
  "playerName": "Player",
  "officerUnitDataId": "unit_usa_officer",
  "officer": {"rank": "Captain", "nameKey": "my_mod.officer"},
  "formation": {"type": "Battalion", "number": 1},
  "startingResources": 15,
  "startTile": {"x": -1, "y": -2, "z": 3},
  "unitsSpawnArea": [{"x": 0, "y": -3, "z": 3}]
}
```

Example per-player initial recruitment:
```json
{
  "playerId": 0,
  "allowAll": false,
  "availableUnitDataIds": ["unit_usa_riflemen", "unit_usa_m4_sherman"]
}
```

The initial recruitment override uses **availableUnitDataIds**; the command update_recruitable_units uses **unitDataIds**. Both require string IDs in the player's unit pool. No initial override means no recruitable units by default in generic scenarios.

Also update old commands' embedded JSON strings, in particular update_units (selector mode requires a nested patch object). Update all selectors including nationIds, unitDataIds and trait arrays.

## Verify before publishing

- The map ID still exists in the registered default map catalog, or the mod includes its own map by path.
- Every startTile coincides with the intended team start marker in the map; otherwise its HQ flag is not shown. All unit and recruitment positions are present and passable.
- Every player has a valid officer.rank and an actual starting officer; set officerUnitDataId explicitly if the pool contains multiple officer variants.
- All IDs referenced in commands, selectors and progression match current catalogs.
- Win actions explicitly include payload "win"; loss actions use "lose".
- Steps, one-shot triggers and linked campaign identities remain unique and stable.
- Test from a fresh match on each difficulty, then save and reload mid-mission to verify persistent flags, counters, patrols, tracked groups and dynamic objectives. Old saves from older content versions are not a reliable test of migrated definitions.

See [Scenario reference](reference/SCENARIO_REFERENCE.md) and [recipes](recipes/).
