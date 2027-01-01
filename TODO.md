# TODO

## GPS location (van on the HA map)

Starlink reportedly stopped sharing dish location over the local network in May 2026,
so use a GPS module on the Canaduino instead.

### Parts ($26.97, ordered from Amazon Dec 28, 2026; check off on arrival)

- [ ] GPS module, GT-U7 / NEO-6M compatible (Beffkkip), $9.99
- [ ] Bingfu waterproof active GPS antenna, SMA male, $8.99
- [ ] Rydocyee IPEX1 (U.FL) to SMA female cable, 6", 2-pack, $7.99

### Wiring

| GT-U7 | Canaduino |
|-------|-----------|
| VCC | 3.3V through REL3, so it can be switched off in the shop (metal roof) |
| GND | GND (J13) |
| TXD | SCL/A5 (GPIO 12) |

Before connecting TXD, check it reads about 3.3V, not 5V (GPIO 12 is a 3.3V pin).
RXD and PPS stay unconnected. GPS output is 9600 baud.

### Steps

- [ ] Solder the header pins or wires first, before the antenna cable is attached
- [ ] Check the module sends data over USB with no antenna, and that TXD reads about 3.3V
- [ ] Plug the IPEX1 adapter cable in once, straight down, and never unplug it (it deforms and pops loose after that; use the spare cable if it has to come off)
- [ ] Bench test over USB by a window with the Bingfu antenna, not the included one (LED blinks once it has a fix)
- [ ] Hot glue the IPEX1 plug and the first inch of cable to the board, and anchor the SMA end so nothing pulls on it
- [ ] Check the SMA plug (~3/8") fits through the Starlink roof port, and how to reseal it
- [ ] Mount the antenna on the roof, a foot or more from the dish, with a drip loop before the port
- [x] Firmware: ESPHome `uart` + `gps` on GPIO 12, publish position over MQTT
- [x] Outside: turn on GPS Power, wait for a fix, check the van shows on the HA map
- [ ] Listen for relay clicks during a restart with GPS on (REL1-3 should hold)
