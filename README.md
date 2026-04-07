# USB-PWM-FAN-CONTROLLER

## About

USB-PWM-FAN-CONTROLLER is a desktop application that provides a graphical interface to control PWM fan speed via an Arduino-based controller.

The Arduino handles all low-level communication with the fan hardware. This application communicates with the Arduino over USB and sends target PWM values, which the Arduino then applies to the fan.

## Architecture

* **GUI Application (this project)**
  Sends PWM values and control commands to the Arduino via USB.

* **Arduino Firmware (separate project)**
  Receives commands from the GUI and generates the PWM signal for the fan.

## Features

* Simple and intuitive graphical interface
* Real-time PWM control
* Manual fan speed adjustment
* USB serial communication with Arduino
* Lightweight and easy to use

## How It Works

1. The Arduino is connected to the PC via USB.
2. The GUI establishes a serial connection to the Arduino.
3. The user sets a desired fan speed in the GUI.
4. The application sends the PWM value to the Arduino.
5. The Arduino updates the fan speed accordingly.

## Requirements

### Hardware

* Arduino board (connected via USB)
* PWM-compatible fan
* Properly flashed Arduino firmware (see related project)

### Software

* This GUI application
* Arduino IDE (for uploading firmware to the Arduino)
* USB drivers (if required for your board)

## Setup

1. Upload the corresponding firmware to your Arduino.
2. Connect the Arduino to your PC via USB.
3. Launch the GUI application.
4. Select the correct serial (COM) port.
5. Start controlling your fan speed.

## Usage

* Adjust the slider or input field to set the desired PWM value.
* The value is sent instantly to the Arduino.
* The fan speed updates in real time.

## Notes

* This application does **not** directly control the fan hardware.
* All hardware-level PWM generation is handled by the Arduino.
* No external USB power supply is required beyond the Arduino's USB connection.

## Future Improvements

* Fan curve profiles
* Temperature-based automation
* Device auto-detection
* Multi-device support
* Logging and monitoring

## License

This project is open-source and available under the MIT License.

## Contributing

Contributions, issues, and feature requests are welcome!

## Author

Moritz T.
