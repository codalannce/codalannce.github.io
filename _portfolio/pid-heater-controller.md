---
title: "PID Controller Heater System"
collection: portfolio
date: 2025-06-01
summary: "Developed a PID controller for temperature-dependent experiments."
teaser: "pid-teaser.jpg"
---

**Lab:** [2D & Strongly Correlated Materials Lab](https://scmlab.org/people.html) (PI: Dr. T. Serkan Kasırga), Bilkent UNAM  
**Tools:** Arduino Nano, C, MAX31865 RTD-to-digital converters, OLED display, rotary encoder

## Overview
Temperature-dependent experiments need the sample to be held at a stable, adjustable temperature. I developed a PID controller that measures the temperature of a heater block and drives the heater to hold a user-defined setpoint.

## What I did
- Wrote the PID control firmware in C on an Arduino Nano
- Built the temperature measurement with RTD sensors read through MAX31865 converters
- Added a local interface: an OLED display showing the temperature and setpoint, and a rotary encoder menu for changing settings
- Prototyped the circuit on a breadboard, then built a soldered perfboard version with a heatsinked power stage for the heater

## Photos

<div class="project-gallery">
  <figure>
    <img src="/images/projects/pid-breadboard.jpg" alt="Breadboard prototype of the PID controller" loading="lazy">
    <figcaption>First breadboard prototype with the RTD converters and the signal circuitry.</figcaption>
  </figure>
  <figure>
    <img src="/images/projects/pid-prototype-running.jpg" alt="Prototype running with heater block and OLED display" loading="lazy">
    <figcaption>Prototype running: the OLED shows the measured temperature and the setpoint; the heater block is at the top.</figcaption>
  </figure>
  <figure>
    <img src="/images/projects/pid-board-front.jpg" alt="Soldered perfboard version, component side" loading="lazy">
    <figcaption>Soldered perfboard version: Arduino Nano, MAX31865, OLED, rotary encoder and the heatsinked power stage.</figcaption>
  </figure>
  <figure>
    <img src="/images/projects/pid-board-back.jpg" alt="Soldered perfboard version, solder side" loading="lazy">
    <figcaption>Solder side of the perfboard build.</figcaption>
  </figure>
  <figure class="project-gallery__wide">
    <img src="/images/projects/pid-lab.jpg" alt="Laboratory at UNAM" loading="lazy">
    <figcaption>The lab at UNAM where the controller is used.</figcaption>
  </figure>
</div>
