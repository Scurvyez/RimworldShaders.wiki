> Namespace: RimWorld<br/>
> Assembly: Assembly-CSharp.dll<br/>
> Implements **IExposable**, **ILoadReferenceable**
<br/>



# [ Fields ]
## `cachedAffectedMaps`
```cs
private List<Map> cachedAffectedMaps = new List<Map>();
```
> Field Value: `List<Map>`
* Cached list of maps affected by the condition.
***

## `cachedAffectedMapsForMaps`
```cs
private List<Map> cachedAffectedMapsForMaps = new List<Map>();
```
> Field Value: `List<Map>`
* Cached list of maps checked to determine affected maps.
***

## `conditionCauser`
```cs
public Thing conditionCauser;
```
> Field Value: `Thing`
* The `Thing` that caused the condition.
***

## `def`
```cs
public GameConditionDef def;
```
> Field Value: `GameConditionDef`
* The `GameConditionDef` containing static data about this condition.
***

## `duration`
```cs
public int uniqueID = -1;
```
> Field Value: `int`
* The duration, in ticks, for which the condition will last.
***

## `forceDisplayAsDuration`
```cs
public bool forceDisplayAsDuration;
```
> Field Value: `bool`
* Whether to force the display of the condition's duration, even if it's permanent.
***

## `gameConditionManager`
```cs
public GameConditionManager gameConditionManager;
```
> Field Value: `GameConditionManager`
* The `GameConditionManager` responsible for handling the condition.
***

## `permanent`
```cs
private bool permanent;
```
> Field Value: `bool`
* Indicates whether the condition is permanent.
***

## `psychicRitualDef`
```cs
public PsychicRitualDef psychicRitualDef;
```
> Field Value: `PsychicRitualDef`
* The `PsychicRitualDef` associated with the condition, if any.
***

## `quest`
```cs
public Quest quest;
```
> Field Value: `Quest`
* The `Quest` associated with the condition, if any.
***

## `startTick`
```cs
public int startTick;
```
> Field Value: `int`
* The game tick at which the condition was first triggered.
***

## `suppressEndMessage`
```cs
public bool suppressEndMessage;
```
> Field Value: `bool`
* Whether to suppress the condition's ending message.
***

## `tmpGameConditionManagers`
```cs
private static List<GameConditionManager> tmpGameConditionManagers = new List<GameConditionManager>();
```
> Field Value: `List<GameConditionManager>`
* Temporary list of `GameConditionManager`'s to reduce allocations during calculations.
***

## `uniqueID`
```cs
public int uniqueID = -1;
```
> Field Value: `int`
* The condition's unique, numeric identifier.
<br/>



# [ Properties ]
## `AffectedMaps`
```cs
public List<Map> AffectedMaps { get; }
```
* A list of all maps affected by the condition, including the owning map and any child maps.
***

## `Description`
```cs
public virtual string Description { get; }
```
* The description of the condition.
***

## `Duration`
```cs
public int Duration { get; set; }
```
* The duration of the condition in ticks. Logs an error if accessed for a permanent condition.
***

## `ElectricityDisabled`
```cs
public virtual bool ElectricityDisabled { get; }
```
* Indicates whether the condition disables electricity on the map.
***

## `Expired`
```cs
public virtual bool Expired { get; }
```
* Indicates whether the condition has expired based on the current game tick and its duration.
***

## `Label`
```cs
public virtual string Label { get; }
```
* The label of the condition.
***

## `LabelCap`
```cs
public virtual string LabelCap { get; }
```
* The capitalized version of the Label.
***

## `LetterText`
```cs
public virtual string LetterText { get; }
```
* The text of the notification or letter associated with the condition.
***

## `Permanent`
```cs
public bool Permanent { get; set; }
```
* Indicates whether the condition is permanent. Permanent conditions have no duration and don’t expire.
***

## `SingleMap`
```cs
protected Map SingleMap { get; }
```
* The map the `GameConditionManager` is managing, which is the "owner map" of this `GameCondition`.
***

## `TicksLeft`
```cs
public int TicksLeft { get; set; }
```
* The number of ticks remaining before the condition expires. Logs an error if accessed for a permanent condition.
***

## `TicksPassed`
```cs
public int TicksPassed { get; }
```
* The number of game ticks that have passed since the condition started.
***

## `TooltipString`
```cs
public virtual string TooltipString { get; }
```
* A string providing detailed information about the condition, including its label, start time, duration, and description, formatted for tooltips.
***

