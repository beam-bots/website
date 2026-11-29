+++
title = "Where do I start?"
description = "Choose your first Beam Bots project: explore without hardware, set up a supported robot, or bring your own sensors and servos."
template = "start.html"
+++

<!--
SPDX-FileCopyrightText: 2026 James Harton

SPDX-License-Identifier: Apache-2.0
-->

## No hardware yet

**Start here if you’re curious and have a computer.** You don’t need to buy a robot
to explore Beam Bots.

**You’ll need:** Elixir 1.19 or later, its compatible Erlang/OTP version, and some
familiarity with Elixir and Mix. The linked tutorials cover project setup.

### Learn how a robot fits together

[Your First Robot](https://hexdocs.pm/bb/01-first-robot.html) walks you through a
small pan-tilt robot definition: links, joints, physical units and movement limits.

**You’ll finish with:** a robot model defined in Elixir and an understanding of how
its parts fit together. Follow the tutorial’s next steps to start the robot and
send it commands.

### Prefer something you can see moving?

Follow the [SO-101 getting-started guide](https://hexdocs.pm/bb_so101/01-getting-started.html),
using its **Without hardware** variation. It sets up an arm definition and a
LiveView dashboard. The [simulation guide](https://hexdocs.pm/bb_so101/run-in-simulation.html)
explains how to run it without connecting servos.

**You’ll finish with:** a simulated arm you can inspect and move in your browser.
This is kinematic simulation: useful for exploring the model and commands, without
modelling the balance, friction or forces of a physical robot.

## I have a supported robot

**Start here if your hardware matches one of these setups.** Use its package guide
for wiring, configuration and calibration.

### SO-101 arm

**You’ll need:** an assembled SO-101 with Feetech STS3215 servos, a compatible USB
serial adapter, the appropriate servo power supply, and a computer running Elixir.
The guide specifies the connections and power requirements.

**You’ll finish with:** a configured arm, calibrated joints and a LiveView dashboard
for controlling them.

[Set up your SO-101](https://hexdocs.pm/bb_so101/01-getting-started.html) ·
[See a community build](@/robots/so101.md)

### Nerves Starter Kit Balance Bot

**Get the hardware:** [NSK Balance Bot from Protolux Electronics](https://protolux.io/store/nsk-balance-bot).

**You’ll need:** a Nerves Starter Kit with its Balance Bot add-on, and a development
environment for building and flashing Nerves firmware. The package documentation
lists the target and system requirements.

**You’ll work towards:** a robot that can read its IMU, drive its wheels and balance.
The `bb_nsk` tools let you add those subsystems one at a time.

[Start with bb_nsk](https://hexdocs.pm/bb_nsk/) ·
[Meet the balance bot](@/robots/balance-bot.md)

## I’m bringing my own hardware

**Start here if you have a different robot, a sensor, or a servo you want to use.**
You’ll need the hardware’s interface and power specifications, plus a way to connect
it to your host computer or board.

1. **Describe a small piece first.** Use [Your First Robot](https://hexdocs.pm/bb/01-first-robot.html)
   to model a joint or mechanism before trying to describe the entire machine.
2. **Look for an existing driver.** Browse the [packages that build on bb](https://hex.pm/packages/bb/dependents)
   and check the relevant package’s supported hardware and setup instructions.
3. **Add support where it’s missing.** The guides to [writing a sensor](https://hexdocs.pm/bb/write-custom-sensor.html)
   and [writing an actuator](https://hexdocs.pm/bb/12-writing-an-actuator.html)
   explain how a hardware module fits into the framework.

**Your first milestone:** one sensor reporting a reading, or one actuator responding
to a command. Get that working, then grow the robot around it.

## Not sure which way to go?

Tell us what you have, what you’d like it to do, and how familiar you are with
Elixir. [Ask on Discord]({{ config.extra.discord_url }}) and we can help you choose
a starting point.

Still looking for an idea? [Meet the robots](@/robots/_index.md) to see what other
people have built.
