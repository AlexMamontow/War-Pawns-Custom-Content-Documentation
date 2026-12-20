# Scenario recipes

Copy examples into the corresponding action, trigger, condition or root section of a v3 scenario. Add placeholder localization keys to your localization file. Adjust coordinates, player IDs and content IDs for your own map and scenario.

- [Win when enemies are destroyed](win_when_enemies_destroyed.md)
- [Spawn reinforcements](spawn_reinforcements.md)
- [Popup on entering a zone](trigger_popup_when_unit_enters_zone.md)
- [Give or take resources](give_or_take_resources.md)
- [Damage or heal units](damage_or_heal_units_in_zone.md)
- [Add/remove traits](add_or_remove_unit_traits.md)
- [Patrols and stationary garrisons](patrols.md)
- [Allied AI and 2 vs 2 scenarios](team_scenarios.md)
- [AI modes and difficulties](ai_and_difficulty.md)
- [Enemy detection and clearances](enemy_detection.md)
- [Tracked spawn groups and casualty counters](tracked_groups_and_counters.md)
- [Evacuation mission](evacuation_mission.md)
- [Random zone control and supply-drop effect](random_zone_control.md)
- [Rescue and transfer units](transfer_units.md)
- [Officer progression](officer_progression.md)
- [Campaign unlocks](unlock_next_campaign_mission.md)
- [Temporary mission completion](temporary_mission_completion_for_testing.md)

## Where does an example go?

- A trigger with `conditions` and `actions` goes in `graph.mainObjective.triggerActions` for mission-wide events. A step-specific branch goes in that step’s `branches`.
- An action such as `SendCommand` goes inside an actions array. A condition such as `RoundAtLeast` goes inside a conditions array.
- For a root property such as `difficultyLevels`, replace the existing property. Do not add a second key with the same name.
- Use unique IDs for new triggers. When copying a recipe into the sample, check whether the sample already rewards the same event.

For commands that take JSON, `payload` is a string. For example, the data `{"playerId":0,"amount":5}` becomes `"payload": "{\"playerId\":0,\"amount\":5}"` inside a `give_resources` action. [Complete example](give_or_take_resources.md)

Full reference: [Scenario scripting](../reference/SCENARIO_REFERENCE.md), [Payloads](../reference/PAYLOADS.md), [IDs](../06_using_ids.md).