## `TransitionTicks`
```cs
public virtual int TransitionTicks { get; }
```
* The number of ticks it takes for the condition to transition (e.g., fade in or out).
<br/>



# [ Members ]
## `AllowEnjoyableOutsideNow`
```cs
public virtual bool AllowEnjoyableOutsideNow(Map map)
```
> Parameters: `Map`<br/>
> Returns: `true`
* Determines whether pawns consider it safe or enjoyable to be outdoors.

**Example:**
```cs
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
```cs
public virtual float AnimalDensityFactor(Map map)
```
> Parameters: `Map`<br/>
> Returns: `1f`
* A multiplier that affects the density of wild animals on the map.

**Example:**
```cs
/// <summary>
/// Reduce animal density by 80%.
/// </summary>
public override float AnimalDensityFactor(Map map)
{
  return 0.2f;
}
```
***

## `CanApplyOnMap`
```cs
public bool CanApplyOnMap(Map map)
```
> Parameters: `Map`<br/>
> Returns: `true`, unless the map is underground (`map.generatorDef.isUnderground`) and the condition does not allow it (`def.allowUnderground == false`).
* Determines if the condition can be applied to a specific map.

## `DoCellSteadyEffects`
```cs
public virtual void DoCellSteadyEffects(IntVec3 c, Map map)
```
> Parameters: `IntVec3`, `Map`<br/>
> Returns: `void`
* Applies effects to individual map cells or things in those cells on a per-tick basis, such as damaging items or pawns.

**Example:**
```cs
/// <summary>
/// Clear the roof at every cell if the cell is roofed.
/// </summary>
public override void DoCellSteadyEffects(IntVec3 c, Map map)
{
  if (c.IsValid && c.Roofed(map))
  {
    map.roofGrid.SetRoof(c, null);
  }
}
```
***

## `End`
```cs
public virtual void End()
```
> Returns: `void`
* Called by the active `GameConditionManager` to run any additional logic when the condition is removed from the current game's list of active conditions.
* Use to send messages on condition removal, update states, or perform other condition removal tasks.

**Example:**
```cs
/// <summary>
/// Ensure the weather switches to the next appropriate weather if this condition forces a different weather.
/// </summary>
public override void End()
{
  base.End();
  foreach (Map affectedMap in AffectedMaps)
  {
    affectedMap.weatherDecider.StartNextWeather();
  }
}
```
***

## `ExposeData`
```cs
public virtual void ExposeData()
```
> Returns: `void`
* Handles serialization and deserialization of the condition’s data.
* Ensures the condition's state is saved and loaded correctly when saving and loading between games.

**Example:**
```cs
// flag to play a sound in `GameConditionTick()` if true
public bool ambientSound;

/// <summary>
/// Persist the sound state across saving/loading.
/// </summary>
public override void ExposeData()
{
  base.ExposeData();
  Scribe_Values.Look(ref ambientSound, "ambientSound", defaultValue: false);
}
```
***

## `ForcedWeather`
```cs
public virtual WeatherDef ForcedWeather()
```
> Returns: `null`
* Specifies if a `WeatherDef` should be enforced on the map during this condition.

**Example:**
```cs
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
```cs
public virtual void GameConditionDraw(Map map)
```
> Parameters: `Map`<br/>
> Returns: `void`
* Called once per frame while the condition is active.
* Use to render custom overlays or effects on the map.

**Example:**
```cs
private List<IntVec3> _cellsToHighlight = new List<IntVec3>();
private Color _highlightColor = Color.green;

/// <summary>
/// Get all cells with shallow water terrain on the owner map.
/// </summary>
public override void GameConditionTick()
{
  foreach (IntVec3 cell in SingleMap.AllCells)
  {
    if (SingleMap.terrainGrid.TerrainAt(cell) == TerrainDefOf.WaterShallow)
    {
      _cellsToHighlight.Add(cell);
    }
  }
}

/// <summary>
/// Highlight all applicable cells.
/// </summary>
public override void GameConditionDraw(Map map)
{
  if (_cellsToHighlight.Count > 0)
  {
    GenDraw.DrawFieldEdges(_cellsToHighlight, _highlightColor);
  }
}
```
***

## `GameConditionTick`
```cs
public virtual void GameConditionTick()
```
> Returns: `void`
* Called once per game tick while the condition is active.
* Use to implement per-tick, non-rendering/drawing, logic for the condition (e.g., reducing duration, applying effects).

