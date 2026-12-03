# Vanta OS — Documentation

## What is Vanta?

Vanta OS is a Debian-based Linux distribution designed for cybersecurity students and professionals looking for a guided, minimal, and powerful pentesting environment.

Unlike other distros that overwhelm users with hundreds of tools, Vanta focuses on a clear workflow — powered by SPECTR as its core engine.

---

## Minimum Requirements

| Component | Minimum |
|---|---|
| CPU | 64-bit dual core |
| RAM | 4GB |
| Storage | 30GB |
| Architecture | x86_64 |

---

## Installation

> Coming soon — ISO under development.

Vanta OS will be distributed as a bootable ISO image, compatible with:
- Installation on physical hardware
- Dual boot with Windows 10/11
- Virtual machine (VirtualBox, VMware)
- Live USB boot

---

## SPECTR — Core engine

SPECTR is the core tool of Vanta OS. Available globally from the terminal:

    spectr scan.txt --lang en --report
    spectr scan.txt --masscan --lang en

More info: [github.com/guiaraneda-blip/spectr](https://github.com/guiaraneda-blip/spectr)

---

## Philosophy

- **Workflow first** — every tool has a clear purpose
- **Bilingual** — native Spanish and English
- **Minimalist** — no noise, no bloat
- **For students** — built by one, for everyone
