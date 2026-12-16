# Räucherofen-Firmware Changelog

Einstieg: `raeucherofen.yaml` + `pakete/`

> **Auf dem Gerät läuft (seit 13.10.2026, 20:05):** FW `2026.10.13-1`, Config-Hash `0x3765f586`.

---

## 2026-10-13: FW 2026.10.13-1 (geflasht 20:05)

Config-Hash `0x3765f586`. Anpassung an die neue Heizung: **PTC-Keramik-Luftheizer 600 W** in einer eigenen
Heizkammer, 230-V-Rohrlüfter parallel am Heiz-SSR, saugt Außenluft an und bläst sie in die Räucherkammer.
Einziger Auslass ist die Servoklappe mit dem Abluftlüfter dahinter.
- Neu: Number **„Klappe beim Heizen“** (Standard 30°, Konfiguration). Solange die Heizung regelt, öffnet die
  Klappe mindestens so weit, auch gegen den Klappen-Override. Vorher stand sie beim Aufheizen auf 0°, und
  der Heizlüfter blies gegen eine geschlossene Kammer. Spülen (90°), Lockout (zu) und Heizung aus
  verhalten sich wie bisher.

Dashboard: „Klappe beim Heizen“ in der Klappensteuerung, Automatik-Hinweis ergänzt.

## 2026-10-11: FW 2026.10.11-5 (geflasht 18:03, abgelöst durch 2026.10.13-1)

Config-Hash `0xbe03be1a`. Bedienung vereinfacht:
- **Programmstart schaltet die Heizung mit ein** (Ende schaltet sie aus, vorher musste man zwei Schalter
  bedienen). Wer ohne Heizung räuchern will, schaltet „Heizung“ nach dem Start aus.
- **Phase 3 Spülen: Heizung pausiert** (heizte vorher gegen 100 % Lüfter und offene Klappe an).
- **Heißräuchern: Phase 2 = Garen** statt Nachräuchern: Pumpe aus, Klappe/Lüfter nur nach Temperatur und
  Feuchte, die Heizung hält die Temperatur. „Nachräucher-Zeit“ bis 180 min.
- Neu: Text-Sensor **„Programm fertig um“** (z. B. „03:40“ oder „morgen 03:40“).
- „Letzte Meldung“: „Neustart – FW …“ bzw. „Neustart während Programm – alles aus“ nach dem Boot;
  Texte sagen „Heizung“ statt „Regelung“ („Programm gestartet“, „Programm fertig – Heizung aus“ …).

HA: Anzeigenamen geändert (Entity-IDs gleich): „Heizung“, „Räucherprogramm“, „Pumpe Override“,
„Nachräuchern / Garen (heiß)“. Auf der ESP-Webseite heißen sie weiter wie in der Firmware.
Telegram: neue Startmeldung mit Profil, Sollwert und Fertig-Uhrzeit. Dashboard: Ablaufhinweis, „Fertig um“.

## 2026-10-11: FW 2026.10.11-4 (geflasht 17:50, abgelöst durch -5)

Config-Hash `0xe4103c8e`. Fixes aus dem Nutzer-Review:
- **PID-I-Anteil** wird zurückgesetzt, solange die Heizung aus ist (ESPHome rechnet den PID auch im
  Modus OFF weiter → mit `max_integral 1.0` stand er beim Einschalten auf 100 % → Überschwingen).
  Zusätzlich Reset beim Einschalten der Regelung. (Fehler aus -2/-3.)
- „Heizung Störung“: Schwelle bezieht sich jetzt auf Nennleistung × Max-Leistung (war bei 30 % tot).
- PZEM: Plausibilitätsfilter (Leistung 0–5000 W, Strom 0–25 A, Spannung 0–300 V, Energie < 10 MWh)
  gegen Müllwerte beim Einschalten; Frische-Zeitstempel (>10 s ohne Antwort = kein Messwert).
