## Recipes

### Use the LCD panel

In Processing, see: _File_ > _Examples…_ > _Libraries_ > _Hardware I/O_ > **I2CScreen**

(If you're not seeing this example, you probably forgot to install the "Hardware I/O" library in Proessing's Library Manager.)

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

### React to physical buttons or switches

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

_Note: With nothing else connected, certain pins will read back as HIGH (because of an internal pull-up resistor), while others will read back as LOW (because of an internal pull-down resistor). Before using other pins than used in the example above, have a look at [this diagram](http://exploringrpi.com/wp-content/uploads/2016/06/188681-c06f001.png) to see which is the case._

### Light LEDs

    import processing.io.*;
    
    void setup() {
      GPIO.pinMode(4, GPIO.OUTPUT);
      frameRate(1);
    }
    
    void draw() {
      if (frameCount % 2 == 0) {
        // this will be true every other frame (every other second)
        fill(255);
        GPIO.digitalWrite(4, GPIO.HIGH);
      } else {
        fill(204);
        GPIO.digitalWrite(4, GPIO.LOW);
      }
      stroke(255);
      ellipse(50, 50, 75, 75);
    }

![](https://sukzessiv.net/~gohai/p5-arm/recipes/hardware-io-ex1-wiring.png)

_Note: For bigger LEDs this will most likely work even without a resistor without problems._