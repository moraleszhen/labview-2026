<h1 align="center">Labview 2026 - Graphical Test and Measurement Development for Windows 10/11</h1>

<p align="center"><i>A block-diagram programming environment for engineers and scientists building automated test, measurement, and control systems. This page covers system requirements, configuration paths, deployment targets, keyboard shortcuts, CLI flags, and troubleshooting steps for Labview 2026 on Windows 10 and Windows 11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-06b6d4?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Labview 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://moraleszhen.github.io/labview-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#deployment-target-comparison">Deployment Target Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Labview 2026 is a graphical development environment where programs are assembled by wiring virtual instruments, terminals, and signal graphs on a block diagram rather than by typing text statements. The environment compiles the diagram to native code and can target the local PC, real-time controllers, or FPGA hardware.

### What It Does

The block diagram editor connects sources, sinks, and analysis nodes with dataflow wires. Front panels expose knobs, gauges, and waveform charts as the runtime interface, and the project explorer tracks VIs, libraries, and hardware targets under one build specification.

### Who It Is For

Test engineers, hardware validation teams, and instrumentation developers who need to acquire signals from DAQ devices, PXI chassis, or serial instruments and turn them into repeatable automated measurements. It is also used in academic settings for teaching dataflow concepts and control loop design.

### What Ships in the Build

The installer bundles the Labview development environment, the NI-DAQmx and VISA runtime dependencies, the hardware configuration utility, and the command-line build tool used for headless compiles. Example projects for analog input, counter I/O, and serial loopback are included.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Quad-core 2.5 GHz | Octa-core 3.2 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| Display | 1920x1080, 100% scaling | 2560x1440, dual monitor |
| Storage | 20 GB free on system drive | 40 GB SSD NVMe |
| Hardware driver | NI-DAQmx 2025 Q4 runtime | NI-DAQmx 2026 with PXIe chassis |

## Key Features

* **Dataflow Block Diagram** , wire terminals and functions together to define execution order by data dependencies rather than line-by-line code.
* **Hardware Deployment Targets** , compile and push the same diagram to a desktop, a real-time PXI controller, or an FPGA target.
* **Front Panel Builder** , design controls, gauges, and waveform charts that bind directly to block diagram terminals.
* **Signal Analysis Libraries** , apply filtering, FFT, peak detection, and statistics nodes without writing DSP code.
* **Project Explorer** , group VIs, hardware targets, and build specifications into a single versionable project file.
* **Headless CLI Build** , invoke the build tool from a batch script or CI agent to compile and package deliverables without opening the IDE.
* **Hardware Configuration Import** , load NI MAX configuration exports so channel names and scaling carry into new diagrams.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\National Instruments\LabVIEW 2026` | User-level IDE preferences, palette customization, recent files |
| `%LOCALAPPDATA%\National Instruments\LabVIEW 2026\Cache` | Compiled object cache, VI snippet thumbnails |
| `%PROGRAMDATA%\National Instruments\LabVIEW 2026` | Machine-wide settings, licensing tokens, template locations |
| `%PROGRAMDATA%\National Instruments\NI-DAQmx\Devices` | Exported hardware configuration for connected DAQ devices |
| `%USERPROFILE%\Documents\LabVIEW 2026\Projects` | Default working directory for new project files |
| `%LOCALAPPDATA%\National Instruments\Logs` | Driver and build tool log output by session |

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switchable to Beta for early hardware driver access |
| Compiler cache size | 2 GB | Raise on machines with many large VIs and 32 GB RAM |
| Auto-start on login | Disabled | Enable per-user in Preferences > Startup |
| Telemetry | Opt-in | Disable in Preferences > Privacy; only anonymized usage counts |
| Default palette tab | Functions | Change to Controls for front panel heavy workflows |
| Log verbosity | Info | Set to Debug for build failures, then revert |
| Compile on save | Enabled | Disable to shorten save time on large projects |

## Deployment Target Comparison

| Target | Compile Time | Typical Latency | Memory Footprint | When to Pick |
|---|---|---|---|---|
| Windows Desktop | 2 to 10 s | 1 to 5 ms | 200 to 800 MB | Bench instrumentation, prototyping |
| NI Real-Time PXI | 1 to 4 min | 50 to 200 us | 64 to 256 MB | Deterministic control loops |
| FPGA (PXIe / RIO) | 5 to 30 min | sub-microsecond | 10 to 50 MB | Hard real-time I/O and custom timing |
| Standalone Executable | 1 to 2 min | 1 to 10 ms | 150 to 600 MB | Shipping a locked test application |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open block diagram | Ctrl+E |
| Toggle front panel / diagram | Ctrl+Shift+E |
| Run VI | Ctrl+R |
| Abort execution | Ctrl+. (period) |
| Add to project | Ctrl+T |
| Show Context Help | Ctrl+H |
| Search palette | Ctrl+Space |
| Zoom to fit | Ctrl+Shift+F |
| Align selected objects | Ctrl+Shift+A |
| Toggle breakpoint | Ctrl+Shift+B |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--build` | `<spec.vi>` | Compile a project build specification headlessly |
| `--target` | `desktop\|rt\|fpga` | Select the deployment target for the build |
| `--output` | `<folder>` | Write the compiled artifact to a specific directory |
| `--log` | `<file>` | Capture build and loader output to a log file |
| `--verbose` | none | Emit per-VI compile timing to stdout |
| `--daq-import` | `<config.xml>` | Load a hardware configuration export before build |
| `--no-cache` | none | Force full recompile, bypassing the object cache |
| `--validate` | `<project.lvproj>` | Check project references without building |

