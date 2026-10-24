**_MapScript** is how maps can be transformed and modified in more advanced ways, such as moving parts, changing Liquid states, and more. This can be paired with **_ClientScript**, a LocalScript which is run on the client.

# Lib
**Lib** is the main prefix that accesses the general library in any **MapScript**. This should be included in the **MapScript** inside the [map kit](). This is usually accessed by `workspace.GetLib:Invoke()` (**_MapScript**) or `workspace.GetRLib:InvokeServer()` (**_ClientScript**)

## Lib.Map
The **model** of the map, allowing for easy access to **contents**.

**Example:**<br>
```
Lib.Map.Part1.Size = Vector3.new(30, 30, 30)
```
<sub>This sets the part named `Part1` inside the map model to have a size of 30x30x30 studs.</sub>

## Lib.ButtonFuncs
An array of functions that activate when the corresponding [Button](Buttons) is pressed.

**Example:**<br>
```
Lib.ButtonFuncs[3] = function(players)
    Lib.Map.Part1.Color = Color3.new(1, 1, 0)
end
```
<sub>This function will set `Part1's` color to yellow when `_Button3` is pressed.</sub>

# Lib.Script (Methods)
A **module** that contains convenient functions for map makers. Any parameters are in order.

## :MoveLiquid()
**Translates** the given part. Works for **any** part, despite the name.

### Parameters
- `liquid:BasePart` - The part to translate. _(Required)_
- `translation:Vector3` - How much to translate by. _(Required)_
- `time:number` - The duration until the translation is complete. _(Default: 1s)_
- `local:boolean` - Chooses if to use the part's local axis, or the global axis for translation. _(Default: false)_

**Example:**<br>
```
Lib.Script:MoveLiquid(Lib.Map.Part1, Vector3.new(0, 20, 0), 2, false)
```
<sub>This moves `Part1` 20 studs on the Y axis in 2 seconds _(10 studs/s)_ on the global axis.</sub>

## :SetLiquidState()
**[!] This function is _ignored_ in _ClientScript.<br><br>**
Changes the given Liquid's state to either 'water', 'acid', or 'lava'.

### Parameters
- `liquid:BasePart` - The liquid for the state to change. _(Required)_
- `state:string` - The state to change it to. Either the examples above, or defaults to water. _(Default: water)_
- `color:Color3` - A custom color to make the part, rather than the default blue, green, or red. Can be set to 'nil' for defaults. _(Default: nil)_
- `transition:number` - The time it takes for the state and color to fully change. _(Default: 1s)_

**Example:**<br>
```
Lib.Script:SetLiquidState(Lib.Map._Liquid1, "lava", nil, 2)
```
<sub>This will set `_Liquid1`'s state to lava, with the default red color in 2 seconds.</sub>

## :CinematicMode()
Toggles the **cinematic bars** for all alive players. _(Current Client for ClientScript)_

### Parameters
- `toggle:boolean` - Toggles cinematic mode. _(Default: true)_

**Example:**<br>
```
Lib.Script:CinematicMode(true)
```
<sub>Enables the cinematic mode.</sub>

## :Alert()
Sends an **Alert** to the selected players. _(Argument 1 is ignored in ClientScript, as it only sends to the current Client.)_

### Parameters
- `targets:array` - The targets of the alert. Can be set to "all" to send the alert to all alive players.
- `text:string` - The text to display. _(Default: "this is a message.")_
- `color:Color3` - The color of the alert. _(Default: 255, 255, 255)_
- `lifetime:number` - The time the alert is visible on screen. _(Default: 3s)_
- `lifeBar:boolean` - Toggles if the life bar is displayed on the alert. _(Default: false)_

**Example:**<br>
```
Lib.Script:Alert("all", "Hello World!", Color3.new(1, 0, 0), 5, true)
```
<sub>This sends an alert to all alive players that says "Hello World!" in a red font for 5 seconds, having a life bar.</sub>

## :End()
**[!] This function is _ignored_ in _ClientScript.<br><br>**
Instantly ends the round.

### Parameters
- `survive:boolean` - Toggles if the round ending should count as survivals.

## :GetAlive()
**[!] This function is _ignored_ in _ClientScript.<br><br>**
Returns an array consisting of all players that are alive.

### Returns
- `{Player}` - The list of players

## :GetLiquids()
Returns an array consisting of all Liquids in a map.

### Returns
- `{BasePart}` - The list of Liquids

## :IsButtonActivated()
Returns if the button with the given ID is activated.

### Returns
- `boolean` - The button is activated.

# Lib.Script (Events)

## .OnEnded
Fires when the round ends, either from death or survival.

## .OnSurvive
Fires when a player survives the map. _(Current Client only for ClientScript, no parameters given.)_

### Parameters
- `Player` - The player object who has survived.