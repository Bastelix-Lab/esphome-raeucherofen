# Inbetriebnahme und offene Punkte

Stand 11.10.2026, FW 2026.10.11-5. Grundlage: Nutzer-Review vom selben Tag.
**Bis der STB eingebaut ist, die Heizung nie unbeaufsichtigt laufen lassen.**

## 1. Hardware

- [ ] **STB** (Klixon KSD301, Öffner, Handreset, ~100–105 °C) in Reihe zur Heizung, oben im Garraum.
- [ ] **BME280** trocknen oder tauschen, mit Lamellen-Wetterschutz montieren. Steht seit 11.10. dauerhaft auf
      100 % Feuchte → die Firmware hält die Außenluft für feuchter und sperrt die Feuchte-Lüftung.
- [ ] Klären, was an der Tasmota-Steckdose **„Smokehouse“** hängt (vermutlich PZEM + Heizkreis).
      Wenn ja: nicht ausschalten, solange geregelt wird; taugt aber als zweiter Abschaltweg bei Lockout.
- [ ] Prüfen, ob der **Lüfter bei 0 % wirklich steht**. Wenn nicht: MOSFET in die 12-V-Leitung.
- [ ] **SSR** als Markenteil (z. B. Omron G3NA-210B) statt Fotek-Kopie.
- [ ] **PTC-Zuluftheizung** (FW 2026.10.13-1): beim Heizen prüfen, ob „Klappe beim Heizen“ (30°) reicht: kein
      Rauch aus den Ritzen, Heizlüfter arbeitet nicht gegen Druck. Einmal Heiß-Modus mit voller Leistung bis zum
      Beharrungszustand: Außen-, End- und Zulufttemperatur notieren (erreichbar ist etwa Außentemperatur +
      1800 / Luftmenge in m³/h). Rückströmung von Rauch in die Heizkammer bei Heizung aus prüfen.
- [ ] Optional: dritter **DS18B20 als Einstechfühler** (Kerntemperatur, ~5 €) am vorhandenen 1-Wire-Bus.
- [ ] Neuaufbau nach `doku/verdrahtung.html` (Treiber mit Pulldowns, Servo-Buck, Pegelwandler PZEM).
      Danach in `raeucherofen.yaml`: `luefter_invertiert`, ggf. `max31865_rref`.

## 2. Einstellungen in HA

- [x] **Max-Temp Cutoff** auf **90 °C** gestellt (11.10.), liegt damit unter dem STB.
- [ ] **PID Kd (Kalt)** bewusst setzen: steht noch auf dem alten Wert 1,0, Startwert für 600 W wäre 3,3.
- [ ] Bis die 600-W-Heizung drin ist: Heizleistung Nennwert **2000 W**, Max-Leistung **30 %** (ist so eingestellt).
      Danach: **600 W** und **100 %**.
- [x] **Telegram-Benachrichtigungen** angelegt (11.10.): Automationen „Räucherofen Meldungen“ (Lockout mit Grund,
      Programm unterbrochen, Rauchgenerator aus, Heizung Störung, Fühler > 2 min, Programmende) und
      „Räucherofen offline“ (5 min weg, während Programm/Regelung liefen). Kopie in `ha/automationen.yaml`.
- [ ] Altlasten vom D1 mini (`*.raucherofen_*`, z. B. `switch.raucherofen_ssr_heater`) aus HA löschen.
- [x] In HA umbenannt (11.10., Entity-IDs gleich): „Heizung“, „Räucherprogramm“, „Pumpe Override“,
      „Nachräuchern / Garen (heiß)“.

## 3. Erster beaufsichtigter Lauf (ohne Ware)

1. **Overrides**: Klappe 0/45/90 (Richtung, Endlagen), Lüfter 0/30/100, Pumpe 85. Danach alle auf Auto (unter 0).
2. **Sicherheitskette**:
   - einen DS18B20 abziehen → nach ~30 s „Fühler-Warnung“
   - bei laufender Regelung beide abziehen → Lockout 2
   - Cutoff kurz auf 80 °C, einen Fühler in 90 °C heißes Wasser → Lockout 1
   - NOTFALL-STOPP drücken → Lockout 5, quittieren
   - PT1000 in kochendes Wasser → ~100 °C (prüft R_ref)
3. **Regelung**: Soll = außen + 10 K, Regelung an. 2 h beobachten: Überschwingen, PZEM-Pulse (~600 W bei 30 %
   von 2000 W), Wärme an Kabeln, SSR und Steuergehäuse.
4. **Heizung Störung** (nach dem Umbau): Sicherung T4A des Heizkreises ziehen → Warnung nach ~2 min.
5. **Heiß** 60 → 75 °C. Optional „PID Autotune“ mit Klappe 0 und Lüfter 0. Ergebnis im Web-Log des ESP
   (http://<IP des ESP>), von Hand in die Heiß-Numbers übernehmen.
6. **Programm** 1 h mit Rauchgenerator: Start schaltet „Heizung“ mit ein, Telegram meldet „fertig um …“.
   Klappe öffnet ab 60 °C RG-Temperatur, „Rauchgenerator glimmt“ geht an. RG ausgehen lassen → „Rauchgenerator aus“.
   In Phase 3 (Spülen) muss der Stellgrad auf 0 gehen.
7. **Stromausfall**: frühestens 60 s nach Programmstart Stecker ziehen → danach alles aus und
   „Programm unterbrochen“. **WLAN** kurz trennen → Programm läuft weiter.

## 4. Wärmeverlust messen (W/K), erst am gedämmten Schrank aussagekräftig

1. Ruhiger Abend/Nacht. Rauch aus, Klappe 0, Lüfter 0 (Overrides). Soll = außen + 30 K, Regelung an.
2. Warten, bis der Garraum eine Stunde lang auf ±0,3 K stabil ist.
3. „Energie-Zähler Zurücksetzen“, nach genau 60 min „Energie Relativ“ ablesen: kWh × 1000 = mittlere Leistung P (W).
4. W/K = P / (T_innen − T_außen), beide als Stundenmittel aus dem HA-Verlauf.
5. Wiederholen mit Klappe 45° und Lüfter 30 % (entspricht dem Räucherbetrieb).
6. Bedarf = W/K (Räucherbetrieb) × (75 °C − kälteste Außentemperatur) + 30 %. Über 600 W → größere Heizung.

## 5. Firmware-Ideen (noch nicht umgesetzt)

- „/“ aus „Betriebsart (Kalt/Heiß)“ entfernen, bevor ESPHome 2027.7 es zum Fehler macht
  (neue Entity-ID → Dashboard anpassen).
- OTA von Passwort auf `encryption` umstellen (Klartext-Fallback entfällt mit ESPHome 2027.3).
- Heißräuchern: Garen bis **Kerntemperatur** statt nach Zeit, optional Trocknen vor dem Räuchern
  (braucht den Einstechfühler; Garen nach Zeit gibt es seit -5).
- Optional: Programm nach Stromausfall fortsetzen statt abbrechen.
