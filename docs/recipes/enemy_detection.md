# Detection, alarms and clearance

Use EnemyDetectedByTeam for current enemy visibility, or EnemyUnitsDetected when only particular units/patrols matter. onlyDuringObserverTurn defaults true; set false to detect on any turn. A surviving unit damaged by the target team can also report contact at the beginning of its owner’s turn with detectOnDamage, supported by EnemyDetectedByTeam. For this case use TurnStarted. A trigger may run after more than one type of command; use executeOnce to avoid repeating the alarm. The clearance objective checks both territorial ownership and enemy presence.

Alert the enemy once they detect the player or report damage:

```json
{
  "id": "alarm",
  "trigger": "TurnStarted",
  "conditions": [
    {
      "type": "EnemyDetectedByTeam",
      "observerTeamId": 1,
      "targetTeamId": 0,
      "onlyDuringObserverTurn": true,
      "detectOnDamage": true
    }
  ],
  "actions": [
    {
      "type": "SetFlag",
      "payload": "alarm"
    },
    {
      "type": "SendCommand",
      "commandId": "update_players",
      "payload": "{\"players\":[{\"playerId\":1,\"aiMode\":\"Defensive\"}]}"
    }
  ],
  "executeOnce": true
}
```


Detect a visible enemy tank:

```json
{
  "type": "EnemyUnitsDetected",
  "observerTeamId": 0,
  "targetTeamId": 1,
  "onlyDuringObserverTurn": true,
  "targets": {
    "unitDataIds": [
      "unit_ger_panzer_4"
    ]
  },
  "intValue": 1
}
```


Secure a hex and exclude enemy units from a defined area (all conditions in one win group):

```json
{
  "conditions": [
    {
      "type": "TeamControlsZones",
      "teamId": 0,
      "zones": [
        {
          "x": 10,
          "y": -14,
          "z": 4
        }
      ]
    },
    {
      "type": "NoUnitsMatch",
      "targets": {
        "teamIds": [
          1
        ],
        "aliveOnly": true,
        "zones": [
          {
            "x": 10,
            "y": -14,
            "z": 4
          },
          {
            "x": 9,
            "y": -13,
            "z": 4
          }
        ]
      }
    }
  ]
}
```

For a territory connection trigger, use this condition. It checks a continuous chain of controlled non-Disabled hexes, not the presence of an occupying unit.

```json
{
  "type": "TerritoryConnection",
  "teamId": 0,
  "startHex": {
    "x": -1,
    "y": -2,
    "z": 3
  },
  "endHex": {
    "x": 10,
    "y": -14,
    "z": 4
  }
}
```
