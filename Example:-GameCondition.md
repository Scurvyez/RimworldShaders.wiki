Class **GameCondition** inherits **_IExposable_**, **_ILoadReferenceable_**


## Fields
| name | Type | description |
| --- | --- | --- |
| _gameConditionManager_ | GameConditionManager | The manager responsible for handling this condition. |
| _conditionCauser_ | Thing | The object that caused this condition. |
| _def_ | GameConditionDef | The GameConditionDef containing static data about this condition. |
| _uniqueID_ | int | This condition's unique, numeric identifier. |
| _startTick_ | int | The game tick at which this condition was first triggered. |
| _suppressEndMessage_ | bool | Whether to suppress this condition's ending message. |
| _duration_ | int | The duration, in ticks, for which this condition will last. |
| _permanent_ | bool | Indicates whether this condition is permanent. |
| _forceDisplayAsDuration_ | bool | Whether to force the display of this condition's duration, even if it's permanent. |
| _cachedAffectedMaps_ | List\<Map> | Cached list of maps affected by this condition. |
| _cachedAffectedMapsForMaps_ | List\<Map> | Cached list of maps checked to determine affected maps. |
| _quest_ | Quest | The quest associated with this condition, if any. |
| _psychicRitualDef_ | PsychicRitualDef | The PsychicRitualDef associated with this condition, if any. |
| _tmpGameConditionManagers_ | List\<GameConditionManager> | Temporary list of GameConditionManagers to reduce allocations during calculations. |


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