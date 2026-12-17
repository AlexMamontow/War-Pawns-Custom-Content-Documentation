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
- [Random zone control and supply-drop effect](random_zone_control.md)
- [Rescue and transfer units](transfer_units.md)
- [Officer progression](officer_progression.md)
- [Campaign unlocks](unlock_next_campaign_mission.md)
- [Temporary mission completion](temporary_mission_completion_for_testing.md)

JSON inside a payload string must be escaped: `"payload": "{\"amount\":5}"`.

Full reference: [Scenario scripting](../reference/SCENARIO_REFERENCE.md), [Payloads](../reference/PAYLOADS.md), [IDs](../06_using_ids.md).
