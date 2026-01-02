# IoT Project – Air Pollution (AQI) Monitoring System

This project is an IoT-based air quality monitoring system built around MQ135 gas sensor(s), Arduino / NodeMCU (ESP8266), and optional buzzer + LED for local alerts. The system can:

- Measure air quality (approx. AQI / gas concentration) in real time
- Display readings on the serial monitor
- Send data to the Blynk cloud and mobile app
- Trigger audible and visual alerts when pollution crosses a threshold

The project was implemented completely using Arduino-compatible boards, MQ135 sensor, buzzer and LED.

---

## Repository Contents

This folder contains the following main files:

- `Direct display output - TECHG3.ino`
  - Simple Arduino sketch that:
    - Reads the analog value from pin `A1` (connected to MQ135 sensor)
    - Prints the reading to the serial monitor as `AQI=<value>ppm`
- `MQ135_Blynk working with buzzer n led.ino`
  - ESP8266 (NodeMCU) + MQ135 + Blynk example that:
    - Connects NodeMCU to Wi‑Fi and Blynk cloud
    - Reads sensor value on analog pin `A0`
    - Sends data to Blynk virtual pin `V2`
    - Turns **buzzer** and **LED** on when sensor value goes above a threshold (air quality becomes poor)
- `Nodemcu mq135 working.ino`
  - ESP8266 (NodeMCU) + MQ135 + Blynk example that:
    - Connects NodeMCU to Wi‑Fi and Blynk cloud
    - Periodically reads MQ135 on `A0`
    - Sends the value (offset-adjusted) to Blynk virtual pin `V2`
    - Does not use buzzer / LED, only cloud monitoring
- `IoT Based Air Pollution Control Project - ABINITIO  Muralidharan.pdf`
  - Project documentation / report describing the system, design, and results.

---

## Hardware Requirements

Depending on which sketch you run, you will need some or all of the following components:

- **Microcontroller / IoT board**
  - Arduino-compatible board (e.g., Arduino UNO / Nano) – used with `Direct display output - TECHG3.ino`
  - NodeMCU ESP8266 – used with `MQ135_Blynk working with buzzer n led.ino` and `Nodemcu mq135 working.ino`
- **Gas sensor**
  - MQ135 gas / air quality sensor module (analog output)
- **Alert components** (for the buzzer + LED sketch)
  - 1 × Active buzzer
  - 1 × LED (any color) + suitable current-limiting resistor (e.g., 220 Ω)
- **Basic electronics**
  - Breadboard
  - Jumper wires
  - USB cable for programming the board
- **Power**
  - 5 V (for Arduino + MQ135 module)
  - 3.3 V / 5 V as supported by NodeMCU and sensor module (follow module pinout)

---

## Software Requirements

- **Arduino IDE** (or PlatformIO) installed on your computer
- **Board support**
  - ESP8266 board package installed in Arduino IDE (for NodeMCU sketches)
- **Libraries**
  - `ESP8266WiFi`
  - `BlynkSimpleEsp8266`
  - `SimpleTimer` (used in `Nodemcu mq135 working.ino`)
- **Blynk account**
  - Blynk mobile app (Android / iOS)
  - Blynk project created with at least one **Value Display** widget bound to virtual pin **V2**

Make sure to install the required libraries from the Arduino Library Manager or manually, and configure the correct board and COM port in the Arduino IDE.

---

## Pin Connections (Typical)

These are typical connections; adjust if your hardware is different:

### Arduino + MQ135 (`Direct display output - TECHG3.ino`)

- MQ135 **AO** → Arduino **A1**
- MQ135 **VCC** → **5V**
- MQ135 **GND** → **GND**

### NodeMCU + MQ135 + Blynk (`MQ135_Blynk working with buzzer n led.ino`)

- MQ135 **AO** → NodeMCU **A0**
- MQ135 **VCC** → **3.3V** or **5V** (check sensor module spec)
- MQ135 **GND** → **GND**
- Buzzer **+** → NodeMCU **D1** (GPIO 5)
- Buzzer **–** → **GND**
- LED **anode** → NodeMCU **D2** (GPIO 4) through resistor
- LED **cathode** → **GND**

### NodeMCU + MQ135 (Blynk only, `Nodemcu mq135 working.ino`)

- MQ135 **AO** → NodeMCU **A0**
- MQ135 **VCC** → **3.3V** or **5V** (check sensor module spec)
- MQ135 **GND** → **GND**

---

## How to Run Each Program

### 1. Serial AQI Display (`Direct display output - TECHG3.ino`)

1. Open `Direct display output - TECHG3.ino` in Arduino IDE.
2. Select the correct **Arduino board** and **COM port**.
3. Wire MQ135 analog output to **A1** on the Arduino.
4. Upload the sketch.
5. Open **Serial Monitor** at **9600 baud**.
6. You will see output similar to:
   - `AQI=123ppm`

This is useful for direct local debugging and calibration of the MQ135 sensor.

### 2. NodeMCU + Blynk + Alerts (`MQ135_Blynk working with buzzer n led.ino`)

1. Open `MQ135_Blynk working with buzzer n led.ino` in Arduino IDE.
2. In the code, update the following with your own values:
   - Blynk **AUTH TOKEN**
   - Wi‑Fi **SSID** and **password**
3. Select **NodeMCU 1.0 (ESP-12E Module)** (or appropriate ESP8266 board) and the correct **COM port**.
4. Wire MQ135, buzzer, and LED according to the pin connections above.
5. Upload the sketch.
6. Open the Blynk mobile app and the project bound to your device and token.
7. Monitor the value on virtual pin **V2**; when air quality crosses the threshold, the **buzzer** and **LED** will activate.

### 3. NodeMCU + Blynk (Monitoring Only, `Nodemcu mq135 working.ino`)

1. Open `Nodemcu mq135 working.ino` in Arduino IDE.
2. Update the Blynk **AUTH TOKEN**, Wi‑Fi **SSID**, and **password** with your own values.
3. Select the correct ESP8266 board and **COM port**.
4. Wire MQ135 to **A0**, power, and ground as described.
5. Upload the sketch.
6. In the Blynk app, bind a Value Display widget to **V2** to see the sensor readings.

This variant is focused on remote monitoring through Blynk without local buzzer/LED alerts.

---

## Example Use Cases

- **Indoor air quality monitoring**
  - Install the MQ135 indoors to monitor air quality in living rooms, offices, or classrooms.
  - Use Blynk to log data and get a quick overview of changes during the day.
- **Pollution hotspot detection**
  - Place the device near traffic-heavy areas, factories, or kitchens to observe pollution spikes.
- **Educational / academic projects**
  - Demonstrate IoT concepts: sensing, data acquisition, cloud connectivity, mobile dashboard, and alerts.
  - Show how thresholds and alarms can be used for safety.
- **Prototype for larger AQI networks**
  - Use multiple nodes with MQ135 + NodeMCU to build a small distributed air quality monitoring network.

---

## Notes and Improvements

- MQ135 provides an approximate indication of air quality and gas concentration. For precise AQI values, proper calibration and additional sensors are required.
- You can tune the alert threshold in `MQ135_Blynk working with buzzer n led.ino` to match your environment.
- Possible extensions:
  - Log data to a database or cloud platform for long-term analysis
  - Add an OLED / LCD display for local visualization
  - Integrate additional sensors (temperature, humidity, PM2.5, etc.)
