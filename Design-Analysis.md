# Overview

This document is an analysis of the issues and successes in the design of the rover. It was deemed that detailing possible solutions was out of scope of this analysis due to changing technologies and amount of research required to ascertain the viability and efficacy of each solution.

# Analysis

## Power

The battery selected for powering the servos was a [NiMH 5100mAh 6-cell battery](https://www.amazon.com/Dynamite-SpeedPack-5100mAh-Batteries-Connection/dp/B008MX5ZLQ/). This selection turned out to be inadequate, with the capacity being insufficient to drive the servos. A temporary alternative solution was used: a [NiMH 9600mAh 4-cell battery](https://www.duracell.co.uk/product/ultra-rechargeable-ultra-aa/) which failed also, however it could only be supposed that output current was dropping too low for the servo draw.

Choosing independent batteries for each voltage was another mistake. This choice led to greater volume being taken up for the same total capacity of the batteries than if fewer, larger capacity batteries with a set of voltage regulators had been selected.

## Electronics

The choice to use a Raspberry Pi as the brain of the rover was a good match. The extensive documentation, large number of HATs that extend its functionality and the ease-of-use of a Linux-based machine making it ideal for such a project. In particular, the [PWM HAT](https://www.adafruit.com/product/2327) used to extend the Raspberry Pi allowed for 16 fully-precise simultaneous PWM channels which provided 100% coverage of all servos and actuators used in the design.

By far the least considered - and resultantly biggest failure - was the wiring. The cable management was not ideal, leading to the cables constraining motion of the robotic arm, and also restricting accessibility to the electronics on the chassis. Further to the cable management, the wires chosen were inappropriate for the amperage going through them; they were too thin and had poor connections.

## Sensors

