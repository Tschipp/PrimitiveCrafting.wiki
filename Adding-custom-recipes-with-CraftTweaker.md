You can add or remove primitive crafting recipes using CraftTweaker.

# Methods
```
/**
 * Adds a primitive recipe.
 */
mods.primitivecrafting.addRecipe(IIngredient a, IIngredient b, IItemStack output)
```

```
/**
 * Removes a primitive recipe. The ingredients and outputs must be 
 * exactly like in the recipe that you want to remove.
 */
mods.primitivecrafting.removeRecipe(IIngredient a, IIngredient b, IItemStack output)
```

# Examples
## Adding recipes
```
mods.primitivecrafting.addRecipe(<minecraft:egg>, <minecraft:wooden_pressure_plate>, <minecraft:sponge> * 4);
mods.primitivecrafting.addRecipe(<minecraft:apple> * 3, <minecraft:stone:3>, <minecraft:arrow>);
mods.primitivecrafting.addRecipe(<ore:plankWood>, <minecraft:gold_ingot>, <minecraft:sign>);
mods.primitivecrafting.addRecipe(<forge:bucketfilled>.withTag({FluidName: "blood", Amount: 1000}), <forge:bucketfilled>.withTag({FluidName: "honey", Amount: 1000}), <minecraft:pumpkin> * 4);
```

If you want to use liquids, you must put them in containers, like buckets. You may **not** do this:
```
mods.primitivecrafting.addRecipe(<liquid:water>, <liquid:lava>, <minecraft:obsidian>);
```
You should do this:
```
mods.primitivecrafting.addRecipe(<minecraft:water_bucket>, <minecraft:lava_bucket>, <minecraft:obsidian>);
```

## Removing Recipes
```
mods.primitivecrafting.removeRecipe(<minecraft:chest>, <minecraft:tripwire_hook>, <minecraft:trapped_chest>);
mods.primitivecrafting.removeRecipe(<minecraft:egg> * 3, <minecraft:stone:3>, <minecraft:sponge> * 4);
mods.primitivecrafting.removeRecipe(<ore:plankWood> * 2, <ore:dyeOrange>, <minecraft:wool:8>);
mods.primitivecrafting.removeRecipe(<forge:bucketfilled>.withTag({FluidName: "blood", Amount: 1000}), <forge:bucketfilled>.withTag({FluidName: "honey", Amount: 1000}), <minecraft:pumpkin> * 4);
```
