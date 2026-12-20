# Officer rank and progression

Each player must define officer.rank. You may supply nameKey or name, formation metadata and an explicit officerUnitDataId in the unit pool. The playerOfficerUnitId identifies the local officer. For a linked campaign, loadProgress can load previously saved officer traits and XP from the campaign scope; inheritRank and inheritName are independent optional flags. For standalone scenarios the progress scope is the scenario. Keep IDs stable. To define selectable promotions use officerPromotionTraitsOverride per player. If no saved data is present, fallbackExperience/fallbackTraitIds are used; if the fixed fallback list is empty, optional randomFallbackTraitIdsPool plus min/max selects a random fallback instead. Use modify_unit_traits for scripted bonuses, not rank UI. The following examples are independent.

Root progression block:

```json
{
  "playerOfficerProgression": {
    "loadProgress": true,
    "inheritRank": true,
    "inheritName": true,
    "fallbackExperience": 0,
    "fallbackTraitIds": [
      "trait_offensive_doctrine"
    ],
    "randomFallbackTraitIdsPool": [],
    "randomFallbackTraitsMinCount": 0,
    "randomFallbackTraitsMaxCount": 0
  }
}
```


To offer a choice of three traits, add this property at the scenario root. The player chooses one trait per rank gained.

```json
{
  "officerPromotionTraitsOverride": [
    {
      "playerId": 0,
      "availableTraitIds": [
        "trait_offensive_doctrine",
        "trait_shooting_instructor",
        "trait_loose_formation"
      ]
    }
  ]
}
```


## Promotion with trait selection

`promote_player_officer` supports both single-rank and multi-rank promotions in one command. The number of selections is the target rank minus the officer's current rank. Existing traits are preserved; already owned and newly selected traits cannot be selected again. The player's available promotion pool (including any scenario override) is used. Ensure it contains enough distinct unowned traits for every rank gained; otherwise the promotion is cancelled.

Queued narrative popups finish before the promotion UI opens. Place narrative actions before the promotion action to introduce the mission first. The final rank and selected traits are applied together after all selections. An equal or lower target rank does not grant a trait. For rank changes without selection use `set_officer_rank`; for scripted trait rewards use `modify_unit_traits`.

Single-rank promotion (omit `targetRank` to advance one rank):

```json
{"type":"SendCommand","commandId":"promote_player_officer","payload":"{\"unitId\":0,\"save\":true}"}
```

Multi-rank promotion from Sergeant (0) to Captain (2): the player selects a Lieutenant trait and then a Captain trait. Set the player's initial `officer.rank` to 0 for this example.

```json
{"type":"SendCommand","commandId":"promote_player_officer","payload":"{\"unitId\":0,\"targetRank\":2,\"save\":true}"}
```

Explicit target rank example (from Captain to Major this grants one trait; from Lieutenant to Major it grants two):

```json
{
  "type": "SendCommand",
  "commandId": "promote_player_officer",
  "payload": "{\"unitId\":0,\"targetRank\":3,\"save\":true}"
}
```


Demotion one rank and remove the last trait:

```json
{
  "type": "SendCommand",
  "commandId": "demote_officer",
  "payload": "{\"playerId\":0,\"removeTrait\":true}"
}
```


Change rank without selection:

```json
{
  "type": "SendCommand",
  "commandId": "set_officer_rank",
  "payload": "{\"playerId\":0,\"targetRank\":2}"
}
```
