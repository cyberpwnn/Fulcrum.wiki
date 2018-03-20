Define your custom inventories as such

### File Structure
You need to add your textures and optionally models to your project resources **Make sure you have .png and .json files set to be exported in maven**
```
src/main/resources
  assets/
    textures/
      inventories/
        inventory_id_top.png # MUST BE ITEM ID EXACTLY + _top
        inventory_id_bottom.png # MUST BE ITEM ID EXACTLY + _bottom
```

### Define your Inventory
```java
import com.volmit.fulcrum.custom.CustomInventory;

public class InventorySmeltery extends CustomInventory
{
    public InventorySmeltery()
    {
        super("smeltery");
		
        // This is also possible
        setEnchantedTop(true);
        setEnchantedBottom(true);
    }
}
```