The second section of the prototype consists of the pneumatics, which control how air flows in and out of our inflatable. The diagram below shows the basic connection and airflow in v2.0. In subsequent versions, a vacuum pump and valves are used for more control.

|Pneumatic Diagram v3.0|
|-|
|![Pneumatics diagram] (https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/v3%20pneumatic%20connection.png)|

## Pneumatic Components
* 1 x 12V DC Solenoid Air Pump
* 1 x HX710B Pressure Sensor
* 4 mm OD, 2 mm ID silicone air tube
* Inflatable (using latex party balloons for testing)

## DC Solenoid Air Pump

## HX710B Pressure Sensor 
A pressure sensor is a device for the pressure measurement of gases or liquids. The pressure is an expression of the force required to stop a fluid from expanding and is usually stated in terms of force per unit area. A pressure sensor usually acts as a transducer, and it generates a signal as a function of the pressure imposed. 
* Operating Voltage: 5V
* Max Operating Current: 1.5 mA
* Connecting Hose OD: 2.5 mm
* Pressure measurement range: 0-5.8 psi or 0-40 kPa

The HX710B pressure sensor module has a published measurement range of 0-5.8 psi. The unit psi is an imperial measurement that stands for pounds per square inch. If the psi unit is converted to the SI unit Pascal (PA), then the measurement range of the pressure sensor denotes 0-40 kPa (1 psi is equal to about 6894.76 Pascal).

To play with the module, you need to know how to connect it up and how to get the electrical signal from it and how to interpret that electrical signal output with a microcontroller so that you can read the result and act upon it. 

As you might have noticed, the pressure sensor module has four connection points, viz. **VCC** (+5V), **GND** (0V), **OUT** (DATA), and **SCK** (CLOCK). There’s no programming required for the internal registers of the HX710B chip because all controls are through the pins. Input selection and output data rate selection are controlled by the number of input SCK pulses.

No library specific for this pressure sensor exists but the same HX711 library for weight sensors can be used. The HX711 and HX710B are both 24-bit analog-to-digital converters and provide the same pulse outputs. However, the original HX711 library gives out raw ADC (analog DC) values and not pressure. These ADC voltage values, which range from 0.5V to 4V, can be linearly mapped to the pressure range of -40 to 40 kPa. After including the voltage sensitivity factor (2^24 for 24 bit) into our equation, the formula goes like this:
```
Pressure = (200 x Voltage) + 500
Voltage = ADCvalue * Sensitivity
Pressure = = 1.430 x 10e-3 * ADCvalue + 500
```

Hence, the HX711 Arduino [library](https://github.com/kurimawxx00/hx710B_pressure_sensor) by @kurimawxx00 was used that gives the output in pascals, mmHg, atm, and psi.

To gain in-depth knowledge about the working of HX710B, visit [this blog](https://www.teachmemicro.com/arduino-pressure-sensor-tutorial).
To buy it online, visit this [purchase link](https://robu.in/product/hx710b-air-pressure-0-40kpa-sensor-module/)