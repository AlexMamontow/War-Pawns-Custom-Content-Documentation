# Evacuation mission

This example escorts four allied AI units to a single exit. It demonstrates scripted waves, strict routes, casualty accounting and difficulty-specific objectives. It is a set of scenario fragments, not a complete playable scenario.

## Setup

Use player 0 as the human, player 1 as an allied AI on the same team, and an opposing AI on another team. Reserve player 1 exclusively for the evacuation units; disable its regular recruitment. Define difficulty IDs `normal` and `easy` (see [AI and difficulty](ai_and_difficulty.md)). Replace all sample cube coordinates with passable hexes on your map. The exit must be a single reachable hex, not a radius. Keep it free of stationary units.

## 1. Spawn two waves

Add these triggers to `graph.mainObjective.triggerActions`. Each unit has its own tracked group and strict route so that each death can be counted individually. The waves arrive on the allied player's turns in rounds 2 and 4.

```json
[
  {
    "id": "wave_1",
    "trigger": "TurnStarted",
    "executeOnce": true,
    "conditions": [
      {
        "type": "RoundEquals",
        "intValue": 2
      },
      {
        "type": "CurrentPlayerIs",
        "playerId": 1
      }
    ],
    "actions": [
      {
        "type": "SendCommand",
        "commandId": "spawn_units",
        "payload": "{\"groupId\":\"evac_1\",\"units\":[{\"ownerPlayerId\":1,\"unitDataId\":\"unit_ger_riflemen\",\"position\":{\"x\":0,\"y\":-1,\"z\":1},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}",
        "patrolId": "route_1",
        "routeMode": "Once",
        "patrolBehavior": "Strict",
        "arrivalRadius": 0,
        "waypoints": [
          {
            "x": 4,
            "y": -4,
            "z": 0
          }
        ]
      },
      {
        "type": "SendCommand",
        "commandId": "spawn_units",
        "payload": "{\"groupId\":\"evac_2\",\"units\":[{\"ownerPlayerId\":1,\"unitDataId\":\"unit_ger_riflemen\",\"position\":{\"x\":1,\"y\":-2,\"z\":1},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}",
        "patrolId": "route_2",
        "routeMode": "Once",
        "patrolBehavior": "Strict",
        "arrivalRadius": 0,
        "waypoints": [
          {
            "x": 4,
            "y": -4,
            "z": 0
          }
        ]
      }
    ]
  },
  {
    "id": "wave_2",
    "trigger": "TurnStarted",
    "executeOnce": true,
    "conditions": [
      {
        "type": "RoundEquals",
        "intValue": 4
      },
      {
        "type": "CurrentPlayerIs",
        "playerId": 1
      }
    ],
    "actions": [
      {
        "type": "SendCommand",
        "commandId": "spawn_units",
        "payload": "{\"groupId\":\"evac_3\",\"units\":[{\"ownerPlayerId\":1,\"unitDataId\":\"unit_ger_riflemen\",\"position\":{\"x\":0,\"y\":-2,\"z\":2},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}",
        "patrolId": "route_3",
        "routeMode": "Once",
        "patrolBehavior": "Strict",
        "arrivalRadius": 0,
        "waypoints": [
          {
            "x": 4,
            "y": -4,
            "z": 0
          }
        ]
      },
      {
        "type": "SendCommand",
        "commandId": "spawn_units",
        "payload": "{\"groupId\":\"evac_4\",\"units\":[{\"ownerPlayerId\":1,\"unitDataId\":\"unit_ger_riflemen\",\"position\":{\"x\":1,\"y\":-3,\"z\":2},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}",
        "patrolId": "route_4",
        "routeMode": "Once",
        "patrolBehavior": "Strict",
        "arrivalRadius": 0,
        "waypoints": [
          {
            "x": 4,
            "y": -4,
            "z": 0
          }
        ]
      }
    ]
  }
]
```

## 2. Remove units arriving at the exit

Add this repeating trigger to the same array. A single occupied hex ensures only one living allied unit is selected. Increment the evacuation counter before removal. Do not spawn units directly on the exit.

```json
{
  "id": "evacuate_ally",
  "trigger": "UnitMoved",
  "executeOnce": false,
  "conditions": [
    {
      "type": "AnyUnitMatches",
      "targets": {
        "ownerPlayerIds": [
          1
        ],
        "aliveOnly": true,
        "zones": [
          {
            "x": 4,
            "y": -4,
            "z": 0
          }
        ]
      }
    }
  ],
  "actions": [
    {
      "type": "AddCounter",
      "payload": "evacuated"
    },
    {
      "type": "SendCommand",
      "commandId": "update_units",
      "payload": "{\"targets\":{\"ownerPlayerIds\":[1],\"aliveOnly\":true,\"zones\":[{\"x\":4,\"y\":-4,\"z\":0}]},\"patch\":{\"personnel\":0}}"
    }
  ]
}
```

