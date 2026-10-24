The **Settings** folder contains all the basic metadata and lighting options for the Map.

# Basic Settings
The main Settings folder parented to the **Map** object. The attributes that are _required_ are `MapName`, `Thumbnail`, `CreatorIDs`, and `Difficulty`.

## MapName
`Attribute: string`<br>
An attribute that contains the **name** of the map that is displayed on _the loading screen_ and on the _voting menu_.

## Thumbnail
`Attribute: number`<br>
The thumbnail **image** that will be displayed in the _loading screen and voting menu_. Can be replaced with [ThumbnailCamera](Mechanics#ThumbnailCamera) for the loading screen.

## CreatorIDs
`Attribute: string`<br>
A list of creator user IDs separated by a comma. _**MUST**_ only contain integers, and commas, or the map will be denied.

## Difficulty
`Attribute: number`<br>
The difficulty of the map in Star Rating. Always rounded _**DOWN**_ to 1 decimal place. Caps at **7.9**.

## Notes
`Attribute: string`<br>
Personal notes viewable in the [map test place](url) **only**. Things like update logs, or other notices can be set here.

## TesterIDs
`Attribute: string`<br>
Similar to **CreatorIDs**, but a list of user IDs that are _privileged_ to playtest the map, disallowing any user ID that is **not** in the list. Does not need to include any IDs listed in **CreatorIDs**.

## MaxTime
`Attribute: number`<br>
The maximum time allocated to a map in seconds. There is no minimum or maximum value. Try to aim for how long it takes **you** to complete the map _+5-20s_, depending on the difficulty and skill level required.

# Lighting
The **Lighting** folder containing information about the **atmosphere**. Lighting **effects** can also be parented to this folder. Any Lighting property can be put into this folder as attributes. _(e.g. `Lighting_FogColor`)_

# Music
The **Music** folder contains attributes that controls the music playing throughout the map. Sound **effects** can be parented to this folder.

## Music_SoundID
`Attribute: number`<br>
Controls the **sound ID** the BGM is assigned.

## Music_Credit
Custom **credits** displayed for the BGM.

## Music_Offset
`Attribute: number`<br>
Controls the **playback offset** of the BGM.

## Music_Pitch
`Attribute: number`<br>
Controls the **pitch** and **playback speed** of the BGM.

## Music_Volume
`Attribute: number`<br>
Controls the **volume** of the BGM.

# Player
Controls the **player** and certain agility actions.

Disabled mechanics are displayed underneath the **time bar**.

## Player_AirDiving
`Attribute: boolean`<br>
Controls if the **air diving** mechanic is enabled.

## Player_Sliding
`Attribute: boolean`<br>
Controls if the **sliding** mechanic is enabled.

## Player_FastClimb
`Attribute: boolean`<br>
Controls if the **fast climbing** mechanic is enabled.

## Player_WalkSpeed
`Attribute: number`<br>
Controls the initial `WalkSpeed` of each player character.

## Player_JumpPower
`Attribute: number`<br>
Controls the initial `JumpPower` of each player character.