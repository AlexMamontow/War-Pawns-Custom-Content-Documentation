# Configure AI and difficulty levels

In each player definition, choose the initial aiMode (see [ENUMS.md](../reference/ENUMS.md)). To change mode during a mission use update_players. Put difficultyLevels and defaultDifficultyId on the scenario root, not in rules. IDs are authored by you; examples are easy and normal. Each level runs its own initialActions before the graph starts. Difficulty options can override turn time in seconds; -1 means unlimited. Use DifficultyIs to restrict triggers, conditions and journal entries. Preserve a normal/base setup and modify only the difficulty-specific differences.

Root fields:

```json
{
  "defaultDifficultyId": "normal",
  "difficultyLevels": [
    {
      "id": "easy",
      "nameKey": "my_mod.easy",
      "overrideTurnTimeLimit": true,
      "turnTimeLimitSecondsOverride": -1,
      "initialActions": [
        {
          "type": "SendCommand",
          "commandId": "update_players",
          "payload": "{\"players\":[{\"playerId\":0,\"hasResources\":true,\"resources\":25}]}"
        }
      ]
    },
    {
      "id": "normal",
      "nameKey": "my_mod.normal",
      "initialActions": []
    }
  ]
}
```


Switch the enemy to Offensive after a flag is set, on its own turn:

```json
{
  "id": "enemy_attack",
  "trigger": "TurnStarted",
  "conditions": [
    {
      "type": "CurrentPlayerIs",
      "playerId": 1
    },
    {
      "type": "FlagTrue",
      "key": "alarm"
    }
  ],
  "actions": [
    {
      "type": "SendCommand",
      "commandId": "update_players",
      "payload": "{\"players\":[{\"playerId\":1,\"aiMode\":\"Offensive\"}]}"
    }
  ],
  "executeOnce": true
}
```


Condition to limit an alternate trigger to easy:

```json
{
  "type": "DifficultyIs",
  "difficultyId": "easy"
}
```
