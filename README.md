# Quizz Buzzer – Infinite Escape

A wireless quiz buzzer system built around ESP8266 (Wemos D1 mini–type) boards, big arcade dome buttons and piezo buzzers. Made for the **Infinite Escape** venue to run quiz rounds the way a TV show does: the first team to press its button wins the right to answer, and everyone else is locked out.

<p align="center">
  <img src="docs/buzzers.jpg" alt="Two of the finished buzzers" width="600">
</p>

## Features

- Game-show style behavior: when a team presses its button, the button lights up and a sound plays
- The other buzzers are locked out for a few seconds, so only the first press counts
- Four buzzer units plus one base station, all working at the same time
- Wireless communication between boards using their MAC addresses (no router needed)
- The base station connects to a laptop and receives the signals from all buzzers

## System overview

| Role | Boards | Description |
|---|---|---|
| Base station ("brain") | 1 | Connected to the laptop, receives the signals sent by the buzzers |
| Buzzer unit | 4 | Wooden box with a dome button, light and piezo buzzer |

## How it works

1. All boards are paired with each other by MAC address.
2. A team presses its dome button: that box lights up its button and sounds the piezo buzzer.
3. The press is sent wirelessly to the base station, and the other buzzers are locked out.
4. After a few seconds the lockout ends and the buzzers are ready for the next question.

## Hardware

**Per buzzer unit**

| Component | Qty | Notes |
|---|---|---|
| ESP8266 board (D1 mini type) | 1 | Micro-USB, 3.3 V logic |
| Arcade dome push button (red) | 1 | Microswitch mounted underneath |
| LED + resistor | 1 | Lights up the button when pressed |
| Active piezo buzzer | 1 | Mounted in a plastic holder inside the box |
| Jumper wires, heat-shrink | – | Soldered to the microswitch |
| Wooden enclosure | 1 | Pine frame, plywood base, laminate top plate |

**Base station:** 1 ESP8266 board connected to a laptop over USB.

## Wiring

Pins on each buzzer unit (D1 mini labels):

| Part | Board pin |
|---|---|
| Button microswitch | `D4` and `GND` |
| Piezo buzzer | `D5` and `GND` |
| LED (via resistor) | `D7` and `GND` |

## Photos

| Enclosure interior | Prototype on the bench |
|---|---|
| ![Interior](docs/interior.jpg) | ![Bench](docs/bench.jpg) |

## Authors

- Daniel-Robert Rădoi – [@RobertRa2](https://github.com/RobertRa2)
- Gabriel Girjaliu
- Răzvan-George Hoescu

> The source code is kept in a private repository.
