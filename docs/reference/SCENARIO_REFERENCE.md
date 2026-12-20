# Scenario scripting reference (format v3)

This reference describes the current JSON scenario graph. Start with [the templates](../../templates/) and [recipes](../recipes/). **Use exact string enum names and content IDs**; numeric enum values are accepted where explicitly supported, but content IDs are no longer list indices.

## Scenario structure and execution

- `formatVersion: 3` is required for `.scenario`. Manifest and `.campaign` files remain version 1.
- `graph.entryStepId` references a valid `graph.steps[].stepId`. Each step may enter/exit with actions and show objectives.
- Step `branches` evaluate their trigger and conditions; `nextStepId` optionally changes the step. Leave it empty for an action-only branch. `mainObjective.triggerActions` work across steps.
- All conditions within a branch, trigger or win/lose condition group are ANDed. Separate win groups or lose groups are ORed. Empty win/lose groups do not finish the mission. Avoid empty zone/unit lists for victory conditions.
- Give every trigger/branch a stable unique `id`. `executeOnce: true` (default) persists the trigger's execution across save/load. With `false`, the action may run on every matching event; use guards to prevent repeated rewards.
- Actions run in listed order. Difficulty initial actions run before the scenario graph starts, after ordinary initial units and zones.
- End a win with `{"type":"EndMission","payload":"win"}`; use `"lose"` for a loss. The win payload is needed to record progression/unlock the following campaign mission.
- Runtime unit IDs are numeric and depend on spawn order. Prefer target selectors or tracked spawn groups over guessed IDs. Initial unit 0 is commonly the local officer; set `playerOfficerUnitId` to the correct ID.

## Combat rules

