# esphome-raeucherofen

ESPHome-Firmware für meinen Räucherschrank. Ein ESP32-S3 regelt die Heizung per PID über ein SSR,
fährt ein Räucherprogramm in drei Phasen (Räuchern, Nachräuchern oder Garen, Spülen), bewegt die
Abluftklappe per Servo und schaltet Lüfter und Luftpumpe des Rauchgenerators. Bedient wird alles
über Home Assistant oder die Webseite des ESP.

English version: [README.md](README.md)

![Räucherschrank von innen, links hängt ein DS18B20](doku/raeucherschrank.jpg)

## Sicherheit zuerst

**Hier schalten 230 V eine Heizung in einem Holzschrank, der draußen steht und stundenlang
unbeaufsichtigt läuft. Das kann brennen und das kann töten.**

- Arbeiten an der 230-V-Seite nur, wenn du dafür ausgebildet bist. Sonst macht das ein Elektriker.
- FI 30 mA, Sicherungen, Schutzleiter an Gehäuse und Heizung, Gehäuse mit passender Schutzart.
- Ein **Sicherheitstemperaturbegrenzer (STB)** gehört in Reihe zur Heizung, zum Beispiel ein Klixon
  KSD301 als Öffner mit Handreset. Die Firmware erkennt ein klebendes SSR und meldet es
  (Lockout Code 4), abschalten kann sie es nicht. Wenn der ESP hängt, hilft nur der STB.
- Ohne STB die Heizung nie unbeaufsichtigt laufen lassen.
- Außen am Gehäuse des Rauchgenerators habe ich bis 276 °C gemessen. Abstand zu allem, was brennt.
- Die Firmware ist ein Hobbyprojekt ohne Prüfung und ohne Zulassung. Nachbau auf eigenes Risiko.

## Warum es das gibt

Beim Kalträuchern darf der Schrank nicht über 25 °C kommen, beim Heißräuchern will ich 75 bis 80 °C
stabil über Stunden. Fertige Schränke mit Elektronik fangen bei rund 400 Euro an und haben fast nie
mehrere Fühler im Garraum, keine Home-Assistant-Anbindung und keinen Verlauf. Also habe ich die
Steuerung selbst gebaut. Die ganze Geschichte steht im Blog:
https://bastelix-lab.com/blog/raeucherschrank-esphome-selbstbau

Projektseite: https://bastelix-lab.com/project/raeucherofen

Der Blogpost ist vom April 2026 und beschreibt einen älteren Stand der Firmware mit adaptiver
Max-Power und gelerntem Wärmeverlust. Beides habe ich im Oktober 2026 beim Neuaufbau in Pakete
wieder entfernt (siehe `CHANGELOG.md`, FW 2026.10.11-2). Dieses Repo enthält den Stand
FW 2026.10.13-1, so wie er auf dem Gerät läuft.

## Was die Firmware macht

- **PID-Regelung** der Garraumtemperatur. Regelgröße ist der Mittelwert aus zwei DS18B20
  (oben 60 %, unten 40 %). Fällt ein Fühler aus, regelt der andere allein weiter.
- **Zwei PID-Sätze** für Kalt und Heiß, einstellbar als Numbers in Home Assistant.
  Startwerte für 600 W: Kp 0,40 / Ki 0,0027 / Kd 3,3 (kalt) und 0,40 / 0,0027 / 1,3 (heiß).
- **Räucherprogramm in drei Phasen:** Räuchern (Pumpe an, Klappe 45° sobald der Rauchgenerator
  glimmt), dann kalt Nachräuchern oder heiß Garen, zum Schluss Spülen mit Klappe 90° und Lüfter
  100 %. Beim Spülen pausiert die Heizung. Am Ende geht alles aus.
- **Sechs Profile** (Schinken, Salami, Käse, Knacker, Lachs, Stremellachs) setzen Temperatur,
  Feuchte und Zeiten. Danach kann man alles einzeln nachstellen.
- **Klappe und Lüfter** kühlen nur, wenn es draußen mindestens 1 K kühler ist. Die Feuchte-Lüftung
  vergleicht die absolute Feuchte innen und außen (SHT31 und BME280).
- **Overrides** für Klappe, Lüfter und Pumpe: unter 0 heißt Automatik, sonst fester Wert.
- **Energiemessung** mit PZEM-004T v4. Der Messwert dient auch der Plausibilität der Heizung.
- **Sicherheits-Lockout** mit fünf Codes: 1 Übertemperatur Garraum, 2 beide Garraum-Fühler weg,
  3 Rauchgenerator zu heiß, 4 Heizung zieht Strom ohne Ansteuerung, 5 NOTFALL-STOPP.
  Lockout heißt: Heizung und Pumpe aus, Programm gestoppt, Lüfter aus, Klappe zu. Er überlebt
  einen Neustart und lässt sich erst quittieren, wenn die Ursache weg ist.
