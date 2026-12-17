# Give or take resources

Add either action to a trigger’s actions. A negative amount takes resources. Use clampToZero to prevent negative resources.

Give player 0 three resources:

```json
{
  "type": "SendCommand",
  "commandId": "give_resources",
  "payload": "{\"playerId\":0,\"amount\":3,\"clampToZero\":true}"
}
```


Take two resources:

```json
{
  "type": "SendCommand",
  "commandId": "give_resources",
  "payload": "{\"playerId\":0,\"amount\":-2,\"clampToZero\":true}"
}
```
