## Pneumatic Components
* 1 x 12V DC Solenoid Air Pump
* 1 x HX710B Air Pressure Sensor
* 4 mm OD, 2 mm ID silicone air tube


|Pneumatic Diagram|
|-|
|![Pneumatics diagram](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v2_continuous_blowing/images/Continuous%20Pumping.png)|

### HX710B Air Pressure Sensor 
A pressure sensor is a device for pressure measurement of gases or liquids. The pressure is an expression of the force required to stop a fluid from expanding and is usually stated in terms of force per unit area. A pressure sensor usually acts as a transducer, it generates a signal as a function of the pressure imposed. 
* Operating Voltage: 5V
* Max Operating Current: 1.5 mA
* Connecting Hose OD: 2.5 mm
* Pressure measurement range: 0-5.8 psi or 0-40 kPa

The HX710B pressure sensor module has a published measurement range of 0-5.8 psi. The unit psi is an imperial measurement which stands for pounds per square inch. If the psi unit is converted to the SI unit Pascal (PA), then measurement range of the pressure sensor denotes 0-40 kPa (1 psi is equal to about 6894.76 Pascal).

In order to play with the module you need to know how to connect it up and how to get the electrical signal from it and how to interpret that electrical signal output with a microcontroller so that you can read the result and act upon it. As you might have noticed, the pressure sensor module has 4 connection points viz. VCC (+5V), GND (0V), OUT (DATA), and SCK (CLOCK). There’s no programming required for the internal registers of the HX710B chip because all controls are through the pins. Nonetheless the hardest part is figuring out the mystic communication protocol as the digital interface is not an I2C type.

[Purchase Link](https://robu.in/product/hx710b-air-pressure-0-40kpa-sensor-module/)