Set `rules.defaultPersonnelLoss` to `0.3` for standard gameplay. See [personnel loss profiles and custom values](../MODDING.md#personnel-loss-rulesdefaultpersonnelloss).

Starting and scripted-spawn units support `experience`; existing units can gain XP via `update_units` with `experienceToAdd`. See [experience and veterancy](../MODDING.md#experience-and-veterancy) for thresholds and bonus behavior.

## Triggers

| Trigger | When evaluated |
| --- | --- |
| ScenarioStarted | When the graph starts. |
| AnyEvent | After any executed game command, excluding scenario start. |
| TurnEnded | After an end-turn command. |
| TurnStarted | After end-turn advances to the next player; for team/unit detection also evaluated on initial StartTurns. Use CurrentPlayerIs to act during the desired player's turn. |
| RoundStarted | After end-turn advances to the first player of a new round. |
| ZoneCaptured | After movement, attack or ownership-changing command. Conditions still need to check actual ownership. |
| UnitAttacked | After an attack or scenario artillery strike. |
| UnitMoved | After movement, adjacent movement or unit swap. |
| UnitKilled | When a command caused at least one living unit to die. |
| PlayerCombat | After a regular attack or raid; add conditions to restrict the relevant side. |

A trigger is an evaluation event, not proof that the particular unit/zone in a condition changed during that event.

## Conditions

| Condition | Fields and meaning |
| --- | --- |
| AlwaysTrue | Always true. |
| FlagTrue / FlagFalse | `key`: persistent scenario flag present / absent. |
| IntAtLeast | `key`, `intValue`: saved counter ≥ value. |
| IntDifferenceAtLeast | `key`, `otherKey`, `intValue`: first saved counter minus second saved counter ≥ value. Missing counters read as zero. |
| TeamControlsZones | `teamId`, `zones` OR `zoneId`: all fixed zones or the named dynamic hex are controlled by the team. -1 means any non-neutral owner. No selected dynamic zone = false. |
| UnitsDead | `unitIds`: all listed runtime units dead. |
| AnyUnitMatches / NoUnitsMatch | `targets`: at least one / no matching units. |
| UnitCountAtLeast / UnitCountAtMost | `targets`, `intValue`: matching count threshold. |
| UnitCountPercentAtLeast / UnitCountPercentAtMost | `key`, `targets`, `intValue` (0–100): current matching count relative to the baseline saved under key with SetCounterToUnitCount. Counts units, not personnel. False before a baseline is saved. |
| SpawnGroupAliveAtMost | `key` = groupId, `intValue` = maximum surviving units. False until a nonempty tracked group is registered. |
| SpawnGroupEnemyDetected | `key` = groupId, `observerTeamId`, `targetTeamId`, `intValue` = minimum visible survivors (at least 1), optional `targets.unitDataIds`, `onlyDuringObserverTurn`. |
| RoundAtLeast / RoundEquals | `intValue`: current round threshold / exact number. |
| CurrentPlayerIs / CurrentTeamIs | `playerId` or `playerIds`; `teamId` or `teamIds`. |
| PlayerResourcesAtLeast / PlayerResourcesAtMost | `playerId` or `playerIds`, `intValue`: every selected player meets threshold. |
| TeamResourcesAtLeast / TeamResourcesAtMost | `teamId` or `teamIds`, `intValue`: every selected team's resource sum meets threshold. |
| DifficultyIs | `difficultyId`: exact ID defined in difficultyLevels. |
| TerritoryConnection | `teamId`, `startHex`, `endHex`: connected path of non-Disabled territory owned by that team, including endpoints. Does not check unit movement costs or occupancy. |
| UnitsInProximity | `sourceTargets`, `targets`, `radius` (≥1): a pair of distinct living units within radius. |
| EnemyDetected | Legacy player-based condition using `playerId`. Prefer explicit team conditions for new scenarios. |
| EnemyDetectedByTeam | `observerTeamId`, `targetTeamId`, `onlyDuringObserverTurn` (default true). Detects currently visible enemy units. Optional `detectOnDamage: true` additionally reports surviving units damaged by the target team at the beginning of their owner's turn. |
| EnemyUnitsDetected | Team detection filtered by `targets`, optional `patrolIds`, `intValue` minimum visible units; optional `restrictObserverPlayer: true`, `observerPlayerId`. |
| DynamicZoneExists | `zoneId`: a named runtime hex has been selected and not cleared. |

Use `AnyEvent` for continuous condition checks after movement/attack, and `TurnStarted` + `CurrentPlayerIs` for turn-specific logic. Detection normally uses current visibility, not revealed terrain or past sightings.

## Scenario actions

| Action type | Fields and effect |
| --- | --- |
| ShowUnitMessagePopup | `popup.pages`: dialogue with title, body, portrait/image, audio, camera focus. A `zoneId` focuses the selected dynamic hex. |
| ShowRegularPopup / ShowTutorialPopup / ShowNarrationPopup | `popup.pages`: regular, hint or narration window. Tutorial hints may be skipped; avoid putting essential mission progression behind them. |
| HighlightZone | `payload` = highlight group key, `relatedZones` or `zoneId`. |
| ClearHighlightZone | Same highlight key in `payload`; remove that highlight. |
| SetFlag | `payload` = flag key, set true. |
| AddCounter | `payload` = counter key, increments it by one. |
| SetCounterToUnitCount | `payload` = counter key, `targets` = selector, records current matching unit count. |
| SendCommand | `commandId` + escaped JSON `payload` string (see [payload reference](PAYLOADS.md)). |
| EndMission | `payload: "win"` or `"lose"`, optional final popup. |
| SetUnitPatrol | `patrolId`, `targets`, `routeMode`, `patrolBehavior`, `waypoints`, `arrivalRadius`. |
| ClearUnitPatrol | `patrolId`: releases all orders in the group. |
| SelectRandomZone | `zoneId`, `zoneCenter`, `zoneRadius`, optional `excludeZoneCenter`. Select a valid infantry-passable map hex (occupied and enemy-owned hexes may qualify). |
| ClearDynamicZone | `zoneId`: forget the selected position; allows a later selection of the same ID. Clear its highlights first. |

A dynamic zone is a single persistent hex, not an area. A repeated SelectRandomZone cannot overwrite it until cleared. A later action using `zoneId` resolves the current coordinates automatically and is skipped if the zone does not exist. Use either `zoneId` or fixed `relatedZones`, not both. See [dynamic objective recipe](../recipes/random_zone_control.md).

## Popup and camera

```json
{
  "type": "ShowUnitMessagePopup",
  "popup": {
    "pages": [{
      "title": "my_mod.officer",
      "body": "my_mod.briefing",
      "thumbnail": "images/officer.png",
      "audioKey": "my_mod.briefing_voice",
      "focusType": "Hex",
      "focusHex": {"x": 10, "y": -14, "z": 4}
    }]
  }
}
```

`focusType`: `None`, `Hex`, or `Unit`. With Unit, use `focusUnitId` or `focusUnitDataId` (first visible living matching unit, by runtime ID). Hidden/dead unit targets are not revealed by the camera. Images are mod-relative; title/body/audioKey refer to localization entries. A dynamic-zone ID on a unit-message action overrides the page focus to the selected hex.

## Dynamic journal objectives

Define entries inside `graph.mainObjective.conditionalObjectives`:

```json
{
  "textKey": "my_mod.hold_zone",
  "showWhen": [{"type": "FlagTrue", "key": "defense_started"}],
  "hideWhen": [{"type": "FlagTrue", "key": "defense_complete"}]
}
```

All show conditions must be true. A nonempty hide list hides the objective when all its conditions are true. Empty show list means always visible, empty hide list means no hiding condition. These are journal entries only; actual victory is defined separately in winConditionGroups. An objective may reappear if its conditions change, unless a persistent completion flag prevents it.

Use `{counter:evacuated}` in the localized objective text to display the current value of the `evacuated` counter. Missing counters display zero. The journal refreshes as scenario counters change during command processing. This is display text, not a victory condition. See [evacuation mission](../recipes/evacuation_mission.md).

## Unit target selector

| Field | Type | Meaning |
| --- | --- | --- |
| allUnits | bool | Explicitly allow selection of all units, narrowed by any filters. Empty selectors match nothing. |
| aliveOnly | bool | Defaults true. |
| unitIds | int[] | Runtime unit IDs. |
| ownerPlayerIds | int[] | Owner player IDs. |
| teamIds | int[] | Team IDs. |
| nationIds | string[] | Global nation IDs. |
| unitDataIds | string[] | Global unit IDs. |
| unitTypes | string[] | UnitType enum names, e.g. Infantry or Tank. |
| unitTypeIds | int[] | Numeric bit-flag UnitType values; prefer names. |
| hexes / zones | vector[] | Exact occupied coordinates; not radius/area. |

A unit must match every populated filter and any one value within each list. When filtering by runtime `unitIds`, leave `allUnits` false. Setting it to true bypasses the `unitIds` check while other filters still apply. `aliveOnly` alone is not a selector. For all living units, set `allUnits: true`.

## Commands

See [PAYLOADS.md](PAYLOADS.md) for all author-facing command shapes and [recipes](../recipes/) for complete examples. Unit actions (move, attack, support, etc.) are a separate catalog in [UNIT_ACTIONS.md](UNIT_ACTIONS.md).
