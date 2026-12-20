# Run your first scenario

## 1. Install the sample

Extract the repository ZIP. In War Pawns, choose **Workshop → Mods → Open folder**. Copy [WarPawns_TemplateScenario](templates/WarPawns_TemplateScenario/) from the extracted `templates` directory into that folder. Keep the images and localization files with the scenario.

On Windows, you should see a path like this.

```text
Documents/War Pawns/Mods/WarPawns_TemplateScenario/manifest.json
```

If there is another folder between `WarPawns_TemplateScenario` and `manifest.json`, move the inner mod folder up one level. [Campaign installation](docs/01_installing_a_template.md)

## 2. Play on Normal

Reopen **Workshop → Mods**, select **Template Standalone Scenario** and check the validation messages. If it is **Valid**, open **Workshop → Scenarios**, select the template and press **Play**. Choose **Normal** in the Scenario Room.

- You start with 15 resources. Keep your officer alive.
- A rifle company joins you at the start of round 2.
- Moving into the marked enemy position earns 3 resources once. The bonus is optional.
- Destroy all enemy units to win.

## 3. Change one number

Exit the mission. In the installed copy, open `scenarios/template_scenario.scenario` in a text editor. Find `playerId` 0 in `players` and change its `startingResources` from 15 to 30. Save the file, reopen **Workshop → Mods**, then start a **new** game on **Normal**.

You should now start with 30 resources. Easy sets your resources to 25 through a difficulty override, so it is a poor test for this edit.

[Create your own scenario](docs/02_creating_your_first_scenario.md) · [Fix a problem](docs/TROUBLESHOOTING.md)
