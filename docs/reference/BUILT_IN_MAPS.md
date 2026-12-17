# Built-in map IDs

Use `"map": {"id": "afccd13f3a754d49aa010c63dc297084"}` (Ardennes). The following maps are registered in the current default map catalog.

| Map | map.id | Camouflage | Tiles |
| --- | --- | --- | --- |
| Forests | 283a9afb960a45e1aa2d3eccf4d313d3 | Regular | 256 |
| Stoneville | 58893908bca24292aab1d45de9d1325b | Winter | 256 |
| Desert | 4879ffb5e6084ca69de42748774ce7b7 | Desert | 256 |
| Cherbourg | 816212df57be4ff3ba1c8b301392bfeb | Regular | 256 |
| Ardennes | afccd13f3a754d49aa010c63dc297084 | Regular | 256 |

Campaign and survival map assets outside the default list are not guaranteed to resolve by their embedded map IDs. The current loader also tries Unity Resources keys; the supplied map assets can be referenced by the resource keys below when present in the build. For your own maps, package the exported file and use `"map": {"path": "maps/my_map.map"}`. Never require another player’s locally installed map. The map ID identifies the map, not its filename. Even when an ID stays unchanged, a game update can alter its terrain and HQ positions; recheck all coordinates after updating.

[Map guide](../05_using_maps.md).

## Additional game map assets

Use the resource key as `map.id` if the game build contains that resource; otherwise use a bundled map file via `map.path`. These are not registered default map IDs. The keys below are verified against the project assets and loader, not an installed game build.

| Map | Resource key | Embedded map ID | Camouflage |
| --- | --- | --- | --- |
| Bastogne | Maps/Bastogne | 783ec03b3de745798397af1926acbc29 | Winter |
| BehindEnemyLines | Maps/BehindEnemyLines | 3f6604f2dac948b7a7ab277af3e918cc | Desert |
| D_Day_Map | Maps/D_Day_Map | 8721cf600ecc41afae64025f6f7c3c1f | Regular |
| HoldTheLine | Maps/HoldTheLine | 762c39eff4f14a9bbf7471dabb98aeb7 | Desert |
| Leipzig | Maps/Leipzig | 6b321e88c6b94627a3e4a2d38975af72 | Regular |
| Overextended | Maps/Overextended | ce7da2e8903642fe8d50f1c0326877f0 | Desert |
| Remagen | Maps/Remagen | 2e26fe58433c46018eb09850d6f278fe | Regular |
| RoadToTunis | Maps/RoadToTunis | af97e0cc56ab4e4ab8341994c2469cc3 | Regular |
| Ruhr | Maps/Ruhr | 1ae6f8f07c894dc69a73cd866839b382 | Regular |
| TurningPoint | Maps/TurningPoint | f495873954784b31a2e172e304ae96bb | Desert |
