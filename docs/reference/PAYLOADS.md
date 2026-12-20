# Scenario command payloads

A scenario graph `SendCommand` has a string `commandId` and a string `payload`. Most commands expect JSON inside that string. Escape the internal quotes.

Readable inner payload: `{"playerId":0,"amount":3,"clampToZero":true}`.

```json
{"type":"SendCommand","commandId":"give_resources","payload":"{\"playerId\":0,\"amount\":3,\"clampToZero\":true}"}
```

The fields below are the inner JSON. Each recipe shows how to put them inside an action. All unit, nation, trait and action IDs are quoted strings.

## spawn_units

Root: `units` array; optional unique `groupId` to track that batch's runtime IDs.

| Per-unit field | Meaning |
| --- | --- |
| ownerPlayerId | Existing player. |
| unitDataId | Global unit ID. |
| position | Cube coordinates. |
| experience | Starting XP; all achieved veterancy bonuses are applied automatically at spawn. |
| personnel | Fraction (0–1); omitted/nonpositive value defaults to full for this spawn command. |
| resourcesCost | Cost, normally 0 for scenario reinforcements. |
| displayOrdinal / displayNameKey | Optional numeric ordinal or localized name. |
| overrideTraits / traitIds | Replace default traits with the supplied list when true. |
| overrideActions / actionIds | Replace default actions with supplied list when true. |
| overrideExpValue / expValue | Override the unit’s base combat XP reward value when `overrideExpValue` is true; this is not its accumulated XP. |

A scenario spawn uses the requested free passable hex; if unavailable, it searches the nearest free passable map hex for that unit type, regardless of ownership. Exact valid slots are reserved first so units cannot displace another unit's valid spawn slot. It does not change normal recruitment rules. Tracked groups are atomic: if all requested units cannot be prepared, the entire group is not spawned. Check registration before using group conditions. A groupId records the first successful batch only; do not reuse it to track a later wave.

On the outer action, optional patrol fields (`patrolId`, `routeMode`, `patrolBehavior`, `arrivalRadius`, `waypoints`) assign the spawned units a route immediately. See [patrol recipe](../recipes/patrols.md).

## update_units

Two shapes: selector mode `{"targets":{...},"patch":{...}}`; explicit mode `{"units":[{"targetUnitId":0,...}]}`. Prefer selectors.

| Patch field | Meaning |
| --- | --- |
| ownerPlayerId / teamId | Transfer ownership/team. A pure owner transfer is applied as a batch. |
| nationId / unitDataId | Change global nation or unit type ID. |
| type | Numeric UnitType bit flag; prefer leaving unchanged. |
| position | Reposition unit. |
| experienceToAdd | Selector patch only; positive base XP award, modified by applicable officer XP effects and rounded up. Zero has no effect. Crossed veterancy bonuses are applied automatically. |
| personnel / personnelDelta | Set or add fractional personnel; clampPersonnel defaults true. Setting personnel to 0 removes a living unit from play and counts as its death, including for tracked group survival checks. |
| power / movement / recon | Set integer statistic. |
| powerDelta / movementDelta / reconDelta | Selector patch only; add to statistics. |
| overrideTraits / traitIds | Replace full trait list. |
| addTraitIds / removeTraitIds | Add or remove string trait IDs. |
| overrideActions / actionIds | Replace action list. |
| displayOrdinal / displayNameKey | Change display ordinal or localization key. |

For scripted evacuation, increment an evacuation counter before removing the unit; distinguish evacuation from combat casualties using `IntDifferenceAtLeast`. See [evacuation mission](../recipes/evacuation_mission.md).

See [experience and veterancy](../MODDING.md#experience-and-veterancy) for XP thresholds and examples.

Omit fields you do not need. Example:
`{"targets":{"ownerPlayerIds":[2],"unitDataIds":["unit_usa_supply_truck_heavy"]},"patch":{"ownerPlayerId":0}}`.

## update_players

Root `players` array. Each entry has `playerId`. Use `hasResources: true` with integer `resources` to set the value; `hasControlType: true` with numeric `controlType` (0=Human, 1=AI); `hasUnitsSpawnArea: true` with new `unitsSpawnArea` array; `aiMode` string (nonempty implicitly enables AI mode update; `hasAiMode: true` also accepted). Omitted updates do not alter state.

Example: `{"players":[{"playerId":1,"aiMode":"Offensive"}]}`.

## update_recruitable_units

Root `players` array of `playerId`, `allowAll`, `unitDataIds` (strings). With allowAll=false, the list replaces recruitable IDs; empty list blocks recruitment. All listed IDs must belong to the player's unit pool. Use `overrideUnitPool` and `unitPool` on the player definition to define a custom pool. Scripted spawns are separate from recruitment.

## give_resources

`playerId`, `playerIds`, `teamIds` or `allPlayers` select recipients; integer `amount` (may be negative), `clampToZero` (default true).

## modify_unit_traits

`targets`, `addTraitIds`, `removeTraitIds`, `overrideTraits`, `traitIds`. See [global trait IDs](TRAITS.md).

## Officer commands

- `promote_player_officer`: optional `unitId`, numeric `targetRank` (or omit for ordinary next rank), `save` (default true). Runs one sequential trait selection per rank gained, after queued narrative popups finish. Existing and newly selected traits are excluded from subsequent choices. Equal or lower target ranks do not promote; insufficient eligible traits cancel the promotion. See [officer progression examples](../recipes/officer_progression.md).
- `set_officer_rank`: `playerId` or `unitId` (default local officer), numeric `targetRank`. Sets rank without the promotion selection UI.
- `demote_officer`: `playerId` or `unitId`, optional numeric `targetRank` (defaults one rank lower), `removeTrait` (default true), optional `traitId` to remove a particular trait; otherwise removes last acquired trait. Cannot demote below valid rank range.

Rank values: [ENUMS.md](ENUMS.md). Example inner JSON: `{"playerId":0,"targetRank":2}`.

## play_scenario_effect

Payload: `{"playbackId":"supply_drop"}`. The **outer action** specifies either `relatedZones` or a `zoneId`. This plays the built-in VFX/audio on the selected positions. It does not spawn units, grant resources, change ownership or create an objective. Authors cannot supply Unity particle prefabs through JSON; the game defines registered playback IDs and their audio/VFX delays, emission duration and cleanup.

Current registered effect: `supply_drop`. See [dynamic zone recipe](../recipes/random_zone_control.md).

## unlock_steam_achievement

Raw payload is the existing achievement API name, not JSON. Only achievements already configured by the game on Steam can be unlocked; custom mods cannot create their own Steam achievement API entries. Do not use this command in general-purpose templates; keep custom goals in scenario memory instead.
