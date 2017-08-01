## Recipes

### Use the LCD panel

In Processing, see: _File_ > _Examples…_ > _Libraries_ > _Hardware I/O_ > **I2CScreen**

What is inside `draw` gets copied to the LCD, using the `sendImage` method. Modify `draw` to change what gets shown. For a listing of Processing's drawing functions, have a look at the [Reference](https://processing.org/reference/).

![](https://sukzessiv.net/~gohai/p5-arm/recipes/small-displays-ex1-wiring2.png)

### Make the Pi say something

    void say(String what) {
      Process p = exec("/bin/sh", "-c", "pico2wave -w /tmp/out.wav \"" + what + "\" && aplay /tmp/out.wav");
      try {
        p.waitFor();
      } catch (Exception e) {
      }
    }

### Reacting to physical buttons or switches

    import processing.io.*;

    void setup() {
      GPIO.pinMode(4, GPIO.INPUT);
    }
    
    void draw() {
      if (GPIO.digitalRead(4) == GPIO.LOW) {
        println("Button pressed");
      } else {
        println("Button not pressed");
      }
    }

![](https://sukzessiv.net/~gohai/p5-arm/recipes/hardware-io-ex4-wiring.png)