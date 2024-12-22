Class **GameCondition** inherits **_IExposable_**, **_ILoadReferenceable_**


## Fields
| name | Type | description |
| --- | --- | --- |
| _gameConditionManager_ | :: GameConditionManager |  |
| _conditionCauser_ | Thing |
| _def_ | GameConditionDef |
| _uniqueID_ | int |
| _startTick_ | int |
| _suppressEndMessage_ | bool |
| _duration_ | int |
| _permanent_ | bool |
| _forceDisplayAsDuration_ | bool |
| _cachedAffectedMaps_ | List\<Map> |
| _cachedAffectedMapsForMaps_ | List\<Map> |
| _quest_ | Quest |
| _psychicRitualDef_ | PsychicRitualDef |
| _tmpGameConditionManagers_ | List\<GameConditionManager> |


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