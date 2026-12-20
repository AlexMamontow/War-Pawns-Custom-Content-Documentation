# War Pawns • Custom scenarios and campaigns

Build a mission in a text editor, test it in War Pawns and share it on Steam Workshop. Both templates use the built-in Ardennes map. You need the game and a text editor. No Unity installation is required.

## Play a sample

1. On GitHub, choose **Code → Download ZIP** and extract the archive.
2. In War Pawns, open **Workshop → Mods → Open folder**.
3. Copy **one complete folder** from [templates](templates/) into the folder that opens. Each mod needs its own `manifest.json` directly inside its folder.
4. Reopen **Workshop → Mods** and check for **Valid**. Then launch the sample from the menu below.

| Copy this folder | Open in War Pawns | What you can try |
| --- | --- | --- |
| [WarPawns_TemplateScenario](templates/WarPawns_TemplateScenario/) | Workshop → Scenarios | Receive reinforcements in round 2 and take a marked position for extra resources. |
| [WarPawns_TemplateCampaign](templates/WarPawns_TemplateCampaign/) | Workshop → Campaigns | Win the first battle to unlock a second mission with a defensive objective. |

[Installation and first test](START_HERE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md)

## Make it yours

| I want to… | Start here |
| --- | --- |
| Change starting resources, units or objectives | [Edit the scenario template](docs/02_creating_your_first_scenario.md) |
| Link missions and carry officer progress forward | [Campaign guide](docs/03_creating_your_first_campaign.md) · [Officer progression](docs/recipes/officer_progression.md) |
| Use my own map | [Map setup](docs/05_using_maps.md) · [Coordinates](docs/reference/COORDINATES.md) |
| Choose units, traits or actions | [How IDs work](docs/06_using_ids.md) · [Units](docs/reference/UNITS.md) · [Traits](docs/reference/TRAITS.md) · [Actions](docs/reference/UNIT_ACTIONS.md) |
| Add patrols, allies, events or reinforcements | [Scenario recipes](docs/recipes/) · [Scripting reference](docs/reference/SCENARIO_REFERENCE.md) |
| Share a mod or update a published item | [Publishing](docs/04_publishing_to_steam_workshop.md) · [Checklist](docs/PUBLISHING_CHECKLIST.md) |

## Updating an existing mod?

Use **v3** for scenarios and **v1** for manifests and campaigns. If your mod uses `trait_air_defense`, switch to `trait_loose_formation`. Armor cooperation keeps its ID. [See the migration steps](docs/MIGRATION_V3.md).

[File formats](docs/MODDING.md) · [Full reference and CSV catalogs](docs/reference/) · [Update history](UPDATE_NOTES.md)
