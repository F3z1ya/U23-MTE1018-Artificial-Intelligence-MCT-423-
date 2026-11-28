**Arduino and ESP32 LED Control Using a Push Button (Wokwi Simulation)**

**Introduction**
This project is a coursework assignment for Artificial Intelligence demonstrating basic digital input and output control on an Arduino Uno and ESP32 using the Wokwi simulator. Pressing the push button sends a signal to the microcontroller, which switches an LED on and off in real time.

**Live Simulation**
You can run and test the circuit directly in Wokwi here: [Paste Your Wokwi Project Link Here]

**Components Used**
* Arduino Uno
* ESP 32 dev Board
* 1x LED
* 1x 220 Ω Resistor
* 1x Pushbutton

**Circuit Connections in Arduino Uno Circuit**
* **LED Anode (+):** Connected to Digital Pin 13 through a 220 Ω resistor
* **LED Cathode (-):** Connected to GND
* **Pushbutton:** Connected between Digital Pin 2 and GND (configured with `INPUT_PULLUP`)

**Files Included**
* `sketch.ino` – Arduino and ESP32 C++ source code
* `diagram.json` – Wokwi circuit layout and wiring configuration
