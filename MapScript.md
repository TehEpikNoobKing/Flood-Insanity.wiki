**_MapScript** is how maps can be transformed and modified in more advanced ways, such as moving parts, changing Liquid states, and more. This can be paired with **_LocalScript**, which is run on the client.

# Lib
**Lib** is the main prefix that accesses the general library in any **MapScript**. This should be included in the **MapScript** inside the [map kit](url).

## Lib.Map
The **model** of the map, allowing for easy access to **contents**.

**Example:**
`Lib.Map.Part1.Size = Vector3.new(30, 30, 30)`
<br><sub>This sets the part named Part1 inside the map model to have a size of 30x30x30 studs.</sub>

## Lib.ButtonFuncs
An array of functions that activate when the corresponding [Button](url) is pressed.

**Example:**
`Lib.ButtonFuncs[3] = function(players)`
<br><sub>This function will run when _Button3 is pressed.</sub>

# Lib.Script
A module that contains every essential for map makers. 