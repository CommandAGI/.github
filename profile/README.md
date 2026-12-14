# CommandAGI

Building the infrastructure for a world under command — the intelligence to see what's moving, the tools to act, and the connections and experience to get it done across markets, companies, software, and the physical world.

**Make anything happen.** *Simple at the surface. Comprehensive underneath. The work is the proof.*

[commandagi.com](https://commandagi.com) · [Documentation](https://commandagi.com/docs) · [@commandAGI](https://x.com/commandAGI) · `hello@commandagi.com`

<p align="center">
  <img src="https://raw.githubusercontent.com/CommandAGI/.github/main/profile/assets/commandagi-overview.jpg" width="100%" alt="CommandAGI environments and CAD/EDA/simulation outputs: humanoid CNC tending, wet-lab plate handling, machined aluminum PCB enclosure, and 3D print farm" />
  <br />
  <em>Clockwise from top-left: Unitree G1 CNC tending in Rapier3D, automated wet-lab bench, 3D print farm replay, and parametric CNC-machined PCB enclosure.</em>
</p>

---

## Core Repositories

| Repository | What it is | Status |
| --- | --- | --- |
| [`commandagi-core-public`](https://github.com/CommandAGI/commandagi-core-public) | Open-core CAD/CAM/EDA kernels, physics & simulation engine, 50+ hardware drivers, local host, and workbench shell | Active |
| [`worldsim`](https://github.com/CommandAGI/worldsim) | Offline 3D embodied simulation suite built on CommandAGI Core (rigid, soft-tissue, vibrational, acoustic & desktop environments) | Active |
| [`commandagi-sdk-python`](https://github.com/CommandAGI/commandagi-sdk-python) | Python SDK (`pip install commandagi`) for threads, cloud computers, 3D robot simulations, and connected hardware | Active |
| [`commandagi-sdk-typescript`](https://github.com/CommandAGI/commandagi-sdk-typescript) | TypeScript SDK (`npm i commandagi`) and `cagi` CLI | Active |
| [`commandagi-sdk-rust`](https://github.com/CommandAGI/commandagi-sdk-rust) | Rust SDK (`cargo add commandagi`) for code-first hardware & document declarations | Active |
| [`canvas-engineering`](https://github.com/CommandAGI/canvas-engineering) | Type system for structured multimodal latent spaces in video diffusion transformers ([site](https://commandagi.github.io/canvas-engineering/)) | Research |
| [`neurosymbolic-harness`](https://github.com/CommandAGI/neurosymbolic-harness) | Graph-structured neurosymbolic runtime combining low-rank neural associators with learnable symbolic subgraphs | Research |

---

## Learning Examples (For Developers & Agents)

Runnable reference examples covering hardware bring-up, simulation, mobile/embodied control, and platform workflows:

- **Hardware & Simulation**: [`connect-a-so101-arm`](https://github.com/CommandAGI/commandagi-example-connect-a-so101-arm) (Python) · [`connect-a-virtual-rover`](https://github.com/CommandAGI/commandagi-example-connect-a-virtual-rover) (Python) · [`host-a-marlin-3d-printer`](https://github.com/CommandAGI/commandagi-example-host-a-marlin-3d-printer) (JS)
- **Mobile & Embodied Control**: [`ios-human-as-robot`](https://github.com/CommandAGI/commandagi-example-ios-human-as-robot) (Swift) · [`android-human-and-drone-control`](https://github.com/CommandAGI/commandagi-example-android-human-and-drone-control) (Kotlin)
- **Agents & Platform Operations**: [`launch-a-computer-agent`](https://github.com/CommandAGI/commandagi-example-launch-a-computer-agent) (JS) · [`rent-and-control-a-device`](https://github.com/CommandAGI/commandagi-example-rent-and-control-a-device) (JS) · [`offer-a-robot-for-rent`](https://github.com/CommandAGI/commandagi-example-offer-a-robot-for-rent) (JS) · [`place-capacity-market-orders`](https://github.com/CommandAGI/commandagi-example-place-capacity-market-orders) (JS)

## Embedded Firmware

Open MIT firmware for connecting physical sensors and actuators directly to CommandAGI:

- [`commandagi-firmware-ESP32-32S-OV3660-cam`](https://github.com/CommandAGI/commandagi-firmware-ESP32-32S-OV3660-cam) · [`commandagi-firmware-ESP32-BLE-relay`](https://github.com/CommandAGI/commandagi-firmware-ESP32-BLE-relay) · [`commandagi-firmware-ESP32-SPI-SO101-arm`](https://github.com/CommandAGI/commandagi-firmware-ESP32-SPI-SO101-arm)

---

*All simulation results, benchmarks, and capability boundaries are documented per-repository alongside test suites and known limitations.*