**Example:**
```cs
/// <summary>
/// Deal 1 burn damage to all pawns every 2,000 ticks.
/// </summary>
public override void GameConditionTick()
{
  if (Find.TickManager.TicksGame % 2000 != 0) 
    return;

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

## `GetUniqueLoadID`
```cs
public string GetUniqueLoadID()
```
> Returns: `string`, in the format `<TypeName>_<uniqueID>`
* Generates a unique identifier for saving and loading this condition.

## `HiddenByOtherCondition`
```cs
public bool HiddenByOtherCondition(Map map)
```
> Parameters: `Map`<br/>
* Returns: `false`, unless another condition listed in `def.silencedByConditions` is active.
* Checks if this condition is suppressed or hidden due to another active condition on the map.

## `Init`
```cs
public virtual void Init()
```
> Returns: `void`
* Called by the `GameConditionManager` to register the condition for the current game.
* Use to send messages on condition initialization, set up initial states, or perform other condition setup tasks such as setting and caching fields.

**Example:**
```cs
/// <summary>
/// Display a message in the top left of the screen when the condition starts.
/// </summary>
public override void Init()
{
  Messages.Message("A strange blood moon has begun!", MessageTypeDefOf.NegativeEvent);
}
```
***

## `PlantDensityFactor`
```cs
public virtual float PlantDensityFactor(Map map)
```
> Parameters: `Map`<br/>
> Returns: `1f`
* A multiplier that affects the density of plants on the map.

**Example:**
```cs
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
```cs
public virtual void PostMake()
```
> Returns: `void`
* Runs immediately after the condition is created.
* Sets the `uniqueID` field for the condition using the `UniqueIDsManager`.
* Use to initialize additional fields or perform setup tasks specific to the condition.

**Example:**
```cs
/// <summary>
/// Log the condition's unique ID value once it has been created.
/// </summary>
public override void PostMake()
{
  Log.Message("Initialized with ID: " + uniqueID);
}
```
***

## `RandomizeSettings`
```cs
public virtual void RandomizeSettings(float points, Map map, List<Rule> outExtraDescriptionRules, Dictionary<string, string> outExtraDescriptionConstants)
```
> Parameters: `float`, `Map`, `List<Rule>`, Dictionary<string, string>`<br/>
> Returns: `void`
* Randomizes the condition's settings based on provided parameters like `points` and `map`.
* Allows setting extra grammar rules or constants for condition descriptions.

**Example:**
```cs
/// <summary>
/// Set a random duration for the condition between 1 and 2 in-game days.
/// </summary>
public override void RandomizeSettings(float points, Map map, List<Rule> outExtraDescriptionRules, Dictionary<string, string> outExtraDescriptionConstants)
{
  Duration = Rand.RangeInclusive(60000, 120000);
}
```

## `SkyGazeChanceFactor`
```cs
public virtual float SkyGazeChanceFactor(Map map)
```
> Parameters: `Map`<br/>
> Returns: `1f`
* Determines a multiplier for the chance of pawns engaging in sky-gazing activities (e.g., stargazing).

**Example:**
```cs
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
```cs
public virtual float SkyGazeJoyGainFactor(Map map)
```
> Parameters: `Map`<br/>
> Returns: `1f`
* Determines a multiplier for how much joy pawns gain from sky-gazing recreation.

**Example:**
```cs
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
```cs
public virtual List<SkyOverlay> SkyOverlays(Map map)
```
> Parameters: `Map`<br/>
> Returns: `null`
* Provides a list of `SkyOverlay` objects that visually modify the sky during this game condition.

**Example:**
```cs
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
```cs
public virtual SkyTarget? SkyTarget(Map map)
```
> Parameters: `Map`<br/>
> Returns: `null`
* Returns the `SkyTarget` `struct` that defines the sky’s appearance under this game condition.

**Example:**
```cs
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
```cs
public virtual float SkyTargetLerpFactor(Map map)
```
> Parameters: `Map`<br/>
> Returns: `0f`
* Determines how strongly the condition affects the sky’s visual appearance while transitioning from one SkyTarget to the next.

**Example:**
```cs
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
```cs
public virtual float TemperatureOffset()
```
> Returns: `0f`
* Returns the temperature change caused by the game condition for all maps.

**Example:**
```cs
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