> Inherits : **IExposable**, **ILoadReferenceable**
***



# [ Fields ]
| Name | Type | Description |
| --- | --- | --- |
| `cachedAffectedMaps` | `List<Map>` | Cached list of maps affected by the condition. |
| `cachedAffectedMapsForMaps` | `List<Map>` | Cached list of maps checked to determine affected maps. |
| `conditionCauser` | `Thing` | The `Thing` that caused the condition. |
| `def` | `GameConditionDef` | The `GameConditionDef` containing static data about this condition. |
| `duration` | `int` | The duration, in ticks, for which the condition will last. |
| `forceDisplayAsDuration` | `bool` | Whether to force the display of the condition's duration, even if it's permanent. |
| `gameConditionManager` | `GameConditionManager` | The `GameConditionManager` responsible for handling the condition. |
| `permanent` | `bool` | Indicates whether the condition is permanent. |
| `psychicRitualDef` | `PsychicRitualDef` | The `PsychicRitualDef` associated with the condition, if any. |
| `quest` | `Quest` | The `Quest` associated with the condition, if any. |
| `startTick` | `int` | The game tick at which the condition was first triggered. |
| `suppressEndMessage` | `bool` | Whether to suppress the condition's ending message. |
| `tmpGameConditionManagers` | `List<GameConditionManager>` | Temporary list of `GameConditionManager`'s to reduce allocations during calculations. |
| `uniqueID` | `int` | The condition's unique, numeric identifier. |

## `cachedAffectedMaps`
```cs
private List<Map> cachedAffectedMaps = new List<Map>();
```
* Cached list of maps affected by the condition.
***

## `cachedAffectedMapsForMaps`
```cs
private List<Map> cachedAffectedMapsForMaps = new List<Map>();
```
* Cached list of maps checked to determine affected maps.
***

## `conditionCauser`
```cs
public Thing conditionCauser;
```
* The `Thing` that caused the condition.
***

## `def`
```cs
public GameConditionDef def;
```
* The `GameConditionDef` containing static data about this condition.
***

## `duration`
```cs
public int uniqueID = -1;
```
* The duration, in ticks, for which the condition will last.
***

## `forceDisplayAsDuration`
```cs
public bool forceDisplayAsDuration;
```
* Whether to force the display of the condition's duration, even if it's permanent.
***

## `gameConditionManager`
```cs
public GameConditionManager gameConditionManager;
```
* The `GameConditionManager` responsible for handling the condition.
***

## `permanent`
```cs
private bool permanent;
```
* Indicates whether the condition is permanent.
***

## `psychicRitualDef`
```cs
public PsychicRitualDef psychicRitualDef;
```
* The `PsychicRitualDef` associated with the condition, if any.
***

## `quest`
```cs
public Quest quest;
```
* The `Quest` associated with the condition, if any.
***

## `startTick`
```cs
public int startTick;
```
* The game tick at which the condition was first triggered.
***

## `suppressEndMessage`
```cs
public bool suppressEndMessage;
```
* Whether to suppress the condition's ending message.
***

## `tmpGameConditionManagers`
```cs
private static List<GameConditionManager> tmpGameConditionManagers = new List<GameConditionManager>();
```
* Temporary list of `GameConditionManager`'s to reduce allocations during calculations.
***

## `uniqueID`
```cs
public int uniqueID = -1;
```
* The condition's unique, numeric identifier.
***



# [ Properties ]
| Name | Type | Description |
| --- | --- | --- |
| `AffectedMaps` | `List<Map>` | A list of all maps affected by the condition, including the owning map and any child maps. |
| `Duration` | `int` | The duration of the condition in ticks. Logs an error if accessed for a permanent condition. |
| `Permanent` | `bool` | Indicates whether the condition is permanent. Permanent conditions have no duration and don’t expire. |
| `SingleMap` | `Map` | The map the `GameConditionManager` is managing, which is the "owner map" of this `GameCondition`.
| `TicksPassed` | `int` |  The number of game ticks that have passed since the condition started. |
| `TicksLeft` | `int` | The number of ticks remaining before the condition expires. Logs an error if accessed for a permanent condition. |
***



# [ Properties | virtual ]
| Name | Type | Description |
| --- | --- | --- |
| `Description` | `string` | The description of the condition. |
| `Label` | `string` | The label of the condition. |
| `LabelCap` | `string` | The capitalized version of the Label. |
| `LetterText` | `string` | The text of the notification or letter associated with the condition. |
| `ElectricityDisabled` | `bool` | Indicates whether the condition disables electricity on the map. |
| `Expired` | `bool` | Indicates whether the condition has expired based on the current game tick and its duration. |
| `TooltipString` | `string` | A string providing detailed information about the condition, including its label, start time, duration, and description, formatted for tooltips. |
| `TransitionTicks` | `int` | The number of ticks it takes for the condition to transition (e.g., fade in or out). |
***



