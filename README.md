# C3-Mini-Sensor-TSL2591-Plug-n-Play-Adapter

<p>
  <img src="./TSL2591%20Plug%20and%20Play%20Adapter%20Front%20View.png" alt="TSL2591 Plug and Play Adapter Front View" width="48%" />
  <img src="./TSL2591%20Plug%20and%20Play%20Adapter%20Back%20View.png" alt="TSL2591 Plug and Play Adapter Back View" width="48%" />
</p>

Carenuity plug-and-play adapter for the Adafruit TSL2591 high dynamic range digital light sensor module.

# Overview 

The TSL2591 is a digital light sensor that measures **brightness** in **lux**. 
It has an extremely wide dynamic range, so the same sensor can measure dim indoor light and bright sunlight. 
It reports lux along with separate ;
- **Full-spectrum**
- **Infrared**
- **Visible light** readings

This PCB carries an **Adafruit TSL2591 sensor** module and plugs directly into the Carenuity headers. 
It follows the Wemos D1 Mini form factor, so it allows easy integration with development platforms such as ESP8266 (D1 Mini), 
C3 Mini and other 3.3V microcontroller systems, with no jumper wires.

# Sensor Features 

- Lux output, which approximates how bright light looks to the human eye
- Separate full-spectrum, infrared and visible light readings
- Very wide dynamic range, from dim light to direct sunlight
- Configurable gain and integration time
- I²C interface

# Specifications

| Parameter | Value | 
|---|---|
| Sensor | TSL2591 on an Adafruit module |
| Output | Lux, full-spectrum, infrared and visible light readings | 
| Measuring range | 	188 µlux to 88,000 lux|
| Dynamic range | 600,000,000:1 | 
| Interface | 	I²C, fixed address `0x29` | 
| Supply and logic level | 	3.3V | 
| Form factor |	Wemos D1 Mini | 
| Dimensions | 	25.6 mm (W) x 28.3 mm (H) | 
| Compatible boards | ESP8266 (D1 Mini), ESP32-C3 Mini, other 3.3V boards | 
| PCB version | V1.0 | 

<img src="./TSL2591%20Adapter%20Fully%20Assembled.png" alt="TSL2591 Adapter Fully Assembled" width="48%" />

> Lux and visible light are calculated from the sensor's full-spectrum and infrared readings.

# Sensor Module Pins

| Pin | Description | 
|---|---|
| VIN | 3.3V Power |
| GND | Ground | 
| 3Vo | 3.3V output from the voltage regulator, maximum output current is 100mA|
| Int | Interrupt pin from the sensor | 
| SDA |	I²C Serial Data| 
| SCL | I²C Serial clock | 

 # Typical Wiring 

| TSL2591 | ESP32-C3 Mini | ESP8266 D1 Mini |
|---|---|---|
| VIN | 3V3 | 3V3 | 
| GND | GND | GND | 
| 3Vo | - | - |
| Int | - | - |
| SDA | GPIO8 | D2(GPIO4) | 
| SCL | GPIO10 | D1(GPIO5) | 

> The I²C address is fixed, so only one TSL2591 can be used on the same I²C bus.

# Schematic
[TSL2591 Adapter Schematic](./TSL2591%20Plug%20and%20Play%20Adapter.pdf)

# Example Usage
TSL2591 adapter with a C3 Mini and a 0.96" OLED showing Lux output, Visible light, Infrared and Full spectrum.

![TSL2591 adapter with C3 Mini and OLED](<./TSL2591-Adapter C3 Mini OLED Example.png>)

 [Get the example usage code here ](https://github.com/Chumba4209/TSL2591/blob/main/src/main.cpp)

 









