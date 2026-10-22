**Buttons** are the main way to progress through a map.

In order for an object to be classified as a Button, the button must be a **Model**, and there _**must**_ be two parts inside called **Light** and **Hitbox**. The Button must have the prefix of `_Button`, followed by the ID.

Buttons are always in sequential order. _(`_Button1`, `_Button2`, `_Button3`, and so forth.)_

# States
Buttons can be in multiple states.

- **Inactive** - The Button has **not** active. _(Yellow light)_
- **Active** - The Button is currently **active**. _(Green light)_
- **ActiveGroup** - The Button is active, and is a **group**. _(Blue light)_
- **ActiveHold** - The Button is active, and is a **hold**. _(Orange light)_
- **ActiveGroupHold** - The Button is active, and is both a **group and hold** button. _(Turquoise light)_
- **Pressed** - The Button has been ..._pressed_. _(Black light)_

# Attributes
These attributes modify the Button which allow it to be in the different states.

## Button_Group
`Attribute: boolean`<br>
Toggles if the Button is a _**group**_ Button.

## Button_Hold
`Attribute: number`<br>
The duration the Button has to be _**held down**_ for when active to be pressed. Anything below **0** will be ignored.

## Button_Explosive
`Attribute: boolean`<br>
Toggles if the Button is an _**explosive**_ Button. Forces the light to be **red**. Any button with this attribute enabled will **explode** on press after a set timer. _(~3s if the difficulty is below 4, ~1.6s if the difficulty is 4 or above)_

## Button_Color
`Attribute: Color3`<br>
Allows for a **custom** Button light color.