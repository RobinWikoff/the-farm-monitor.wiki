# Hosting Infrastructure

## Purpose
Documents the physical hardware, network layout, and procurement status for self-hosted deployment of the Rust farm-monitor-api binary (Phase D, see issue #95 and #131).

## Terminal Naming Standard
Use these exact terms for all setup instructions:
- VS Code Terminal: terminal inside this repository workspace.
- Pi SSH via PC Terminal: terminal session where the PC is SSH'ed into the Raspberry Pi.

Instruction convention:
- Build/cross-compile and `scp` from VS Code Terminal.
- Service management and runtime checks from Pi SSH via PC Terminal.

### Reconnect Protocol (after Pi reboot)
Use this exact flow every time a reboot is part of the step list:
1. Open Pi SSH via PC Terminal.
2. Run:
```bash
ssh robinwikoff@farm-monitor-pi.local
```
3. If hostname resolution fails, use Pi IP:
```bash
ssh robinwikoff@192.168.0.194
```
4. Verify session target:
```bash
hostname
```
Expected: `farm-monitor-pi`.

---

## Hardware Inventory

### Accessories and Cables (shared / still needed)

| Item | Status | Notes |
|---|---|---|
| Ethernet cable (Cat5e or Cat6) | **In hand** | Shared between Pi and laptop via switch |
| Unmanaged ethernet switch (5-port) | **In hand** | Splits one router port to Pi 4 + laptop |
| MicroHDMI cable | Optional | Pi 4 uses micro-HDMI; only needed for monitor setup — headless SSH avoids this |

---

## Network Layout

```
[Router/Modem]
      |
      | (one ethernet port)
      |
[5-port unmanaged switch]
      |           |
[Raspberry Pi]  [Laptop]  (+ 2 spare ports)
```

Both Pi and laptop share the single router port through the switch. Pi gets a stable wired connection; laptop uses ethernet when needed and WiFi otherwise.

### Remote Access (to decide — see issue #131)
- **Tailscale** (recommended): install on Pi, access dashboard by Pi's Tailscale IP from anywhere. No port forwarding, no public IP exposure.
- **Local only**: access via Pi's LAN IP, no external access.
- **Port forward**: expose port 8080 on home router's public IP. Simple but exposes the service publicly.

---

## Procurement List

| Item | Est. Cost | Where to get |
|---|---|---|
| Ethernet cable Cat5e/Cat6 (3–6 ft) | Acquired | — |
| 5-port unmanaged switch | Acquired | — |
**Estimated additional required spend: $0** (current core hosting hardware in hand)

> Pi 1 fallback would also need: full-size SD card ($8–12), Micro USB power supply ($5–10) — adds ~$13–22.

### Raspberry Pi 4 Model B — **Preferred host candidate**

| Item | Value |
|---|---|
| Model | Raspberry Pi 4 Model B |
| RAM | 4 GB |
| CPU | Quad-core Cortex-A72 (ARMv8), 1.5 GHz |
| Ethernet | Gigabit (built-in) |
| Storage slot | MicroSD |
| Power connector | USB-C (5V/3A) |
| Status | **In hand** |
| Source | CanaKit Pi 4 4GB Ultimate Kit |

### Pi 4 Accessories (from CanaKit Ultimate Kit)

| Item | Status | Notes |
|---|---|---|
| CanaKit USB-C Power Supply (5V/3A, noise filter) | **In hand** | 5-foot cable, UL listed |
| SanDisk 32 GB MicroSD card (NOOBS pre-loaded) | **In hand** | Class 10; flashed with Raspberry Pi OS |
| CanaKit Premium Black Case (high gloss) with fan | **In hand** | Fan included in case |
| Set of 3 aluminum heat sinks | **In hand** | Pre-install before first boot |
| Micro HDMI to HDMI cable (6 ft, 4K60P) | **In hand** | Available if headless setup fails |
| USB card reader | **In hand** | For flashing MicroSD from laptop |
| Ethernet cable | **Needed** | Shared with laptop via switch |

### Raspberry Pi 1 Model B V1.1 — Backup / retire

| Item | Value |
|---|---|
| Model | Raspberry Pi 1 Model B V1.1 (2014) |
| RAM | 512 MB |
| CPU | Single-core ARM1176JZF-S (ARMv6), 700 MHz |
| Ethernet | 100 Mbps (built-in) |
| Storage slot | Full-size SD card (confirmed) |
| Power connector | Micro USB (5V, 1A minimum) |
| Status | **In hand** — backup option only |

---

## Technical Notes

### Architecture — Pi 4 (preferred)
The Pi 4 uses ARMv8 (`aarch64` / `arm64`). Cross-compile from the dev container targeting `aarch64-unknown-linux-gnu`.

Key implications:
- Full modern OS support: **Raspberry Pi OS 64-bit (Bookworm)** recommended.
- Rust `aarch64-unknown-linux-gnu` is Tier 1 supported — straightforward cross-compilation.
- Cross-compilation via `cross` crate or `cargo build --target aarch64-unknown-linux-gnu` with `gcc-aarch64-linux-gnu` linker.

### OS Recommendation (Pi 4)
- **Raspberry Pi OS 64-bit (Bookworm)** — current stable, full ARMv8, `apt`, SSH, systemd.
- Flash with Raspberry Pi Imager; enable SSH and set hostname/user before first boot (headless — no monitor needed).

### Architecture — Pi 1 Model B (fallback only)
- ARMv6 (`armv6l`), target `arm-unknown-linux-gnueabihf`.
- Requires Raspberry Pi OS Legacy 32-bit (Bullseye). Modern OS images do not support ARMv6.
- Only use if Pi 4 is unavailable.

### Resource Fit
The `farm-monitor-api` binary uses ~15–30 MB RAM and negligible CPU. The Pi 4 (any RAM variant) is well above the minimum. Even the Pi 1's 512 MB handles it, but Pi 4 is strongly preferred for OS support simplicity.

---

## Task List

### Physical setup
- [x] Check Pi 4 RAM variant (label on board) — 4 GB
- [x] Check microSD card size (label on card) — 32 GB
- [x] Procure: ethernet cable, 5-port switch
- [x] Flash Raspberry Pi OS 64-bit (Bookworm) to microSD (headless, SSH enabled)
- [x] Connect Pi 4 to switch; connect switch to router and laptop
- [x] Boot Pi 4, confirm SSH access from laptop (user: robinwikoff)

### Software setup
- [x] Install Rust cross-compilation toolchain (`aarch64-unknown-linux-gnu`) in dev container
- [x] Build release binary: `cargo build --release --target aarch64-unknown-linux-gnu`
- [x] Copy binary to Pi via `scp`
- [ ] Set up `VISUAL_CROSSING_API_KEY` environment variable on Pi (placeholder file created; real key still needed)
- [x] Create systemd unit to run `farm-monitor-api` as a persistent service
- [x] Confirm dashboard loads from laptop browser at Pi's LAN IP:8080

### Current runtime status (2026-06-23)
- `farm-monitor.service` is enabled and survives reboot.
- Service binds to `0.0.0.0:8080` via systemd override (`FM_BIND_ADDR=0.0.0.0:8080`).
- Health endpoint reachable from PC:
      - `curl -I http://farm-monitor-pi.local:8080/healthz` -> `HTTP/1.1 200 OK`

### Network / access
- [ ] Decide on remote access method (Tailscale vs local-only vs port forward) — close issue #131
- [ ] If Tailscale: install on Pi, install on client devices, confirm access

### Phase D cutover
- [ ] Side-by-side validation: compare Rust dashboard output against Python/Streamlit
- [ ] Document rollback procedure (revert: `streamlit run app.py` or Streamlit Cloud)
- [ ] Decommission Streamlit Cloud deployment
- [ ] Close issue #95

---

## Related Issues
- [#131](https://github.com/RobinWikoff/the-farm-monitor/issues/131) — Deployment target decision
- [#95](https://github.com/RobinWikoff/the-farm-monitor/issues/95) — Phase D cutover runbook
