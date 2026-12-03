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

[Get the example usage code here ](https://github.com/Chumba4209/TSL2591/blob/main/src/main.cpp)


<img width="1524" height="1032" alt="TSL2591-C3-Mini-OLED-Display" src="https://github.com/user-attachments/assets/34238ae9-9cc4-4019-bdc2-c255b0dbf6d5" />

 # Applications 
 
- Ambient light measurement and data logging
- Automatic display and lighting brightness control
- Smart lighting and home automation
- Greenhouse and plant light monitoring
- Light meters and low-light sensing projects

 # Support Files 
 [Adafruit TSL2591 Guide](https://learn.adafruit.com/adafruit-tsl2591)
 
 [TSL2591 Datasheet](https://cdn-shop.adafruit.com/datasheets/TSL25911_Datasheet_EN_v1.pdf)

 # License 
[MIT License](./LICENSE)


## Example Code

Prints the full-spectrum, infrared, visible light and lux readings to the Serial Monitor using the Carenuity C3 Mini.

Install the **Adafruit TSL2591 Library** from the Arduino Library Manager. It may also ask you to install **Adafruit Unified Sensor**, so accept that.

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <Adafruit_TSL2591.h>

// I2C Configuration
#define SDA_PIN 8
#define SCL_PIN 10

// TSL2591 Configuration
Adafruit_TSL2591 tsl = Adafruit_TSL2591(2591);

bool sensorReady = false;

// I2C Scanner
void scanI2C() {
  Serial.println("\nScanning I2C bus...");

  int devices = 0;

  for (uint8_t address = 1; address < 127; address++) {
    Wire.beginTransmission(address);

    if (Wire.endTransmission() == 0) {
      Serial.printf("Device found at 0x%02X\n", address);
      devices++;
    }
  }

  Serial.printf("Total devices: %d\n", devices);
}

// Configure TSL2591
void configureSensor() {
  // Medium gain
  tsl.setGain(TSL2591_GAIN_MED);

  // Integration time: 100 ms
  tsl.setTiming(TSL2591_INTEGRATIONTIME_100MS);

  Serial.println("[TSL2591] Sensor configured");
}

// Setup
void setup() {
  Serial.begin(115200);
  delay(1500);

  Serial.println();
  Serial.println(".......");
  Serial.println(" ESP32-C3 + TSL2591");
  Serial.println(".......");

  // Initialize I2C
  Wire.begin(SDA_PIN, SCL_PIN);
  Wire.setClock(100000);
  Wire.setTimeOut(100);

  scanI2C();

  // Initialize TSL2591
  sensorReady = tsl.begin();

  if (sensorReady) {
    Serial.println("[TSL2591] Sensor detected");
    configureSensor();
  } else {
    Serial.println("[TSL2591] Sensor not detected. Check wiring (I2C address 0x29)");
  }

  delay(1000);
}

// Main Loop
void loop() {
  if (!sensorReady) {
    Serial.println("TSL2591 unavailable");
    delay(2000);
    return;
  }

  // Read both light channels
  uint32_t lum = tsl.getFullLuminosity();

  // Extract infrared and full spectrum
  uint16_t ir = lum >> 16;
  uint16_t full = lum & 0xFFFF;

  // Calculate visible light
  uint16_t visible = (full >= ir) ? (full - ir) : 0;

  // Calculate lux
  float lux = tsl.calculateLux(full, ir);

  Serial.println("\n----- TSL2591 DATA -----");
  Serial.printf("Full     : %u\n", full);
  Serial.printf("Infrared : %u\n", ir);
  Serial.printf("Visible  : %u\n", visible);

  if (isfinite(lux) && lux >= 0) {
    Serial.printf("Lux      : %.2f lx\n", lux);
  } else {
    Serial.println("Lux      : Invalid/Saturated");
  }

  delay(2000);
}

 ```

**Notes**

- **Invalid/Saturated lux** appears in very bright light. Lower the gain to `TSL2591_GAIN_LOW`. In very dim light, raise it to `TSL2591_GAIN_HIGH`.
- The I²C scanner is a quick wiring check. It should list `0x29`.










