---
title: "PAM3 vs PAM4 in High-Speed Signaling & Modern Protocols"
date: 2026-12-26
slug: pam3-vs-pam4-signaling
summary: "A technical deep dive into 3-level (PAM3) and 4-level (PAM4) Pulse Amplitude Modulation: Nyquist bandwidth savings, SNR penalties, ternary block coding (3B2T/11B7T), Gray coding, SerDes equalization, FEC, and adoption across USB4 v2, GDDR7, 1000BASE-T1, PCIe 6.0, and 400G/800G Ethernet."
tags: [signal-integrity, electronics, protocols, serdes, pam4, pam3]
series: "SIGNAL INTEGRITY"
draft: false
---

## Why Binary NRZ Hit a Physical Wall

For decades, high-speed serial links relied on **NRZ (Non-Return-to-Zero, or PAM2)**: two voltage levels representing 1 bit per symbol (Unit Interval, UI). Scaling throughput meant doubling the symbol rate (baud rate), which pushes the signal's fundamental **Nyquist frequency** (`f_Nyquist = Baud / 2`) higher into the channel's steepest insertion-loss region.

On copper PCB traces, backplanes, and passive USB-C cables, **skin effect** (proportional to `sqrt(f)`) and **dielectric loss** (proportional to `f`) attenuate high-frequency harmonics rapidly, closing the receiver's eye via **Inter-Symbol Interference (ISI)**. Past ~28–32 Gbps per lane, keeping NRZ forces expensive ultra-low-loss laminates, shorter reach, or active retimers.

![Real digital oscilloscope eye diagram capture illustrating NRZ signal transitions and jitter margin (Source: Wikimedia Commons, CC BY-SA 3.0)](../../assets/oscilloscope-eye-diagram.png)

To keep scaling data rates without pushing Nyquist frequencies into unusable attenuation bands, modern SerDes architectures moved to **multi-level Pulse Amplitude Modulation (PAM)**—encoding more than 1 bit per symbol so the baud rate (and therefore the Nyquist frequency) stays lower:

- **PCIe 6.0 (64 GT/s per lane):** Running NRZ would require 64 GBaud (`32 GHz` Nyquist). Switching to **PAM4** halves the symbol rate to **32 GBaud** (`16 GHz` Nyquist)—the exact same Nyquist frequency as PCIe 5.0!
- **USB4 Version 2.0 (80 Gbps symmetric = 2 × 40 Gbps lanes):** Running **25.6 GBaud PAM3** keeps the Nyquist frequency at **12.8 GHz**, allowing existing passive 40 Gbps USB-C cables to carry double the bandwidth.

---

## Core Signal-Integrity Trade-Off: NRZ vs PAM3 vs PAM4

| Parameter | NRZ (PAM2) | PAM3 | PAM4 |
|---|---|---|---|
| **Voltage Levels** | 2 (`-1, +1`) | 3 (`-1, 0, +1`) | 4 (`-3, -1, +1, +3`) |
| **Vertical Eyes** | 1 | 2 | 3 |
| **Theoretical Bits / Symbol** | `1.000` (`log2(2)`) | `~1.585` (`log2(3)`) | `2.000` (`log2(4)`) |
| **Practical Coding Efficiency** | `1.00` (before line coding) | `1.50`–`1.57` (`3B2T` / `11B7T`) | `2.00` (Gray-coded pairs) |
| **Eye Height (same Vpp)** | `1.00 × Vpp` | `0.50 × Vpp` | `0.333 × Vpp` |
| **Peak-to-Peak SNR Penalty vs NRZ** | `0 dB` | `~6.02 dB` (`20·log10(2)`) | `~9.54 dB` (`20·log10(3)`) |
| **FEC / Equalization Overhead** | Optional / light | Moderate (CTLE/DFE + light FEC) | Mandatory (ADC/DSP + strong FEC) |

