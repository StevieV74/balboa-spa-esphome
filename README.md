# Balboa hot tub in Home Assistant with an M5Stack AtomS3

Control a hot tub with a Balboa controller locally from Home Assistant: temperature, jet, lights, filter schedule and faults. No cloud and no Balboa Wi-Fi module.

The hard part, talking to the spa, is done by the [esphome-balboa-spa](https://github.com/brianfeucht/esphome-balboa-spa) component by Brian Feucht. This repository adds a complete example for small M5Stack hardware, plus two things I needed in daily use:

- **Watchdog.** After a power cut, my spa sometimes kept sending its status but ignored every command. The config checks every 5 minutes whether the spa clock follows Home Assistant. If the spa stops listening, the ESP registers again.
- **Filter sync.** After a restart, the first filter command could overwrite the schedule of filter 1 with 00:00. The config first copies the real schedule from the spa.

> [!CAUTION]
> A spa combines mains voltage and water. Switch it off at the breaker before you open the control box, stay away from the 230 V side, and hire an electrician if you are not qualified. A wrong connection can damage the spa controller. You use this at your own risk.

## How it works

```mermaid
flowchart LR
  S[Balboa controller] <-->|RS485| R[Atomic RS485 Base]
  S -->|12 V| R
  R <--> A[AtomS3]
  A <-->|Wi-Fi| H[Home Assistant]
```

## Hardware

| Part | Notes |
| --- | --- |
| Hot tub with a Balboa BP controller | Mine: BP21, model BP6013G1 |
| M5Stack AtomS3 or AtomS3 Lite | An Atom Lite works too, with other pins |
| [M5Stack Atomic RS485 Base](https://docs.m5stack.com/en/atom/Atomic%20RS485%20Base) | Converts RS485 and makes 5 V from the spa's 12 V, so no separate power supply |
| 4-wire cable with a plug for the spa board | The protocol documentation lists Molex 430250400 or TE 794617-4 |
| Multimeter | To check 12 V and GND before you connect anything |

You also need Home Assistant with ESPHome Device Builder, and 2.4 GHz Wi-Fi at the tub.

## Wiring

![Wiring diagram](wiring.svg)

| Balboa pin | Signal | Atomic RS485 Base |
| --- | --- | --- |
| 1 | +12 to 15 V DC | 12V |
| 2 | RS485 D+ (called "B" by Balboa) | A |
| 3 | RS485 D- (called "A" by Balboa) | B |
| 4 | GND | GND |

The pin numbers come from the [community documentation of the Balboa protocol](https://github.com/ccutrer/balboa_worldwide_app/wiki#physical-layer), so check them on your own board:

1. Breaker off. Find a free 4-pin connector on the controller. On the [Balboa diagram for a BP21 board](https://www.balboawater.com/wp-content/uploads/2025/03/BP21MS2B-Current.pdf) these are **J34** and **J35**: one for the control panel, the other for a Wi-Fi module. Other boards can differ. Both in use? Then you need a Y-splitter on the cable of the control panel.
2. Breaker on, touch nothing else, and measure DC voltage. Pin 1 against pin 4 must give 12 to 15 V.
3. Breaker off again. Connect the four wires.
4. Keep the two RS485 wires twisted together.

Wire colours differ per spa. Go by the measurement, not by the colour.

![Inside the control box of my spa](images/control-box.jpg)

*Inside my control box. Go by the number printed next to a connector, not by its shape or position. White plugs such as **J1, J9, J21 and J33 carry 230 V** on the BP21 diagram, also those close to the low-voltage part.*

## Installation

1. Open **Secrets** in ESPHome Device Builder and add the lines from [`secrets.example.yaml`](secrets.example.yaml) with your own values. Skip names that are already there.
2. Create a new device and paste [`balboa-spa.yaml`](balboa-spa.yaml).
3. **Flash on your desk by USB, not connected to the spa.** Hold the reset button of the AtomS3 for about 2 seconds until the green LED lights up, then choose **Install**.
4. Unplug USB. Put the AtomS3 on the base, connect it to the spa and switch the breaker on.
5. Add the discovered device in Home Assistant.
6. **Connected** should become on within a minute. **Spa Accepts Commands** follows after about 5 minutes.

## What you have to fill in

Search the files for `FILL IN`.

| Where | What |
| --- | --- |
| `secrets.yaml` | Wi-Fi name and password, API key, passwords |
| `balboa-spa.yaml` | `timezone` |
| `balboa-spa.yaml` | `spa_temp_scale`: C or F, the unit on your spa panel |
| `balboa-spa.yaml` | `jet_2`: remove the `#` if you have a second jet |
| Only for an Atom Lite | `uart_tx_pin: GPIO19`, `uart_rx_pin: GPIO22`, `board: m5stack-atom`, and remove `platformio_options` |

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Nothing at all from the spa | Swap the two RS485 wires (A and B). Never swap 12 V and GND |
| Many CRC errors in the log | Some are normal near pumps and heaters. Twist the RS485 wires and keep them short |
| Values arrive, but commands do nothing | Wait for the watchdog, about 15 minutes. Otherwise switch the spa off and on at the breaker |
| Bad Wi-Fi | Water and the metal box block the signal. Move the module or add an access point |

The spa has a limited number of slots for connected devices, and every ESP restart uses one until the spa itself loses power. That is why the watchdog restarts at most 3 times in a row. The component has since gained its own recovery for some of these cases, see its [README](https://github.com/brianfeucht/esphome-balboa-spa#channel-registration-and-esp-reboots).

Heating on solar surplus is a logical next step: change the temperature of the thermostat entity from an automation. My own rules depend too much on my batteries and meter to be useful here.

## Based on and related projects

- [esphome-balboa-spa](https://github.com/brianfeucht/esphome-balboa-spa) by Brian Feucht: the component that this config uses. You need it, ESPHome downloads it by itself
- [ESPHome-Balboa-Spa](https://github.com/Dakoriki/ESPHome-Balboa-Spa) by Dakoriki: the project that component is based on
- [M5Tough-BalboaSpa-esphome](https://github.com/dhWasabi/M5Tough-BalboaSpa-esphome) by dhWasabi: the example I started from, for the M5Stack Tough
- [balboa_worldwide_app](https://github.com/ccutrer/balboa_worldwide_app) by Cody Cutrer: documents the Balboa protocol and the connector
- [esp32_balboa_spa](https://github.com/shomanjk/esp32_balboa_spa) by shomanjk: a complete firmware for the same M5Stack hardware, with MQTT instead of ESPHome. I used it before this config. Its wiki has a useful list of tested spas

## Photos

<!-- Add photos to the images folder (see images/README.md), then remove the comment marks:
![The module next to the spa controller](images/module-installed.jpg)
![The connector on the spa board](images/spa-connector.jpg)
-->
A photo of the module will follow.

## Support

Did this save you some time? You can [buy me a coffee](https://buymeacoffee.com/steviev). Questions and improvements are welcome as an issue.

## Status

The files here are a cleaned-up English version of what runs in my house. They pass the ESPHome 2026.12 and Home Assistant configuration checks, but I have not flashed them in exactly this form. If something is wrong, please open an issue.

License: [MIT](LICENSE) for the files in this repository.

Credits: [esphome-balboa-spa](https://github.com/brianfeucht/esphome-balboa-spa) by Brian Feucht and contributors (BSD 2-Clause), [balboa_worldwide_app](https://github.com/ccutrer/balboa_worldwide_app) by Cody Cutrer for the protocol, and [M5Tough-BalboaSpa-esphome](https://github.com/dhWasabi/M5Tough-BalboaSpa-esphome) by dhWasabi, which got me started. Not affiliated with Balboa Water Group or M5Stack.
