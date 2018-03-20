### File Structure
You need to add your textures and optionally models to your project resources **Make sure you have .png and .json files set to be exported in maven**
```
src/main/resources
  assets/
    textures/
      items/
        item_id.png # MUST BE ITEM ID EXACTLY
```
If you are using multiple layers, the structure should be 
```
src/main/resources/assets/textures/items/
  item_id_0.png
  item_id_1.png
  item_id_2.png
  item_id_3.png
```

### Define your Item
```java
import com.volmit.fulcrum.custom.CustomItem;
import com.volmit.fulcrum.custom.MultiCustomSound;

public class MyItem extends CustomItem
{
    public MyItem()
    {
        super("ruby");

        // Give it a name
        setName("Ruby");
		
        // You can use block sounds to get the pickup sound
        setPickupSound(new MyBlockSound().get("pickup"));
		
        // Or just use a basic sound
        setPickupSound(new SomePickupSound());
		
        //Set enchanted effect just like blocks
        setEnchanted(true);
		
        // Default is 1
        // Setting it to 3 expects
        // ruby_0.png
        // ruby_1.png
        // ruby_2.png
        setLayers(3);
    }
}
```