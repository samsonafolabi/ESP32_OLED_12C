# ESP32 OLED Display — I²C Communication

A hands-on embedded systems experiment using an ESP32 to communicate with a 0.96-inch OLED display through the I²C protocol.

## Project Overview

This project demonstrates how a microcontroller communicates with an external display module, initializes its display driver, and sends text to be rendered on the screen.

The ESP32 communicates with the OLED using two I²C signal lines: SDA (data) and SCL (clock).

The experiment successfully displays **Hello World!** on the OLED.

## Hardware Components

- ESP32 development board
- 0.96-inch OLED display (128 × 64)
- Breadboard
- Jumper wires
- USB cable

## Circuit Connections

The OLED module has four pins:

| OLED pin  | ESP32 connection |
| --------- | ---------------- |
| GND       | GND              |
| VDD       | 3V3              |
| SCK / SCL | GPIO 22          |
| SDA       | GPIO 21          |

The display is powered using the ESP32's 3.3V supply.

## I²C Communication

I²C (Inter-Integrated Circuit) is a serial communication protocol that allows devices to communicate using two main signal lines.

- **SDA (Serial Data):** Carries the data being transmitted.
- **SCL (Serial Clock):** Provides the timing signal that coordinates communication.

The ESP32 acts as the controller and the OLED responds at the I²C address `0x3C`.

An I²C scanner was used to confirm that a device was responding at this address.

## Software and Libraries

The project uses:

- Arduino framework for ESP32
- `Wire.h` — I²C communication
- `Adafruit_GFX` — graphics and text drawing functions
- `Adafruit_SSD1306` — OLED display driver

## How the Code Works

**1. Configure the display**

The display dimensions are defined as 128 × 64 pixels. The SSD1306 driver object is created using the I²C interface.

**2. Initialize I²C**

`Wire.begin(21, 22)` configures GPIO 21 as SDA and GPIO 22 as SCL.

**3. Initialize the OLED**

`display.begin(SSD1306_SWITCHCAPVCC, 0x3C)` initializes the display driver using the OLED's I²C address.

**4. Prepare the display buffer**

`display.clearDisplay()` clears the display's in-memory drawing buffer.

**5. Draw text**

The text size, colour, and cursor position are configured before `display.println()` writes the message into the buffer.

**6. Update the physical screen**

`display.display()` transfers the buffered image to the OLED controller over I²C.

## Concepts Explored

- I²C serial communication
- SDA and SCL signal lines
- I²C device addressing
- OLED display initialization
- Display drivers and graphics libraries
- Framebuffer-based rendering
- Microcontroller-to-peripheral communication

## Project Demonstration

![ESP32 OLED I²C Display](images/oled-display.jpg)

## Learning Outcome

Successfully connected an OLED display to an ESP32, identified its I²C address, initialized the display driver, and rendered text on the screen.

This experiment introduced communication between a microcontroller and an external peripheral using a standard serial communication protocol.
