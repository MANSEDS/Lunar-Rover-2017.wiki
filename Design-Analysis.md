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

The [proximity sensors](https://www.pololu.com/product/1135) selected lacked any field of view, meaning that they only detected things directly in a line in front of them. This meant that with the three sets selected, good coverage of drive angles could not be achieved.The rest of the sensors were well-selected for the design, however the [inertial measurement unit](https://www.pololu.com/product/2736) selected was under-utilised; using one more would have allowed for relative tracking of the chassis and robotic arm.

The [breakout board](https://www.sparkfun.com/products/13233) used for the [FLIR Lepton sensor](http://www.flir.com/cores/lepton/) worked, however it did not provide quick enough time-to-image (at < 0.5 seconds) to provide a good streaming experience of the FLIR sensor. The FLIR sensor itself provided good resolution of ice against Earth terrain - no testing was made for lunar condition.

## Drive System

The [H bridge selected](http://www.robotshop.com/uk/l298-dual-h-bridge-dc-motor-controller.html) lacked any surge protection, and was responsible for two motors. This meant the drive system was easily overburdened. The [motors](http://www.robotshop.com/uk/12v-26rpm-583oz-in-precision-planetary-gearmotor.html) and [wheels](http://www.active-robots.com/dagu-wheel-120x60mm-pair-with-4mm-shaft-adapters-chrome) selected for the design performed ideally, with good traction and torque.

## Robotic Arm

The materials used for the robotic arm were too fragile; both the 3D printed components and the cut acrylic.

## Control

The scripts written for the motors, servos and actuators were not updatable - i.e. changes required ending running processes and starting new ones. The servos (as a result of the prior)

## Structure

The final design was missing a full CAD assembly, leading to unforeseen design limitations. One such limitation was that too many structures were located in proximity to the arm, restricting its motion.

The Raspberry Pi and battery mounting was badly designed and, while untested, would likely not have survived a vibration test. 

The axle design took up too great a volume unnecessarily, preventing using the space beneath the chassis for other systems.

No passive resting solution was provided for the robotic arm, making it more susceptible to vibrations.

## Communications

Communication was all done via the onboard WiFi chipset.