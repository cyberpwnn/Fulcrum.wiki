Create Custom content in Fulcrum. Register through the plugin yml! First, be sure to define your content in the plugin yml and place your resources in the correct place.

##### Depend on Fulcrum so you load after Fulcrum does in the plugin.yml
```yml
depend: [Fulcrum]
```

### Define your content in the plugin.yml
```yml
name: YourPlugin
main: com.you.YourPlugin
version: 1.0
depend: [Fulcrum]
commands:
  some-command-of-yours:
    aliases: [alia, s, es]
permissions:
  some.permission.of.yours:
    description: You get the drill
    default: op
# This is where you define content
content:
  sounds:
    material-hardwood:
      volume: 0.8f
      pitch: 1f
      subtitle: 'Hard Wood'
      resources: 
      - 'wood/wood_walk<1-11>'
      - 'wood/deckwood_run3'
    material-hardwood-step: 
      copy: material-hardwood
      volume: 0.3f
      pitch: 1.2f
  blocks:
    hard-wood: 
      render-mode: ALL
      name: 'Hard Wood'
      sounds: 
        break: material-hardwood
        place: material-hardwood
        step: material-hardwood-step
```
See how to add content here
* [Custom Sounds](Custom-Sounds)
* [Custom Blocks](Custom-Blocks)

### Register your plugin
```java
public class YourPlugin extends JavaPlugin
{
    public void onEnable()
    {
        Fulcrum.contentRegistry.register(this);
    }
}
```

That's It!

```
Registering YourPlugin
 Registering 2 Sounds
 Registering Sounds PASS 1
  Registered Plugin Sound: yourplugin.material.hardwood v:0.8 p:1.0 r:12 s:Hard Wood
 Registering Sounds PASS 2
  Registered Plugin Sound: yourplugin.material.hardwood.step v:0.3 p:1.2 r:12 s:Hard Wood
 Registering 1 Blocks
  Registered BLOCK hard_wood to 0
1 of 1561 total predicates generated (0% Utilization)
Reading 549 default sound entries
Remapped Sound material.metal.break
Remapped Sound material.metal.step
Remapped Sound material.metal.place
Remapped Sound material.metal.hit
Remapped Sound material.hoe.till
Remapped Sound material.metal.fall
Registering 2 custom sounds
Registering Sound: fulcrum.material.hardwood.step
Registering Sound: fulcrum.material.hardwood
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_all.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_bottom_top.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_column.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_top.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_pedistal.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\hard_wood.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\item\diamond_hoe.json
Zipping plugins\Fulcrum\temp\assets\minecraft\models\item\diamond_hoe_super.json
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\silent.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\deckwood_run3.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk1.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk10.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk11.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk2.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk3.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk4.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk5.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk6.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk7.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk8.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\yourplugin\wood\wood_walk9.ogg
Zipping plugins\Fulcrum\temp\assets\minecraft\sounds.json
Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\hard_wood.png
Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\mob_spawner.png
Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\unknown.png
Zipping plugins\Fulcrum\temp\assets\minecraft\textures\items\unknown.png
Zipping plugins\Fulcrum\temp\pack.mcmeta
Zipping plugins\Fulcrum\temp\pack.png
```