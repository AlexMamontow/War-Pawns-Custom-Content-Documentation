# Creating your first campaign

Start from `templates/WarPawns_TemplateCampaign`.

A campaign mod has one `manifest.json`, one `.campaign` file, and one or more `.scenario` files.

## 1. Copy the campaign template

Copy:

```text
templates/WarPawns_TemplateCampaign
```

to:

```text
Documents/War Pawns/Mods/MyFirstCampaign
```

Before opening your copy in the game, make two literal replacements in the copied folder.

1. In all `.json`, `.campaign` and `.scenario` files, replace `template_campaign_mod` with `my_campaign_mod`. This covers the campaign ID, both mission IDs and the unlock requirement.
2. In `localization/en.json`, the `.campaign` file and both `.scenario` files, replace `template_campaign.` with `my_campaign.` to rename the text keys. **Skip the manifest for this step** so its file path stays intact.

Set your author name, edit the visible titles in `localization/en.json` and leave `workshopId` empty for a new item.

## 2. Understand the files

```text
MyFirstCampaign/
  manifest.json
  campaigns/template_campaign.campaign
  scenarios/mission_01.scenario
  scenarios/mission_02.scenario
  localization/en.json
```

`manifest.json` tells the game this is a campaign mod.

`template_campaign.campaign` lists the campaign missions and unlock rules.

Each `.scenario` file is a playable mission.

## 3. Campaign manifest

For a campaign, `manifest.json` must use:

```json
"contentType": "Campaign",
"entry": "campaigns/template_campaign.campaign"
```

The `campaignId` in the manifest should match the `campaignId` in the `.campaign` file.

## 4. Campaign file

A minimal campaign has a list of scenarios:

```json
"scenarios": [
  {
    "scenarioId": "my_campaign_mod.mission_01",
    "path": "scenarios/mission_01.scenario"
  },
  {
    "scenarioId": "my_campaign_mod.mission_02",
    "path": "scenarios/mission_02.scenario",
    "requiredScenarioIds": ["my_campaign_mod.mission_01"]
  }
]
```

This means:

- mission 1 is available immediately
- mission 2 unlocks after mission 1 is completed

## 5. Mission scenario IDs must match

If the campaign file says:

```json
"scenarioId": "my_campaign_mod.mission_01"
```

then `scenarios/mission_01.scenario` must also contain:

```json
"scenarioId": "my_campaign_mod.mission_01"
```

If these do not match, the campaign can become invalid or the mission will not launch.

## 6. Testing campaign unlocks

Check **Workshop → Mods**, then open **Workshop → Campaigns**. With a fresh campaign ID, only the first mission should be available. Win it and check that the second mission unlocks.

For testing, you can temporarily make mission 1 complete immediately or after round 1.

Use this recipe:

[recipes/temporary_mission_completion_for_testing.md](recipes/temporary_mission_completion_for_testing.md)

Remove the temporary win condition before publishing.

## 7. Mission progression and difficulties

Each scenario uses formatVersion 3, while campaign/manifest use 1. A mission must end with `EndMission` and payload `win` to unlock the next mission. Use [officer progression](recipes/officer_progression.md) for shared officer advancement and [difficulty levels](recipes/ai_and_difficulty.md) for selectable mission variants.
