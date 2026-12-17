# Spawn reinforcements

Add a trigger to `graph.mainObjective.triggerActions`. This moves a free US rifle company onto the requested hex at the start of player 0’s turn from round 2 onward (once). Use a unique groupId to track the batch. The free/passable fallback is based on the unit type, not hex ownership. A tracked group is registered only when the full batch spawns. ID is global; it does not depend on the owner nation. Choose coordinates valid for your map.

Trigger:

```json
{
  "id": "allied_reinforcement",
  "trigger": "TurnStarted",
  "conditions": [
    {
      "type": "CurrentPlayerIs",
      "playerId": 0
    },
    {
      "type": "RoundAtLeast",
      "intValue": 2
    }
  ],
  "actions": [
    {
      "type": "SendCommand",
      "commandId": "spawn_units",
      "payload": "{\"groupId\":\"allied_reinforcement\",\"units\":[{\"ownerPlayerId\":0,\"unitDataId\":\"unit_usa_riflemen\",\"position\":{\"x\":0,\"y\":-3,\"z\":3},\"experience\":0,\"personnel\":1,\"resourcesCost\":0}]}"
    }
  ],
  "executeOnce": true
}
```


Check when all members of the batch are dead:

```json
{
  "type": "SpawnGroupAliveAtMost",
  "key": "allied_reinforcement",
  "intValue": 0
}
```
