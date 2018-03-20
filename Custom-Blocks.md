So blocks are very cool. Especially when they are actually spawners :P
### File Structure
You need to add your textures and optionally models to your project resources **Make sure you have .png and .json files set to be exported in maven**
```
src/main/resources
  assets/
    textures/
      blocks/
        block_id.png # MUST BE BLOCK ID EXACTLY
```

### Your custom block
```java
import org.bukkit.block.Block;
import org.bukkit.block.BlockFace;
import org.bukkit.entity.Item;
import org.bukkit.entity.Player;

import com.volmit.fulcrum.custom.CustomBlock;
import com.volmit.fulcrum.custom.ToolLevel;
import com.volmit.fulcrum.custom.ToolType;

public class MyCustomBlock extends CustomBlock
{
    public MyCustomBlock()
    {
        super("block_id");

        // Give it a name
        setName("My Custom Block");

        // Stack size is 64 by default
        setStackSize(16);

        // Use MultiCustomSound
        setSound(new MyCoolSound());
    
        // Yes you can do this even when its placed
        setEnchanted(true);

        // What tool is effective against it?
        setToolType(ToolType.PICKAXE);

        // If the tool is lower than this it wont drop
        setMinimumToolLevel(ToolLevel.STONE);

        // Hard as stone
        setHardness(1.5);
    }

    @Override
    public void onPickedUp(Player player, Item item, boolean cancel)
    {
        // Someone picked up this block in item form
    }

    @Override
    public void onPlaced(Player player, Block block, Block against, BlockFace on, boolean cancel)
    {
        // It was placed
    }

    @Override
    public void onBroke(Player player, Block block, boolean cancel)
    {
        // It was destroyed
    }

    @Override
    public void onStartDig(Player player, Block block, boolean cancel)
    {
        // Someone began to dig it
    }

    @Override
    public void onCancelDig(Player player, Block block)
    {
        // Someone decided to stop digging it
    }
}
```

### Render Modes
You can use multiple textures or new model types
```java
setRenderType(BlockRenderType.ALL);
```

#### Render Type ALL
Requires Textures
* block_id.png

#### Render Type TOP
Requires Textures
* block_id_top.png
* block_id_side.png

#### Render Type TOP_BOTTOM
Requires Textures
* block_id_top.png
* block_id_bottom.png
* block_id_side.png

#### Render Type PILLAR
Requires Textures
* block_id_side.png
* block_id_end.png

#### Render Type PEDESTAL
Requires Textures
* block_id_top.png
* block_id_bottom.png
* block_id_pillar.png

#### Render Type MANUAL
Requires Textures
* block_id_up.png
* block_id_down.png
* block_id_north.png
* block_id_south.png
* block_id_east.png
* block_id_west.png
