# Patrols and fixed garrisons

Patrols override AI movement for the matched units. Strict patrols follow the route without normal combat; CombatEnabled patrols can combat/support while remaining constrained by the route. Use Loop or PingPong with at least two waypoints, or Once with at least one waypoint; Once releases the order after arriving at the final waypoint (arrivalRadius permits a nearby endpoint). For a stationary active guard, repeat the same passable coordinate twice in a Loop, with arrivalRadius 0. Use stable group IDs and ensure no other patrol overwrites the same unit. A spawn can assign a patrol immediately using the same fields on the outer SendCommand action.

Stationary guard (add in onStartActions; assumes a rifleman at that coordinate):

```json
{
  "type": "SetUnitPatrol",
  "patrolId": "gate_guard",
  "targets": {
    "ownerPlayerIds": [
      1
    ],
    "unitDataIds": [
      "unit_ger_riflemen"
    ],
    "hexes": [
      {
        "x": 9,
        "y": -13,
        "z": 4
      }
    ]
  },
  "routeMode": "Loop",
  "patrolBehavior": "CombatEnabled",
  "arrivalRadius": 0,
  "waypoints": [
    {
      "x": 9,
      "y": -13,
      "z": 4
    },
    {
      "x": 9,
      "y": -13,
      "z": 4
    }
  ]
}
```


Release it:

```json
{
  "type": "ClearUnitPatrol",
  "patrolId": "gate_guard"
}
```


Spawn a patrolling scout directly:

```json
{
  "type": "SendCommand",
  "commandId": "spawn_units",
  "payload": "{\"groupId\":\"scout\",\"units\":[{\"ownerPlayerId\":1,\"unitDataId\":\"unit_ger_riflemen\",\"position\":{\"x\":9,\"y\":-13,\"z\":4},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}",
  "patrolId": "scout_route",
  "routeMode": "PingPong",
  "patrolBehavior": "CombatEnabled",
  "arrivalRadius": 0,
  "waypoints": [
    {
      "x": 9,
      "y": -13,
      "z": 4
    },
    {
      "x": 10,
      "y": -14,
      "z": 4
    }
  ]
}
```