- Overrides: Minimum −5 statt −1, damit HA-Slider auf 0/45/90 bzw. 0/100 % einrasten. Unter 0 = Auto.
- Kühlen per Klappe/Lüfter nur, wenn außen mindestens 1 K kühler ist (Sommer-Kalträuchern bläst
  sonst Warmluft hinein). Hinweis in „Safety-Grund“, wenn Kühlen nicht möglich ist.
- Neu: „Rauchgenerator glimmt“, „Rauchgenerator aus“ (Phase 1 > 20 min ohne Glut), Text-Sensor
  „Letzte Meldung“ (Ereignisse, Ablehnungen, Lockout-Grund, Grundlage für HA-Benachrichtigungen).
- Lockout, Quittierung und Programmstart werden sofort in den Flash geschrieben.
- „System Status“: „Aufheizen“ / „Zu warm“ / „Programm ohne Heizung“ statt „Außerhalb Toleranz“.

Dashboard „Smokehouse“: Safety-Status, Letzte Meldung und aktive Overrides oben, NOTFALL-STOPP oben
(mit Rückfrage), Lockout-Banner zeigt den Grund und fragt vor dem Quittieren, Leistung immer sichtbar,
Thermostat ohne Modus-Buttons, Texte auf 600 W / aktuelle Logik, „Profil Deaktivieren“ entfernt.

## 2026-10-11: FW 2026.10.11-3 (geflasht 17:25, abgelöst durch -4)

Config-Hash `0xcfe738b5`. Zwei Punkte aus einem externen Review nachgezogen:
- Jeder Lockout setzt die Overrides (Klappe, Lüfter, Pumpe) auf Auto zurück → Lüfter aus, Klappe zu.
  Danach kann man bewusst neu übersteuern.
- „PZEM Energie“ mit 10 s statt 60 s throttle, damit „Energie Delta 10s“ echte 10-s-Werte bekommt.

Nach dem Flashen in HA eingestellt: „Heizleistung Nennwert“ 2000 W (alte Heizung noch drin),
„Heizung Max-Leistung“ 30 % (= 600 W, damit die 600-W-PID-Startwerte schon jetzt passen).
HA-Dashboard „Smokehouse“ (`smok-neu`) auf die neue `dashboard.yaml` umgestellt. Neue Entitäten heißen in HA `garten_raucherofen_*`.

## 2026-10-11: FW 2026.10.11-2: Neuaufbau in Paketen (geflasht 17:18, abgelöst durch -3)

Config-Hash `0x7c7d7b2d`. Hardware/Pins unverändert, Entity-Namen wie bisher (HA-Verlauf bleibt).

**Struktur:** `raeucherofen.yaml` (alle Pins/Parameter als substitutions) + `pakete/`
basis · hardware · sicherheit · regelung · bedienung · mqtt_logging.
Ein Regel-Takt (2 s) ist der einzige Schreiber für Lüfter, Klappe und Pumpe.
Overrides = Number ≥ 0, −1 = Automatik (keine Override-Globals mehr).

**Sicherheit**
- Fühler-Ausfall wird jetzt erkannt: Zeitstempel nur bei gültigem Wert, kein heartbeat mehr.
  Ein Fühler weg → Mittelwert aus dem anderen + Warnung; beide weg (bei Regelung/Programm) → Lockout.
- Lockout-Codes: 1 Übertemp. Garraum, 2 Fühler weg, 3 Rauchgenerator > Max-Temp (neu, 320 °C,
  Logdaten: max. 276 °C), 4 Heizung zieht >50 W ohne Ansteuerung (SSR klebt?), 5 NOTFALL-STOPP.
- Lockout stoppt jetzt auch Pumpe und Programm, Lüfter aus, Klappe zu; überlebt Neustart;
  Reset nur, wenn die Ursache weg ist.
