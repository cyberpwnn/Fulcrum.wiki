Custom sounds make the game feel alive. Especially if you have custom blocks and other content.

### File Structure
You need to add your sounds to your project resources **Make sure you have .ogg files set to be exported in maven**
```
src/main/resources
  assets/
    sounds/
      you.ogg
      also-you.ogg
      also/
        could/
          be/
            you.ogg
```

### Basic Custom Sounds
Class: **com.volmit.fulcrum.custom.CustomSound**
```java
import com.volmit.fulcrum.custom.CustomSound;

public class MyCoolSound extends CustomSound
{
    public MyCoolSound()
    {
        // Shown in the sounds.json
        super("this.is.your.sound.node");
		
        setSuggestedVolume(1f);
        setSuggestedPitch(1.5f);
        setSubtitle("Did you heard dat?");
		
        // Adds /assets/sounds/hear/that.ogg
        addSound("hear/that");
		
        // Adds /assets/sounds/multiple2.ogg
        // Adds /assets/sounds/multiple3.ogg
        // Adds /assets/sounds/multiple4.ogg
        // Adds /assets/sounds/multiple5.ogg
        // Adds /assets/sounds/multiple6.ogg
        // Adds /assets/sounds/multiple7.ogg
        addSound("multiple$", 2, 7);
    }
}
```

### Sounds for Blocks
How many different sounds do blocks use again? Step? Break? Pickup??? Place? Dig?

Using block sounds the following will happen
* You define a "soft" sound
* You define a "hard" sound

This sound converts those two resources into 5 different sounds
* your.node.**step**: Using SOFT 0.4V 1.3P
* your.node.**break**: Using HARD 1V 1P
* your.node.**place**: Using HARD 1V 1P
* your.node.**dig**: Using SOFT 0.6V 0.4P
* your.node.**pickup**: Using SOFT 0.6V 1.5P

Class: **com.volmit.fulcrum.custom.MultiCustomSound**

```java
import com.volmit.fulcrum.custom.MultiCustomSound;

public class MyCoolSound extends MultiCustomSound
{
    public MyCoolSound()
    {
        // Shown in the PREFIX sounds.json
        super("my.material");
		
        // Adds resource to my.material.break
        // Adds resource to my.material.place
        addHard("block/something");
				
        // Adds resource to my.material.step
        // Adds resource to my.material.dig
        // Adds resource to my.material.pickup
        addSoft("block/somethingsoft");
		
        // Guess what these do
        addHard("block/multi", 1, 5);
        addSoft("block/multi", 6, 11);
    }
}
```