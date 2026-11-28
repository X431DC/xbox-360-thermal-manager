# xbox-360-thermal-manager
Temperature-responsive fan control plugin for compatible softmodded xbox 360 TRINITY consoles V1.1-BETA
# Xbox 360 Thermal Manager – V1.1 Beta (Phat & Slim Consoles)

A lightweight, near-silent custom fan-control plugin for the Xbox 360. It replaces the stock SMC automatic fan curve with a smooth, temperature-responsive thermal ramp designed to keep Trinity consoles noticeably cooler than stock without annoying fan hunting or sudden 100% spin-ups.

## Compatibility & Testing

**Motherboards:** All Phat and Slim models.

Corona, Trinity, Falcon and Jasper boards have been tested.

**Environments tested:** Tested and verified stable over several hours of idle and gameplay using PeerSlop and compatible Bad Avatar / Bad Update / XeUnshackle setups that support DashLaunch `launch.ini` plugins.

**Important:** This plugin will not load on vanilla Peer Pressure, as it does not support DashLaunch `launch.ini` plugins.

## Temperature Targets & Fan Control

The plugin polls the SMC every 5 seconds and controls the fan based on whichever temperature sensor has the highest cooling demand.

**Target temperatures:**
- CPU: 65°C
- GPU: 60°C
- eDRAM: 58°C

**Idle baseline – 25% slims & 40% Phat consoles**

A near-silent baseline fan speed designed to maintain airflow without unnecessarily increasing fan noise.

**Normal load – 25% to 55% slims & 40% to 70%**

As the console temperature rises towards its target, fan speed gradually increases from 25% to 55% or 40% to 70% depending on model. The adjustment is smooth and progressive, keeping temperatures under control without noticeable changes in fan noise or sudden increases in speed.
**Thermal failsafe – 55% to 100%**

A steeper cooling ramp above the target temperatures, increasing fan speed rapidly when additional cooling is required.

The fan reaches 100% at the following maximum thermal thresholds:
- CPU: 75°C
- GPU: 70°C
- eDRAM: 68°C

## Anti-Hunting Control

The plugin uses an asymmetrical adjustment system to respond quickly to rising temperatures while avoiding unnecessary fan-speed fluctuations.

Fan speed increases in larger steps when temperatures rise, with additional cooling applied when temperatures exceed their targets. As temperatures settle, fan speed reduces gradually in smaller increments, with a temperature buffer to prevent constant up-and-down adjustments.

The result is a smooth fan response without the noticeable hunting associated with aggressive fan-control settings.

## Safety Mechanism

**SMC automatic fan-control handback**

If an SMC temperature read fails or the plugin is unloaded, it immediately sends `0x7F` to hand fan control back to the stock SMC automatic fan curve.

**Hardware protection**

The console's built-in SMC hardware thermal shutdown remains completely untouched.

## Installation

1. Copy `thermal-manager.xex` to the root of your Xbox 360 internal hard drive.
2. Open DashLaunch and add `thermal-manager.xex` to an empty plugin slot, or edit your `launch.ini` manually.
3. Save your `launch.ini`.
4. Reboot the console.

The plugin will load automatically through DashLaunch when the console starts.

## Feedback & Version 2 Roadmap

This is a V1.1 beta test release to gather real-world feedback from the Xbox 360 community.

The plugin has been tested successfully on two Trinity, Corona, Falcon and Jasper consoles, but wider community testing will help establish compatibility and performance across different setups.

If you test it, please share:

- Which softmod / exploit setup you are using.
- Idle CPU, GPU and eDRAM temperatures.
- Temperatures during gameplay.
- How the fan behaves under changing loads.
- Any stability issues or unexpected behaviour.

Both successful results and problems are useful. The more feedback we can gather, the better.

**Version 2 roadmap**

Version 2 will introduce an INI configuration file, allowing users to set their own custom temperature targets while retaining the same proportional fan-control system.

Broader motherboard support is also planned.

---

**Xbox 360 Thermal Manager – V1 Beta (TRINITY)**

Community testing and feedback appreciated.
