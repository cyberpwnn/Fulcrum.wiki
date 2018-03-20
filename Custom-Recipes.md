### Shaped Recipes
Shaped recipes require structure and must be in the same order when crafted
```java
// Define the result and the structure
new CustomShapedRecipe(new BlockSteel(), "BAB", "BAB", "BAB")
    .addIngredient("A", new ItemSteelIngot())
    .addIngredient("B", Material.IRON_INGOT));

// 2x2
new CustomShapedRecipe(new BlockSteel(), "BA", "AB")
    .addIngredient("A", new ItemSteelIngot())
    .addIngredient("B", new BlockType(Material.INK_SAC, 4)));

// Door?
new CustomShapedRecipe(new SteelDoor(), "AA", "AA", "AA")
    .addIngredient("A", new ItemSteelIngot());
```

### Shapeless Recipes
Shapeless can only have up to 9 ingredients. Shapeless recipes dont need a shape as it's just a list of recipes required
```java
new CustomShapelessRecipe(new ItemSteelIngot())
    .addIngredient(Material.IRON_INGOT)
    .addIngredient(new BlockType(Material.DIRT, 1))
    .addIngredient(new BlockRubble())
    .addIngredient(new ItemPageFragment());
```