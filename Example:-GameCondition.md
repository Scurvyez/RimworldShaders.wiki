Class **GameCondition** inherits **_IExposable_**, **_ILoadReferenceable_**

***

# Fields
| Name | Type | Description |
| --- | --- | --- |
| `gameConditionManager` | `GameConditionManager` | The `GameConditionManager` responsible for handling this condition. |
| `conditionCauser` | `Thing` | The `Thing` that caused this condition. |
| `def` | `GameConditionDef` | The `GameConditionDef` containing static data about this condition. |
| `uniqueID` | `int` | This condition's unique, numeric identifier. |
| `startTick` | `int` | The game tick at which this condition was first triggered. |
| `suppressEndMessage` | `bool` | Whether to suppress this condition's ending message. |
| `duration` | `int` | The duration, in ticks, for which this condition will last. |
| `permanent` | `bool` | Indicates whether this condition is permanent. |
| `forceDisplayAsDuration` | `bool` | Whether to force the display of this condition's duration, even if it's permanent. |
| `cachedAffectedMaps` | `List<Map>` | Cached list of maps affected by this condition. |
| `cachedAffectedMapsForMaps` | `List<Map>` | Cached list of maps checked to determine affected maps. |
| `quest` | `Quest` | The `Quest` associated with this condition, if any. |
| `psychicRitualDef` | `PsychicRitualDef` | The `PsychicRitualDef` associated with this condition, if any. |
| `tmpGameConditionManagers` | `List<GameConditionManager>` | Temporary list of `GameConditionManager`'s to reduce allocations during calculations. |

***

# Properties
| Name | Type | Description |
| --- | --- | --- |
| `Label` | `string` | The label of this condition. |
| `LabelCap` | `string` | The capitalized version of this Label. |
| `LetterText` | `string` | The text of the notification or letter associated with this condition. |
| `Expired` | `bool` | Indicates whether this condition has expired based on the current game tick and its duration. |
| `ElectricityDisabled` | `bool` | Indicates whether this condition disables electricity on the map. |
| `TicksPassed` | `int` |  The number of game ticks that have passed since this condition started. |
| `Description` | `string` | The description of this condition. |
| `TransitionTicks` | `int` | The number of ticks it takes for this condition to transition (e.g., fade in or out). |
| `TicksLeft` | `int` | The number of ticks remaining before this condition expires. Logs an error if accessed for a permanent condition. |
| `Permanent` | `bool` | Indicates whether this condition is permanent. Permanent conditions have no duration and don’t expire. |
| `Duration` | `int` | The duration of this condition in ticks. Logs an error if accessed for a permanent condition. |
| `TooltipString` | `string` | A string providing detailed information about this condition, including its label, start time, duration, and description, formatted for tooltips. |
| `AffectedMaps` | `List<Map>` | A list of all maps affected by this condition, including the owning map and any child maps. |

***

# Members
| Name | Return Type | Parameters |
| --- | --- | --- |
| `ExposeData()` | `void` |  |
| `GameConditionTick()` | `void` |  |
| `GameConditionDraw()` | `void` | `Map` |
| `Init()` | `void` |  |
| `End()` | `void` |  |
| `SkyGazeChanceFactor()` | `float` | `Map` |
| `SkyGazeJoyGainFactor()` | `float` | `Map` |
| `TemperatureOffset()` | `float` |  |
| `SkyTargetLerpFactor()` | `float` | `Map` |
| `SkyTarget()` | `SkyTarget`? | `Map`  |
| `AnimalDensityFactor()` | `float` | `Map` |
| `PlantDensityFactor()` | `float` | `Map` |
| `AllowEnjoyableOutsideNow()` | `bool` | `Map` |
| `SkyOverlays()` | `List<SkyOverlay>` | `Map` |
| `DoCellSteadyEffects()` | `void` | `IntVec3`, `Map` |
| `ForcedWeather()` | `WeatherDef` |  |
| `PostMake()` | `void` |  |
| `RandomizeSettings()` | `void` | `float`, `Map`, `List<Rule>`, `Dictionary<string, string>` |
| `CanApplyOnMap()` | `bool` | `Map` |
| `HiddenByOtherCondition()` | `bool` | `Map` |
| `GetUniqueLoadID()` | `string` |  |

***

## `ExposeData`
* Handles serialization and deserialization of this condition’s data.
* Ensures this condition's state is saved and loaded correctly when saving and loading between games.
***

## `GameConditionTick`
* Called once per game tick.
* Use to implement per-tick logic for this condition (e.g., reducing duration, applying effects).
***

## `GameConditionDraw`
* Called once per frame.
* Use to render custom overlays or effects on the map.
***

## `Init`
* Initializes this condition after it is created or loaded.
* Use to send messages on condition initialization, set up initial states, or perform other condition setup tasks.
***

## `End`
* Called by the active `GameConditionManager` to run any additional logic when this condition is removed from the list of active conditions.
* Use to send messages on condition removal, update states, or perform other condition removal tasks.
***

## `SkyGazeChanceFactor`
* A multiplier used to determine the chance that pawns will engage in sky-gazing recreation.
***

## `SkyGazeJoyGainFactor`
* 
***

## `TemperatureOffset`
* 
***

## `SkyTargetLerpFactor`
* 
***

## `SkyTarget`
* 
***

## `AnimalDensityFactor`
* 
***

## `PlantDensityFactor`
* 
***

## `AllowEnjoyableOutsideNow`
* 
***

## `SkyOverlays`
* 
***

## `DoCellSteadyEffects`
* 
***

## `ForcedWeather`
* 
***

## `PostMake`
* 
***

## `RandomizeSettings`
* 
***

## `CanApplyOnMap`
* 
***

## `HiddenByOtherCondition`
* 
***

## `GetUniqueLoadID`
* 