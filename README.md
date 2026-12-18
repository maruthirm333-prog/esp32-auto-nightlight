# ESP32 Automatic Night Light

Automatically turns on an LED when it gets dark using an LDR and ESP32.

## How it works
Reads LDR value on GPIO 34. When value drops below 1500 (darkness), LED on GPIO 25 turns ON automatically. Turns OFF when light returns.

## Components
- ESP32 Dev Board
- LDR + 10kΩ resistor (voltage divider)
- LED + 220Ω resistor

## Wiring
| Component       | ESP32 Pin |
|-----------------|-----------|
| LDR (via divider) | GPIO 34 |
| LED             | GPIO 25   |

## Threshold
Adjust `ldrValue < 1500` in code to calibrate for your environment.

## Part of
[EC Simplified](https://www.youtube.com/@ECSimplifiedKannada) — ESP32 beginner series