> **The key engineering intuition:** At equal peak-to-peak transmitter swing (`Vpp`), PAM4 doubles bit density per baud but compresses each of its 3 vertical eyes to **one-third** of NRZ (`20·log10(1/3) = -9.54 dB` SNR penalty). PAM3 sacrifices ~21% of PAM4's theoretical spectral efficiency (`1.585` vs `2.0` bits/symbol) to recover **~3.5 dB of vertical eye height** (`-6.02 dB` vs `-9.54 dB`), making it far more tolerant of crosstalk, reflections, and low-cost connectors.

![NRZ vs PAM3 vs PAM4 vertical eye opening and SNR penalty comparison](../../assets/pam-eye-comparison.svg)

---

## Line Coding: Ternary Block Mapping (PAM3) vs Gray Coding (PAM4)

### How PAM3 Maps Binary Bits to Ternary Symbols ("Trits")

Because `3` is not a power of `2`, a single PAM3 symbol cannot represent an integer number of bits. Instead, PAM3 PHYs group multiple bits across multiple Unit Intervals:

- **`3B2T` (IEEE 802.3bp 1000BASE-T1 & GDDR7):** Two ternary symbols provide `3^2 = 9` unique combinations, which cleanly encode **3 binary bits** (`2^3 = 8` data states) with **1 spare state** reserved for control, framing, or DC-balance management (`1.50` bits/symbol).
- **`11B7T` (USB4 Version 2.0):** Seven ternary symbols provide `3^7 = 2,187` combinations, encoding **11 binary bits** (`2^11 = 2,048` states) with 139 spare codewords for disparity control and run-length limiting—achieving `11/7 ≈ 1.571` bits/symbol (**>99% of the theoretical `log2(3)` limit**).

### Why PAM4 Mandates Gray Coding

In PAM4, the most probable slicing error caused by additive Gaussian noise or residual ISI is misreading a voltage level as one of its **immediate neighbors**. If binary encoding (`00, 01, 10, 11`) were used linearly, a single-level error between `01` and `10` would flip **both bits**. Gray coding solves this so adjacent levels differ by exactly 1 bit:

```text
Voltage Level:   -3      -1      +1      +3
Gray Mapping:    00      01      11      10
Adjacent Diff:       1b      1b      1b
```

With Gray coding, `BER ≈ SER / 2` at high SNR, cutting effective bit errors nearly in half before Forward Error Correction even runs.

---

## Equalization, Receiver Architecture & Mandatory FEC

Compressing vertical eyes by `6–9.5 dB` also makes links far more sensitive to **nonlinearities** (transmitter RLM — Ratio of Level Mismatch), **jitter**, and **reflections**. Modern PHYs combine three layers of defense:

1. **Transmit Pre-Emphasis (TX FFE):** A 3- to 5-tap Feed-Forward Equalizer boosts high-frequency transitions at the transmitter to pre-compensate for channel roll-off.
2. **Receiver Equalization (CTLE + DFE / ADC-DSP):**
   - PAM3 links (like GDDR7 and USB4 v2) can often close the eye with analog **CTLE** (Continuous-Time Linear Equalizer) + **DFE** (Decision Feedback Equalizer), keeping silicon area and picojoules-per-bit low.
   - 100G/lane+ PAM4 links (IEEE 802.3ck / 802.3dj) typically move to **ADC + DSP** receivers, sampling the waveform digitally to run deep FFE + MLSE/Viterbi equalization at the cost of higher power and latency.
3. **Forward Error Correction (FEC):**
   - Raw **pre-FEC BER** on a 100G PAM4 link is often around `1e-4` to `1e-5`—completely unusable for raw packets.
   - **400G/800G Ethernet** uses **Reed-Solomon RS(544, 514)** KP4-FEC (~100 ns latency) to drive **post-FEC BER below `1e-15`**.
   - **PCIe 6.0** cannot tolerate Ethernet-style 100 ns FEC latency on memory loads/stores, so it introduces fixed 256-byte **Flit mode** with a lightweight, low-latency FEC (<10 ns) backed by link-level CRC retry.

---

## Where Each Scheme Wins in Production Protocols

![High-speed protocol landscape mapping NRZ, PAM3, and PAM4 across lane rates](../../assets/pam-protocols-map.svg)

