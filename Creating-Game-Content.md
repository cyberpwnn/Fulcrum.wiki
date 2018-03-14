### Custom Sounds
Create sounds to be packaged into a resource pack sent to players on a temp web server. 

Sounds are placed in your resources under **src/main/resources/assets/sounds/**. Sub folders are allowed.

Plugin.yml structure

```yml
name: PluginStuff
main: plugin.stuff
version: pluginStuff
# Content is defined in the plugin.yml
content:
  sounds:
    # This is a sound for hard wood
    material-hardwood:
      volume: 0.8f # Suggested Volume
      pitch: 1f # Suggested pitch
      subtitle: 'Hard Wood' # Subtitle if they are on for the client
      # Define resources (sound files for this sound to randomly pick one)
      # You can automate this partially if you have a lot of sound files
      # such as break1.ogg break2.ogg, etc. Automate by using break<1-2>.ogg
      resources: 
      - 'wood/wood_walk<1-11>'
      - 'wood/deckwood_run3'
    material-hardwood-step: 
      # You can also copy a previous sound's properties and override them
      copy: material-hardwood
      volume: 0.3f
      pitch: 1.2f
```