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


To offer a choice of three traits, add this property at the scenario root. The last option grants +2 Power when defending against artillery. The player chooses a trait when promoted.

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


Promotion with choice and saving:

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