- Warnung „Heizung Störung“: soll heizen, PZEM misst kaum etwas (STB ausgelöst? Heizstab?).
- `reboot_timeout: 0s` für API, WLAN, MQTT: kein Neustart mehr, wenn HA/WLAN/Broker weg sind.
- Nach Neustart ist alles AUS; lief ein Programm, meldet „Programm unterbrochen“ das in HA.
- Webserver-Auth auf `digest`.

**Regelung**
- Entfernt: Closed-Loop-PWM-Kalibrierung, Heat-Loss-Lernen, adaptive Max-Power, `pwm_calibration_factor`.
- PID `max_integral` 0.3 → 1.0 (hat die Leistung nahe Sollwert gedeckelt), `min_integral` 0.
- Kp/Ki/Kd kommen laufend aus den Numbers (Kalt-/Heiß-Satz), keine doppelten Globals mehr.
  Startwerte für 600 W: 0.40 / 0.0027 / 3.3 (kalt), 0.40 / 0.0027 / 1.3 (heiß). Gespeicherte
  alte Werte werden beim Flashen übernommen.
- Neu: „Heizleistung Nennwert“ (W, Plausibilität/Logging), „Heizung Max-Leistung“ (%),
  „Heizung Stellgrad“, Button „PID Autotune“ (Ergebnis im Log).
- „PID Zurücksetzen“ setzt nur noch den I-Anteil zurück (schaltet nicht mehr HEAT ein).
- Sollwert: Number und HA-Thermostat bleiben synchron.
- Programm-Phasen mit eigener Startzeit je Phase: „Sofort Spülen“ spült die volle Spülzeit
  (vorher nach 60 s zurück auf Räuchern).
- Rauchgenerator-Hysterese 55/60 °C wirkt jetzt (vorher Klappe zu zwischen 55 und 60).
- Feuchte-Lüftung vergleicht absolute Feuchte (g/m³) statt relativer Feuchte; neue Sensoren
  „Absolute Feuchte Garraum/Außen“.
- Lüfter/Klappe laufen auch bei Programm ohne Regelung (vorher nur mit „Auto-Start Regelung“).
- Profil wird nur bei Auswahl angewendet, nicht beim Neustart. „Aus“ ändert nichts mehr.

**Bugfixes**
- NOTFALL-STOPP: fuhr den Servo auf 270° statt 90°. Jetzt: alles aus, Klappe zu, Lockout (Code 5).
- „PZEM Energie“ war Wh mit Einheit kWh (26448 „kWh“ = 26,4 kWh) → jetzt echte kWh.
  HA sieht das einmal als Zählersprung. MongoDB-Feld `heizung_energie_kwh` ab hier in kWh.
- Lüfter blieb nach Override-Ende auf dem alten Wert hängen.

**Entfernte Entitäten:** PWM Kalibrierungs-Faktor, Heat Loss Koeffizient, Heat Loss Learning,
PSRAM Gesamt/Frei/Verwendet/Nutzung, Heap Fragmentierung, CPU Frequenz, ESP32 Chip Model.
**Neue Entitäten:** Safety-Grund, Heizung Störung, Fühler-Warnung, Programm unterbrochen,
Heizung Stellgrad, Heizleistung Nennwert, Heizung Max-Leistung, Rauchgenerator Max-Temp,
Absolute Feuchte Garraum/Außen, PID Autotune, IP Adresse.
**Geänderte Bedeutung:** „Pumpe Level“ ist jetzt ein Override (−1 = Automatik).

---

## 2026-10-11: FW 2026.10.11-1: Build-Fix ESPHome 2026.9.1 + Versionsanzeige (nicht geflasht)

- **Build-Fix:** ESPHome 2026.x baut nativ mit ESP-IDF, `platformio_options` werden ignoriert.
  `-DARDUINO_USB_CDC_ON_BOOT=1` brach den Build (`USBSerial` nicht deklariert) → entfernt.
  `build_flags` von `platformio_options` nach `esphome: build_flags` verschoben.
  CPU-Takt jetzt ESPHome-Default = 240 MHz (die laufende Firmware meldet 160 MHz).
