# Add a weapon upgrade to a unit

- Version: draft
- Tested on: not tested

## Rules

1. Append your option once to the current list. Keep other options in order with their prices, requirements and defaults. If registration fails, leave existing entries intact. If the display is full, follow `add-ui-element` rule 2.
2. Change only your own copies of weapons, projectiles and effects. Another upgrade may use the originals.
3. Handle only your own orders and cancellations. Match the player, unit, slot and option even if selection changes or another mod moves a button.
4. Alternatives in the same slot may replace each other. Keep upgrades in independent slots even when a purchase replaces the unit. For example, changing the main gun must preserve a separately purchased roof gun.
5. Remove only your own entries. Restoring a saved list can erase a later addition from another mod.

## Check

Use two mods that upgrade different slots on the same unit type. Record the choices, prices and any cancellation refunds with each mod alone. With both active, check that the original choices remain and each addition appears once at its usual price.

If a choice is missing, check whether it was registered but hidden. Report a registration limit only if confirmed. Check that no existing choice was displaced and leave the combined purchase unverified.

Otherwise build two units. Buy both upgrades on the first, selecting the second while an order runs. Repeat in reverse purchase order on fresh units. Fire each weapon. Check one charge per paid upgrade and unchanged starting equipment on the second unit and a later recruit.

Where supported, cancel each upgrade in turn with the other already installed. The installed weapon must still work and the refund must match the single-mod result. If a mod removes options during play, check that the other mod's options survive.

Report the game build, mod versions, load and purchase order, and the first difference from the single-mod results.
