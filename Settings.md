The **Settings** folder contains all the basic information in the map using attributes. The attributes that are required are **MapName**, **Thumbnail**, **CreatorIDs**, and **Difficulty**.

## MapName
An attribute that contains the **name** of the map that is displayed on _the loading screen_ and on the _voting menu_.

## Thumbnail
The thumbnail **image** that will be displayed in the _loading screen and voting menu_. Can be replaced with [ThumbnailCamera](Mechanics#ThumbnailCamera) for the loading screen.

## CreatorIDs
A list of creator user IDs separated by a comma. _**MUST**_ only contain integers, and commas, or the map will be denied.

## Difficulty
The difficulty of the map in Star Rating. Always rounded _**DOWN**_ to 1 decimal place. Caps at **7.9**.

## Notes
Personal notes viewable in the [map test place](url) **only**. Things like update logs, or other notices can be set here.

## TesterIDs
Similar to **CreatorIDs**, but a list of user IDs that are _privileged_ to playtest the map, disallowing any user ID that is **not** in the list. Does not need to include any IDs listed in **CreatorIDs**.

## MaxTime
The maximum time allocated to a map. There is no minimum or maximum value. Try to aim for how long it takes **you** to complete the map _+5-20s_, depending on the difficulty and skill level required.
