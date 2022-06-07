# Electronics & Circuitry 
Following are the electrical components required to test these iterations. I use Arduino Nano for the sake of compactness but the circuit connections are theoretically the same for any Arduino board.

|Circuit diagram v3.0|
|-|
|![Circuit diagram](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/v3%20circuit%20diagram.png)|

### Electronic Components
* 1 x Arduino Nano
* 12V, 1-2A Power Adaptor
* 1 x TIP122/TIP120 NPN Transistor
* 1 x PN Diode
* 1 * 1k Ohm resistor (brown, black, red, gold)
* Jumper wires

The picture below shows the circuit connections of the electronic components. Below we discuss a few of the electronic components in a bit detail, especially the analog and digital pins of the Arduino Nano and the choice of the transistor over a buck converter.

### Controlling DC solenoid component with Arduino
The air pump(s) in our setup are connected to the analog pins of the Arduino Nano using an NPN Darlington bridge transistor. This is a standard setup for any DC solenoid motor that works on a voltage higher than 5V (max pinout voltage from an Arduino). The diagram above shows the connection between the Arduino, the bridge and the solenoid pump.

It should also be noted that a diode with reverse polarity has been placed between the 12V power supply and ground to prevent any back EMF current flowing into the Arduino and damaging it.

### Connecting Pressure Sensor Module with Arduino
The pressure sensor module requires 5V power supply at its VCC pin and is connected to the analog pins of the Nano. The readings are collected  in the background and pressure is calculated based on calculations indicated in the Pneumatics page of this wiki. We use the HX7108 library to perform these calculations.

# Pneumatics

The second section of the prototype consists of the pneumatics, which control how air flows in and out of our inflatable. The diagram below shows the basic connection and airflow in v2.0. In subsequent versions, a vacuum pump and valves are used for more control.

|Pneumatic Diagram v3.0|
|-|
|![Pneumatics diagram](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/v3%20pneumatic%20connection.png)|

### Pneumatic Components
* 1 x 12V DC Solenoid Air Pump (Double Nozzle)
* 1 x HX710B Pressure Sensor
* 4 mm OD, 2 mm ID silicone air tube
* Inflatable (using latex party balloons for testing)

## DC Solenoid Air Pump
The DC Solenoid pump used in our prototypes takes 12V input and deliver a constant flow rate of 600ml/min. There are two nozzles on the pump where the air enters and leaves the pump respectively. Hence, a single pump can act like a blower and a vacuum pump based on which nozzle is connect to the balloon.

* Operating Voltage: 12V
* Operating Current: 0.3A
* Nozzle outer diameter: 2.5 mm

## HX710B Pressure Sensor 
The module has four connection points, viz. **VCC** (+5V), **GND** (0V), **OUT** (DATA), and **SCK** (CLOCK). There’s no programming required for the internal registers of the HX710B chip because all controls are through the pins. Input selection and output data rate selection are controlled by the number of input SCK pulses.

* Operating Voltage: 5V
* Output Voltage: 500mv
* Gain factor: 128x
* Output Voltage after gain: 0-6.4V (limited to 5V)
* Max Operating Current: 1.5 mA
* Connecting Hose OD: 2.5 mm
* Pressure measurement range: 5.8 psi or 40 kPa (1 psi ≈ 6894.76 Pascal)

No library specific to this pressure sensor exists, but the same HX711 library for weight sensors can be used. The HX711 and HX710B are both 24-bit analog-to-digital converters and provide the same pulse outputs. However, the original HX711 library gives out raw ADC (analog DC) values and not pressure. This needed to be accommodated in our library, but first, let's understand how the voltage output works.

The HX710B module consists of an MPS20N0040D Pressure Transducer, a signal amplifier with a gain of 128, and a 24-bit analog-to-digital converter (ADC). The transducer output voltage values, which have a 50mV range, can measure a pressure range of 40 kPa. Thus, when applying 5V to the sensor, we get a possible response of 0V to (128 * 50mV) 6.4V. Thus, under the assumption of linearity (typical for pressure transducers), the response of the MPS20N0040D can be approximated using a slope and intercept relationship between the electrical signal and measured pressure:
```
P = Vr/µ + b/µ        // Vr, Output voltage by the pressure sensor, ranges from 0V - 6.4V
                      // µ, the sensitivity of the system, assumed to be 5V/40kPa based on the datasheet
                      // b, DC offset, assumed to be ±25mV
```
The HX710B limits the response to 5V, so the effective range is limited. In observation of the plot above, the operating range of the pressure transducer can be approximated between -20kPa and 12 kPa. This is the expected response recordable by the ADC. The theoretical response of the MPS20N0040D Pressure Transducer is shown in the plot below:

![Pressure and Vout plot](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/Transducer%20response%20curve.png)

So finally, the response of the MPS20N0040D transducer can be written in terms of the derived parameters relating to its physical and electrical characteristics:
```
Vr = 5 * Z / (128 * 2^24)            // Z, average values read from the MPS20N0040D transducer
                                     // 5V is the range of the module. 128x gain and 24 bit ADC conversion

(P - 0)/40 = (Vr - 0) / 64 * 10      // Vr, voltage outputted by the MPS20N0040D in V
                                     // P, approximate pressure in kPa
```
If we wanted to go directly from ADC output from the MPS20N0040D breakout board to pressure, it would take the following form:
```
P = (6250 * α * Z) + c       // α = 5 / 2^24, or the resolution of our 24-bit sensor 
                             // constant value c = 1000, derived calibrating transducer at normal atmospheric pressure
                             // P is pressure relative to normal atmospheric pressure in Pa
```

## References 
- [Arduino Pressure Sensor Tutorial by Roland Pelayo](https://www.teachmemicro.com/arduino-pressure-sensor-tutorial) 
- [Hrisko, J. (2020). MPS20N0040D Pressure Sensor Calibration with Arduino, Maker Portal](https://makersportal.com/blog/2020/6/4/mps20n0040d-pressure-sensor-calibration-with-arduino).
- [Purchase link for Pressure Sensing Module](https://robu.in/product/hx710b-air-pressure-0-40kpa-sensor-module/)
- [Purchase link for 12V DC Solenoid Pump](https://robu.in/product/kamoer-12v-0-3a-600ml-min-diaphragm-pump-model-edlp600-12a/)