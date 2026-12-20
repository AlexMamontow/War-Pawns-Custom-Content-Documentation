# War Pawns custom content format (December 2026)

This is the current overview of the custom-content format. It supersedes the old numeric-ID reference. Start from the supplied templates, not an empty file.

## Files and versions

```text
Documents/War Pawns/Mods/MyMod/
  manifest.json
  scenarios/mission_01.scenario
  campaigns/my_campaign.campaign   (campaign only)
  localization/en.json
  images/preview.png
  audio/                           (optional)
  maps/my_map.map                  (optional)
```

Manifest and campaign formatVersion = 1; scenario formatVersion = 3. One playable entry per mod, Scenario or Campaign. A manifest references entry, ID, preview, localization and optional Workshop metadata. The entry and every resource path are relative to the mod root. See [installation](01_installing_a_template.md) and [publishing](04_publishing_to_steam_workshop.md).

## Scenario root fields

| Field | Meaning |
| --- | --- |
| formatVersion | 3 (required) |
| scenarioId / titleKey | Stable scenario identity and localized title |
| map | Exactly one of id or path |
| rules | Fog of war, timer (-1 unlimited), round limit (-1 unlimited), resourcesPerImportantTilePerRound, passiveResourcesPerRound, defaultPersonnelLoss |
| localPlayerId / playerOfficerUnitId | Local player and its starting officer runtime ID |
| players | Players, team assignment, nation ID, Human or AI, officer, formation, resources, HQ/recruitment coordinates |
| initialUnits | Starting unit definitions in authored order, including officers |
| initialZones | Starting ownership by ownerTeamId (or ownerPlayerId convenience) |
| initialRecruitableUnitsOverride | Per-player recruitment lists; generic scenario recruitment is off unless configured |
| officerPromotionTraitsOverride | Per-player selectable officer trait lists |
| playerOfficerProgression | Persistent campaign/scenario officer progress and fallback values |
| defaultDifficultyId / difficultyLevels | Optional named difficulty modes and initial actions |
| graph | Entry step, step branches, main objectives, global triggers and end conditions |

A player may customize its unit pool with overrideUnitPool and unitPool, and specify officerUnitDataId. Each player requires officer.rank. Use the actual team marker coordinate for startTile to display an HQ flag; scenario spawn locations are independent. The initial units list must contain the player officer used by the progression system and actual starting officer units for AI players as appropriate.

See [IDs](06_using_ids.md), [enums](reference/ENUMS.md), [map guide](05_using_maps.md), and the [scenario template](../templates/WarPawns_TemplateScenario/scenarios/template_scenario.scenario).

## Personnel loss (`rules.defaultPersonnelLoss`)

This numeric (floating-point) scenario rule sets the base personnel-loss parameter used for combat. Use `0.3` for standard gameplay, as in the supplied scenario and campaign templates.

| In-game profile | Value |
| --- | ---: |
| Lowest | `0.2` |
| Low (standard) | `0.3` |
| Medium | `0.4` |
| High | `0.5` |
| Highest | `0.6` |

These are the built-in game profiles, not a documented validation range. Scenario authors specify a numeric value directly rather than a profile ID. Custom values outside these presets should be tested in-game; their accepted range is not established here. Avoid `0.0` for normal combat, as it may result in no personnel damage. Set the field explicitly in every scenario.

## Experience and veterancy

Set `experience` to a nonnegative integer on an `initialUnits` entry or a unit in `spawn_units`. This is the unit's starting accumulated XP. The game automatically determines its veterancy and applies the configured bonuses when the unit spawns.

| Veterancy level | Minimum XP | XP range |
| --- | ---: | --- |
| 0 | 0 | 0–9 |
| 1 | 10 | 10–24 |
| 2 | 25 | 25–44 |
| 3 | 45 | 45+ |

Bonuses are unit-specific and can increase Power, Movement or Recon. Level 3 is the highest veterancy level.

For an existing unit, use `update_units` with `experienceToAdd` in a selector patch. This grants base XP rather than setting total XP. Applicable officer XP effects multiply the award, which is rounded up to an integer. Every newly crossed level applies its bonus. For an exact starting XP value, prefer `experience` at spawn.

Example inner payload granting base 10 XP to player 0's German machine gunners:

```json
{"targets":{"ownerPlayerIds":[0],"unitDataIds":["unit_ger_machinegunner"]},"patch":{"experienceToAdd":10}}
```

`expValue` is different: it is the unit's base reward value used to calculate combat XP, not its accumulated XP. In `spawn_units`, use `overrideExpValue: true` to override that reward value. See [command payloads](reference/PAYLOADS.md).

## Graph and advanced tools

See the [complete scenario scripting reference](reference/SCENARIO_REFERENCE.md) for every supported trigger, condition and action, and the [payload reference](reference/PAYLOADS.md) for all command payloads. Use the [recipes](recipes/) for difficulty variations, patrols, detection, tracked reinforcements, casualty baselines, dynamic objectives, supply drops, rescue/transfer, camera and officer progression, including [evacuation missions](recipes/evacuation_mission.md). Separate journal visibility from win/lose logic.

## Localization

Manifest localization is an array, e.g. [{"language":"en","path":"localization/en.json"}]. Localization file contains texts and audio arrays of key/path pairs. Text paths are visible text, while audio paths point at mod-relative audio files. Keep keys unique to your mod to avoid conflicts. Popup thumbnails and preview files are mod-relative paths. `manifest.preview` also supplies the Steam Workshop item preview; popup thumbnails are independent. For a popup's camera use focusType and focusHex/focusUnitId/focusUnitDataId. See template localization and [troubleshooting](TROUBLESHOOTING.md).

## Campaigns

Use a .campaign file (formatVersion 1) to list scenarioId, path, titleKey, descriptionKey, preview and requiredScenarioIds. IDs must match scenario files. Required IDs refer to earlier completed missions in the same campaign. EndMission with win payload records completion. See [campaign guide](03_creating_your_first_campaign.md).

## Known limitations

Custom content can assemble existing game data, not introduce new Unity ScriptableObject unit definitions or executable C# via JSON. Scenario effects use registered game playback IDs, not custom Unity prefabs. Custom Workshop mods cannot create new Steam achievement API entries. Custom paths must remain inside the mod root. An older scenario must be migrated to v3; see [migration guide](MIGRATION_V3.md).

Validate in-game, test all difficulty options and save/load, and follow the [publishing checklist](PUBLISHING_CHECKLIST.md).
