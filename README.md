# Vanta OS
### A cybersecurity-focused Linux distribution built for pentesters who are just getting started.

> "Lo ve todo. No lo ve nadie."

![Vanta OS Boot Screen](branding/bootscreen/vanta-bootscreen.svg)

---

## What is Vanta?

Vanta is a Debian-based Linux distribution designed for penetration testing and ethical hacking. Unlike other security distros that overwhelm users with hundreds of tools, Vanta focuses on a curated, guided workflow — powered by SPECTR as its core engine.

Built by a cybersecurity student, for cybersecurity students.

---

## Why Vanta over Kali?

| | Kali Linux | Vanta OS |
|---|---|---|
| Tools | 600+ preinstalled | Curated essentials |
| Target user | Advanced professionals | Beginners → Advanced |
| Core engine | None | SPECTR (built-in) |
| Language | English only | Spanish + English |
| Philosophy | Tools first | Workflow first |

---

## Roadmap

What the code in this repo already does:

- [x] Tool installer for Debian/Ubuntu: base system, Go and Python tools, Nuclei templates, wordlists, post-exploitation and tunneling tools, Mullvad VPN — `scripts/install.sh`
- [x] SPECTR installed globally as the `spectr` command — `scripts/install.sh`
- [x] Recon pipeline `vanta-recon <IP|domain>`: masscan → nmap → SPECTR → subdomains and live hosts (domains only) → nuclei → ffuf — `scripts/vanta-recon.sh`
- [x] Consolidated Markdown report from a recon output folder — `scripts/generate_report.sh`
- [x] Terminal menu with a legal notice at start: SPECTR, recon, exploitation and post-exploitation tools, reports, Anonymity Mode (Tor, MAC randomization, UFW), encrypted report backups (GPG) and Timeshift snapshot listing — `scripts/boot_demo.py`
- [x] Branding: color palette and boot screen design — `branding/`
- [x] Documentation in Spanish and English — `docs/`

Not built yet:

- [ ] Bootable ISO (Debian + XFCE)
- [ ] Branding applied to GRUB, login screen and wallpaper
- [ ] Default hardening described in `config/README.md` (no config files yet)

---

## Demo

```bash
# Boot demo
python3 scripts/boot_demo.py

# SPECTR live demo
bash scripts/spectr_demo.sh
```

---

## Status

> Early development. Today Vanta is a set of scripts for Debian-based systems (developed on Kali under WSL); the bootable ISO is not built yet.

---

## Author

by GA — Cybersecurity student @ Duoc UC, Chile  
GitHub: [guiaraneda-blip](https://github.com/guiaraneda-blip)  
SPECTR: [github.com/guiaraneda-blip/spectr](https://github.com/guiaraneda-blip/spectr)

---

## Disclaimer

Vanta OS is intended for educational purposes and authorized penetration testing only.