- Nach jedem Neustart ist alles aus. Lief vorher ein Programm, meldet die Firmware das.
- Fällt WLAN, Home Assistant oder der MQTT-Broker aus, regelt der Ofen allein weiter
  (`reboot_timeout: 0s`).

## Teile

Das ist bei mir verbaut:

| Teil | Wofür |
|---|---|
| ESP32-S3-DevKitC-1 N16R8 | Steuerung, 16 MB Flash, 8 MB PSRAM |
| 2x DS18B20, wasserdicht | Garraum oben und unten |
| SHT31 | Feuchte im Garraum (I2C 0x44) |
| BME280 | Außentemperatur, Außenfeuchte, Luftdruck (I2C 0x76) |
| PT1000 mit MAX31865 | Temperatur außen am Rauchgenerator in der Brennzone |
| Kaltrauchgenerator aus Edelstahl mit Luftpumpe | Rauch |
| SSR, bei mir ein SSR-40DA | schaltet die Heizung, slow PWM mit 10 s Periode |
| MS24 Servo, 270° | Abluftklappe |
| Lüfter 12 V, per PWM angesteuert | Abluft hinter der Klappe |
| PZEM-004T v4 | Strom, Spannung, Leistung, Energie des Heizkreises |
| Heizung | PTC-Keramik-Luftheizer mit 600 W in eigener Heizkammer, darauf ist die Firmware seit 13.10.2026 ausgelegt |
| STB, Sicherungen, Netzteil, Gehäuse | siehe `doku/verdrahtung.html` |

Ohne Heizung lag ich bei rund 100 Euro für die Steuerung. Den ESP gibt es für etwa 10 Euro, die
DS18B20 für etwa 3 Euro pro Stück, den Rauchgenerator für rund 53 Euro.

## Verdrahtung

Die Pins stehen gesammelt oben in `raeucherofen.yaml`:

| GPIO | Funktion |
|---|---|
| 4 | 1-Wire, 2x DS18B20 |
| 5 | Heizung (SSR) |
| 6 | Lüfter, PWM 25 kHz |
| 7 | Pumpe Rauchgenerator, PWM 1 kHz |
| 8 / 9 | I2C SDA / SCL (SHT31, BME280) |
| 10 / 11 / 12 / 13 | SPI CS / MOSI / MISO / CLK (MAX31865) |
| 16 / 17 | UART RX / TX zum PZEM-004T, 9600 Baud |
| 18 | Servo, 50 Hz |

Der ausführliche Plan liegt in `doku/verdrahtung.html` (im Browser öffnen; die Seite lädt ihre
Schriften von Google Fonts). Er beschreibt den geplanten Neuaufbau vom Breadboard: Treiberstufen
mit Pulldown vor jeder Last, eigene 6-V-Versorgung für den Servo, Pegelwandler zum PZEM, STB,
Sicherungen und eine Stückliste. Typen und Werte ohne Quellenangabe sind dort Vorschläge, keine
Messungen.

## Einrichtung

Gebaut habe ich mit ESPHome 2026.9.1.

1. Zugangsdaten anlegen:
   ```bash
   cp secrets.example.yaml secrets.yaml
   ```
   In `secrets.yaml` WLAN, Passwort für den Fallback-Hotspot, Web-Passwort (Benutzer `admin`),
   OTA-Passwort und den API-Schlüssel eintragen. Den Schlüssel erzeugt `openssl rand -base64 32`.
   Die drei MQTT-Einträge braucht nur das Logging-Paket.
2. In `raeucherofen.yaml` anpassen:
   - `ds18b20_oben` und `ds18b20_unten`: die Adressen deiner eigenen Fühler. ESPHome schreibt
     gefundene Adressen beim Start ins Log.
   - `max31865_rref`: den Wert vom Referenzwiderstand deines Boards. Bei mir 4680 Ω, das
     Adafruit-Board für PT1000 hat 4300 Ω. Ein falscher Wert verfälscht die Messung um rund 9 %.
   - `heizleistung_nenn`: Nennleistung deiner Heizung in Watt.
   - `luefter_invertiert`: `"true"`, wenn der Lüfter über einen Open-Drain-Treiber läuft.
   - `geraet_name`: bei mir `rauchertest2`. Daran hängen die Entity-IDs in Home Assistant.
3. Wer kein MQTT will, kommentiert in `raeucherofen.yaml` die Zeile `mqtt_logging` aus. Das Paket
   schickt nur alle 10 s einen Datensatz als JSON auf `raeucherofen/training/data`. Für den
   Betrieb braucht es das nicht.
4. Bauen und flashen:
   ```bash
   esphome run raeucherofen.yaml
   ```
   Das erste Mal per USB, danach OTA.
