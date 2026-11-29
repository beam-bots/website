+++
title = "NSK Balance Bot"
description = "Two wheels, an expressive face, and a lot of work going into standing still."
weight = 1

[extra]
kicker = "Balance & personality"
image = "/balance-face-poster.jpg"
image_alt = "A two-wheeled balance bot with a face on its e-paper display"
video = "/balance-bot-faces-lars.mp4"
portrait = true
credit = "Video by Lars Wikman."
credit_url = "https://github.com/lawik"
builders = "James Harton, Gus Workman & Lars Wikman"
hardware = "Nerves Starter Kit + Balance Bot add-on"
role = "Sensing, balance control & wheel actuation"
+++

<!--
SPDX-FileCopyrightText: 2026 James Harton

SPDX-License-Identifier: Apache-2.0
-->

## Standing still is quite a trick

The balance bot began as a Goatmire workshop project. Then people took theirs home,
and things got interesting: Gus Workman improved the balance controller, Lars
Wikman gave his robot a face, and Gus added remote control from a conference badge.

The video shows Lars’s expressive version. Same little platform; plenty of room
for its owner’s personality.

## What’s doing the work?

The Nerves Starter Kit and its Balance Bot add-on provide the board, two motors,
an IMU and an e-paper display. Beam Bots connects the sensor readings, balance
controller and wheel actuators. The `bb_nsk` package supplies board support and
tools for adding those pieces to a Nerves project.

Gus’s remote uses a Goatmire badge running AtomVM. It talks to the robot over
Erlang distribution: a handheld BEAM sending drive requests to another BEAM on wheels.

## Explore the build

- [Get an NSK Balance Bot from Protolux Electronics](https://protolux.io/store/nsk-balance-bot)
- [Board support and source: bb_nsk](https://github.com/beam-bots/bb_nsk)
- [Setup and package documentation](https://hexdocs.pm/bb_nsk/)
- [Gus’s community firmware: goatbot](https://github.com/gworkman/goatbot)
- [The build story: faces, remote controls and feline inspection](@/blog/progress-2026-10-12.md)

The featured face and badge remote are community variations. Follow the package
documentation for the base robot, and the build story for those experiments.
