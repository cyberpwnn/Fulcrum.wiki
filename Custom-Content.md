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
[04:27:12 INFO]: Registering Fulcrum
[04:27:12 INFO]:  Registering 2 Sounds
[04:27:12 INFO]:  Registering Sounds PASS 1
[04:27:12 INFO]:   Registered Plugin Sound: fulcrum.material.hardwood v:0.8 p:1.0 r:12 s:Hard Wood
[04:27:12 INFO]:  Registering Sounds PASS 2
[04:27:12 INFO]:   Registered Plugin Sound: fulcrum.material.hardwood.step v:0.3 p:1.2 r:12 s:Hard Wood
[04:27:12 INFO]:  Registering 1 Blocks
[04:27:12 INFO]: Registered BLOCK hard_wood to 0
[04:27:12 INFO]: 1 of 1561 total predicates generated (0% Utilization)
[04:27:13 INFO]: Reading 549 default sound entries
[04:27:13 INFO]: Remapped Sound material.metal.break
[04:27:13 INFO]: Remapped Sound material.metal.step
[04:27:13 INFO]: Remapped Sound material.metal.place
[04:27:13 INFO]: Remapped Sound material.metal.hit
[04:27:13 INFO]: Remapped Sound material.hoe.till
[04:27:13 INFO]: Remapped Sound material.metal.fall
[04:27:13 INFO]: Registering 2 custom sounds
[04:27:13 INFO]: Registering Sound: fulcrum.material.hardwood.step
[04:27:13 INFO]: Registering Sound: fulcrum.material.hardwood
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_all.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_bottom_top.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_column.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_cube_top.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\fulcrum_pedistal.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\block\hard_wood.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\item\diamond_hoe.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\models\item\diamond_hoe_super.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\silent.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\deckwood_run3.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk1.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk10.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk11.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk2.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk3.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk4.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk5.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk6.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk7.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk8.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds\fulcrum\wood\wood_walk9.ogg
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\sounds.json
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\hard_wood.png
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\mob_spawner.png
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\textures\blocks\unknown.png
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\assets\minecraft\textures\items\unknown.png
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\pack.mcmeta
[04:27:13 INFO]: Zipping plugins\Fulcrum\temp\pack.png
```