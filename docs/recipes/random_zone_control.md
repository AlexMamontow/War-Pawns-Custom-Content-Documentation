# Random control point with supply-drop playback

This example creates a temporary supply point near the local HQ, plays the built-in supply-drop audiovisual effect, and rewards control at the next round. It is not necessary to keep a unit physically on the hex; ownership is sufficient. The random selection, highlight, effect, dialogue, reward and cleanup are independent actions. It picks an infantry-passable hex within radius and may choose an occupied/enemy-owned position. The point exists until ClearDynamicZone. If no eligible hex exists, zone-dependent actions skip; only pay if DynamicZoneExists and TeamControlsZones.

Place these three triggers in the indicated order in mainObjective.triggerActions. The successful reward trigger comes before cleanup; cleanup always runs at round 4 if a zone exists, so the next event cannot pay again. For another drop, duplicate the arrival/reward/cleanup triplet with new trigger IDs and later round numbers; the same zone ID may be reused after clearing. For recurring rounds, use separate scheduled triggers to avoid an unconditional per-command repeat.

Round 3: select and announce the point:

```json
{
  "id": "drop_round3",
  "trigger": "RoundStarted",
  "conditions": [
    {
      "type": "RoundEquals",
      "intValue": 3
    }
  ],
  "actions": [
    {
      "type": "SelectRandomZone",
      "zoneId": "supply",
      "zoneCenter": {
        "x": -1,
        "y": -2,
        "z": 3
      },
      "zoneRadius": 3,
      "excludeZoneCenter": true
    },
    {
      "type": "HighlightZone",
      "payload": "supply_marker",
      "zoneId": "supply"
    },
    {
      "type": "SendCommand",
      "commandId": "play_scenario_effect",
      "payload": "{\"playbackId\":\"supply_drop\"}",
      "zoneId": "supply"
    },
    {
      "type": "ShowUnitMessagePopup",
      "zoneId": "supply",
      "popup": {
        "pages": [
          {
            "title": "my_mod.officer",
            "body": "my_mod.drop_arrived"
          }
        ]
      }
    }
  ],
  "executeOnce": true
}
```


Round 4: pay and announce only on success:

```json
{
  "id": "drop_reward_round4",
  "trigger": "RoundStarted",
  "conditions": [
    {
      "type": "RoundEquals",
      "intValue": 4
    },
    {
      "type": "DynamicZoneExists",
      "zoneId": "supply"
    },
    {
      "type": "TeamControlsZones",
      "teamId": 0,
      "zoneId": "supply"
    }
  ],
  "actions": [
    {
      "type": "SendCommand",
      "commandId": "give_resources",
      "payload": "{\"playerId\":0,\"amount\":10,\"clampToZero\":true}"
    },
    {
      "type": "ShowUnitMessagePopup",
      "popup": {
        "pages": [
          {
            "title": "my_mod.officer",
            "body": "my_mod.drop_collected"
          }
        ]
      }
    }
  ],
  "executeOnce": true
}
```


Round 4: always clear after the reward check:

```json
{
  "id": "drop_cleanup_round4",
  "trigger": "RoundStarted",
  "conditions": [
    {
      "type": "RoundEquals",
      "intValue": 4
    },
    {
      "type": "DynamicZoneExists",
      "zoneId": "supply"
    }
  ],
  "actions": [
    {
      "type": "ClearHighlightZone",
      "payload": "supply_marker",
      "zoneId": "supply"
    },
    {
      "type": "ClearDynamicZone",
      "zoneId": "supply"
    }
  ],
  "executeOnce": true
}
```


Temporary journal entry:

```json
{
  "textKey": "my_mod.secure_supplies",
  "showWhen": [
    {
      "type": "DynamicZoneExists",
      "zoneId": "supply"
    }
  ],
  "hideWhen": []
}
```
