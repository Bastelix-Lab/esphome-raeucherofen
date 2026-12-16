# esphome-raeucherofen

ESPHome firmware for my smoker cabinet. An ESP32-S3 runs a PID loop that drives the heater through
an SSR, steps through a smoking program in three phases (smoke, post-smoke or cook, purge), moves
the exhaust damper with a servo and switches the fan and the air pump of the smoke generator.
Everything is operated from Home Assistant or the web page of the ESP.

Deutsche Version: [README.de.md](README.de.md)

![Inside of the smoker cabinet, a DS18B20 hangs on the left](doku/raeucherschrank.jpg)

Entity names, comments, log messages and the extra docs in this repo are in German. That is how
it runs on my device, and I did not translate it for the release.

## Safety first

**This switches a 230 V heater inside a wooden cabinet that stands outdoors and runs unattended
for hours. It can start a fire and it can kill you.**

- Only work on the mains side if you are trained to do so. Otherwise get an electrician.
- RCD 30 mA, fuses, protective earth on the enclosure and the heater, an enclosure with a suitable
  IP rating.
- A **thermal cutoff with manual reset** belongs in series with the heater, for example a Klixon
  KSD301 (normally closed). The firmware detects a stuck SSR and reports it (lockout code 4), but
  it cannot switch it off. If the ESP hangs, only the thermal cutoff helps.
- Without a thermal cutoff, never leave the heater running unattended.
- I measured up to 276 °C on the outside of the smoke generator housing. Keep it away from
  anything that burns.
- This firmware is a hobby project, not tested or certified by anyone. Build it at your own risk.

## Why this exists

For cold smoking the cabinet must stay below 25 °C. For hot smoking I want 75 to 80 °C, stable,
for hours. Ready-made cabinets with electronics start at around 400 euros and almost never have
several probes in the chamber, Home Assistant integration or a history. So I built the controller
myself. The full story is in the blog:
https://bastelix-lab.com/en/blog/raeucherschrank-esphome-selbstbau

Project page: https://bastelix-lab.com/en/project/raeucherofen

The blog post is from April 2026 and describes an older firmware with adaptive max power and a
learned heat loss model. I removed both in October 2026 when I rebuilt the config as packages (see
`CHANGELOG.md`, FW 2026.10.11-2). This repo contains FW 2026.10.13-1, the version that runs on
the device.

## What the firmware does

- **PID control** of the chamber temperature. The controlled value is the mean of two DS18B20
  (top 60 %, bottom 40 %). If one probe fails, the other one carries on alone.
- **Two PID sets** for cold and hot, adjustable as numbers in Home Assistant. Starting values for
  600 W: Kp 0.40 / Ki 0.0027 / Kd 3.3 (cold) and 0.40 / 0.0027 / 1.3 (hot).
- **Smoking program in three phases:** smoke (pump on, damper at 45° once the smoke generator is
  glowing), then post-smoke in cold mode or cook in hot mode, and finally purge with the damper
  at 90° and the fan at 100 %. The heater pauses during the purge. At the end everything is off.
- **Six profiles** (ham, salami, cheese, Knacker sausage, salmon, hot-smoked salmon) set
  temperature, humidity and times. After that you can adjust each value on its own.
- **Damper and fan** only cool when it is at least 1 K cooler outside. Humidity venting compares
  the absolute humidity inside and outside (SHT31 and BME280).
- **Overrides** for damper, fan and pump: below 0 means automatic, anything else is a fixed value.
- **Energy metering** with a PZEM-004T v4. The reading is also used to check the heater for
  plausibility.
- **Safety lockout** with five codes: 1 chamber over temperature, 2 both chamber probes gone,
  3 smoke generator too hot, 4 heater draws current without being driven, 5 emergency stop.
  Lockout means heater and pump off, program stopped, fan off, damper closed. It survives a
  reboot and can only be acknowledged once the cause is gone.
- After every reboot everything is off. If a program was running, the firmware reports that.
- If Wi-Fi, Home Assistant or the MQTT broker go away, the smoker keeps regulating on its own
  (`reboot_timeout: 0s`).

## Parts

This is what I have installed:

| Part | Purpose |
|---|---|
| ESP32-S3-DevKitC-1 N16R8 | controller, 16 MB flash, 8 MB PSRAM |
| 2x DS18B20, waterproof | chamber top and bottom |
| SHT31 | humidity in the chamber (I2C 0x44) |
| BME280 | outside temperature, humidity, pressure (I2C 0x76) |
| PT1000 with MAX31865 | temperature on the outside of the smoke generator at the burn zone |
| Stainless steel cold smoke generator with air pump | smoke |
| SSR, mine is an SSR-40DA | switches the heater, slow PWM with a 10 s period |
| MS24 servo, 270° | exhaust damper |
| 12 V fan, PWM driven | exhaust behind the damper |
| PZEM-004T v4 | current, voltage, power, energy of the heater circuit |
| Heater | 600 W PTC ceramic air heater in its own heating chamber, the firmware is laid out for it since 13 Oct 2026 |
| Thermal cutoff, fuses, power supply, enclosure | see `doku/verdrahtung.html` |

Without the heater I ended up at around 100 euros for the controller. The ESP is about 10 euros,
the DS18B20 about 3 euros each, the smoke generator around 53 euros.

## Wiring

All pins are collected at the top of `raeucherofen.yaml`:

