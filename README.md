# Wartronick Lab — Home Assistant IIoT Hub

Central Home Assistant (`2026.12.2`) configuration running on a **Raspberry Pi 4 Model B** (64-bit Debian Trixie, Docker), orchestrating workshop lighting, energy metering, 3D printers, environmental telemetry, media, and dual voice/AI control (**Google Home** + **LLuMy / Xiaozhi MCP**).

---

## Architecture

```mermaid
flowchart LR
    subgraph Edge["Workshop / Showroom / Highground"]
        Tuya["Tuya Devices\n(Lights, Breaker, TH Sensor, Motion)"]
        RM["ESP RainMaker\n(8 Relays + Env Sensors)"]
        Printers["Ender 3A & Ender 3B\n(OctoPrint + Cameras)"]
        RPi3["Raspberry Pi 3\n(Telemetry)"]
    end

    subgraph RPi4["Raspberry Pi 4 Master (Docker)"]
        MQTT["Mosquitto Broker :1883"]
        HA["Home Assistant Core :8123\n(2026.12.2)"]
        Go2RTC["go2rtc :1984"]
    end

    subgraph Voice["Voice, AI & Remote"]
        Tailscale["Tailscale Mesh & Funnel\n(HTTPS :443)"]
        GHome["Google Home\n(Nest Mini + Nest Hub 7 in)"]
        LLuMy["LLuMy (Xiaozhi)\n(ws_mcp_server)"]
        Spotify["Spotify Connect"]
    end

    RM --> MQTT --> HA
    RPi3 --> MQTT
    Tuya --> HA
    Printers --> HA
    Go2RTC --> HA
    HA --> Tailscale --> GHome
    HA <--> LLuMy
    Spotify <--> HA
```

---

## Hardware & Stack

| Component | Details |
| :--- | :--- |
| **Host** | Raspberry Pi 4 Model B (4 GB RAM, 128 GB MicroSD, Debian 13 aarch64) |
| **Core** | `ghcr.io/home-assistant/home-assistant:stable` (`2026.12.2`, `network_mode: host`) |
| **Telemetry Bus** | Eclipse Mosquitto MQTT + custom YAML entities (`mqtt_sensors/`, `mqtt_switches/`) |
| **Areas** | `Workshop` (`mdi:tools`), `Showroom` (`mdi:store`), `Highground` (`mdi:stairs-up`) |
| **Remote & Voice** | Tailscale Funnel (`https://<node>.ts.net`), Google Home Cloud-to-Cloud, Xiaozhi MCP (`ws_mcp_server`) |

---

## Dashboards & Custom Theme

- **Custom Theme (`themes/wartronick_lab.yaml`):** Dark obsidian palette (`#0b0f17` / `#151d2e`) with cyan (`#00d4ff`) and amber (`#f59e0b`) accents.
- **Overview (`dashboards/overview.yaml`):** 3-column symmetrical `sections` layout separating **Switches & Controls** (Column 1), **Energy Telemetry 2×2 + 3D Printer Telemetry & Cameras + Climate** (Column 2), and **Servers & Network + Presence + Media** (Column 3).
- **3D Printers (`dashboards/3d_printers.yaml`):** Side-by-side Ender 3A & Ender 3B gauges, `- / +` tile temperature controls, `Preheat PLA (60 / 200 °C)` / `Cooldown (0 °C)` scripts, and live camera feeds.
- **Energy Dashboard:** Tracks `Smart Meter WiFi Pro` (`kWh` + `W`) with static `0.85 BRL/kWh` tariff.

### Screenshots

| Overview (`Wartronick Lab` Theme — 1920×1080) | 3D Printers |
| :---: | :---: |
| ![Overview](docs/images/overview.png) | ![3D Printers](docs/images/3d_printers.png) |

| Wartronick Lab | Energy Dashboard | Cameras |
| :---: | :---: | :---: |
| ![Wartronick Lab](docs/images/wartronick_lab.png) | ![Energy](docs/images/energy.png) | ![Cameras](docs/images/cameras.png) |

| Integrations | Voice Assistants (LLuMy / Assist) | Media & Spotify | Areas (`Workshop`, `Showroom`, `Highground`) |
| :---: | :---: | :---: | :---: |
| ![Integrations](docs/images/integrations.png) | ![Voice Expose](docs/images/voice_expose.png) | ![Media](docs/images/media_spotify.png) | ![Areas](docs/images/areas.png) |

---

## Voice & Automation Highlights

- **3D Printer Voice Control (`scripts.yaml`):**
  - `script.preheat_ender3a_pla` / `script.preheat_ender3b_pla` (Bed `60 °C`, Tool `200 °C`)
  - `script.cooldown_ender3a` / `script.cooldown_ender3b` (Bed `0 °C`, Tool `0 °C`)
- **Google Home (`google_assistant` in `configuration.yaml`):** `expose_by_default: false` with explicit non-native exposure (Ender 3A/3B telemetry, cameras, reboot, preheat/cooldown scripts, and RainMaker sensors — avoiding duplicates with native Tuya/RainMaker links).
- **LLuMy (Xiaozhi):** Connected via `ws_mcp_server` exposing 50+ curated workshop entities and scripts.

---

## Repository Structure

```text
├── configuration.yaml          # Core HA config, frontend themes, recorder, MQTT includes, Google Assistant
├── scripts.yaml                # Ender 3A & 3B Preheat PLA / Cooldown scripts
├── automations.yaml            # Lab automations
├── themes/wartronick_lab.yaml  # Custom dark engineering theme
├── mqtt_sensors/               # RainMaker, RPi 3 & RPi 4 MQTT sensor definitions (with unique_id)
├── mqtt_switches/              # RainMaker 8-channel relay definitions (with unique_id)
├── dashboards/                 # Exported Lovelace YAML dashboards (overview, 3d_printers, wartronick_lab, cameras)
└── docker-compose.example.yml  # Container deployment template
```

> **Security Note:** `secrets.yaml`, `SERVICE_ACCOUNT.json`, and `.storage/` are excluded via `.gitignore`.
