## Recipes

### Using the LCD panel

In Processing, see: _File_ > _Examples…_ > _Libraries_ > _Hardware I/O_ > **I2CScreen**

(If you're not seeing this example, you probably forgot to install the "Hardware I/O" library in Processing's Library Manager.)

What is inside `draw` gets copied to the LCD, using the `sendImage` method. Modify `draw` to change what gets shown. For a listing of Processing's drawing functions, have a look at the [Reference](https://processing.org/reference/).

![](https://sukzessiv.net/~gohai/p5-arm/recipes/small-displays-ex1-wiring2.png)

### Using dithering for half-tone graphics

Since the LCD can display pixels in black and white only, the following function helps us out with [[Atkinson dithering|http://www.tannerhelland.com/4660/dithering-eleven-algorithms-source-code/]]:

    void dither(PImage img) {
      img.loadPixels();
    
      for (int y=0; y < img.height; y++) {
        for (int x=0; x < img.width; x++) {
          // set current pixel and error
          float bright = brightness(img.pixels[y*img.width+x]);
          float err;
          if (bright <= 127) {
            img.pixels[y*img.width+x] = 0x000000;
            err = bright;
          } else {
            img.pixels[y*img.width+x] = 0xffffff;
            err = bright-255;
          }
          // distribute error
          int offsets[][] = new int[][]{{1, 0}, {2, 0}, {-1, 1}, {0, 1}, {1, 1}, {0, 2}};
          for (int i=0; i < offsets.length; i++) {
            int x2 = x + offsets[i][0];
            int y2 = y + offsets[i][1];
            if (x2 < img.width && y2 < img.height) {
              float bright2 = brightness(img.pixels[y2*img.width+x2]);
              bright2 += err * 0.125;
              bright2 = constrain(bright2, 0.0, 255.0);
              img.pixels[y2*img.width+x2] = color(bright2);
            }
          }
        }
      }
    
      img.updatePixels();
    }

You can use it like this:

    void draw() {
      // regular drawing code goes here
    
      // this makes a copy of what was drawn so far
      PImage bw = get();
      // convert it to black & white
      dither(bw);
      image(bw, 0, 0);
      // and send it to the LCD
      oled.sendImage(bw);
    }

### Making the Pi say something

    void say(String what) {
      Process p;
      try {
        if (PApplet.platform == MACOSX) {
          p = exec("/bin/sh", "-c", "say \"" + what + "\"");
          p.waitFor();
        } else if (PApplet.platform == LINUX) {
          p = exec("/bin/sh", "-c", "pico2wave -w /tmp/out.wav \"" + what + "\" && aplay /tmp/out.wav");
          p.waitFor();
        } else if (PApplet.platform == WINDOWS) {
          println(what);
        }
      } catch (Exception e) {
      }
    }

### Talking with other sketches on the local network

Install the following libraries in the Library Manager: _UDP_

    import hypermedia.net.*;
    
    UDP udp;
    
    void setup() {
      // 6000 is the port number, this could be a different one, but needs to be > 1024
      udp = new UDP(this, 6000);
      udp.listen(true);
      // this sends "Hello" to everyone else on the local network that is listening
      udp.send("Hello", "192.168.2.255", 6000);
    }
    
    void draw() {
    }
    
    void mousePressed() {
      udp.send("Hello again", "192.168.2.255", 6000);
    }
    
    void receive(byte[] data, String ip, int port) {
      // this gets called when a message got received
      String msg = new String(data);
      println(ip + " said: " + msg);
    }

[[https://pastebin.com/jcTRiR6w|https://pastebin.com/jcTRiR6w]]

### Detecting faces using the camera module

Install the following libraries in the Library Manager: _GL Video_, _OpenCV for Processing_

    import gohai.glvideo.*;
    import gab.opencv.*;
    import java.awt.Rectangle;

    GLCapture camera;
    OpenCV opencv;

    void setup() {
      size(320, 240, P2D);
      // start the camera
      String[] devices = GLCapture.list();
      camera = new GLCapture(this, devices[0], 320, 240, 25);
      camera.start();
      // load OpenCV
      opencv = new OpenCV(this, 320, 240);
      opencv.loadCascade(OpenCV.CASCADE_FRONTALFACE);  
    }
    
    void draw() {
      background(0);
      if (camera.available()) {
        camera.read();
        opencv.loadImage(camera);
        image(camera, 0, 0);
      }
    
      Rectangle[] faces = opencv.detect();
      println(faces.length + " faces detected");

      // you can get the positions by looking through the faces array like so
      for (int i=0; i < faces.length; i++) {
        int x = faces[i].x + faces[i].width/2;
        int y = faces[i].y + faces[i].height/2;
        println("There is a face at " + x + "/" + y);
      }
    }

_Besides faces, the OpenCV library also comes with these other classifiers that can be experimented with: OpenCV.CASCADE_CLOCK, OpenCV.CASCADE_EYE, OpenCV.CASCADE_FULLBODY, OpenCV.CASCADE_LOWERBODY, OpenCV.CASCADE_MOUTH, OpenCV.CASCADE_NOSE, OpenCV.CASCADE_PEDESTRIAN, OpenCV.CASCADE_PEDESTRIANS, OpenCV.CASCADE_PROFILEFACE, OpenCV.CASCADE_RIGHT_EAR, OpenCV.CASCADE_UPPERBODY_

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

_Note: With nothing else connected, certain pins will read back as HIGH (because of an internal pull-up resistor), while others will read back as LOW (because of an internal pull-down resistor). Before using other pins than used in the example above, have a look at [this diagram](http://exploringrpi.com/wp-content/uploads/2016/06/188681-c06f001.png) to see which is the case._

### Lighting LEDs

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

### Moving small servo motors

    import processing.io.*;
    
    SoftwareServo servo;
    
    void setup() {
      size(300, 100);
      servo = new SoftwareServo(this);
      servo.attach(4);
    }
    
    void draw() {
      background(255);
      float angle = 90 + sin(frameCount/100.0) * 85;
      servo.write(angle);
      float x = map(angle, 0, 180, 0, width);
      line(x, 0, x, height);
    }

![](https://sukzessiv.net/~gohai/p5-arm/recipes/hardware-io-ex17-wiring2.png)

### Detecting the presence of magnets

Works like [buttons and switches](#reacting-to-physical-buttons-or-switches), but just using a small glass tube, which conducts when a permanent magnet is nearby. (Very handy.)

![](https://standexelectronics.com/wp-content/uploads/reed-switch-ksk-1a52-sm.png)

### Using a receipt printer

Install the following libraries in the Library Manager: _Simple Receipt Printer_

In Processing, see: _File_ > _Examples…_ > _Contributed Libraries_ > _Simple Receipt Printer_ > **ReceiptPrinter**

For best results, use a 9V or 12V power supply.

![](https://sukzessiv.net/~gohai/p5-arm/recipes/small-displays-ex8-wiring.png)