
# Welcome to the BlueVGA wiki!
This Library is used to display regular (ASCII) and graphical characters to a VGA monitor, using the well known Bluepill board (STM32F103C8T6).
A Timer is used to run the VGA driver routine by interrupting your Arduino Sketch execution, in a very similar way to how a preemptive system works.
The VGA Timer execution has always execution precedence over your Arduino Sketch.

## Using the library
First of all, this library can be used with Arduino IDE or PlatformIO IDE. The code runs on a Bluepill STM32F103C8 or any other compatible STM32F103Cx board.

To install this library there are two ways: 
1. To install it by using the Library Manager Menu Option on the Arduino IDE, by searching for BlueVGA.
2. To install it by downloading its code and copying it to your library directory for your Arduino environment.

## About coding
The VGA driver is automatically activated by just creating an instance of BlueVGA class, like the example bellow:

`#inclue `

