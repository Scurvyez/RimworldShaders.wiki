Class **GameCondition** inherits **_IExposable_**, **_ILoadReferenceable_**


## Fields
| name | Type |
| --- | --- |
| gameConditionManager | GameConditionManager |
| conditionCauser | Thing |
| def | GameConditionDef |
| uniqueID | int |
| startTick | int |
| suppressEndMessage | bool |
| duration | int |
| permanent | bool |
| forceDisplayAsDuration | bool |
| cachedAffectedMaps | List\<Map> |
| cachedAffectedMapsForMaps | List\<Map> |
| quest | Quest |
| psychicRitualDef | PsychicRitualDef |
| tmpGameConditionManagers | List\<GameConditionManager> |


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