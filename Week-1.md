This week we will be programming Arduino Nano boards.

![](https://github.com/sgould/naps_code_club/blob/master/images/arduino_nano.jpg)

Code for Arduinos is written in the C programming language. To get the code onto
the board you must first compile it ![](https://github.com/sgould/naps_code_club/blob/master/images/compile.png)
and then upload it to you board ![](https://github.com/sgould/naps_code_club/blob/master/images/upload.png). Of course the board must first be connected to your computer via the USB port. Make sure you have the right board (sometimes called device) selected and the Chrome CodeBender app installed. You will get an error message if your code fails to compile or can't be uploaded.

Try the compile and upload the following program to make an LED flash.

```
const int RED_PIN = 12;
 
void setup() {
  // set up LEDs as output and turn off
  pinMode(RED_PIN, OUTPUT);
  digitalWrite(RED_PIN, LOW);
}

void loop() {
  // flash red LED
  digitalWrite(RED_PIN, HIGH);
  delay(1000);
  digitalWrite(RED_PIN, LOW);
  delay(1000);
}
```

Note that the semi-colons (`;`) at the end of each line are important and so are the braces (`{}`) around code. The code is also case-sensitive so be careful with capital and lowercase letters. Unlike Python, which you may have already learned, white-space is not important in C programming. Everything after `//` is treated as a comment and will be ignored by the compiler (but is useful for programmers to document what they are doing).

Once you have your code working try flash the LED at a different rate.

Now try change which LED flashes or flash the LEDs in interesting patterns. The other LEDs are connected as follows:
```
const int RED_PIN = 12;
const int YELLOW_PIN = 10;
const int GREEN_PIN = 8;
const int BLUE_PIN = 6;
```

You can save your code to your computer by clicking the ![](https://github.com/sgould/naps_code_club/blob/master/images/menu.png) button and choosing Save.