# Home Assistant Server

Minimal Home Assistant Container setup intended for an always-on Mac mini.

## Requirements

- Docker Desktop
- The Mac mini connected to the home LAN
- Port `8123` available

In Docker Desktop settings, enable startup at login. Configure macOS so the
Mac mini does not sleep while it is acting as the Home Assistant server.

## Start

```bash
docker compose up -d
```

Open Home Assistant from another device on the same LAN:

```text
http://MAC_MINI_LAN_IP:8123
```

To find the Mac mini's LAN IP in macOS, open:

```text
System Settings
-> Network
-> Ethernet or Wi-Fi
-> Details
-> IP Address
```

You can also check from Terminal. Run both commands and use the address returned
by the active network connection:

```bash
ipconfig getifaddr en0
ipconfig getifaddr en1
```

The address normally begins with `192.168.` or `10.`. This Docker setup publishes
port `8123` on the Mac mini itself, so use the Mac mini's IP address rather than
a Docker container IP.

For example:

```text
http://192.168.1.50:8123
```

Reserve the Mac mini's IP address in the router so clients and hooks always use
the same address.

## Status and logs

```bash
docker compose ps
docker compose logs -f home-assistant
```

## Stop

```bash
docker compose down
```

## Update

```bash
docker compose pull
docker compose up -d
```

Home Assistant data is stored under `config/`. Back up this directory before
updating or moving the server.

## Migrate the existing desk-alive Home Assistant

Do not run the old and new Home Assistant instances at the same time.

First stop the existing instance:

```bash
cd ../desk-alive
docker compose down
```

Then, from this directory, copy its Home Assistant data:

```bash
rsync -a ../desk-alive/ha-config/ ./config/
```

Transfer this entire `home-assistant-server` directory to the Mac mini and run:

```bash
docker compose up -d
```

After verifying the new instance, update clients such as desk-alive:

```text
DESK_ALIVE_HA_URL=http://MAC_MINI_LAN_IP:8123
```

Keep Home Assistant on the LAN. Do not expose port `8123` directly to the
internet.
