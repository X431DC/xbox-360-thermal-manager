# Xbox 360 Thermal Manager

## Latest Release: Version 2 – Plugin + Companion GUI

I've been working on a proper update to Thermal Manager, and it's finally ready to share. Version 2 pairs an updated version of the background plugin with a brand-new standalone **Thermal Manager GUI** app so you don't have to guess what your console is doing or mess about with config files manually.

### What's new in v2

- **Standalone GUI app:** A clean 720p interface that shows your motherboard revision, whether the plugin is active, live CPU/GPU/eDRAM temperatures, and your current fan duty percentage.
- **Custom target temperatures (45°C–70°C):** You can now dial in your own targets for CPU, GPU, and eDRAM right from the controller (hold D-pad Left/Right to scroll quickly). Sliders stay green up to 60°C and turn amber above 60°C as a quick visual heads-up that you're into the warmer end.
- **Instant apply:** Hitting **A** saves your settings to `Hdd1:\thermalmanager.cfg` and pushes them straight to the running plugin in real time—no reboot required.
- **Updated plugin:** Now communicates directly with the GUI for live fan duty readouts and instant target updates, while keeping the smooth automatic fan ramping from v1.

### How it works

The plugin still does all the heavy lifting in the background. On boot, it checks for `Hdd1:\thermalmanager.cfg` and uses your saved targets. If there's no config file, it simply runs on its built-in defaults. Fan control stays completely automatic based on whichever sensor needs the most cooling, and if anything ever goes wrong, it hands control straight back to the SMC so your console stays safe.

### Installation

1. **Plugin:** Copy `thermal manager.xex` to your hard drive and set it as a plugin in DashLaunch, then reboot.
2. **GUI:** Unzip the `ThermalManagerGUI` folder (keeping all four files together inside it) and drop it wherever you keep your homebrew—`Hdd1:\Apps\`, a USB stick, etc. Launch `default.xex` whenever you want to check temps or tweak your targets.

### Controls (GUI)

- **D-Pad Up / Down:** Select CPU, GPU, or eDRAM
- **D-Pad Left / Right (tap or hold):** Adjust target temperature
- **A:** Save & apply immediately
- **X:** Reset to defaults
- **B:** Exit back to dashboard

---




## Previous Release: Version 1.1 Beta


# xbox-360-thermal-manager
Temperature-responsive fan control plugin for compatible softmodded xbox 360 consoles V1.1-BETA
# Xbox 360 Thermal Manager – V1.1 Beta (Phat & Slim Consoles)

A lightweight, near-silent custom fan-control plugin for the Xbox 360. It replaces the stock SMC automatic fan curve with a smooth, temperature-responsive thermal ramp designed to keep consoles noticeably cooler than stock without annoying fan hunting or sudden 100% spin-ups.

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


---

**Xbox 360 Thermal Manager – V1.1 Beta**

Community testing and feedback appreciated.
