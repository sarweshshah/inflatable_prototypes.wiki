The second section of the prototype consists of the pneumatics, which control how air flows in and out of our inflatable. The diagram below shows the basic connection and airflow in v2.0. In subsequent versions, a vacuum pump and valves are used for more control.

|Pneumatic Diagram v3.0|
|-|
|![Pneumatics diagram](https://github.com/sarweshshah/inflatable_prototypes/blob/main/v3_pressure_sensing/images/v3%20pneumatic%20connection.png)|

## Pneumatic Components
* 1 x 12V DC Solenoid Air Pump
* 1 x HX710B Pressure Sensor
* 4 mm OD, 2 mm ID silicone air tube
* Inflatable (using latex party balloons for testing)

## DC Solenoid Air Pump

## HX710B Pressure Sensor 
The module has four connection points, viz. **VCC** (+5V), **GND** (0V), **OUT** (DATA), and **SCK** (CLOCK). There’s no programming required for the internal registers of the HX710B chip because all controls are through the pins. Input selection and output data rate selection are controlled by the number of input SCK pulses.

* Operating Voltage: 5V
* Output Voltage: 0-6.4V (limited to 5V)
* Max Operating Current: 1.5 mA
* Connecting Hose OD: 2.5 mm
* Pressure measurement range: 0-5.8 psi or 0-40 kPa (1 psi = ~6894.76 Pascal)

No library specific for this pressure sensor exists but the same HX711 library for weight sensors can be used. The HX711 and HX710B are both 24-bit analog-to-digital converters and provide the same pulse outputs. However, the original HX711 library gives out raw ADC (analog DC) values and not pressure. This needed to be accommodated in our library but first lets understand the how the voltage output works.

The HX710B module consists of a MPS20N0040D Pressure Transducer, signal amplifier with a gain of 128 and a 24-bit analog-to-digital converter (ADC). The transducer output voltage values, which have a 50mV range, can measure pressure range of 40 kPa. Thus, when applying 5V to the sensor, we get a possible response of 0V to (128 * 50mV) 6.4V. Thus, under the assumption of linearity (common for pressure transducers), the response of the MPS20N0040D can be approximated using a slope and intercept relationship between electrical signal and measured pressure:
```
P = Vr/S + b/S
```
where the voltage outputted by the pressure sensor, Vr, ranges from 0V - 6.4V. The variable S is the sensitivity of the system, assumed to be 50mV/40kPa based on the datasheet, and b is the DC offset assumed to be +25mV. The HX710B limits the response to 5V, so the effective range is limited as such. In observation of the plot above, the working range of the pressure transducer can be approximated between -20kPa and 12 kPa. This is the expected response recordable by the ADC. The theoretical response of MPS20N0040D Pressure Transducer is shown in the plot below:

![Pressure and Vout plot](https://images.squarespace-cdn.com/content/v1/59b037304c0dbfb092fbe894/1591400681412-ABL78M6UG99U95SLQ5X6/mps20N0040D_theoretical_curve.png?format=2500w)

To gain in-depth knowledge about the working of HX710B, visit [this blog](https://www.teachmemicro.com/arduino-pressure-sensor-tutorial) & this [explanation for calibration of sensor](https://makersportal.com/blog/2020/6/4/mps20n0040d-pressure-sensor-calibration-with-arduino).
To buy it online, visit this [purchase link](https://robu.in/product/hx710b-air-pressure-0-40kpa-sensor-module/)