5. In Home Assistant taucht das Gerät über die ESPHome-Integration auf.
6. Vor dem ersten Räuchern die Liste in `INBETRIEBNAHME.md` durchgehen: Overrides, Sicherheitskette,
   Regelung, Stromausfall. Das sind meine eigenen Notizen vom Oktober 2026 mit meinen offenen
   Punkten, sie taugen aber als Prüfliste.

### Home Assistant

- `dashboard.yaml` ist mein Lovelace-Dashboard. Es braucht die Custom Cards Mushroom,
  mini-graph-card, bar-card und card-mod.
- `ha/automationen.yaml` enthält zwei Automationen für Meldungen (Lockout, Programm unterbrochen,
  Rauchgenerator aus, Heizung Störung, Fühlerausfall, Start und Ende) und für den Fall, dass der
  Ofen 5 Minuten nicht erreichbar ist. Sie rufen `notify.telegram_notifier` auf.
- In beiden Dateien stehen meine Entity-IDs (`*.rauchertest2_*` und `*.garten_raucherofen_*`).
  Die musst du auf deine eigenen umstellen.

### Dateien

| Datei | Inhalt |
|---|---|
| `raeucherofen.yaml` | Einstieg: Firmware-Version, Pins und Parameter als `substitutions`, Paketliste |
| `pakete/basis.yaml` | Chip, WLAN, API, OTA, Webserver, Diagnose, Verhalten beim Start |
| `pakete/hardware.yaml` | Busse, Sensoren, Ausgänge, keine Logik |
| `pakete/sicherheit.yaml` | Watchdog, Lockout, Plausibilität von Heizung und SSR |
| `pakete/regelung.yaml` | PID, Programm-Phasen, Regel-Takt für Lüfter, Klappe und Pumpe |
| `pakete/bedienung.yaml` | Profile, Schalter, Einstellungen, Buttons |
| `pakete/mqtt_logging.yaml` | optionales Logging per MQTT |
| `dashboard.yaml`, `ha/` | Dashboard und Automationen für Home Assistant |
| `doku/verdrahtung.html` | Verdrahtungsplan und Stückliste |
| `INBETRIEBNAHME.md` | Prüfliste und offene Punkte |
| `CHANGELOG.md` | was sich an der Firmware geändert hat und warum |

## Stand und Einschränkungen

- Die Firmware läuft bei mir seit 13.10.2026 als FW 2026.10.13-1. Für dieses Repo habe ich nur
  die Zugangsdaten herausgenommen. Das Passwort für den Fallback-Hotspot kommt hier aus
  `secrets.yaml`, auf meinem Gerät stand es noch fest in der YAML. Diese Fassung habe ich mit
  `esphome config` geprüft, aber nicht noch einmal geflasht.
- Die PID-Startwerte für 600 W sind nicht getunt. Sie passen zu meinem Schrank oder auch nicht,
  zu deinem sicher nicht auf Anhieb. Es gibt einen Button „PID Autotune“, das Ergebnis steht im
  Log und muss von Hand in die Numbers.
- Stand meiner Notizen vom Oktober 2026: Der STB war noch nicht eingebaut, der Aufbau lief noch
  auf dem Breadboard, der BME280 stand dauerhaft auf 100 % Feuchte. Der Verdrahtungsplan ist der
  Plan für den Neuaufbau, kein Foto vom fertigen Schaltkasten.
- Beim Heißräuchern läuft das Garen nach Zeit. Einen Kerntemperaturfühler gibt es in der Firmware
  nicht.
- Nach einem Stromausfall wird das Programm abgebrochen und nicht fortgesetzt.
- ESPHome 2026.9.1 warnt an zwei Stellen: Der Schrägstrich im Namen „Betriebsart (Kalt/Heiß)“
  wird mit 2027.7 zum Fehler, und OTA per Passwort soll durch `encryption` ersetzt werden.
- Namen, Kommentare und Meldungen sind deutsch.
- Die Regel „Klappe beim Heizen“ (mindestens 30° offen, solange geheizt wird) gehört zu meiner
  Zuluftheizung, die Außenluft in den Schrank bläst. Bei einem Heizstab im Garraum stellst du die
  Number auf 0.

Fertige Geräte oder Bausätze gibt es nicht. Individuelle Anpassungen über Fiverr:
https://www.fiverr.com/bastelixiot

## Lizenz

Private, nicht-kommerzielle Nutzung erlaubt (PolyForm Noncommercial 1.0.0, siehe LICENSE.md).
Kommerzielle Nutzung nur nach Absprache. Ohne Gewähr, Nachbau auf eigenes Risiko.

Required Notice: Copyright (c) 2026 Mike Sobczinski (https://bastelix-lab.com)
