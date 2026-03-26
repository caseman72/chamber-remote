# Chamber Remote

ESPHome-based Chamberlain garage door controller using an AUNMAS dual relay module (ESP32-WROOM-32E).

## Hardware

**Board:** [AUNMAS Dual Channel Relay Module](https://www.amazon.com/dp/B0CDGP1LZT) (ESP32-WROOM-32E, 4MB flash, DC 5-60V)

### Pin Map

| Pin    | GPIO | Function        |
|--------|------|-----------------|
| DO1    | 16   | Door relay      |
| DO2    | 17   | (unused)        |
| DI1    | 32   | Closed sensor   |
| DI2    | 25   | Open sensor     |
| DI3    | 27   | Move button     |
| LED    | 23   | Status LED      |

### Wiring

- **Relay (DO1)** connects across the garage door wall button terminals (simulates button press)
- **Closed sensor (DI1)** connects to a limit switch at bottom of door travel
- **Open sensor (DI2)** connects to a limit switch at top of door travel
- **Move button (DI3)** optional physical button for local control

## Setup

1. Copy `secrets.example.h` to `secrets.h` and fill in your credentials
2. First flash via USB (requires external CP2102 adapter — no onboard USB):
   ```bash
   ./build.sh
   esptool --before no-reset --after hard-reset --baud 460800 \
     --port /dev/cu.usbserial-0001 --chip esp32 write-flash -z \
     --flash-size detect \
     0x1000 .esphome/build/chamber-remote/.pioenvs/chamber-remote/bootloader.bin \
     0x8000 .esphome/build/chamber-remote/.pioenvs/chamber-remote/partitions.bin \
     0x9000 .esphome/build/chamber-remote/.pioenvs/chamber-remote/ota_data_initial.bin \
     0x10000 .esphome/build/chamber-remote/.pioenvs/chamber-remote/firmware.bin
   ```
3. Subsequent updates via OTA:
   ```bash
   ./upload.sh chamber-remote.local
   ```

## Home Assistant

Auto-discovers via MQTT as a **cover** entity (`device_class: garage`) with:

- **Open/Close/Stop** actions (all pulse the same relay — single-button door)
- **State tracking** via limit switch sensors (open, closed, or transitioning)

## MQTT Topics

| Topic | Description |
|-------|-------------|
| `chamber-remote/cover/garage_door/state` | open / closed |
| `chamber-remote/cover/garage_door/command` | OPEN / CLOSE / STOP |
| `chamber-remote/binary_sensor/door_closed/state` | ON / OFF |
| `chamber-remote/binary_sensor/door_open/state` | ON / OFF |
| `chamber-remote/status` | online / offline |
