# Damage or heal units in a zone

Use selector mode with a nested patch. These are changes to the personnel fraction, not absolute soldier counts.

Damage enemies in the selected hex by 25 percentage points:

```json
{
  "type": "SendCommand",
  "commandId": "update_units",
  "payload": "{\"targets\":{\"aliveOnly\":true,\"teamIds\":[1],\"zones\":[{\"x\":10,\"y\":-14,\"z\":4}]},\"patch\":{\"personnelDelta\":-0.25}}"
}
```


Heal allies by 25 percentage points:

```json
{
  "type": "SendCommand",
  "commandId": "update_units",
  "payload": "{\"targets\":{\"aliveOnly\":true,\"teamIds\":[0],\"zones\":[{\"x\":-1,\"y\":-2,\"z\":3}]},\"patch\":{\"personnelDelta\":0.25}}"
}
```


Set selected unit personnel to zero:

```json
{
  "type": "SendCommand",
  "commandId": "update_units",
  "payload": "{\"targets\":{\"unitIds\":[10,11]},\"patch\":{\"personnel\":0}}"
}
```
