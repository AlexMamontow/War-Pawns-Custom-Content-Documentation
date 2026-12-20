# Track casualties and temporary objectives

Use spawn_units with a unique groupId for a specific reinforcement or counterattack. Registration is represented by FlagTrue with key spawn_group_registered:<groupId>. SpawnGroupAliveAtMost counts only surviving original members, not later recruits; choose floor(initial count × allowed survivor fraction). For ten units and 80% destruction, at most two may survive. For existing forces, save their count under a counter key using SetCounterToUnitCount and later compare UnitCountPercentAtMost/AtLeast. The second selector must represent the intended population; this is a count snapshot, not individual identity tracking. Use a group when identity matters.

Journal entry appearing on group registration and disappearing once defeated (place in conditionalObjectives):

```json
{
  "textKey": "my_mod.repel_attack",
  "showWhen": [
    {
      "type": "FlagTrue",
      "key": "spawn_group_registered:counterattack"
    }
  ],
  "hideWhen": [
    {
      "type": "SpawnGroupAliveAtMost",
      "key": "counterattack",
      "intValue": 2
    }
  ]
}
```


Take snapshot of living enemy count:

```json
{
  "type": "SetCounterToUnitCount",
  "payload": "enemy_start_count",
  "targets": {
    "aliveOnly": true,
    "teamIds": [
      1
    ]
  }
}
```


Only 20% of baseline may remain:

```json
{
  "type": "UnitCountPercentAtMost",
  "key": "enemy_start_count",
  "intValue": 20,
  "targets": {
    "aliveOnly": true,
    "teamIds": [
      1
    ]
  }
}
```

## Distinguish removal from combat casualties

A unit removed by `update_units` with `personnel: 0` is counted as dead. If `totalDead` counts all dead members of the same tracked population and `evacuated` counts successful scripted removals, the following condition becomes true at three combat losses. Count each unit only once and increment `evacuated` before removal.

```json
{
  "type": "IntDifferenceAtLeast",
  "key": "totalDead",
  "otherKey": "evacuated",
  "intValue": 3
}
```

See [evacuation mission](evacuation_mission.md) for the complete pattern.
