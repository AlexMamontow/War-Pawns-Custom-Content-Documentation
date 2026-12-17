# Rescue an isolated allied unit

Define a separate allied AI player (e.g. player 2, team 0, distinct from player 0). Place their supply truck on the map. Give it a stationary patrol using CombatEnabled if it should stay put. When player 0 approaches within one hex, use a pure owner transfer. Clear the old patrol first, transfer the existing unit (not a copy), and announce the rescue only once. The player pool controls hiring, not possession of scenario units.

A proximity-based rescue trigger:

```json
{
  "id": "rescue_truck",
  "trigger": "UnitMoved",
  "conditions": [
    {
      "type": "UnitsInProximity",
      "sourceTargets": {
        "ownerPlayerIds": [
          0
        ],
        "aliveOnly": true
      },
      "targets": {
        "ownerPlayerIds": [
          2
        ],
        "unitDataIds": [
          "unit_usa_supply_truck_heavy"
        ],
        "aliveOnly": true
      },
      "radius": 1
    }
  ],
  "actions": [
    {
      "type": "ClearUnitPatrol",
      "patrolId": "isolated_truck"
    },
    {
      "type": "SendCommand",
      "commandId": "update_units",
      "payload": "{\"targets\":{\"ownerPlayerIds\":[2],\"unitDataIds\":[\"unit_usa_supply_truck_heavy\"],\"aliveOnly\":true},\"patch\":{\"ownerPlayerId\":0}}"
    },
    {
      "type": "ShowUnitMessagePopup",
      "popup": {
        "pages": [
          {
            "title": "my_mod.officer",
            "body": "my_mod.truck_rescued"
          }
        ]
      }
    },
    {
      "type": "SetFlag",
      "payload": "truck_rescued"
    }
  ],
  "executeOnce": true
}
```
