This document provides helpful hints and reminders for NAPS Code/Robotics Club. It is not intended to be a comprehensive source of information. You can cut-and-paste code from this page to reduce the amount of typing that you have to do by going to

```
https://github.com/sgould/naps_code_club/wiki/cheatsheet
```

# Arduinos

We will be using two different types of Arduino microcomputers. The first is an Arduino Nano (**Arduino Nano w/ ATmega328**). We have wired four LEDs onto the board, two buttons and a 4-digit display. The second is a littleBits Arduino board (**Arduino Leonardo**). It allows you to interface with other littleBits components. The Arduino Nano can be powered from the USB port but the littleBits Arduino requires a separate source of power. Both Arduinos are programmed by connecting them to a computer via the USB port and uploading a program. They keep the last program that was uploaded.

![](https://github.com/sgould/naps_code_club/blob/master/images/arduino.jpg)

## C Programming

We write code for the Arduino in the C programming language. This is a little more complicated than block programming or even Python. In C programs are *compiled* before they can be run. Compiling a program may produce errors (sometimes called *syntax errors*) that you need to fix before your code will run. The following list of things will help reduce the errors in your code:

* Statements in C end in a `;` (semi-colon)
* Keywords, function names and variable names) are case-sensitive
* Multiple statements should be wrapped in braces `{ }` (curly brackets)
* Comments start with `//` and the rest of the line is then ignored by the compiler
* Whitespace (e.g., indentation at the beginning of a line) does not matter in C but will help make your code more readable; you do need to put spaces between words
* `if`, `for` and `while` statements (which result in conditional execution and loops) can be nested (i.e., put one inside the other)
* Some of the important keywords and symbols in C are: `break`, `case`, `char`, `const`, `continue`, `default`, `else`, `float`, `for`, `if`, `int`, `return`, `switch`, `void`, `while`, `\\`, `*`, `;`, `{ }`, `( )`, `[ ]`, `.`, `&`. You should know what most of these mean, and may encounter others in code that you look at from time-to-time. Many maths symbols have the usual meaning: `+`, `-`, `*`, `/` and `=`. Comparison and logical operators are a little different: `==` (is equal to), `!=` (is not equal to), `<=` (is less than or equal to), `>=` (is greater than or equal to), `&&` (logical and), `||` (logical or).

## Structure of Ardunio Code

Programs for Arduino are sometimes called a *Sketch* and have the following basic structure:

```
// global variables and other useful functions go here

void setup()
{
    // code run once when the board is first powered or reset
    // often used to set up hardware and serial interfaces
}

void loop()
{
    // code that keeps repeating every time the function finishes
}
```

There can be only one `setup()` function and one `loop()` function in your program, so when you cut-and-paste code snippets below make sure to put the code between the braces (`{` and `}`) of these functions, if they're already there.

## CodeBender

To compile code and upload it to the Arduino we will use CodeBender. You can access CodeBender from the following URL. Replace `*NAPS_PASS_WORD*` replaced with the password provided for Code Club.
```
https://edu.codebender.cc/class/*NAPS_PASS_WORD*
```

Make sure your also have the CodeBender App installed on your Chromebook. You can get it from the Chrome store.

