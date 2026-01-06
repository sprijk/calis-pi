# MIQ - Raspberry Pi 5 Home Server

## Project Overview

Dit project beheert een Raspberry Pi 5 als home server, bereikbaar via SSH en WireGuard VPN.

## Hardware

- Raspberry Pi 5
- 52Pi N04 NVMe HAT (M.2 2280)
- Transcend 512GB NVMe SSD (TS512GMTE220S)
- Boot vanaf NVMe (geen SD-kaart nodig)

## Netwerk

| Interface | IP-adres | MAC-adres | Omschrijving |
|-----------|----------|-----------|--------------|
| eth0 | 192.168.178.143 | 2c:cf:67:f5:26:cc | Lokaal (Ziggo netwerk) |
| wlan0 | 192.168.178.145 | 2c:cf:67:f5:26:cd | WiFi (SSID: ziggo) |
| wg0 | 10.100.200.3 | - | WireGuard VPN |

### WireGuard VPN
- Endpoint: vpn.nauticsensors.com:51820
- Server: 10.100.200.1
- Config: `/etc/wireguard/wg0.conf`

## SSH Toegang

```bash
# Via lokaal netwerk
ssh pi@192.168.178.143

# Via WireGuard VPN
ssh pi@10.100.200.3
```

## Geinstalleerde Services

### Docker
- Versie: 26.1.5
- Compose: 2.26.1

### Home Assistant
- Locatie: `/home/pi/homeassistant/`
- Config: `/home/pi/homeassistant/config/`
- Custom components (HACS): `/home/pi/homeassistant/config/custom_components/`
- Web UI: http://192.168.178.143:8123
- HACS: Geinstalleerd

```bash
# Start/stop Home Assistant
cd /home/pi/homeassistant
docker compose up -d
docker compose down

# Logs bekijken
docker logs -f homeassistant

# HACS updaten
docker exec homeassistant bash -c 'wget -O - https://get.hacs.xyz | bash -'
docker restart homeassistant
```

### ESPHome
- Locatie: `/home/pi/esphome/`
- Web UI: http://192.168.178.143:6052
- Geconfigureerde apparaten:
  - `analogboard.yaml`
  - `espcrouser.yaml`

```bash
# Start/stop ESPHome
docker start esphome
docker stop esphome

# Logs bekijken
docker logs -f esphome
```

### Enphase Envoy (Zonnepanelen)
Twee Envoys beschikbaar in het netwerk:
- 192.168.178.104 (SN: 122230052082, met meter)
- 192.168.178.190 (SN: 121904077051, zonder meter)
- Firmware: D8.3.5167 (vereist Enphase Cloud credentials)

## OS Informatie

- OS: Debian GNU/Linux 13 (trixie) 64-bit
- Kernel: aarch64
- Geinstalleerd via Raspberry Pi Network Install

## Belangrijke Commando's

```bash
# Systeem status
docker ps
sudo wg show
lsblk

# NVMe HAT config (in /boot/firmware/config.txt)
dtparam=pciex1
dtparam=pciex1_gen=3
```

## Toekomstige Projecten

- [ ] Meer Docker containers toevoegen
- [ ] Backup strategie implementeren
- [ ] Monitoring setup (Prometheus/Grafana)
