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
|  |  |
| --- | --- |
| Label |  |
| LabelCap |  |
| LetterText |  |
| Expired |  |
| ElectricityDisabled |  |
| TicksPassed |  |
| Description |  |
| TransitionTicks |  |
| TicksLeft |  |
| Permanent |  |
| Duration |  |
| TooltipString |  |
| AffectedMaps |  |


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