# USB-PWM-FAN-CONTROLLER

## About

USB-PWM-FAN-CONTROLLER is an Arduino-powered PWM fan controller that allows flexible control over connected fans. It can operate in two modes:

* **Manual Mode** – Users can directly set fan speed.
* **Sensor Mode** – The controller mimics the behavior of a selected motherboard fan sensor, adjusting fan speed automatically based on temperature readings.

## Features

* USB-powered operation
* PWM fan speed control
* Dual operating modes (Manual / Sensor-based)
* Adjustable fan curves (in sensor mode)
* Compact and customizable design

## How It Works

The controller uses an Arduino microcontroller to generate PWM signals that regulate fan speed. In sensor mode, it reads temperature data (from a motherboard or external sensor) and dynamically adjusts the PWM output to match desired cooling behavior.

## Hardware Requirements

* Arduino board (e.g., Uno, Nano, etc.)
* PWM-compatible fan(s)
* USB power source
* Temperature sensor or motherboard interface (optional for sensor mode)
* Supporting components (resistors, wires, etc.)

## Software Requirements

* Arduino IDE
* Required libraries (if applicable)

## Setup

1. Connect the PWM fan to the controller.
2. Wire the Arduino according to the circuit design.
3. Upload the firmware using the Arduino IDE.
4. Select the desired mode:

   * Manual control via input (e.g., potentiometer or software)
   * Sensor-based control via temperature input

## Usage

* In **Manual Mode**, adjust fan speed directly.
* In **Sensor Mode**, the system automatically adjusts fan speed based on temperature readings, mimicking motherboard fan curves.

## Future Improvements

* OLED/LCD display for real-time monitoring
* Software interface for configuration
* Multiple fan channel support
* Improved sensor compatibility

## License

This project is open-source and available under the MIT License.

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## Author

Moritz T.
