# Calis Pi

Raspberry Pi 5 home server configuratie voor de familie Calis.

## Overzicht

Deze repository bevat documentatie en configuratie voor onze Raspberry Pi 5 home server met:

- **Home Assistant** - Domotica platform met HACS
- **ESPHome** - DIY sensor en device management
- **WireGuard VPN** - Veilige remote toegang
- **Docker** - Container management

## Hardware

- Raspberry Pi 5
- 52Pi N04 NVMe HAT
- Transcend 512GB NVMe SSD
- Boot vanaf NVMe (geen SD-kaart)

## Documentatie

Zie [CLAUDE.md](CLAUDE.md) voor gedetailleerde configuratie en commando's.

## Toegang

De Pi is bereikbaar via:
- Lokaal netwerk (Ziggo)
- WireGuard VPN

## Services

| Service | Poort | Beschrijving |
|---------|-------|--------------|
| Home Assistant | 8123 | Domotica dashboard |
| ESPHome | 6052 | ESP device management |
