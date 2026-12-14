---
title: Jacdac cartridge
order: 6
listed: true
summary: Jacdac connector, so that kidDo can join a Jacdac network of plug-and-play sensors and actuators, or control one.
front: /assets/img/cartridges/jacdac_front.png
back: /assets/img/cartridges/jacdac_back.png
---

The Jacdac cartridge has two [Jacdac](https://microsoft.github.io/jacdac-docs/) connectors on top. It works in both directions: kidDo can be a Jacdac service that offers its own peripherals, such as the accelerometer, buttons, LEDs and rumbler, to other devices, or it can be the brain that the other devices connect to, in which case the cartridge also powers the Jacdac bus.

The Jacdac protocol is a single-wire UART with a few extra tweaks, which is easy to implement on the RP2350's PIO. The [lab log entry]({{ '/log/2026/08/jacdac/' | relative_url }}) tells the story of how the cartridge came to be.
