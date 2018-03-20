Create custom content using fulcrum!

## Add Fulcrum to your project
Fulcrum will be required to be a plugin on the server. Set as provided

#### Maven
```xml
<repository>
  <id>volmit</id>
  <url>http://nexus.volmit.com/content/repositories/volmit</url>
</repository>
<dependency>
  <groupId>com.volmit</groupId>
  <artifactId>Fulcrum</artifactId>
  <version>PICK A VERSION</version>
  <scope>provided</scope>
</dependency>
```

#### Gradle
```gradle
// Fucking later i promise
```

## Create Content
* [Custom Sounds](Custom-Sounds)
* [Custom Blocks](Custom-Blocks)
* [Custom Items](Custom-Items)
* [Custom Inventories](Custom-Inventories)
* Custom Entities
* [Custom Recipes](Custom-Recipes)
* Custom Advancements

## Registry
You need to setup a few things for fulcrum to manage content for you **You do NOT need to depend on fulcrum unless you intend to use it before the server has finished starting up**

#### In your main plugin class
```java
public class You extends JavaPlugin implements Listener
{
    public void onEnable()
    {
        // Register your plugin for events
        // You can also use this if you are lazy Fulcrum.register(this);
        getServer().getPluginManager().registerEvents(this,this);
    }

    @EventHandler
    public void on(ContentRegistryEvent e)
    {
        // Register Blocks
        e.register(new BlockCoolWood());
        e.register(new BlockSteel());
        e.register(new BlockMud());
        e.register(new BlockRubble());

        // Register your custom sounds
        e.register(new SoundPickupPaper());
        e.register(new SoundSteel());
        e.register(new SoundThiccWood());
        e.register(new SoundRubble());
        e.register(new SoundMud());

        // Register your items
        e.register(new ItemSteelIngot());
        e.register(new ItemPageFragment());

        // Got any custom inventories?
        e.register(new InventorySmeltery());
    }

    @EventHandler
    public void on(ContentRecipeRegistryEvent e)
    {
        // You can simply create new custom instances
        // They are just used to reference an already registered object
        // Shapeless recipes
        e.register(new CustomShapelessRecipe(new ItemSteelIngot())
            .addIngredient(Material.IRON_INGOT)
            .addIngredient(Material.COAL)
            .addIngredient(new ItemPageFragment()));
        
        // Shaped recipes
        e.register(new CustomShapedRecipe(new BlockSteel(), "AAA", "BAB", "AAA")
            .addIngredient("A", new ItemSteelIngot())
            .addIngredient("B", Material.IRON_INGOT));
    }
}
```
