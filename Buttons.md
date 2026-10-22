**Buttons** are the main way to progress through a map.

In order for an object to be classified as a Button, the button must be a **Model**, and there _**must**_ be two parts inside called **Light** and **Hitbox**. The Button must have the prefix of `_Button`, followed by the ID.

Buttons are always in sequential order. _(`_Button1`, `_Button2`, `_Button3`, and so forth.)_

# States
Buttons can be in multiple states.

- **Inactive** - The button has **not** active.
- **Active** - The button is currently **active**.
- **ActiveGroup** - The button is active, and is a **group** button.
- **ActiveHold** - The button is active, and is a **hold** button.
- **ActiveGroupHold** - The button is active, and is both a **group and hold** button.
- **Pressed** - The button has been ..._pressed_.