# [ Members ]
## `CanApplyOnMap`
* Determines if the condition can be applied to a specific map.
* Returns: `true`, unless the map is underground (`map.generatorDef.isUnderground`) and the condition does not allow it (`def.allowUnderground == false`).
***

## `GetUniqueLoadID`
* Generates a unique identifier for saving and loading this condition.
* Returns: `string`, in the format `<TypeName>_<uniqueID>`
***

## `HiddenByOtherCondition`
* Checks if this condition is suppressed or hidden due to another active condition on the map.
* Returns: `false`, unless another condition listed in `def.silencedByConditions` is active.
***



# [ Members | virtual ]
## `AllowEnjoyableOutsideNow`
* Determines whether pawns consider it safe or enjoyable to be outdoors.
* Returns: `true`

```csharp
/// <summary>
/// Don't allow enjoyable outside activities when it's raining.
/// </summary>
public override bool AllowEnjoyableOutsideNow(Map map)
{
  if (map.weatherManager.curWeather == WeatherDefOf.Rain)
  {
    return false;
  }

  return true;
}
```
***

## `AnimalDensityFactor`
* Returns a multiplier that affects the density of wild animals on the map.
* Returns: `1f`

```csharp
/// <summary>
/// Reduce animal density by 80%.
/// </summary>
public override float AnimalDensityFactor(Map map)
{
  return 0.2f;
}
```
***

## `DoCellSteadyEffects`
* Applies effects to individual map cells on a steady basis, such as damaging items or pawns.
* Returns: `void`

```csharp
/// <summary>
/// Clear the roof at every cell if the cell is roofed.
/// </summary>
public override void DoCellSteadyEffects(IntVec3 c, Map map)
{
  if (c.IsValid && c.Roofed(map))
  {
    map.roofGrid.SetRoof(c, RoofDefOf.Clear);
  }
}
```
***

## `End`
* Called by the active `GameConditionManager` to run any additional logic when the condition is removed from the list of active conditions.
* Use to send messages on condition removal, update states, or perform other condition removal tasks.
* Returns: `void`

```csharp
/// <summary>
/// Display a message in the top left of the screen when the condition ends, if it does.
/// </summary>
public override void End()
{
  base.End();
  Messages.Message("The blood moon has ended.", MessageTypeDefOf.PositiveEvent);
}
```
***

## `ExposeData`
* Handles serialization and deserialization of the condition’s data.
* Ensures the condition's state is saved and loaded correctly when saving and loading between games.
* Returns: `void`

```csharp
/// <summary>
/// Save a new temperature offset value which may change across save states.
/// </summary>
public override void ExposeData()
{
  base.ExposeData();
  Scribe_Values.Look(ref mapTemperatureOffset, "mapTemperatureOffset", 0f);
}
```
***

## `ForcedWeather`
* Specifies if a `WeatherDef` should be enforced on the map during this condition.
* Returns: `null`

```csharp
/// <summary>
/// Change the weather to clear if it isn't already.
/// </summary>
public override WeatherDef ForcedWeather()
{
  if (gameConditionManager.ownerMap.weatherManager.curWeather != WeatherDefOf.Clear)
  {
    return WeatherDefOf.Clear;
  }

  return null;
}
```
***

## `GameConditionDraw`
* Called once per frame while condition is active.
* Use to render custom overlays or effects on the map.
* Returns: `void`

```csharp
/// <summary>
/// Highlight all cells with a specific terrain type.
/// </summary>
public override void GameConditionDraw(Map map)
{
  TerrainDef desiredTerrain = TerrainDefOf.WaterShallow;
  List<IntVec3> cellsToHighlight = new List<IntVec3>();

  foreach (IntVec3 cell in map.AllCells)
  {
    if (map.terrainGrid.TerrainAt(cell) == desiredTerrain)
    {
      cellsToHighlight.Add(cell);
    }
  }

  if (cellsToHighlight.Count > 0)
  {
    GenDraw.DrawFieldEdges(cellsToHighlight, hightlightColor);
  }
}
```
***

## `GameConditionTick`
* Called once per game tick while the condition is active.
* Use to implement per-tick logic for the condition (e.g., reducing duration, applying effects).
* Returns: `void`