```bash
lvbuild-cli --build "MotorTest.lvproj" --target rt --output "\\builds\motor" --log build.log
```

| Exit Code | Meaning |
|---|---|
| 0 | Build completed successfully |
| 1 | Build specification not found or malformed |
| 2 | VI compile error, check the log file |
| 3 | Hardware target unreachable |
| 4 | License check failed for the target module |

## Troubleshooting

### Block diagram will not compile after upgrade

VIs saved in an older format may reference deprecated primitives that no longer link cleanly in Labview 2026.

1. Open the affected VI and run Tools > Profile > VI Analyzer on the project.
2. Replace deprecated nodes flagged in the analyzer report with their current equivalents.
3. Clear the compile cache at `%LOCALAPPDATA%\National Instruments\LabVIEW 2026\Cache`.
4. Rebuild and confirm the error count drops to zero.

### FPGA compile times out on the CI agent

Headless FPGA compiles need a running compile worker that the agent cannot reach.

1. Verify the compile worker service is running on the build machine.
2. Confirm firewall rules allow traffic on the worker port from the CI subnet.
3. Pass `--no-cache --verbose` to the build command to see which stage stalls.
4. Extend the build timeout in the CI job definition to at least 45 minutes.

### DAQ device not detected in the project

The device appears in Windows Device Manager but not in the Labview hardware tree.

1. Open NI MAX and confirm the device initializes without an error code.
2. Export the hardware configuration from NI MAX to `%PROGRAMDATA%\National Instruments\NI-DAQmx\Devices`.
3. Restart the hardware configuration service, then rescan in the project explorer.
4. Check that the NI-DAQmx runtime version matches the IDE version.

### Front panel scaling broken on high DPI monitors

Controls and graphs render oversized or clipped when the display scale is above 150%.

1. Right-click the Labview shortcut and open Properties > Compatibility.
2. Set the override to "Application" for DPI scaling behavior.
3. In Preferences, set the front panel scale mode to Fixed Size.
4. Reopen the VI and confirm controls snap to the intended pixel grid.

## FAQ

### Can the same block diagram target both a desktop PC and an FPGA?

Yes. The diagram must be partitioned so hardware-timed loops sit inside the FPGA target and host-side logic stays on the desktop. Shared memory and DMA nodes bridge the two, and each partition compiles separately against the FPGA clock constraint.

### Does the CLI build tool require a licensed IDE session?

No. The build tool authenticates against the installed license at `%PROGRAMDATA%` and runs without the IDE open, which is why it works inside CI agents. FPGA builds still need the FPGA module license present on the compile machine.

### How do I move a project between two machines with different hardware?

Remove absolute target references from the project, then use the hardware configuration export from NI MAX to rebind device names on the destination machine. Relative paths for VIs and libraries should be used throughout so the project opens without relinking.

## Notes

Labview, NI-DAQmx, and PXI are trademarks of National Instruments Corporation. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Interface details, driver versions, and defaults described here reflect the current Labview 2026 release and may change in future updates.