- **Versionsanzeige:** `substitutions: fw_version / fw_notes` ganz oben. Sichtbar als
  `esphome: comment` (Webseite des ESP), `esphome: project` und Text-Sensor „Firmware Stand“.
  Der Sensor „ESPHome Version“ zeigt seit 2026.x automatisch Config-Hash + Build-Zeit.
  Hash einer YAML nachrechnen: `esphome config-hash <datei>.yaml` (dieser Stand: `0x1d19c8e3`).
- Offene Build-Warnungen: `/` in „Betriebsart (Kalt/Heiß)“ (ab 2027.7 Fehler),
  OTA-Passwort statt Verschlüsselung, Webserver-Auth `basic` (Default wird 2027.1 `digest`).

## 2026-07-14: nachgetragen (war nicht dokumentiert)

- MAC-Sensor von `WiFi.macAddress()` auf `get_mac_address_pretty()` umgestellt (Compile-Fix
  für neueres ESPHome). Kompiliert mit ESPHome 2026.6.5, nicht geflasht.
- Bereits seit Jan. 2026 drin, aber nie im Changelog: Lüfter-Override-System ersetzt die
  Number „Lüfter Level“ (neue Number „Lüfter Override“, −1 = Auto).

---

## 2026-05-14: Bugfix Manual-Override + Sicherheits-Watchdog

### P0: Bugfix: Lüfter/Klappe nach Programmende per HA nicht bedienbar

**Symptom:** Nach Programmende war die Steuerung scheinbar im Manual-Modus, aber Slider für Lüfter und Klappe in Home Assistant haben nichts bewirkt.

**Root Cause:** Im Programmende-Branch (`else` nach Phase 3) wurde `auto_start_enabled` nicht zurückgesetzt. Die Auto-Intervalle (10 s Klappe, 15 s Lüfter) haben weiter geregelt und manuelle Eingaben sofort überschrieben.

**Fix (Programmende-Branch):**
- `auto_start_enabled = false` + `auto_start_switch.turn_off()`
- Override-Latches zurückgesetzt: `damper_override_active`, `fan_override_active`, `damper_override_position = -1.0`, `fan_override_level = -1.0`
- Slider-Werte in HA gepusht: `damper_override_number.publish_state(-1)`, `fan_override_number.publish_state(-1)`
- Log-Message angepasst: jetzt klar "Auto-Regelung AUS, Lüfter/Klappe wieder manuell bedienbar"

**Verhaltensänderung:** Nach Programmende geht die Steuerung jetzt explizit in den Manual-Modus, statt automatisch weiterzuregeln.

---

### P1: Sicherheits-Watchdog

#### Neue Globals
- `last_temp_oben_ms` (int): Timestamp letzter DS18B20-OBEN-Update
- `last_temp_unten_ms` (int): Timestamp letzter DS18B20-UNTEN-Update
- `safety_lockout` (bool): aktiv = Heizung hart aus, manueller Reset nötig
- `max_temp_cutoff` (float, restore_value: yes, default 110.0): Übertemperatur-Schwelle

#### Sensor on_value erweitert
- `temp_garraum_oben.on_value`: setzt zusätzlich `last_temp_oben_ms = millis()`
- `temp_garraum_unten.on_value`: setzt zusätzlich `last_temp_unten_ms = millis()`

#### Boot-Init
- Neuer Schritt im `on_boot`: `heizung_pwm_physical` explizit auf 0% (Safe-Boot)
- Logger-Message: "Heizung initialisiert auf 0% (Safe-Boot)"

#### Heizung-Output erweitert
- `heizung_pwm.write_action`: prüft `safety_lockout` zuerst: bei aktivem Lockout sofort `set_level(0.0)` + `actual_heater_output = 0`, kein PID-Durchgriff mehr möglich.

