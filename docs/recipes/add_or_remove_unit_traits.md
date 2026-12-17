# Add or remove unit traits

Use global trait IDs from [TRAITS.md](../reference/TRAITS.md). Traits and effects should be applied to appropriate units. Replace the full list with overrideTraits only if intentional.

Grant allied infantry an action-granting trait:

```json
{
  "type": "SendCommand",
  "commandId": "modify_unit_traits",
  "payload": "{\"targets\":{\"ownerPlayerIds\":[0],\"aliveOnly\":true,\"unitTypes\":[\"Infantry\"]},\"addTraitIds\":[\"trait_encourage_granting_trait\"]}"
}
```


Remove a trait:

```json
{
  "type": "SendCommand",
  "commandId": "modify_unit_traits",
  "payload": "{\"targets\":{\"ownerPlayerIds\":[0],\"aliveOnly\":true,\"unitTypes\":[\"Infantry\"]},\"removeTraitIds\":[\"trait_encourage_granting_trait\"]}"
}
```
