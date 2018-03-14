### Custom Blocks
Create blocks to be packaged into a resource pack sent to players on a temp web server. This also acts as registry for the blocks.

Textures are placed in your resources under **src/main/resources/assets/textures/blocks/**.

Plugin.yml structure

```yml
name: PluginStuff
main: plugin.stuff
version: pluginStuff
# Content is defined in the plugin.yml
content:
  blocks:
    hard-wood: # Define the block id 
      render-mode: ALL # See RenderModes below
      name: 'Hard Wood' # Set the block name (visible to players)
      sounds: # Define sounds referenced in this file (under sounds section) for block sounds
        break: material-hardwood
        place: material-hardwood
        step: material-hardwood-step
```

### Render Modes
Defining the render mode ALL (the default) specifies that every face of the block is the same texture. For this render mode, the ContentRegistrar will look for <block_id>.png only. For more complex render modes, different textures may be needed such as <block_id>_top.png etc etc. If a texture is not found, a warning will be shown in the console, and an unknown texture will be visible ingame (yellow and black tile)

| Render Mode | Required Textures | Description |
|---|---|---|
| ALL | [ID].png | The default cube all sides are the same |
| TOP | [ID]_top.png & [ID]_side.png | The top texture is the top, everything else is the side texture |
| TOP_BOTTOM | [ID]_top.png, [ID]_bottom.png & [ID]_side.png | The top texture is the top, the bottom is the bottom everything else is the side texture |
| PILLAR | [ID]_end.png & [ID]_side.png | The end texture is used on the top and bottom, everything else is side |
| MANUAL | [ID]_up.png, [ID]_down.png, [ID]_north.png, [ID]_south.png, [ID]_east.png & [ID]_west.png | Every side has it's own texture |
| PEDESTAL | [ID]_top.png, [ID]_bottom.png & [ID]_pillar.png | Custom model with two plates connected by a pillar |
