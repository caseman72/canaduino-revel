# Revel Monitor

ESPHome-based monitor for Revel van using a Canaduino PLC and Arduino Nano ESP32. Monitors temperature, DC voltage, and Lithionics LiFePO4 batteries via BLE.

## Hardware

- **Controller**: [Canaduino MEGA328 PLC](https://www.universal-solder.ca/product/canaduino-mega328-plc-100-v2-smd-for-arduino-nano/) with Arduino Nano ESP32
- **Temperature Sensor**: DS18B20 on 1-Wire bus (GPIO 11 / Canaduino SDA/A4 terminal)
- **GPS**: GT-U7 (NEO-6M) with an external antenna, UART on GPIO 12 (Canaduino SCL/A5 terminal)
- **Batteries**: 3x Lithionics LiFePO4 with NeverDie BMS (BLE)

## Features

- Revel van temperature monitoring (DS18B20)
- DC voltage monitoring (0-25V ADC sensor)
- Lithionics battery monitoring via BLE (voltage, cell voltages, SOC, current, temperature, capacity)
- Relay-controlled fan output
- Starlink power via REL2, with RF remote override on DI3 (QIACHIP 433MHz relay)
- Starlink auto-on: 5 min without WiFi turns REL2 on, unless the last network was
  AC-917 (a deliberate Starlink-off while away sticks; flag persisted across reboots)
- Van location on the HA map (GPS, powered by REL3). GPS turns on and off with
  Starlink; the HA switch overrides until Starlink is next switched
- Fan, Starlink and GPS relays hold through reboots and OTA updates (`hold_state`)
- Sprinter key fob control via REL4–REL6: Unlock, Lock, Unlock & Windows Down,
  Lock & Windows Up, Vent Windows & Lock, Close Vent & Lock (fob is unpowered except
  while a command runs). Ignored while the van is moving (GPS over about 5 mph, until
  30 s after stopping); without a GPS fix the fob always works
- MQTT trouble light: the Nano's RGB LED is red whenever the broker is unreachable
- WiFi diagnostics (RSSI, IP, connected SSID)
- Dual WiFi network support with automatic failover (ESPHome `networks:` block)
- Remote restart capability (P5 button)

## MQTT

Connects to a local Mosquitto broker at `hive.manion.org` (port 1883). Topic prefix: `revel`

Home Assistant auto-discovery enabled with MAC-based unique IDs.

> **Note:** `hive.manion.org` is a public A-record pointing at a **Tailscale-only IP**
> (`100.77.186.118`). The ESP32 can't run Tailscale, so it reaches the broker through the
> van's GL.iNet router (`AC-917`), which bridges LAN → tailnet. See
> [Router: reaching the Tailscale broker](#router-reaching-the-tailscale-broker) if the
> device shows "unavailable" in Home Assistant.

## Router: reaching the Tailscale broker

Because the broker lives on Tailscale and the ESP32 doesn't, the GL.iNet router
(GL-MT3000 Beryl AX "small-slate", firmware 4.11, `172.16.8.1`) has to forward and **masquerade**
the van LAN into the tailnet. In the GL.iNet web UI, *Applications → Tailscale*:

1. **Advertise LAN Subnets = ON** — creates the `lan → tailscale0` forwarding and advertises
   `172.16.8.0/24` (approve the route in the Tailscale admin console).
2. **NAT (masquerading) = ON** — sets `firewall.tailscale0.masq='1'`. Without it, the broker's
   replies have no route back to the van LAN and the ESP32 shows "unavailable".

Both are native GUI settings on 4.11, so they **survive reboots** and further toggle changes
(verified 2026-10-30). Exit node and WAN access stay off.

> **History:** the van previously ran a GL-AXT1800 on firmware 4.8.3, which had no NAT toggle —
> masquerade had to be set by hand (`uci set firewall.tailscale0.masq='1'; uci commit firewall;
> /etc/init.d/firewall reload`) and was wiped whenever the GUI Tailscale toggles regenerated the zone.

The runbook script [`router/fix-mqtt-tailscale.sh`](router/fix-mqtt-tailscale.sh) still works on
small-slate (same `172.16.8.1`) — `diagnose`/`verify` are the useful modes now; `apply` is only
needed if the NAT toggle is ever off. Run it *on the router*, or pipe it over SSH:
`ssh small-slate 'sh -s verify' < router/fix-mqtt-tailscale.sh`

```sh
./fix-mqtt-tailscale.sh diagnose   # read-only health check
./fix-mqtt-tailscale.sh apply      # apply the masquerade fix + verify
```

Verify the path from any LAN host (laptop on `AC-917`):

```sh
nc -z hive.manion.org 1883
mosquitto_sub -h hive.manion.org -u canaduino -t 'revel/#' -v
```

## Setup

1. Copy `secrets.example.h` to `secrets.h` and fill in your credentials
2. First flash via USB: see [First Flash (USB)](#first-flash-usb)
3. OTA updates: `./upload.sh`

## Secrets

The `secrets.h` file is gitignored and contains:
- Primary and secondary WiFi credentials
- MQTT broker URL and credentials
- OTA password
- Lithionics battery BLE MAC addresses

See `secrets.example.h` for the template.

## Wiring

### DS18B20 Temperature Sensor
| Wire | Canaduino Terminal | Notes |
|------|-------------------|-------|
| Data | SDA/A4 (GPIO 11) | Breakout module includes the 4.7kΩ pull-up (bare sensor would need one) |
| VCC | 5V | |
| GND | GND | |

### Starlink Power + RF Remote Override
| Connection | Canaduino Terminal | Notes |
|------------|-------------------|-------|
| Van 12V (yellow) | REL2 COM (D3 / GPIO 6) | HA switch "Starlink Power", state restored on reboot |
| Starlink module REM | REL2 NO | Contact closes when REL2 is ON → Starlink enabled |
| RF box REM output (12V) | DI3 (D12 / GPIO 47) | Van 12V switched by QIACHIP (latching mode); PLC opto inputs rated to 24V. Rising edge → REL2 ON, falling edge → REL2 OFF |

Previously the RF box output fed the Starlink module's REM directly; now the RF box
only feeds DI3, and REL2 is the sole switch on the Starlink REM line.

While DI3 is held ON, HA can still turn REL2 off; cycling the RF relay off→on
(new rising edge) is required to turn it back on via RF.

### GPS (GT-U7)
| Connection | Canaduino Terminal | Notes |
|------------|-------------------|-------|
| 3.3V supply | REL3 COM (D4 / GPIO 7) | |
| VCC | REL3 NO | HA switch "GPS Power", state restored on reboot |
| GND | GND | |
| TXD | SCL/A5 (GPIO 12) | 9600 baud; RXD and PPS unconnected |

"GPS Status" in HA: Off, No data (powered but nothing heard: check the wiring), Searching
(no fix yet), or Fix with the satellite count. A first fix can take several minutes with a
clear sky.

"GPS Direction" is the direction of travel in degrees from true north (0 = N, 90 = E). It
only updates above about 3.5 mph, so a parked van keeps its last direction.

### Sprinter Key Fob
A spare fob with wires soldered to it; REL4 stands in for the coin cell.

| Connection | Canaduino Terminal | Notes |
|------------|-------------------|-------|
| Buck converter 3.3V | REL4 COM (D5 / GPIO 8) | 5V → 3.3V buck |
| Fob battery + | REL4 NO | Fob is powered only while REL4 is ON |
| Buck converter GND | REL5 COM, REL6 COM, fob battery − | |
| Fob unlock button | REL5 NO (A2 / GPIO 3) | |
| Fob lock button | REL6 NO (A3 / GPIO 4) | |

Every command runs power on → 2s → hold button → 2s → power off. Unlock and Lock hold
for 503ms; the windows buttons hold for "Windows Down Hold Time" / "Windows Up Hold Time"
(0–9s, adjustable in HA, default 8.5s). Vent Windows & Lock holds unlock for "Vent Hold Time"
(0–5s, default 2.5s), then clicks lock 1s later; each press lowers the windows further.
Close Vent & Lock holds lock for Vent Hold Time + 0.5s. A command sent while another is running waits
for it to finish. The three relays are not exposed to HA and are OFF at every boot.

## BLE Battery Discovery

The `ble_discovery/` directory contains Python tools for discovering Lithionics battery BLE addresses and protocol details:

```bash
cd ble_discovery
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python lithionics_scanner.py scan          # Find batteries
python lithionics_scanner.py enumerate MAC # List GATT services
python lithionics_scanner.py monitor MAC   # Raw BLE data
python lithionics_scanner.py parse MAC --uuid 0000ffe1-0000-1000-8000-00805f9b34fb
```

Batteries use the HM-10 BLE UART service (`0xFFE0`) and send CSV data via notifications on characteristic `0xFFE1`.

## First Flash (USB)

Connect the Nano ESP32 via USB and run:

```bash
./upload.sh /dev/cu.usbmodemXXXX   # your serial port: ls /dev/cu.usbmodem*
```

Use the script rather than running `esphome` directly: it passes in the values from `secrets.h`.

## License

MIT
