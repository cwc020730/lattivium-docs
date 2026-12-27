# Build a schematic

Start with the [nine-block pad](../guide/start). The input limit is 1–8,192 non-air cells, an extent of 64×36×64 and 65,536 decoded cells. Individual states must also be supported. Start with simple full blocks. Directional logs, slabs and stairs use Servux precise placement. Do not assume arbitrary container contents or multi-block structures will import.

## Level ground

Put the file in the current world’s `schematics/` folder. Substitute the file name and absolute origin, which may not be the lowest corner. The origin is in the Bot’s current dimension. Supply routes can cross dimensions.

```text
/ltv Worker enqueue BuildSchematicFlow pad.litematic 6 -60 0
```

## A gentle slope

Use the [stone pad](../guide/start) again on a second 3×3 plot, X=6–8, Z=5–7 at Y=−60, over solid ground. Place dirt at (6, −60, 5) and (7, −60, 5), leaving the other seven cells empty. Stand outside the plot near the chest. Substitute your own coordinates if necessary. Use a new Bot with an empty inventory.

This authorizes clearing inside the blueprint bounds and may remove existing blocks. Check the volume and back up the world first. External supports, water isolation and fluid placement are separate permissions.

```text
/player Slope spawn
/gamemode survival Slope
/ltv Slope inventory
/ltv Slope enqueue BuildSchematicFlow {"file":"pad.litematic","origin":{"x":6,"y":-60,"z":5},"prepareSite":true}
/ltv Slope status
```

Check for `last=BuildSchematicFlow:SUCCEEDED`. The two dirt blocks should be gone, all nine cells should be stone and the surrounding ring should be unchanged. After both examples the chest should hold 14 of its original 32 stone.

See [BuildSchematicFlow](../reference/flows#buildschematicflow) for details.

## Switch supply after a blocked approach

In the same Peaceful superflat test world, keep the food chest stocked. Save <a href="/lattivium-docs/alt.litematic" download="alt.litematic">alt.litematic</a> in the world’s `schematics/` directory. This pad uses **white concrete**. Reserve X=−9…−7, Z=−8…−6 at Y=−60. Use only an empty test area.

Place three barrels with 16 plain white concrete each: two out of reach at (−3, −50, 0) and (−3, −50, 1), and one on accessible ground at (−27, −60, 0). Keep the chunks loaded through an Atlas scan. Start with default source weights, no elytra and no other white concrete available.

```text
/player RoofAlpha spawn at 0 -60 0
/gamemode survival RoofAlpha
/ltv RoofAlpha inventory
/ltv RoofAlpha enqueue BuildSchematicFlow alt.litematic -9 -60 -8
/ltv RoofAlpha status
```

The two high barrels stayed at 16 each. The ground barrel fell to 7, and all nine cells became white concrete. A navigation failure in the server log can be recoverable; check the final task status. A registered container does not guarantee a viable path.
