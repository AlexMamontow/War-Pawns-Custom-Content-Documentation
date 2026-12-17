# Enums and common IDs

Content IDs are **strings**; enum values may support numeric representations, but use names for graph/player fields whenever possible. Case-sensitive content ID matching: copy the exact ID.

## Nations

| nationId | Nation |
| --- | --- |
| nation_germany | Germany |
| nation_ussr | USSR |
| nation_britain | Great Britain |
| nation_usa | USA |

Teams and players use integer IDs. Team 0 and team 1 conventionally are opposing sides. Give allies the same team ID and distinct player IDs. `localPlayerId` picks the human player. `controlType`: `Human`, `AI` (numeric 0, 1). In nested command payloads that use C# enums, use numeric values.

## Officer and formation

Required `officer.rank` in each player: Sergeant (0), Lieutenant (1), Captain (2), Major (3), Colonel (4), General (5). `officer.nameKey` is a localization key; `officer.name` is a literal name; omit both for an automatically selected name. Formation types: Battalion (0), Regiment (1), Division (2). `formation.number` is nonnegative; use `nameKey` or literal `name` if desired.

## AI modes

| aiMode | Behavior |
| --- | --- |
| Regular | Balanced combat, movement and objectives. |
| Passive | Low initiative; may engage when appropriate, but does not conduct normal offensive operations. |
| Reactive | Reacts to hostile activity and prioritizes responding to threats. |
| Defensive | Emphasizes holding and preserving positions. |
| Offensive | Emphasizes pressure, advances and attacks. |

The initial player field and `update_players` accept these named modes. Avoid legacy Simple and EndTurnOnly. Patrol orders can independently constrain an AI unit in any mode.

## Unit types

These are bit flags, **not** old 0-based list indices. Prefer `unitTypes: ["Infantry"]`.

| unitTypeId | UnitType |
| --- | --- |
| 1 | Officer |
| 2 | Infantry |
| 4 | Tank |
| 8 | SpecialInfantry |
| 16 | Vehicle |
| 32 | Artillery |
| 64 | SpecialVehicle |
| 128 | SelfPropelledArtillery |
| 256 | SupportInfantry |

## Patrol and camera modes

- routeMode: Loop, PingPong, Once.
- patrolBehavior: Strict (movement restriction without combat), CombatEnabled (combat/actions allowed under the patrol order).
- focusType: None, Hex, Unit.
- For all other trigger, condition and action enums, refer to [SCENARIO_REFERENCE.md](SCENARIO_REFERENCE.md).
