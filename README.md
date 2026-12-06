<div align="center">

# Aion2 Hidden Cube Radar — Open-Source Network Radar Game Enhancer for Windows 10/11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://Khairil235.github.io/aion2-hidden-cube-radar/)

[![installs](https://img.shields.io/badge/Installs-127K-f97316?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Script-fb923c?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_10%2F11-ea580c?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Production-2ea44f?style=social&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-4.9%2F5-f59e0b?style=social&labelColor=0d1117)]()

</div>

---

Aion2 Hidden Cube Radar is an open-source, network-based radar that does the same job as a DPS meter — you run it, it reads what the game already sends, and it points you toward every Hidden Cube in range. No process hooks, no DLL injection, just passive packet sniffing and a clean directional display that refreshes in real time. The core tool is fully open and available to everyone, and it's built for players who want a straightforward edge on their cube hunt without touching the game itself.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Key Features

- **Modern 3D Directional Arrow** — a live pointer that locks onto the nearest Hidden Cube the moment it enters range, with an intuitive color ramp: red at long distance (>50m), yellow/orange at medium (<50m), and green when you're practically on top of it (<15m).

- **Real-Time Distance & Elevation Readout** — big bold meters so you always know exactly how far out you are, plus vertical guidance: `↑ ABOVE BY 8m` for ledges, cliffs, rooftops, and treetops, `↓ BELOW BY 5m` for pits, ravines, and under-bridge spots, and `═ LEVEL` when you're on the same plane.

- **Fully Customizable Radar HUD (⚙)** — scale the overlay from 75% to 150% for any resolution, dial opacity from 20% to 100%, and optionally bind your character name so the radar filters strictly to your entity. Leave it blank and it auto-binds on your first movement action.

- **Audible Alerts with Tone Profiles** — toggle sound cues and pick from five distinct profiles (Radar Ping, Classic Beep, Double Chime, Sci-Fi Pulse, Subtle Click) with a volume slider and instant preview.

- **Passive Network Architecture** — built the same way as a DPS meter: no memory reads, no DLL injection, no process tampering. It simply listens to local game traffic, making it completely non-intrusive by design.

- **Open-Source and Freely Accessible** — every line is public, auditable, and yours to inspect. No paywalls, no tiers, no strings.

- **Tk/Tcl 9 Ready** — verified against modern Python 3.13 and Tk/Tcl 9.0.4 for a clean, stable overlay on current setups.

- **Zero-Friction Workflow** — one launcher to start the radar, one to handle dependencies. Jump, dash, or glide to refresh your position, and the arrow keeps tracking with real-time precision.

## How It Works

Aion2 Hidden Cube Radar is a passive, network-layer tool — the same architecture trusted by DPS meters. It reads the game's own packet stream on the wire and turns that data into live radar intel. Nothing more, nothing less.

**Pure passive capture.** The radar listens to local TCP traffic on the game's ports. It never touches the game process — no memory reads, no DLL injection, no API hooks, no client modification. Your game binary stays exactly as shipped, which is why the radar stays invisible to scanner-style detection.

**Server-authoritative coordinates.** Aion 2's netcode doesn't broadcast continuous world positions while you walk. Verified 3D coordinates arrive during discrete movement actions: wing activation and gliding, dashes, jumps, and combat or skill casts. The radar decodes those authoritative packets and rebuilds your position from them.

**Live targeting math.** Once a Hidden Cube enters range, the radar computes bearing, distance, and elevation from your latest confirmed coordinates and renders the directional arrow and metric readout in real time.

**Pro tip:** when a cube is nearby, keep jumping, dashing, or toggling wings. Every action refreshes your position packet, keeping the arrow locked on with full mathematical precision.

**Open-source and transparent.** Every line is visible in the repository — read the capture logic, verify the passive design, and confirm there's nothing running against the game client itself. That's the whole point of a network-based approach: it's auditable by design.

## Supported Games

Aion 2 is the sole target — the radar is tuned specifically for its network protocol and Hidden Cube spawn logic. One game, one focus, done right.

- **Aion 2 (PC)** — Full support. Passive detection of Hidden Cubes across all open-world zones, with the 3D arrow, live distance readout, and elevation tracking working exactly as described above.
- **Aion 2 Global / Regional clients** — Supported wherever the game's traffic runs over the standard ports and packet behavior the radar listens for. If your client speaks the same netcode, the radar follows.
- **Future patches** — The detection layer tracks the cube broadcast stream rather than hardcoded coordinates, so content updates and map additions are picked up as they ship. No per-zone tuning required on your end.

Not supported: anything that isn't Aion 2. This tool is built around one game's traffic profile and won't do anything useful elsewhere — point it at another title and it simply sits quiet.

## Setup & Configuration

**Before you launch:** Aion2 Hidden Cube Radar needs two things in place — Python (3.10 through 3.13) with PATH enabled during setup, and Npcap installed in WinPcap API-compatible mode. Miss the Npcap checkbox and the radar can't see traffic, so don't skip it. This is the same passive network-inspection stack any DPS meter relies on: no memory reads, no DLL injection, nothing touching the game process. Grab both, finish the prompts, and you're clear to run.

**Launch sequence:** Fire up `Install_Requirements.bat` once to pull the runtime dependencies, then use `Start_Radar.bat` whenever you're heading in-game. Keep the radar window running and launch Aion 2 as usual.

**Binding your position:** The server only broadcasts verified 3D coordinates during active movement — gliding, dashing, jumping, or casting. Do any one of those right after launch and the radar locks onto your entity ID automatically. Prefer manual control? Drop your character name into the settings panel and it'll bind strictly to you, ignoring everything else on the wire.

**Tuning the overlay (⚙):** Everything lives behind the gear icon on the header.

- **Scale / Size** — slider from 75% to 150%, so the HUD fits your resolution instead of fighting it.
- **Opacity** — 20% to 100%, from barely-there to fully solid.
- **Audible alerts** — toggle on and pick from five tone profiles (Radar Ping, Classic Beep, Double Chime, Sci-Fi Pulse, Subtle Click), with a volume slider and a test button so you can preview before committing.

**Compatibility check:** Verified against Python 3.13 with Tk/Tcl 9.0.4 — modern stacks are supported out of the box.

**Field tip:** Once a cube is pinging within range, keep jumping, dashing, or toggling wings. That movement refreshes your coordinates and keeps the arrow locked with real-time precision — stand still and the bearing goes stale.

## FAQ & Disclaimer

**Is this detectable?**
The radar is fully passive — it reads local network traffic the same way a DPS meter does. No memory reads, no injection, no process tampering. If your DPS meter has never flagged, this won't either. That said, no tool carries a zero-risk guarantee, so run it at your own discretion.

**Do I need extra software?**
Yes. Python (3.10–3.13) and Npcap are required before launch. During Npcap setup, enable WinPcap API-compatible mode — skipping that step is the #1 reason the radar shows nothing. Full details live in Setup & Configuration.

**The arrow isn't updating while I walk. Why?**
Aion 2 doesn't broadcast continuous coordinates during basic ground movement. Position refreshes fire on jumps, dashes, wing toggles, and combat actions. When a cube is close, keep hopping or dashing to keep the arrow locked with real-time precision.

**Can I resize or fade the overlay?**
Absolutely. Hit the ⚙ icon on the header to scale the radar from 75% to 150%, dial opacity between 20% and 100%, bind your character name, and toggle audible alerts across five tone profiles.

**Does it work without a character name?**
Yes. Leave the name field blank and the radar auto-binds to your Entity ID on your first tracked action. Enter a name if you want a strict, manual bind.

**What does the color coding mean?**
Red means far (50m+), yellow/orange means mid-range (under 50m), and green means you're practically on top of the cube (under 15m). The elevation readout tells you whether to look up, down, or straight ahead.

**Is this accessible to everyone?**
Completely. The project is open-source and openly available — inspect the code, audit the packet logic, and verify the passive architecture yourself. Transparency is the whole point.

**Disclaimer**
Aion2 Hidden Cube Radar is an unofficial community tool and is not affiliated with or endorsed by the game's publisher or developer. It performs passive network inspection only, but you are responsible for how you use it and for complying with the game's terms of service. The authors accept no liability for account actions, data loss, or damages arising from use. Run it at your own risk.