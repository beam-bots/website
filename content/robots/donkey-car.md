+++
title = "Lars’s Donkey Car"
description = "A conference leftover with chunky tyres and a new life running Elixir."
weight = 3

[extra]
kicker = "Wheels & experiments"
image = "/donkey-car-lars-2026-11.jpg"
image_alt = "An RC car with chunky tyres and a yellow frame carrying a Raspberry Pi and PCA9685 board"
portrait = false
credit = "Photo: Lars Wikman, Underjord. All Rights Reserved."
credit_url = "https://underjord.io"
builders = "Lars Wikman"
hardware = "RC chassis, Raspberry Pi & PCA9685 board"
role = "Throttle, steering & a LiveView dashboard"
+++

<!--
SPDX-FileCopyrightText: 2026 James Harton

SPDX-License-Identifier: Apache-2.0
-->

## A donkey joins the herd

Lars picked up a free Donkey Car at a conference. A standard RC chassis, a
Raspberry Pi and a PCA9685 servo board gave him the ingredients for another
Beam Bots experiment: getting it to drive around.

It’s a useful reminder that a robot project doesn’t have to begin with designing
a robot. Sometimes the hardware is already there, waiting for different software.

## What’s doing the work?

The Raspberry Pi runs Nerves, with Beam Bots controlling throttle and steering
through the PCA9685 board. Lars also added controls to the LiveView dashboard
and a live camera stream using Membrane.

In [his November 20 write-up](https://underjord.io/reviving-the-donkey-car-with-erlang.html),
Lars describes driving from the browser with that camera feed, before the camera
failed after a collision. Coordinated driving and computer vision are ideas for
further tinkering.

## Explore the build

- [Lars’s build story: Reviving the Donkey Car with Erlang](https://underjord.io/reviving-the-donkey-car-with-erlang.html)
- [The earlier Beam Bots progress update](@/blog/progress-2026-11-10.md)
- [PCA9685 driver source](https://github.com/beam-bots/bb_servo_pca9685)
- [PCA9685 package documentation](https://hexdocs.pm/bb_servo_pca9685/)

The build story doesn’t include a repository for this particular car. The driver
links are a starting point for your own hardware, rather than the source for Lars’s build.
