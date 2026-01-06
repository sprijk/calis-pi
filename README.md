# Calis Pi

Raspberry Pi 5 home server configuratie voor de familie Calis.

## Overzicht

Deze repository bevat documentatie en configuratie voor onze Raspberry Pi 5 home server met:

- **Home Assistant** - Domotica platform met HACS
- **ESPHome** - DIY sensor en device management
- **Docker** - Container management

## Hardware

- Raspberry Pi 5
- 52Pi N04 NVMe HAT
- Transcend 512GB NVMe SSD
- Boot vanaf NVMe (geen SD-kaart)

## Verbinden met de Pi

### Vanuit het thuisnetwerk (Ziggo 192.168.178.x)

Als je verbonden bent met het Ziggo WiFi netwerk, kun je de Pi bereiken op:

| Verbinding | IP-adres | Status |
|------------|----------|--------|
| WiFi | 192.168.178.145 | Actief (primair) |
| Ethernet | 192.168.178.143 | Niet aangesloten |

**SSH verbinding:**
```bash
ssh pi@192.168.178.145
```

### Web Interfaces

| Service | URL | Beschrijving |
|---------|-----|--------------|
| Home Assistant | http://192.168.178.145:8123 | Domotica dashboard |
| ESPHome | http://192.168.178.145:6052 | ESP device management |

## Handige Commando's

Na het inloggen via SSH:

```bash
# Bekijk draaiende containers
docker ps

# Home Assistant logs bekijken
docker logs -f homeassistant

# ESPHome logs bekijken
docker logs -f esphome

# Home Assistant herstarten
docker restart homeassistant

# Systeem status
lsblk              # Schijven bekijken
df -h              # Schijfruimte
free -h            # Geheugen
```

## Documentatie

Zie [CLAUDE.md](CLAUDE.md) voor gedetailleerde technische configuratie.

## Toekomstige Plannen

- [ ] **VPN server** - Voor familieleden om veilig op afstand te verbinden
- [ ] **Externe toegang Home Assistant** - Via Cloudflare Tunnel of port forwarding door de Ziggo router
- [ ] **Backup strategie** - Automatische backups van configuratie
- [ ] **Monitoring** - Prometheus/Grafana voor systeem monitoring
