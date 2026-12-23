# Model-Driven Trustworthy Digital Twins: 4-Layer Drift (A2), Loss-Aware Lineage (A3), SHACL/IDS Gates (A4) & Bounded Agency A0-A3 (A5) (`mde-trustworthy-dt`)

Flagship research, experiment, and product repository orchestrated externally by `agent-ops`.

- **Objective:** `mde-trustworthy-dt`
- **Target Venues:** ACM/IEEE MODELS / IEEE TSE / SoSyM
- **Hardware Target:** `docker-x86-arm64`
- **Default Compute Target:** `mac-docker`

## Structure
- `repo_manifest.yaml` — Declarative contract read by `agent-ops` (`merge_gate.py`, `deliverables.py`).
- `specs/` — Approved `SPEC.md`, `tasks.json` DAGs, and locked `falsification_rules.json`.
- `src/` — Product & core mechanism implementation.
- `experiments/` — `harness.yaml`, `hil_requirements.yaml`, SOTA baselines, adaptive adversary probes, and ablations.
- `firmware/teensy41/` — Bare-metal ARM Cortex-M7 DWT/PMU firmware (for Teensy 4.1 HIL targets).
- `tests/` — Unit/integration suites (`tests/locked/` is immutable to worker branches).
- `paper/` — LaTeX manuscript importing `paper/generated/metrics_macros.tex` compiled strictly from `results.json`.

## Hardware-in-the-Loop (HIL) Setup (Hybrid Docker + Edge Teensy 4.1 Telemetry)

- **Primary Docker Suite (`A3` PROV-O Loss-Aware Lineage & `A4` SHACL vs IDS Gates):** Runs deterministically in offline Docker (`docker-x86-arm64`) with RDF/SHACL/IFC/NGSI-LD test corpora.
- **Edge HIL Suite (`A2` 4-Layer Semantic Drift & `A5` Bounded Agency A0–A3 Shadow Mode):** Uses a physical **Teensy 4.1** connected to `ubuntu-lab` as a live cyber-physical edge telemetry source emitting `ARM_DWT_CYCCNT`-timestamped sensor frames (with hardware-injected bias, schema mutation, and synchronization-horizon drift).

### Required & Optional Bench Hardware
| Component | Requirement | Purpose |
| :--- | :--- | :--- |
| `ubuntu-lab` SSH host | **Required** for edge HIL bridge | Hosts live edge telemetry ingestion & synchronization-horizon timing |
| **Teensy 4.1** + data Micro-USB cable (`/dev/ttyACM*`) | Optional for `A3`/`A4`, **Recommended for `L3` `A2`/`A5`** | Streams real hardware-timestamped telemetry (onboard MCU temp/ADC or I2C BME280/INA219 sensor) |
| I2C Sensor Breakout (BME280 / INA219 on `SDA=Pin 18`, `SCL=Pin 19`, `3.3V`, `GND`) | Optional | Adds real physical environmental/power drift beyond synthetic sensor faults |

### Host Setup on `ubuntu-lab` (Teensy 4.1 Toolchain & Permissions)
```bash
ssh ubuntu-lab '
  sudo apt-get update && sudo apt-get install -y \
    gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi \
    libusb-dev git make gcc pipx can-utils iproute2 python3-serial
  pipx install platformio
  git clone https://github.com/PaulStoffregen/teensy_loader_cli /tmp/teensy_loader_cli || true
  make -C /tmp/teensy_loader_cli && sudo install -m 755 /tmp/teensy_loader_cli/teensy_loader_cli /usr/local/bin/
  curl -fsSL https://www.pjrc.com/teensy/00-teensy.rules | sudo tee /etc/udev/rules.d/00-teensy.rules >/dev/null
  sudo udevadm control --reload-rules && sudo udevadm trigger
  sudo usermod -aG dialout,plugdev $USER
'
```
*(Re-open SSH or reboot `ubuntu-lab` after `usermod` so the `dialout` group takes effect.)*

### Preflight, Execution & Missing-Setup Diagnostics
Run deterministic HIL preflight from `agent-ops` before dispatching silicon measurements:
```bash
./scripts/agentops.sh cli hil preflight --repo mde-trustworthy-dt
./scripts/agentops.sh cli hil run --repo mde-trustworthy-dt --trials 1000
```

- **Logs:** Every preflight check appends structured entries to `agent-ops/logs/hil_preflight.log` and writes `hil-preflight.json` + `hil-preflight.log` inside the run artifact directory.
- **Missing Setup Behavior (Fail-Closed, Zero Fabrication):** If any required check fails, `hil preflight` / `hil run` logs `[HIL-PREFLIGHT] [MISSING][REQUIRED] <check_id>` with detected host state and copy-paste remediation commands, and exits **`11` (`AWAITING_HIL_SETUP`)** without fabricating `L3-TEENSY41-PMU` silicon numbers.
