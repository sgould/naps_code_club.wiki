This week we're going to explore communicating with the Arduino from your computer via the USB port. This is called a serial interface---and is the same interface used to load programs onto the Arduino in the first place. We have pre-loaded a mastermind guessing game on your Arduino. 

1. Plug the Arduino into your computer. You should see a flashing sequence on the LEDs.

2. Open CodeBender in your Chrome browser (replace `*NAPS_PASS_WORD*` with the password provided for the NAPS Code Club):

```https://edu.codebender.cc/class/*NAPS_PASS_WORD*```

3. Open a serial interface by clicking on the Serial Monitor button:
![](https://github.com/sgould/naps_code_club/blob/master/images/serial.png)

4. Instructions should come up in the Serial Monitor window. You can now play a game of mastermind. Press the reset button on the Arduino to re-start the game.

**Now let's start writing code...**

***

## Hello World

TODO

```
void setup() {
  // initialize serial port and wait for it to open
  Serial.begin(9600);
  while (!Serial) {
    // do nothing
  }
}

void loop() {
  // print message and wait for reply
  Serial.println("What is your name?");
  while (Serial.available() == 0) {
    // do nothing
  }

  // get the reply
  String name = Serial.readString();
  Serial.println("Hello " + name);
}
```

Instead of having to type in all this code yourself you can download it (with a few extra bells and whistles) from this link: https://raw.githubusercontent.com/sgould/naps_code_club/master/lessons/week2/week2.ino

Then click the
![](https://github.com/sgould/naps_code_club/blob/master/images/menu.png) button and choose Load to read in the file into CodeBender. Compile it and upload it to the Arduino.

## Inputting Strings and Numbers

TODO

```
String text = Serial.readString();
```

```
int number = Serial.parseInt();
```

## Generating Random Numbers

TODO

## Write Your Own Guessing Game

TODO
