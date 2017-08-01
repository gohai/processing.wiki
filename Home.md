## Recipes

### Make the Pi say something

    void say(String what) {
      Process p = exec("/bin/sh", "-c", "pico2wave -w /tmp/out.wav \"" + what + "\" && aplay /tmp/out.wav");
      try {
        p.waitFor();
      } catch (Exception e) {
      }
    }