| GPIO | Function |
|---|---|
| 4 | 1-Wire, 2x DS18B20 |
| 5 | heater (SSR) |
| 6 | fan, PWM 25 kHz |
| 7 | smoke generator pump, PWM 1 kHz |
| 8 / 9 | I2C SDA / SCL (SHT31, BME280) |
| 10 / 11 / 12 / 13 | SPI CS / MOSI / MISO / CLK (MAX31865) |
| 16 / 17 | UART RX / TX to the PZEM-004T, 9600 baud |
| 18 | servo, 50 Hz |

The detailed plan is in `doku/verdrahtung.html` (open it in a browser, German, the page loads its
fonts from Google Fonts). It describes the planned rebuild from the breadboard: driver stages with
a pulldown in front of every load, a separate 6 V supply for the servo, a level shifter to the
PZEM, the thermal cutoff, fuses and a parts list. Part types and values without a source are
suggestions there, not measurements.

## Setup

I built this with ESPHome 2026.9.1.

1. Create your credentials file:
   ```bash
   cp secrets.example.yaml secrets.yaml
   ```
   Fill in Wi-Fi, the password for the fallback hotspot, the web password (user `admin`), the OTA
   password and the API key in `secrets.yaml`. Generate the key with `openssl rand -base64 32`.
   The three MQTT entries are only needed by the logging package.
2. Adjust `raeucherofen.yaml`:
   - `ds18b20_oben` and `ds18b20_unten`: the addresses of your own probes. ESPHome prints the
     addresses it finds to the log at startup.
   - `max31865_rref`: the value of the reference resistor on your board. Mine is 4680 Ω, the
     Adafruit board for PT1000 has 4300 Ω. A wrong value puts the reading off by about 9 %.
   - `heizleistung_nenn`: rated power of your heater in watts.
   - `luefter_invertiert`: `"true"` if the fan runs through an open drain driver.
   - `geraet_name`: mine is `rauchertest2`. The entity IDs in Home Assistant depend on it.
3. If you do not want MQTT, comment out the `mqtt_logging` line in `raeucherofen.yaml`. The
   package only publishes one JSON record every 10 s to `raeucherofen/training/data`. The smoker
   does not need it to run.
4. Build and flash:
   ```bash
   esphome run raeucherofen.yaml
   ```
   The first time over USB, after that OTA.
5. The device shows up in Home Assistant through the ESPHome integration.
6. Before the first real run, go through the list in `INBETRIEBNAHME.md` (German): overrides,
   safety chain, control loop, power failure. These are my own notes from October 2026 including
   my open items, but they work as a checklist.

### Home Assistant

- `dashboard.yaml` is my Lovelace dashboard. It needs the custom cards Mushroom, mini-graph-card,
  bar-card and card-mod.
- `ha/automationen.yaml` holds two automations: one for notifications (lockout, program
  interrupted, smoke generator out, heater fault, probe failure, start and end) and one for the
  case that the smoker is unreachable for 5 minutes. They call `notify.telegram_notifier`.
- Both files contain my entity IDs (`*.rauchertest2_*` and `*.garten_raucherofen_*`). You have to
  change them to your own.

### Files

| File | Content |
|---|---|
| `raeucherofen.yaml` | entry point: firmware version, pins and parameters as `substitutions`, package list |
| `pakete/basis.yaml` | chip, Wi-Fi, API, OTA, web server, diagnostics, boot behaviour |
| `pakete/hardware.yaml` | buses, sensors, outputs, no logic |
| `pakete/sicherheit.yaml` | watchdog, lockout, plausibility of heater and SSR |
| `pakete/regelung.yaml` | PID, program phases, control tick for fan, damper and pump |
| `pakete/bedienung.yaml` | profiles, switches, settings, buttons |
| `pakete/mqtt_logging.yaml` | optional logging over MQTT |
| `dashboard.yaml`, `ha/` | dashboard and automations for Home Assistant |
| `doku/verdrahtung.html` | wiring plan and parts list |
| `INBETRIEBNAHME.md` | commissioning checklist and open items |
| `CHANGELOG.md` | what changed in the firmware and why |

## Status and limitations

- The firmware has been running on my device since 13 Oct 2026 as FW 2026.10.13-1. For this repo
  I only took out the credentials. The password for the fallback hotspot comes from
  `secrets.yaml` here, on my device it was still written directly into the YAML. I checked this
  version with `esphome config`, but I did not flash it again.
- The PID starting values for 600 W are not tuned. They may or may not fit my cabinet, and they
  will not fit yours right away. There is a "PID Autotune" button, the result ends up in the log
  and has to be copied into the numbers by hand.
- According to my notes from October 2026: the thermal cutoff was not installed yet, the build
  was still on the breadboard, and the BME280 was stuck at 100 % humidity. The wiring plan is the
  plan for the rebuild, not a photo of a finished control box.
- In hot mode the cook phase runs by time. There is no core temperature probe in the firmware.
- After a power failure the program is cancelled, not resumed.
- ESPHome 2026.9.1 warns in two places: the slash in the name "Betriebsart (Kalt/Heiß)" becomes
  an error with 2027.7, and OTA by password should be replaced with `encryption`.
- The rule "Klappe beim Heizen" (damper at least 30° open while heating) belongs to my supply air
  heater, which blows outside air into the cabinet. With a heating element inside the chamber,
  set that number to 0.

There are no finished devices or kits. Custom adaptations via Fiverr:
https://www.fiverr.com/bastelixiot

## License

Private, non-commercial use is allowed (PolyForm Noncommercial 1.0.0, see LICENSE.md).
Commercial use only by arrangement. No warranty, build at your own risk.

Required Notice: Copyright (c) 2026 Mike Sobczinski (https://bastelix-lab.com)
