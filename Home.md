## Recipes

### Use the LCD panel

In Processing, see: _File_ > _Examples…_ > _Libraries_ > _Hardware I/O_ > **I2CScreen**

What is inside `draw` gets copied to the LCD, using the `sendImage` method. Modify `draw` to change what gets shown. For a listing of Processing's drawing functions, have a look at the [Reference](https://processing.org/reference/).

### Make the Pi say something

    void say(String what) {
      Process p = exec("/bin/sh", "-c", "pico2wave -w /tmp/out.wav \"" + what + "\" && aplay /tmp/out.wav");
      try {
        p.waitFor();
      } catch (Exception e) {
      }
    }