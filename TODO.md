# TODO

## GPS location (van on the HA map)

Starlink reportedly stopped sharing dish location over the local network in May 2026,
so use a GPS module on the Canaduino instead.

### Parts (~$27, Amazon)

- [ ] GPS module, GT-U7 / NEO-6M compatible (Beffkkip), $9.99
- [ ] Bingfu waterproof active GPS antenna, SMA male, $8.99
- [ ] Rydocyee IPEX1 (U.FL) to SMA female cable, 6", 2-pack, $7.99

### Wiring

| GT-U7 | Canaduino |
|-------|-----------|
| VCC | Same power terminal as the DS18B20 |
| GND | GND |
| TXD | SCL/A5 (GPIO 12) |

RXD and PPS stay unconnected. GPS output is 9600 baud.

### Steps

- [ ] Bench test over USB by a window with the included antenna (LED blinks once it has a fix)
- [ ] Solder the header pins or wires
- [ ] Check the SMA plug (~3/8") fits through the Starlink roof port, and how to reseal it
- [ ] Mount the antenna on the roof, a foot or more from the dish, with a drip loop before the port
- [ ] Firmware: ESPHome `uart` + `gps` on GPIO 12, publish position over MQTT
- [ ] HA: add the van as a device tracker on the map
