# Hardware and Pin Connections

This pin map is taken from the current V6 Studio firmware.

## NodeMCU ESP8266 connections

| Function | ESP8266 GPIO | NodeMCU label | Notes |
|---|---:|---|---|
| TFT CS | GPIO5 | D1 | ST7735 chip select |
| TFT RESET | GPIO4 | D2 | ST7735 reset |
| TFT DC | GPIO2 | D4 | ST7735 data / command |
| TFT backlight | GPIO15 | D8 | PWM backlight; keep LOW during boot |
| TFT SPI clock | GPIO14 | D5 | Hardware SPI SCLK |
| TFT SPI MOSI | GPIO13 | D7 | Hardware SPI MOSI |
| Relay 1 | GPIO3 | RX | Serial RX pin is used for relay output; firmware does not use Serial |
| Relay 2 | GPIO0 | D3 | Boot-strapping pin; external circuit must preserve required boot level |
| PZEM UART RX | GPIO12 | D6 | ESP software-UART receive |
| PZEM UART TX | GPIO16 | D0 | ESP software-UART transmit |
| Three-button resistor ladder | ADC0 | A0 | All three buttons share the analog input |

## PZEM UART

The sketch creates a SoftwareSerial interface with ESP8266 RX on GPIO12 (D6) and TX on GPIO16 (D0). Cross-connect the UART signals:

- PZEM TX → ESP8266 GPIO12 (D6 / software RX)
- PZEM RX → ESP8266 GPIO16 (D0 / software TX)

Check the exact PZEM-004T V3 module and isolation arrangement before connecting. Do not connect a mains-referenced TTL interface directly to a computer or an unisolated circuit.

## TFT SPI

The display uses hardware SPI clock (D5 / GPIO14) and MOSI (D7 / GPIO13). CS, RESET and DC use the pins listed above.

## Relay outputs

The firmware defines both relay outputs as active-HIGH:

- Relay 1: GPIO3 (RX)
- Relay 2: GPIO0 (D3)

Use suitable transistor / MOSFET driver stages and flyback protection for relay coils. Never drive a relay coil directly from an ESP8266 pin.

**Boot warning:** GPIO0 and GPIO15 are boot-strapping pins. GPIO0 is also assigned to Relay 2, so the attached driver circuit must not force an invalid level while the ESP8266 is booting. GPIO15 is used for TFT backlight and must remain LOW at reset. Test boot behavior with loads disconnected first.

## Buttons

The three-button resistor ladder connects to A0. The intended actions in this firmware are:

1. Restart the ESP8266.
2. Change the LCD information page.
3. Change the LCD theme / accent colour.

Use the actual resistor values and ADC thresholds from the firmware when building the ladder; do not assume arbitrary resistor values will work.

## Mains safety

This is a prototype, not a certified energy meter or protective device. Use appropriate isolation, enclosure, fuse protection, wire gauge, creepage and clearance, relay ratings, and strain relief. Have the mains side reviewed by a qualified electrician / engineer. Do not wire or test exposed live mains.