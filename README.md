# Smart Energy Monitor V6 Studio

ESP8266 / NodeMCU ESP-12E energy-monitoring project using a PZEM-004T meter and an ST7735 SPI TFT display. The firmware provides a local Wi-Fi dashboard, live electrical readings, history graphs, LCD page/layout/theme controls, and two relay controls with a watt-limit trip function.

> **Important:** This is a hobby / prototype project. Do not connect mains wiring or switch a real load until the electrical design, isolation, enclosure, relay ratings, fusing, PCB clearances, and fail-safe behavior have been checked by a qualified person. The firmware is not a certified protection device.

## Features

- Live voltage, current, active power, apparent power, power factor, frequency and energy readings from the PZEM.
- Calculated apparent/reactive power and phase estimate. These are derived values, not independent sensor measurements.
- Local web dashboard with live charts (last 60 samples, sampled every 5 seconds).
- LCD with six information pages, six layout styles and eight accent themes.
- Relay 1 load control with configurable watt limit and overload latch.
- Relay 2 series-light / direct mode control.
- Tariff entry and energy-cost estimates.
- Three calculated dashboard values: load utilization, estimated cost per hour and 30-day cost projection.

## Hardware

- NodeMCU ESP8266 / ESP-12E
- PZEM-004T V3 energy meter (UART interface)
- 1.8-inch ST7735 SPI TFT display
- Two relay-driver channels (see relay safety notes below)
- Three-button resistor ladder connected to A0

See [Hardware and pin connections](docs/HARDWARE.md) before wiring.

## Arduino libraries

Install the ESP8266 board package and the libraries listed in [firmware/libraries.txt](firmware/libraries.txt). Select the matching NodeMCU ESP8266 board in Arduino IDE, then open:

`firmware/Smart_Energy_Monitor_V6_STUDIO.ino`

## Wi-Fi dashboard

The firmware starts its own Wi-Fi access point:

- **SSID:** `ESP_ENERGY_MONITOR`
- **Default password in this source:** `12345678`
- **Dashboard:** `http://192.168.4.1`

Connect your phone or computer to the device's Wi-Fi network and open the dashboard address in a browser. The device runs as an access point; internet access is not required.

**Before deploying:** change `AP_PASS` in the sketch to a strong, unique password. This repository is public, so the default password shown in the source is visible to everyone.

## Notes and limitations

- The history graph stores up to 60 samples in RAM and is cleared after reboot.
- “Today's Energy” is measured from the device's stored baseline / boot window. With no RTC or internet time source, it is not a calendar-midnight reading.
- Apparent power, reactive power and phase are calculated estimates based on PZEM readings.
- The sketch intentionally does not use Serial output because GPIO3 (RX) is assigned to Relay 1.
- Relay outputs are configured active-HIGH in this version. Verify the driver circuit and startup behavior before connecting a load.

## Safety notes

- GPIO0 is assigned to Relay 2 and is also an ESP8266 boot-strapping pin. The external circuit must not force an invalid boot level. The relay may change state during reset/boot depending on the hardware.
- GPIO15 is assigned to TFT backlight and must remain LOW during boot.
- Do not connect a relay board or mains circuit directly to an ESP8266 GPIO.
- Use proper isolation, transistor/driver stages, fuses, suitable relay ratings, strain relief and an insulated enclosure.
- Never work on live mains wiring.

## Repository

- `firmware/` — Arduino firmware and library list
- `docs/` — hardware pin map and wiring notes

No license has been added yet.