- **PAM3 Production Standards:**
  - **USB4 Version 2.0:** `25.6 GBaud` PAM3 (`11B7T`) achieving 80 Gbps symmetric (or 120/40 Gbps asymmetric) over existing certified passive USB-C cables.
  - **GDDR7 (JEDEC JESD239):** `3 bits / 2 UI` PAM3 delivering 32–48 Gbps/pin with lower thermal and power-per-bit overhead than GDDR6X's PAM4.
  - **1000BASE-T1 (IEEE 802.3bp):** `750 MBaud` PAM3 (`3B2T`) over a single unshielded twisted pair for automotive EMC compliance.
- **PAM4 Production Standards:**
  - **IEEE 802.3bs & 802.3ck (400G / 800G Ethernet):** `26.5625 GBaud` (50G/lane) and `53.125 GBaud` (100G/lane) PAM4 with mandatory RS(544, 514) FEC.
  - **PCI Express 6.0:** `32 GBaud` PAM4 delivering 64 GT/s per lane (~128 GB/s bidirectional on x16) using Flit mode + lightweight FEC.
  - **IEEE 802.3dj (200G/lane Ethernet):** Pushes PAM4 past 106 GBaud with ADC/DSP equalization and concatenated FEC.

---

## Practical Takeaways for Hardware & Infrastructure Design

1. **Insertion-Loss Dominated Channels:** Choose **PAM4** when high-frequency loss is the primary bottleneck and the system budget supports DSP equalization + FEC (datacenter fabrics, PCIe 6.0, optical transceivers).
2. **Power, Latency & Legacy-Cable Budgets:** Choose **PAM3** when reusing bandwidth-limited copper interconnects or minimizing transceiver power/area (USB4 v2, GDDR7, automotive single-pair Ethernet).
3. **System-Level Budget Matters More Than Raw Modulation:** Always evaluate **pJ/bit**, **FEC latency**, **RLM linearity**, and **channel return loss** together—moving from PAM3 to PAM4 buys ~26% more bits/Hz, but costs ~3.5 dB of SNR margin and significantly heavier receiver complexity.

---

## Verified Open-Access References

1. **IEEE 802.3bs Public Task Force** — *200 Gb/s and 400 Gb/s Ethernet (PAM4 & RS-FEC Baseline Presentations)* — [ieee802.org/3/bs](https://www.ieee802.org/3/bs/)
2. **IEEE 802.3ck Public Task Force** — *100 Gb/s per Lane Electrical Interfaces (53.125 GBaud PAM4)* — [ieee802.org/3/ck](https://www.ieee802.org/3/ck/)
3. **IEEE 802.3bp Public Task Force** — *1000BASE-T1 Single Twisted-Pair Automotive Ethernet (PAM3 / 3B2T)* — [ieee802.org/3/bp](https://www.ieee802.org/3/bp/)
4. **USB-IF Document Library** — *USB4 Version 2.0 Public Specifications (PAM3 80 Gbps / 120 Gbps)* — [usb.org/documents](https://www.usb.org/documents)
5. **Wikipedia — Pulse-Amplitude Modulation** — *Mathematical overview of NRZ, PAM3, PAM4, and SNR trade-offs* — [Pulse-amplitude modulation](https://en.wikipedia.org/wiki/Pulse-amplitude_modulation)
6. **Wikipedia — PCI Express (6.0)** — *64 GT/s PAM4, Flit Mode, and Lightweight FEC architecture* — [PCI Express](https://en.wikipedia.org/wiki/PCI_Express)
7. **Wikipedia — GDDR7 SDRAM** — *Transition from GDDR6X PAM4 to GDDR7 PAM3 signaling* — [GDDR7 SDRAM](https://en.wikipedia.org/wiki/GDDR7_SDRAM)
8. **Wikipedia — USB4 (Version 2.0)** — *25.6 GBaud PAM3 physical layer over USB Type-C* — [USB4](https://en.wikipedia.org/wiki/USB4)
9. **Wikimedia Commons (CC BY-SA 3.0)** — *Real Oscilloscope Eye Diagram Capture (`File:Augendiagramm_oszi.png`)* — [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Augendiagramm_oszi.png)
