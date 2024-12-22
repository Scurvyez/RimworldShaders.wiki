Class **GameCondition** inherits **_IExposable_**, **_ILoadReferenceable_**


## Fields
| name | Type | description |
| --- | --- | --- |
| `gameConditionManager` | GameConditionManager | The `GameConditionManager` responsible for handling this condition. |
| `conditionCauser` | Thing | The `Thing` that caused this condition. |
| `def` | GameConditionDef | The `GameConditionDef` containing static data about this condition. |
| `uniqueID` | int | This condition's unique, numeric identifier. |
| `startTick` | int | The game tick at which this condition was first triggered. |
| `suppressEndMessage` | bool | Whether to suppress this condition's ending message. |
| `duration` | int | The duration, in ticks, for which this condition will last. |
| `permanent` | bool | Indicates whether this condition is permanent. |
| `forceDisplayAsDuration` | bool | Whether to force the display of this condition's duration, even if it's permanent. |
| `cachedAffectedMaps` | List\<Map> | Cached list of maps affected by this condition. |
| `cachedAffectedMapsForMaps` | List\<Map> | Cached list of maps checked to determine affected maps. |
| `quest` | Quest | The `Quest` associated with this condition, if any. |
| `psychicRitualDef` | PsychicRitualDef | The `PsychicRitualDef` associated with this condition, if any. |
| `tmpGameConditionManagers` | List\<GameConditionManager> | Temporary list of `GameConditionManager`'s to reduce allocations during calculations. |


## Properties
| name | Type |
| --- | --- |
| Label | string |
| LabelCap | string |
| LetterText | string |
| Expired | bool |
| ElectricityDisabled | bool |
| TicksPassed | int |
| Description | string |
| TransitionTicks | int |
| TicksLeft | int |
| Permanent | bool |
| Duration | int |
| TooltipString | string |
| AffectedMaps | List\<Map> |


## Inherited Members
|  |  |
| --- | --- |
| ExposeData |
| GameConditionTick |
| GameConditionDraw |
| Init |
| End |
| SkyGazeChanceFactor |
| SkyGazeJoyGainFactor |
| TemperatureOffset |
| SkyTargetLerpFactor |
| SkyTarget |
| AnimalDensityFactor |
| PlantDensityFactor |
| AllowEnjoyableOutsideNow |
| SkyOverlays |
| DoCellSteadyEffects |
| ForcedWeather |
| PostMake |
| RandomizeSettings |


## Members
|  |  |
| --- | --- |
| CanApplyOnMap |
| HiddenByOtherCondition |
| GetUniqueLoadID |