## 3. Count all deaths

Add these four one-time triggers. Unregistered groups do not satisfy `SpawnGroupAliveAtMost`. Both combat deaths and scripted removals contribute to `totalDead`; subtracting `evacuated` yields combat losses. Keep the evacuation trigger before the death checks. Do not reuse group IDs.

```json
[
  {
    "id": "dead_1",
    "trigger": "AnyEvent",
    "executeOnce": true,
    "conditions": [
      {
        "type": "SpawnGroupAliveAtMost",
        "key": "evac_1",
        "intValue": 0
      }
    ],
    "actions": [
      {
        "type": "AddCounter",
        "payload": "totalDead"
      }
    ]
  },
  {
    "id": "dead_2",
    "trigger": "AnyEvent",
    "executeOnce": true,
    "conditions": [
      {
        "type": "SpawnGroupAliveAtMost",
        "key": "evac_2",
        "intValue": 0
      }
    ],
    "actions": [
      {
        "type": "AddCounter",
        "payload": "totalDead"
      }
    ]
  },
  {
    "id": "dead_3",
    "trigger": "AnyEvent",
    "executeOnce": true,
    "conditions": [
      {
        "type": "SpawnGroupAliveAtMost",
        "key": "evac_3",
        "intValue": 0
      }
    ],
    "actions": [
      {
        "type": "AddCounter",
        "payload": "totalDead"
      }
    ]
  },
  {
    "id": "dead_4",
    "trigger": "AnyEvent",
    "executeOnce": true,
    "conditions": [
      {
        "type": "SpawnGroupAliveAtMost",
        "key": "evac_4",
        "intValue": 0
      }
    ],
    "actions": [
      {
        "type": "AddCounter",
        "payload": "totalDead"
      }
    ]
  }
]
```

## 4. Set victory and defeat conditions

Place the following arrays in `graph.mainObjective.winConditionGroups` and `graph.mainObjective.loseConditionGroups`, respectively. Normal requires three survivors to evacuate; Easy requires two. Conditions inside a group are ANDed; separate groups are alternatives.

```json
[
  {
    "conditions": [
      {
        "type": "IntAtLeast",
        "key": "evacuated",
        "intValue": 3
      },
      {
        "type": "DifficultyIs",
        "difficultyId": "normal"
      }
    ]
  },
  {
    "conditions": [
      {
        "type": "IntAtLeast",
        "key": "evacuated",
        "intValue": 2
      },
      {
        "type": "DifficultyIs",
        "difficultyId": "easy"
      }
    ]
  }
]
```

```json
[
  {
    "conditions": [
      {
        "type": "IntDifferenceAtLeast",
        "key": "totalDead",
        "otherKey": "evacuated",
        "intValue": 2
      },
      {
        "type": "DifficultyIs",
        "difficultyId": "normal"
      }
    ]
  },
  {
    "conditions": [
      {
        "type": "IntDifferenceAtLeast",
        "key": "totalDead",
        "otherKey": "evacuated",
        "intValue": 3
      },
      {
        "type": "DifficultyIs",
        "difficultyId": "easy"
      }
    ]
  }
]
```

## 5. Display progress

Place these entries in `graph.mainObjective.conditionalObjectives`.

```json
[
  {
    "textKey": "my_mod.evac_normal",
    "showWhen": [
      {
        "type": "DifficultyIs",
        "difficultyId": "normal"
      }
    ],
    "hideWhen": []
  },
  {
    "textKey": "my_mod.evac_easy",
    "showWhen": [
      {
        "type": "DifficultyIs",
        "difficultyId": "easy"
      }
    ],
    "hideWhen": []
  }
]
```

Add localized text keys `my_mod.evac_normal` and `my_mod.evac_easy` with values `Evacuate allied units ({counter:evacuated}/3)` and `Evacuate allied units ({counter:evacuated}/2)`. Add translations for every supported language in your mod.

## Testing

Check both difficulties, a blocked exit, combat deaths before and after evacuation, and save/load during the mission. Ensure all four groups actually spawn; a failed tracked spawn is not a death and can make the objective unreachable. For a final officer withdrawal, set a completion flag once the required count is reached and combine that flag with an `AnyUnitMatches` condition selecting the living officer at the exit. Keep journal text separate from victory logic.
