https://maker.pro/storage/ZTUXLMv/thumb/ZTUXLMvJ55MXtwzsl3WyvU2I0ScK53cmLet0JBGT.png# Pwnagotchi - 3D Printed Case Build Log

> A portable WiFi handshake collector built on a Raspberry Pi Zero W, Waveshare 2.13" e-ink display, UPS-Lite battery board, and PCF8523 RTC module. Housed in a custom 3D printed copper PLA case.

![All parts laid out](images/all-parts.jpg)

---

## Table of Contents

- [Overview](#overview)
- [Parts List](#parts-list)
- [RTC Wiring](#rtc-wiring)
- [Assembly](#assembly)
- [Software Setup](#software-setup)
- [Results](#results)

---

A pwnagotchi is an AI-powered device that learns to maximize WiFi handshake capture by tuning its behavior over time. It runs [Pwnagotchi](https://pwnagotchi.ai/) - an open source project that turns a Raspberry Pi into a passive network auditing tool with a personality.

This build wraps the standard hardware stack in a custom 3D printed enclosure with a copper PLA finish, adds an RTC module for timekeeping without network sync, and integrates a UPS-Lite battery board for portable operation.

## Overview


| Property  | Value                               |
| --------- | ----------------------------------- |
| SBC       | Raspberry Pi Zero W                 |
| Display   | Waveshare 2.13" e-Paper HAT Rev 2.1 |
| Battery   | UPS-Lite V1.2                       |
| RTC       | PCF8523 module                      |
| Case      | FDM 3D printed, copper PLA          |
| Firmware  | Pwnagotchi (jayofelony fork)        |
| Interface | I2C (display + RTC), SPI            |

---

## Parts List


| Part                        | Notes                                          |
| --------------------------- | ---------------------------------------------- |
| Raspberry Pi Zero W         | Single core, built-in WiFi                     |
| Waveshare 2.13" e-Paper HAT | Rev 2.1, SPI interface, fits Pi Zero footprint |
| UPS-Lite V1.2               | Pi Zero battery board, I2C battery monitoring  |
| PCF8523 RTC module          | I2C, CR1220 coin cell backup battery           |
| CR1220 coin cell            | RTC backup power                               |
| 3D printed enclosure        | Copper PLA, custom design                      |
| Micro SD card               | 8GB minimum, name brand recommended            |
| Dupont jumper wires         | For RTC connections                            |

---

## RTC Wiring

The Raspberry Pi Zero W has no onboard RTC - without network access it loses time on every reboot. The PCF8523 module adds hardware timekeeping via I2C, backed by a CR1220 coin cell so time persists when the device is powered off.

*RTC setup reference: [How to Add an RTC Module to Raspberry Pi](https://maker.pro/raspberry-pi/tutorial/how-to-add-an-rtc-module-to-raspberry-pi) - Jonathan Miller, Maker Pro*

![RTC wiring diagram](https://maker.pro/storage/ZTUXLMv/thumb/ZTUXLMvJ55MXtwzsl3WyvU2I0ScK53cmLet0JBGT.png)
*Image credit: [maker.pro](https://maker.pro/raspberry-pi/tutorial/how-to-add-an-rtc-module-to-raspberry-pi)*

The Waveshare HAT occupies the full 40-pin header. Wire the RTC to the HAT's passthrough header - electrically identical to wiring direct to the Pi.


| PCF8523 Pin | GPIO Header Pin | Function |
| ----------- | --------------- | -------- |
| VCC         | Pin 1           | 3.3V     |
| GND         | Pin 6           | Ground   |
| SDA         | Pin 3           | GPIO2    |
| SCL         | Pin 5           | GPIO3    |

The PCF8523 sits at I2C address `0x68`. The UPS-Lite sits at `0x36`. No address conflict.

![RTC wired to stack](images/rtc-wired.jpg)

---

## Assembly

The stack order from bottom to top: UPS-Lite battery board, Pi Zero W, Waveshare e-Paper HAT. The RTC module mounts separately and routes wires through a slot in the enclosure to the HAT passthrough pins, then hot-glued in place with the case lid covering it.

![Dry fit of full stack](images/dry-fit.jpg)

![Completed build](images/completed.jpg)

---

## Software Setup

Running the [jayofelony fork](https://github.com/jayofelony/pwnagotchi) of pwnagotchi - the original project is unmaintained.

**Flash the image:**

Use Raspberry Pi Imager. Extract the `.img.xz` first if Imager won't accept it directly. Use a name-brand SD card - cheap cards fail under sustained writes.

**Boot partition edits before first boot:**

`config.txt` - add at the bottom:

```
dtoverlay=i2c-rtc,pcf8523
dtoverlay=dwc2
dtparam=spi=on
dtparam=i2c_arm=on
```

`cmdline.txt` - add after `rootwait` (keep everything on one line):

```
modules-load=dwc2,g_ether
```

Create `config.toml` on the boot partition (Save As, All Files in Notepad to avoid `.txt` extension):

```toml
main.name = "pwnagotchi"
main.lang = "en"
main.whitelist = []

main.plugins.grid.enabled = true
main.plugins.grid.report = true
main.plugins.grid.exclude = []

ui.display.enabled = true
ui.display.type = "waveshare_2"
ui.display.color = "black"

fs.memory.enabled = true
fs.memory.mounts.data.size = "100m"

main.iface = "wlan0"
main.mon_start_cmd = "iw phy phy0 interface add mon0 type monitor && ifconfig mon0 up"

wifi.client.enabled = true
wifi.client.password = "yourpassword"
wifi.client.ssid = "yourssid"
```

**After first boot - RTC setup via SSH:**

```bash
# Verify RTC detected (should show UU at 0x68 after overlay loads)
sudo i2cdetect -y 1

# Remove fake hardware clock
sudo apt-get -y remove fake-hwclock
sudo update-rc.d -f fake-hwclock remove
sudo systemctl disable fake-hwclock

# Comment out systemd check in hwclock-set
sudo nano /lib/udev/hwclock-set
# Comment out: if [ -e /run/systemd/system ] ; then / exit 0 / fi
# Comment out the two --systz lines

# Sync time from Pi to RTC (requires network on first run)
sudo hwclock -w

# Verify
sudo hwclock -r
```

**SSH via USB:**

Set a static IP on the USB network adapter that appears when the Pi is connected via data port:

- IP: `10.0.0.1`
- Subnet: `255.255.255.0`
- Gateway: `10.0.0.1`

```bash
ssh pi@10.0.0.2
# default password: raspberry
```

---

## Results

Portable pwnagotchi in a 3D printed copper PLA enclosure with e-ink display, hardware RTC, and integrated battery management.

![Completed build](images/completed.jpg)

---

## Resources

- [Pwnagotchi Project](https://pwnagotchi.ai/)
- [jayofelony/pwnagotchi](https://github.com/jayofelony/pwnagotchi) - actively maintained fork
- [How to Add an RTC Module to Raspberry Pi](https://maker.pro/raspberry-pi/tutorial/how-to-add-an-rtc-module-to-raspberry-pi) - Jonathan Miller, Maker Pro
- [Waveshare 2.13" e-Paper HAT Wiki](https://www.waveshare.com/wiki/2.13inch_e-Paper_HAT)

---

*Built by [Christopher Wells](https://github.com/ChrisWells-Dev) - Part of an ongoing series of hand-built hardware projects.*
