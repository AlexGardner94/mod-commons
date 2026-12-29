# Add a weapon upgrade to a unit

- Version: draft
- Tested on: not tested in a two-mod skirmish
- Offline check: Land Raider project, development fixtures for 7153.120364. Main and roof upgrades survived both purchase orders. Extra choices or a ninth slot blocked some clicks. A late completion after a cancelled main upgrade stopped the Land Raider upgrade handler. Cleanup dropped a later slot from the authoring list only.

## Rules

1. When extending a shared list, append your option once. Preserve existing choices, order, prices, requirements and defaults, even if registration fails. For a full display, follow `add-ui-element` rule 2.
2. Change only your own copies of weapons, projectiles and effects. Another upgrade may use the originals.
3. Handle only your own orders and cancellations. Match the player, unit, slot and option. Keep valid orders working when selection changes or another mod adds or reorders slots or choices.
4. Alternatives in the same slot may replace each other. Keep upgrades in independent slots even when a purchase replaces the unit. For example, changing the main gun must preserve a separately purchased roof gun.
5. Remove only your own entries. Preserve later additions even if another mod edits a list in place or replaces only its simulation array. Keep the authoring and simulation entries paired.

## Check

Use two mods that upgrade different slots on the same unit type. Record the choices, prices and any cancellation refunds with each mod alone. With both active, check that the original choices remain and each addition appears once at its usual price.

Try the previously available choices on fresh units. Distinguish missing registration, a hidden button and a refused order. Report a game limit only if confirmed. If a purchase is blocked, report the first failure and leave the combined purchase unverified.

Otherwise build two units. Buy both upgrades on the first, selecting the second while an order runs. Repeat in reverse purchase order on fresh units. Fire each weapon. Check one charge per paid upgrade and unchanged starting equipment on the second unit and a later recruit.

Where supported, cancel each upgrade in turn with the other already installed. Check that the installed weapon still works and the refund matches the single-mod result. Retry the cancelled purchase.

In an offline test, cancel each upgrade in turn and deliver its completion late. Verify that the cancelled weapon stays unequipped and a new valid order can start.

Test cleanup in both registration orders. Have the second mod append to the existing authoring list and replace the simulation array. Remove the first mod's entries. Both lists must agree, retain the later choice and contain no stale entries.

Report the game build, mod versions, load and purchase order, and the first difference from the single-mod results. Label simulations separately from gameplay.