```csharp
/// <summary>
/// Deal 1 burn damage to all pawns every 2,000 ticks.
/// </summary>
public override void GameConditionTick()
{
  if (Find.TickManager.TicksGame % 2000 != 0) return;
  foreach (Map map in AffectedMaps)
  {
    foreach (Pawn pawn in map.mapPawns.AllPawnsSpawned)
    {
      if (!pawn.Dead && pawn.Spawned)
      {
        pawn.TakeDamage(new DamageInfo(DamageDefOf.Burn, 1f));
      }
    }
  }
}
```
***

## `Init`
* Initializes the condition after it is created or loaded.
* Use to send messages on condition initialization, set up initial states, or perform other condition setup tasks.
* Returns: `void`

```csharp
/// <summary>
/// Display a message in the top left of the screen when the condition starts.
/// </summary>
public override void Init()
{
  base.Init();
  Messages.Message("A strange blood moon has begun!", MessageTypeDefOf.NegativeEvent);
}
```
***

## `PlantDensityFactor`
* Returns a multiplier that affects the density of plants on the map.
* Returns: `1f`

```csharp
/// <summary>
/// Reduce plant density by 50%.
/// </summary>
public override float PlantDensityFactor(Map map)
{
  return 0.5f;
}
```
***

## `PostMake`
* Runs immediately after the condition is created.
* Sets the `uniqueID` field for the condition using the `UniqueIDsManager`.
* Use to initialize additional fields or perform setup tasks specific to the condition.
* Returns: `void`

```csharp
/// <summary>
/// Log the condition's unique ID value once it has been created.
/// </summary>
public override void PostMake()
{
  base.PostMake();
  Log.Message("Initialized with ID: " + uniqueID);
}
```
***

## `RandomizeSettings`
* Randomizes the condition's settings based on provided parameters like `points` and `map`.
* Allows setting extra grammar rules or constants for condition descriptions.
* Returns: `void`

```csharp
/// <summary>
/// Set a random duration for the condition between 1 and 2 in-game days.
/// </summary>
public override void RandomizeSettings(float points, Map map, List<Rule> outExtraDescriptionRules, Dictionary<string, string> outExtraDescriptionConstants)
{
  Duration = Rand.RangeInclusive(60000, 120000);
}
```

## `SkyGazeChanceFactor`
* Determines a multiplier for the chance of pawns engaging in sky-gazing activities (e.g., stargazing).
* Returns: `1f`

```csharp
/// <summary>
/// Double the chance of sky-gazing.
/// </summary>
public override float SkyGazeChanceFactor(Map map)
{
  return 2f;
}
```
***

## `SkyGazeJoyGainFactor`
* Determines a multiplier for how much joy pawns gain from sky-gazing activities.
* Returns: `1f`

```csharp
/// <summary>
/// Reduce the amount of joy gained from sky-gazing by half.
/// </summary>
public override float SkyGazeJoyGainFactor(Map map)
{
  return 0.5f;
}
```
***

## `SkyOverlays`
* Provides a list of `SkyOverlay` objects that visually modify the sky during this game condition.
* Returns: `null`

```csharp
/// <summary>
/// Add a fog overlay to the sky.
/// </summary>
public override List<SkyOverlay> SkyOverlays(Map map)
{
  return new List<SkyOverlay> 
  { 
    new WeatherOverlay_Fog() 
  };
}
```
***

## `SkyTarget`
* Returns the `SkyTarget` `struct` that defines the sky’s appearance under this game condition.
* Returns: `null`

```csharp
/// <summary>
/// Set a custom sky effect with red and blue tones.
/// </summary>
public override SkyTarget? SkyTarget(Map map)
{
  return new SkyTarget(0.7f, new SkyColorSet(Color.red, Color.blue, Color.black, 1f), 1f);
}
```
***

## `SkyTargetLerpFactor`
* Determines how strongly the condition affects the sky’s visual appearance.
* Returns: `0f`

```csharp
/// <summary>
/// Smoothly transition from the current SkyTarget to the one set by this instance. 
/// Apply over the duration of TransitionTicks.
/// </summary>
public override float SkyTargetLerpFactor(Map map)
{
  return GameConditionUtility.LerpInOutValue(this, TransitionTicks);
}
```
***

## `TemperatureOffset`
* Returns the temperature change caused by the game condition for all maps.
* Returns: `0f`

```csharp
/// <summary>
/// Adjust the temperature of all affected maps by +10 degrees Fahrenheit.
/// Apply the change slowly over the duration of TransitionTicks.
/// </summary>
public override float TemperatureOffset()
{
  return GameConditionUtility.LerpInOutValue(this, TransitionTicks, 10f);
}
```
***