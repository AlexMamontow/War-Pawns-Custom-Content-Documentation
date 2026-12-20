# Turn the sample into your own scenario

[Play the sample first](../START_HERE.md). This walkthrough uses the standalone template. For linked missions, use the [campaign guide](03_creating_your_first_campaign.md).

## 1. Give your copy a unique identity

Copy the original `WarPawns_TemplateScenario` folder into your local Mods folder as `RiverWatch`. Before reopening the game, use **Replace in files** on this copy only. Include `.json` and `.scenario` files.

| Find | Replace with |
| --- | --- |
| `template_standalone_scenario_mod` | `river_watch_mod` |
| `template_standalone.` | `river_watch.` |

The first replacement updates the mod ID, scenario ID and manifest text keys. The second gives your mission text its own keys. Check that `scenarioId` is now `river_watch_mod.scenario_01` in both the manifest and the scenario. Keep `entry` unchanged unless you rename the scenario file. Set your author name and leave `workshopId` empty for a new item.

## 2. Change what players see

In `localization/en.json`, edit the existing `path` values. Keep the keys matched to the files that use them.

| Key after renaming | Example text |
| --- | --- |
| `river_watch_mod.title` | River Watch |
| `river_watch_mod.description` | A short battle on the Ardennes map. |
| `river_watch.scenario.title` | River Watch |

Check **Workshop → Mods**, then start the mission from **Workshop → Scenarios**.

## 3. Add a starting unit

In `scenarios/template_scenario.scenario`, find `initialUnits`. Keep both officers in their original order. Put a comma after the second officer’s closing brace and append this object before the closing `]`.

```json
{
  "ownerPlayerId": 0,
  "unitDataId": "unit_usa_engineers",
  "position": { "x": 0, "y": -3, "z": 3 },
  "personnel": 1.0,
  "experience": 0
}
```

This places engineers on your second deployment hex. Move them off it before round 2 if you want the rifle company to arrive there. Adding a starting unit does not unlock recruitment. To recruit engineers too, add `"unit_usa_engineers"` to player 0’s `availableUnitDataIds` in `initialRecruitableUnitsOverride`.

To start the engineers at veterancy level 1, change `experience` to `10`. Levels 2 and 3 start at 25 and 45 XP respectively. The game applies the unit-specific bonuses automatically. See [experience and veterancy](MODDING.md#experience-and-veterancy).

## 4. Find the rule you want to change

| In the scenario file | What it controls |
| --- | --- |
| `players` | Starting resources, teams, officers and deployment areas |
| `difficultyLevels[].initialActions` | Changes applied when a difficulty is selected |
| `graph.steps[].branches` | The one-time reward for entering the marked zone |
| `graph.mainObjective.triggerActions` | The round 2 reinforcement |
| `graph.mainObjective.winConditionGroups` | What actually wins the mission |
| `graph.mainObjective.playerObjectivesText` | What players read in the journal |

Changing journal text alone leaves the victory rules unchanged. When changing a rule, update the corresponding briefing and journal text too. Test each change in a new game.

[Choose a map](05_using_maps.md) · [Find a unit ID](reference/UNITS.md) · [Add an event](recipes/) · [Troubleshooting](TROUBLESHOOTING.md)
