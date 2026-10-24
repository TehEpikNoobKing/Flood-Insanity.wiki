Liquids are parts where the player can **swim** in. Any liquid part must be prefixed with the `_Liquid` tag, and must be _CanCollide_ **false** Below properties of Liquids can be changed through **attributes**.

A player is considered _submerged_ if at least **half** of their head is inside the Liquid. _(At least 4.5 studs from the ground.)_

# Liquid_State
`Attribute: string`<br>
The _state_ of the Liquid, either "**water**", "**acid**", or "**lava**". Inputting an invalid value defaults to **water**.

- **Water** - Drains **8** O<sub>2</sub>/s whilst submerged.
- **Acid** - Drains **30** O<sub>2</sub>/s whilst submerged.
- **Lava** - Ignores Oxygen, instantly kills whilst submerged.

# Liquid_NoSwim
`Attribute: boolean`<br>
Toggles if a Liquid is considered as "_No Swim_". If a Liquid is in this state, the player does **not** swim while being submerged, instead being allowed to walk, jump, and use other agility freely.

# Liquid_NoEffects
`Attribute: boolean`<br>
Toggles if there are no **special effects** while the camera is _submerged_ in the Liquid. _(Camera swaying, blur, and the color correction.)_

# Liquid_DrainMultiplier
`Attribute: number`<br>
A multiplier of the amount of **Oxygen drain**. For example, water with a **DrainMultiplier** of **2** will drain **16 O<sub>2</sub>/s** instead of 8.

# Liquid_DepthMultiplier
`Attribute: number`<br>
Similar to **DrainMultiplier**, but instead multiplies relative on the _distance_ from the **top face** of the Liquid.