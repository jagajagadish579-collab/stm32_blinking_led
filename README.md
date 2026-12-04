# Automatic Sensor-Based LED Control System Using STM32

## Aim

To interface a digital sensor with an STM32 microcontroller and automatically control an LED according to the sensor output.

## Apparatus Required

| S. No. | Component | Quantity |
|---:|---|---:|
| 1 | STM32 development board | 1 |
| 2 | Digital sensor or push button | 1 |
| 3 | LED | 1 |
| 4 | 220–330 Ω resistor | 1 |
| 5 | Breadboard | 1 |
| 6 | Jumper wires | As required |
| 7 | USB cable | 1 |

## Algorithm
1. Start the program.
2. Initialize the STM32 microcontroller and system clock.
3. Configure PA0 as a GPIO input pin.
4. Configure PB3 as a GPIO output pin.
5. Read the digital sensor output through PA0.
6. If the sensor output is HIGH, turn ON the LED.
7. Otherwise, turn OFF the LED.
8. Repeat steps 5–7 continuously.




## Program
<img width="1280" height="1044" alt="WhatsApp Image 2026-12-04 at 10 45 32 AM" src="https://github.com/user-attachments/assets/1b7d3986-5983-4d38-bc86-0d284e7285f3" />



## Result

The digital sensor was successfully interfaced with the STM32 microcontroller. The LED connected to `PA5` turned ON when the sensor input at `PA0` was HIGH and turned OFF when the sensor input was LOW.