To get the code onto the Arduino you must first connect the board to your computer via the USB port (and make sure it's powered if using the littleBits board). You then need to compile your code ![](https://github.com/sgould/naps_code_club/blob/master/images/compile.png)
and upload it ![](https://github.com/sgould/naps_code_club/blob/master/images/upload.png). Make sure you have the right board (sometimes called device) selected. You will get an error message if your code fails to compile or can't be uploaded.

You can save your code to your computer by clicking the ![](https://github.com/sgould/naps_code_club/blob/master/images/menu.png) button and choosing *Save*. Previously saved code can be loaded into CodeBender by clicking the ![](https://github.com/sgould/naps_code_club/blob/master/images/menu.png) button and choosing *Load*.

## Serial Communications

Communication between the Arduino and your computer can be done via the serial interface. Click 
![](https://github.com/sgould/naps_code_club/blob/master/images/serial.png) to open the *Serial Monitor*. Then click *Connect* to connect to your Ardunio. Click *Disconnect* when your finished.

# Code Examples

## Flashing LED

```
const int RED_PIN = 12;

void setup() 
{
    pinMode(RED_PIN, OUTPUT);
    digitalWrite(RED_PIN, LOW); 
}

void loop()
{
    digitalWrite(RED_PIN, HIGH);
    delay(1000);
    digitalWrite(RED_PIN, LOW);
    delay(1000);
}
```

## Serial Communications

### Hello World

```
void setup() {
    // initialize serial port and wait for it to open
    Serial.begin(9600);
    while (!Serial) {
        // do nothing while waiting for computer
    }

    // print hello message
    Serial.println("Hello");
}

void loop()
{
    // do nothing
}
```

### Reading an Integer

The following code snippet shows you how to read a single integer (i.e., whole number) from the serial interface. It assumes that the serial interface has been initialized like in the Hello World example.

```
    // wait for serial input
    while (Serial.available() == 0) {
        // do nothing
    }

    // get the number
    int number = Serial.parseInt();
    // clear the buffer
    while (Serial.available() > 0) {
        Serial.read();
    }

    // write the number that was read
    Serial.println("You entered " + String(number));
    Serial.flush();
```

### Reading Text

```
void loop()
{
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

## Generating Random Numbers

```
int secret_number;

void setup() 
{
    // choose a random number between 1 and 10
    randomSeed(analogRead(0));
    secret_number = random(10) + 1;
}
```
## Buttons

Buttons are connected to digital inputs. The following code shows you how to check if a button is pressed. 

```
const int LEFT_BUTTON = A5; // left button pin
const int RIGHT_BUTTON = 4; // right button pin

void setup() 
{
    // setup button pins as input
    pinMode(LEFT_BUTTON, INPUT_PULLUP);
    pinMode(RIGHT_BUTTON, INPUT_PULLUP);
}

void loop()
{
    // check if left button is down
    if (digitalRead(LEFT_BUTTON) == LOW) {
      
        // do something

        // wait for button to be released
        while (digitalRead(LEFT_BUTTON) == LOW) {
            delay(1);
        }
    }
}
```

## Controlling Motors and Servos

When a voltage is applied to a motor is spins around and around whereas when a voltage is applied to a servo is turns to a specific location (and stops). The higher the voltage the faster a motor will spin; the higher the voltage the further a servo will turn. The littleBits motor (o25) and servo (o11) should be connected to **analog** outputs and the motor set to **ccw** or **cw** for turning anti-clockwise to clockwise, respectively. The furthest the servo can turn is 180 degrees (corresponding to an analog output value of `255`).

```
const int MOTOR_PIN = 9;
const int SERVO_PIN = 5;

void setup() 
{
    pinMode(MOTOR_PIN, OUTPUT);
    analogWrite(MOTOR_PIN, 0);
    pinMode(SERVO_PIN, OUTPUT);
    analogWrite(SERVO_PIN, 0);
}

void loop() 
{
    // motor stopped and servo at 0 degrees
    analogWrite(MOTOR_PIN, 0);
    analogWrite(SERVO_PIN, 0);
    delay(2000);
    // motor half speed and servo at 90 degrees
    analogWrite(MOTOR_PIN, 128);
    analogWrite(SERVO_PIN, 128);
    delay(2000);
    // motor full speed and servo at 180 degrees
    analogWrite(MOTOR_PIN, 255);
    analogWrite(SERVO_PIN, 255);
    delay(2000);
}
```

### Turning Motor in Either Direction

Setting the littleBits motor (o25) to **var** mode will allow you to turn it in either direction:
* `analogWrite(MOTOR_PIN, 0);` is full speed backwards,
* `analogWrite(MOTOR_PIN, 128);` is stopped, and
* `analogWrite(MOTOR_PIN, 255);` is full speed forwards.

## Proximity Sensor

The littleBits proximity sensor (i8) should be connected to one of the analog inputs (A0 or A1). When read into a variable with `analogRead(A0);` it will return a number from 0 to 1023.