#### Neuer 2-Sekunden-Watchdog (am Anfang des `interval:`-Blocks)
- **Übertemperatur-Check:** wenn `temp_garraum_oben` oder `_unten > max_temp_cutoff` → `safety_lockout = true`
- **Sensor-Loss-Check:** wenn beide DS18B20 länger als 60 s ohne Update (mit 90 s Boot-Grace) → `safety_lockout = true`
- **Beim Auslösen:** Heizung hart auf 0, `auto_start_enabled = false`, `auto_start_switch.turn_off()`, PID auf `CLIMATE_MODE_OFF`
- Bei aktivem Lockout: Heizung wird in jedem Watchdog-Tick erneut auf 0 forciert (Belt-and-Suspenders)

#### Neue HA-Entitäten
- **Binary Sensor:** "Safety-Lockout" (`device_class: problem`, Icon `mdi:shield-alert`): zeigt Lockout-Status in HA
- **Button:** "Safety-Lockout Reset" (`mdi:shield-refresh`): quittiert Lockout manuell
- **Number:** "Max-Temp Cutoff" (`entity_category: config`, 80-150 °C, default 110 °C, Icon `mdi:thermometer-alert`): Cutoff-Schwelle aus HA konfigurierbar, synct ins Global `max_temp_cutoff`

#### Verhalten im Fehlerfall
1. DS18B20 ausgefallen (beide): nach 60 s Stale → Lockout, Heizung aus, HA zeigt rotes "Safety-Lockout: problem"
2. Übertemperatur >110 °C: Heizung sofort aus, gleicher Lockout
3. Recovery: Ursache prüfen → "Safety-Lockout Reset" drücken → `auto_start_switch` wieder einschalten

#### Test-Hinweise
- Erst-Flash: Watchdog ist aktiv, sollte aber nicht triggern (DS18B20 müssen innerhalb der 90 s Boot-Grace ihre ersten Werte liefern)
- Funktions-Test Sensor-Loss: beide DS18B20 abklemmen → nach ~60 s Lockout
- Ein DS18B20 alleine reicht zum Weiterlaufen: Watchdog will *beide* stale sehen
- Funktions-Test Übertemp: `max_temp_cutoff_number` in HA temporär auf ~30 °C setzen, leicht aufheizen → Lockout

---

### P2: Konsistenz- und Refactor-Fixes

- **Klappe-Override-Drift behoben:** `damper_override_number.on_value` setzt jetzt zusätzlich `target_damper_position = x`. Vorher wurde nur `current_damper_position` gesetzt → nach Override-Ende driftete die Klappe von der manuellen Position weg, weil die Auto-Logik gegen das alte `target_damper_position` verglich.
- **`last_luefter_level` von Lambda-static auf Global migriert:** Neue Global `last_luefter_level` (float, `restore_value: no`, init `-1.0`). Wird nach Notfall-Stopp und nach Programmende auf `-1.0` zurückgesetzt, damit der Auto-Lüfter-Loop den nächsten Wert sicher schreibt statt am alten Referenzpunkt zu kleben.
- **`rauch_switch.turn_off()` schließt Klappe nicht mehr in Phase 3 (Spülen):** vorherige Phase wird gemerkt; bei `prev_phase == 3` bleibt die Klappe stehen (Spülen braucht Klappe auf), sonst wie bisher Klappe zu: sofern kein User-Override aktiv ist.
- **`max_heater_power` entfernt:** Global + die parallele Zuweisung in der 30s-Max-Power-Schleife sind weg. War redundant zu `calculated_max_power`, nur Verwirrungsquelle, an keiner Stelle (HA-Entity, Notfall, anderer Lambda) gelesen. Falls später ein User-Cap gewünscht ist, sauber als eigene Number-Entity wieder einführen.

### Bekannte offene P3-Punkte (Wartbarkeit, nicht kritisch)
- Magic Numbers (Heizleistung 2000 W, Klappen-Hysterese 5°, RG-Thresholds 60/55 °C) als Number-Entities extrahieren
