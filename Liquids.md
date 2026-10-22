Liquids are parts where the player can **swim** in. Any liquid part must be prefixed with the **_Liquid** tag. Below properties of Liquids can be changed through **attributes**.

A player is considered _submerged_ if at least **half** of their head is inside the Liquid. _(At least 4.5 studs from the ground.)_

# Liquid_State
`Attribute: string`<br>
The _state_ of the Liquid, either "**water**", "**acid**", or "**lava**". Inputting an invalid value defaults to **water**.

- **Water** drains a player's _Oxygen_ by **8** units a second.
- **Acid** drains a player's _Oxygen_ by **30** units a second. Players can indicate acid through a visual on the Oxygen bar shown below.
- **Lava** ignores a player's _Oxygen_, instantly **killing** the player.

# Liquid_NoSwim
`Attribute: boolean`<br>
Toggles if a Liquid is considered as "_No Swim_". If a Liquid is in this state, the player does **not** swim, instead being allowed to walk, jump, and use other agility freely.