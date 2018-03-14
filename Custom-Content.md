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