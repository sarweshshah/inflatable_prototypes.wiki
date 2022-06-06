
Following are the electrical components required to test these iterations. I use Arduino Nano for the sake of compactness but the circuit connections are theoretically same for any Arduino board.

|Circuit diagram v3.0|
|-|
|![Circuit diagram](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/v3%20circuit%20diagram.png)|

## Electronic Components
* 1 x Arduino Nano
* 12V, 1-2A Power Adaptor
* 1 x TIP122/TIP120 NPN Transistor
* 1 x PN Diode
* 1 * 1k Ohm resistor (brown, black, red, gold)
* Jumper wires

The picture below shows the circuit connections of the electronic components. Below we discuss a few of the electronic components in a bit detail, especially the analog and digital pins of the Arduino Nano and the choice of transistor over a buck converter.

### Controlling DC solenoid component with Arduino
The air pump(s) in our setup are connected to the analog pins of the Arduino Nano using an NPN Darlington bridge transistor. This is a standard setup for any DC solenoid motor that works on a voltage higher than 5V (max pinout voltage from an Arduino). The diagram above shows the connection between the Arduino, the bridge and the solenoid pump.

It should also be noted that a diode with reverse polarity has been placed between the 12V power supply and ground to prevent any back EMF current flowing into the Arduino and damaging it.

### Connecting Pressure Sensor Module with Arduino
The pressure sensor module requires 5V power supply at its VCC pin and is connected to the analog pins of the Nano. The readings are collected  in the background and pressure is calculated based on calculations indicated in the Pneumatics page of this wiki. We use the HX7108 library to perform these calculations.
