# Remotelight – Paul-Neuhaus-Lampen per iPhone, Siri und Apple Home

Dieses Projekt macht aus einem **ESP32** und einem **CC1101-Funkmodul (433 MHz)** eine kleine Funkbrücke:
Das iPhone schaltet über **Apple Home** bzw. **Siri** den ESP32, und der ESP32 sendet dieselben
Funkbefehle, die sonst die Original-Fernbedienung der Paul-Neuhaus-Lampen (Typ **E0040036**) sendet.

```
iPhone / Siri ──WLAN──▶ ESP32 ──SPI──▶ CC1101 ──433,92 MHz──▶ Lampe
```

Das Ganze läuft in zwei Phasen:

1. **Phase 1 – Lernen:** Der ESP32 hört der Fernbedienung zu und zeigt die Funkcodes an.
2. **Phase 2 – Steuern:** Die gelernten Codes werden eingetragen, der ESP32 erscheint als Lampen in Apple Home.

> **Wichtig vorab:** Welches Funkprotokoll die Fernbedienung nutzt, ist noch nicht geprüft.
> Viele günstige 433-MHz-Fernbedienungen senden einen **festen Code** (Chips wie EV1527 oder PT2262).
> Dann klappt alles hier. Falls die Fernbedienung einen **wechselnden Code** (Rolling Code) nutzt,
> lässt sich das Signal nicht einfach nachsenden. Genau das prüfen wir in Phase 1.

---

## Inhalt

- [Was du brauchst](#was-du-brauchst)
- [Verdrahtung](#verdrahtung)
- [Software einrichten](#software-einrichten)
- [Phase 1: Codes lernen](#phase-1-codes-lernen)
- [Phase 2: Lampen in Apple Home](#phase-2-lampen-in-apple-home)
- [Mehrere Zimmer: zweite Box fürs Arbeitszimmer](#mehrere-zimmer-zweite-box-fürs-arbeitszimmer)
- [Variante B: über Home Assistant](#variante-b-über-home-assistant)
- [Fehlersuche](#fehlersuche)
- [Dateien im Repo](#dateien-im-repo)

---

## Was du brauchst

| Teil | Details |
|---|---|
| ESP32-Board | ESP32-WROOM-32 DevKit, 30 Pins, USB-C, USB-Chip CP2102 |
| Funkmodul | CC1101, 433 MHz, mit SMA-Antenne, 8-poliger Stecker (2×4) |
| Kabel | 8 Jumper-Kabel Buchse–Buchse (F2F) |
| USB-C-Kabel | muss **Daten** übertragen können, nicht nur laden |
| Computer | Mac, Windows oder Linux, zum ersten Flashen |
| iPhone | mit der App **Home** |

**Treiber:** Falls der Computer das Board nicht erkennt, den
[CP210x-Treiber von Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) installieren.

**Home-Steuerzentrale:** Ein Apple TV oder HomePod als „Steuerzentrale“ brauchst du **nur**, wenn du die
Lampen auch **von unterwegs** oder per Automationen (z. B. Zeitplan) steuern willst. Zuhause im selben WLAN
geht es auch ohne.

---

## Verdrahtung

> ⚠️ **Das CC1101 verträgt nur 3,3 V.** VCC gehört an **3V3**, **niemals an VIN** (dort liegen 5 V an,
> das zerstört das Modul).

> ⚠️ Verdrahte nur, wenn das ESP32 **nicht** am USB hängt. Antenne immer aufschrauben, bevor gesendet wird.

| CC1101 Pin | Signal | ESP32-Beschriftung | GPIO | Aufgabe |
|:-:|---|---|---|---|
| 1 | GND | **GND** | – | Masse |
| 2 | VCC | **3V3** | – | Stromversorgung 3,3 V (**nicht VIN!**) |
| 3 | GDO0 | **D4** | GPIO4 | Daten **senden** |
| 4 | CSN (CS) | **D5** | GPIO5 | SPI Chip Select |
| 5 | SCK | **D18** | GPIO18 | SPI Takt |
| 6 | MOSI (SI) | **D23** | GPIO23 | SPI Daten ESP32 → CC1101 |
| 7 | MISO (SO/GDO1) | **D19** | GPIO19 | SPI Daten CC1101 → ESP32 |
| 8 | GDO2 | **D21** | GPIO21 | Daten **empfangen** |

**Wichtig:** Die Pin-Nummern 1–8 gelten für das übliche grüne 2×4-Modul. Es gibt Varianten mit anderer
Reihenfolge. **Verlass dich auf die Beschriftung, die auf deinem Modul aufgedruckt ist** (GND, VCC, GDO0, CSN,
SCK, MOSI, MISO, GDO2) und nicht auf die Position.

Das ist die von ESPHome empfohlene „Dual Pin“-Verdrahtung: ein eigener Draht zum Senden (GDO0) und einer zum
Empfangen (GDO2) ([ESPHome-Doku CC1101](https://esphome.io/components/cc1101/)).

---

## Software einrichten

Wir nutzen [ESPHome](https://esphome.io) (Version **2026.1 oder neuer**, denn erst seitdem gibt es die
eingebaute CC1101-Unterstützung). Die Konfigurationen wurden mit **ESPHome 2026.11.1** validiert (`esphome config`), aber noch nicht auf echter Hardware getestet.

### 1. ESPHome installieren

Im Terminal (Mac: Programm „Terminal“; Windows: „PowerShell“). Python 3.11 oder neuer muss installiert sein.

```bash
python3 -m venv ~/esphome-venv
source ~/esphome-venv/bin/activate        # Windows: ~\esphome-venv\Scripts\activate
pip install esphome
esphome version
```

Alternativ geht es ohne Terminal mit dem [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/)
(z. B. als Home-Assistant-Add-on). Die YAML-Dateien hier funktionieren dort genauso.

### 2. Repo holen

```bash
git clone https://github.com/odienerme/Remotelight_app.git
cd Remotelight_app/esphome
```

### 3. Zugangsdaten eintragen

```bash
cp secrets.yaml.example secrets.yaml
```

Dann `secrets.yaml` öffnen und WLAN-Name, WLAN-Passwort und die übrigen Werte eintragen.
Die Datei `secrets.yaml` steht in `.gitignore` und wird **nie** ins Repo hochgeladen.

> Der ESP32 kann nur **2,4-GHz-WLAN**, kein 5 GHz.

---

## Phase 1: Codes lernen

### 1. Lernmodus flashen

ESP32 per USB anschließen, dann:

```bash
esphome run lampen-lernmodus.yaml
```

- Beim ersten Mal dauert das Kompilieren einige Minuten.
- ESPHome fragt, wohin geflasht werden soll: den **USB-Port** wählen (z. B. `/dev/cu.usbserial-…` am Mac
  oder `COM3` unter Windows).
- Falls das Flashen nicht startet: die Taste **BOOT** am ESP32 gedrückt halten, bis „Connecting…“ weitergeht.

Danach zeigt das Terminal automatisch das Log. Achte auf eine Zeile wie:

```
[D][cc1101]: CC1101 found! Chip ID: 0x0014
```

(Die Chip-ID kann je nach Modul etwas anders lauten.)

Dann ist das Funkmodul richtig verbunden. Erscheint stattdessen `Failed to verify CC1101`, stimmt die
Verdrahtung nicht (siehe [Fehlersuche](#fehlersuche)).

Das Log kannst du später jederzeit wieder öffnen mit `esphome logs lampen-lernmodus.yaml` oder im Browser
unter **http://lampen-funk.local**.

### 2. Fernbedienung abhören

Halte die Fernbedienung etwa 0,5 bis 2 m vom Modul entfernt und drücke **eine** Taste kurz.
Im Log erscheinen dann Zeilen wie:

```
[I][remote.rc_switch]: Received RCSwitch Raw: protocol=1 data='100010000000000010111110'
[I][remote.raw]: Received Raw: 350, -1050, 350, -1050, 1050, -350, ...
```

Wichtig ist die Zeile **`RCSwitch Raw`**: Dort stehen das **Protokoll** und der **Code** (die Nullen und Einsen).

> Es kann auch zwischendurch „Rauschen“ von anderen Geräten (Wetterstation, Nachbars Funksteckdose) im Log
> auftauchen. Die echten Codes erkennst du daran, dass sie genau dann kommen, wenn du die Taste drückst.

### 3. Fester Code oder Rolling Code? (Der entscheidende Test)

Drücke **dieselbe Taste 5-mal hintereinander**, mit etwa einer Sekunde Pause, und vergleiche die Codes:

| Beobachtung | Bedeutung | Weiter? |
|---|---|---|
| Jedes Mal **derselbe** `RCSwitch`-Code | **Fester Code** (EV1527/PT2262 o. ä.) | ✅ Weiter mit Phase 2 |
| Code **ändert sich jedes Mal** | **Rolling Code** | ❌ Einfaches Nachsenden funktioniert nicht |
| Nur `Raw`-Zeilen, nie `RCSwitch` | Anderes Protokoll | ⚠️ Raw-Werte notieren, siehe unten |
| Gar nichts | Kein Empfang | Siehe [Fehlersuche](#fehlersuche) |

### 4. Alle Tasten notieren

Wenn der Code fest ist: Drücke nacheinander jede Taste, die du brauchst, und notiere Protokoll und Code,
zum Beispiel:

| Lampe | Taste | Protokoll | Code |
|---|---|---|---|
| Wohnzimmer | AN | 1 | `100010000000000010111110` |
| Wohnzimmer | AUS | 1 | `100010000000000010111101` |
| Stehlampe | AN | 1 | `…` |
| Stehlampe | AUS | 1 | `…` |

Notiere auch Tasten wie „heller/dunkler“ oder Farbtemperatur, falls vorhanden. Die lassen sich später
ergänzen.

> **Hat die Fernbedienung nur eine Taste pro Lampe** (Umschalten statt AN/AUS)? Dann trägst du in Phase 2
> denselben Code für AN und AUS ein.

**Code zur Auswertung schicken:** Kopiere ruhig einen Ausschnitt des Logs (von 2–3 Tastendrücken) in den
Chat. Dann lässt sich gemeinsam prüfen, was die Fernbedienung sendet.

---

## Phase 2: Lampen in Apple Home

Variante A bringt die Lampen **direkt** in Apple Home, ohne zusätzlichen Server. Dafür nutzen wir die
Community-Komponente [HAP-ESPHome](https://github.com/rednblkx/HAP-ESPHome), die das HomeKit-Protokoll auf
dem ESP32 selbst laufen lässt.

### 1. Codes eintragen

Öffne `lampen-homekit.yaml`. Ganz oben unter `substitutions:` stehen die Codes. Die gelernten Codes der
Fernbedienung sind schon eingetragen:

```yaml
  rc_protokoll: "1"
  lampe_1_name: "Lampe"      # Name in Apple Home, dort jederzeit änderbar
  lampe_1_code_an:      "100000100110101011010100"
  lampe_1_code_aus:     "100000100110101011010101"
  lampe_1_code_heller:  "100000100110101011010110"
  lampe_1_code_dunkler: "100000100110101011011100"
  helligkeit_stufen: "17"    # Tastendrücke von ganz dunkel bis ganz hell
```

**Dimmen:** Die Lampe erscheint in Apple Home mit Helligkeitsregler. Schiebst du ihn, sendet der ESP32 so oft
„Heller“ oder „Dunkler“, bis die gewünschte Stufe erreicht ist. Damit das passt, muss `helligkeit_stufen`
stimmen. So findest du den Wert heraus: Lampe mit der echten Fernbedienung ganz dunkel dimmen, dann „Heller“
einzeln drücken und zählen, bis sie nicht mehr heller wird.

Weil die Lampe ihre Helligkeit nicht zurückmeldet, merkt sich der ESP32 die Stufe selbst. Benutzt jemand
zwischendurch die echte Fernbedienung, passt die Anzeige nicht mehr. Dann auf http://lampen-funk.local den
Knopf **„Lampe Helligkeit kalibrieren“** drücken (Lampe muss an sein).

Die Logik steht in `common/lampen.yaml`. Für eine zweite Lampe kopierst du dort alle Blöcke mit `lampe_1`,
benennst sie in `lampe_2` um, ergänzt die `lampe_2_…`-Codes in den `substitutions` und `- id: lampe_2` unter
`homekit:`.

### 2. HomeKit-Code festlegen

In `secrets.yaml` steht `homekit_setup_code`. Das ist der Code, den du beim Koppeln eintippst
(Format `XXX-XX-XXX`). Wähle eigene Ziffern, keine einfachen Muster wie `111-11-111` oder `123-45-678`.

### 3. Flashen

```bash
esphome run lampen-homekit.yaml
```

Die erste Installation geht per USB. Danach kannst du künftige Änderungen auch **per WLAN** einspielen;
ESPHome bietet dann `lampen-funk.local` als Ziel an.

### 4. Testen ohne iPhone

Öffne **http://lampen-funk.local** im Browser. Dort siehst du die Lampe mit Helligkeitsregler. Schalte
sie ein und aus, ändere die Helligkeit und prüfe, ob die echte Lampe reagiert.

- Reagiert die Lampe nicht: `wiederholungen` auf `15` oder `20` erhöhen und Antenne/Abstand prüfen.
- Reagiert sie nur manchmal: siehe [Fehlersuche](#fehlersuche).

### 5. In Apple Home hinzufügen

1. iPhone im **selben WLAN** wie der ESP32.
2. App **Home** öffnen → **＋** → **Gerät hinzufügen**.
3. **Weitere Optionen…** antippen. Dort sollte **„Lampen Funk“** erscheinen.
4. Antippen, die Warnung „Nicht zertifiziertes Gerät“ mit **Trotzdem hinzufügen** bestätigen.
5. Den `homekit_setup_code` aus deiner `secrets.yaml` eingeben.
6. Räume und Namen für die Lampen vergeben. Fertig.

Jetzt geht auch Siri: *„Hey Siri, schalte die Wohnzimmerlampe ein.“*

**Neu koppeln:** Auf http://lampen-funk.local gibt es den Knopf **„HomeKit-Kopplungen zurücksetzen“**.

> **Hinweis zu HAP-ESPHome:** Das ist ein Community-Projekt und kein offizieller Teil von ESPHome. Die
> Konfiguration besteht die Prüfung mit ESPHome 2026.11.1; ob sie fehlerfrei kompiliert, zeigt sich beim ersten
> `esphome run`. Falls ein künftiges ESPHome-Update
> damit nicht mehr kompiliert, ist Variante B der sichere Ausweg.

---

## Mehrere Zimmer: zweite Box fürs Arbeitszimmer

Jedes Zimmer bekommt eine **eigene Box** (ESP32 + CC1101) mit eigenem Namen. In Apple Home erscheint jede
Box als eigenes Gerät, das du dem passenden Raum zuordnest. Die App auf dem iPhone ist dann einfach die
**Home-App**: Raum wählen, Lampe antippen, fertig.

| Zimmer | Konfiguration | Name im WLAN | Weboberfläche | HomeKit-Code (secrets.yaml) |
|---|---|---|---|---|
| Schlafzimmer | `lampen-homekit.yaml` | `lampen-funk` | http://lampen-funk.local | `homekit_setup_code` |
| Arbeitszimmer | `arbeitszimmer-homekit.yaml` | `arbeitszimmer-funk` | http://arbeitszimmer-funk.local | `homekit_setup_code_arbeitszimmer` |

Die Schlafzimmer-Box bleibt, wie sie ist. Du musst sie weder neu flashen noch neu koppeln.

### 1. Zweite Box verdrahten

Genau wie die erste, siehe [Verdrahtung](#verdrahtung).

### 2. Codes der Arbeitszimmer-Fernbedienung lernen

```bash
cd Remotelight_app/esphome
esphome run arbeitszimmer-lernmodus.yaml
```

Per USB flashen, dann die Tasten **AN, AUS, Heller, Dunkler** der Arbeitszimmer-Fernbedienung drücken und die
`RCSwitch Raw`-Codes notieren (wie in [Phase 1](#phase-1-codes-lernen)).

> **Abkürzung:** Die Schlafzimmer-Box hört ebenfalls mit. Du kannst die Arbeitszimmer-Fernbedienung auch neben
> die Schlafzimmer-Box halten und die Codes im Log auf http://lampen-funk.local ablesen.

> **Wichtig:** Sind die Codes **identisch** mit denen der Schlafzimmer-Fernbedienung, würde jede Box beide
> Lampen schalten (Funk geht durch Wände). Dann melde dich, bevor du weitermachst.

### 3. Codes eintragen und HomeKit-Code festlegen

- In `arbeitszimmer-homekit.yaml` die vier Platzhalter (`000…`) durch die gelernten Codes ersetzen.
  `helligkeit_stufen` neu zählen, falls es ein anderes Lampenmodell ist.
- In deiner `secrets.yaml` eine Zeile ergänzen (eigene Ziffern wählen):
  ```yaml
  homekit_setup_code_arbeitszimmer: "593-28-614"
  ```

### 4. Flashen und koppeln

```bash
esphome run arbeitszimmer-homekit.yaml
```

Beim ersten Mal per USB, danach geht es per WLAN (`arbeitszimmer-funk.local`). Warte im Log auf
**„Boot seems successful“**, bevor du die Box ausstöpselst oder neu startest.

Dann in der Home-App: **＋** → **Gerät hinzufügen** → **Weitere Optionen…** → **„Arbeitszimmer Funk“** →
**Trotzdem hinzufügen** → `homekit_setup_code_arbeitszimmer` eingeben → Raum **Arbeitszimmer** wählen.

Siri: *„Hey Siri, schalte das Licht im Arbeitszimmer ein.“* oder *„Hey Siri, dimme die Arbeitszimmerlampe auf
30 Prozent.“*

### Updates später

Änderungen an `common/…` gelten für beide Zimmer. Dann **beide** Boxen nacheinander aktualisieren:

```bash
esphome run lampen-homekit.yaml          # Schlafzimmer
esphome run arbeitszimmer-homekit.yaml   # Arbeitszimmer
```

---

## Variante B: über Home Assistant

Nimm diese Variante, wenn Variante A Probleme macht oder du ohnehin
[Home Assistant](https://www.home-assistant.io) nutzt (z. B. auf einem Raspberry Pi oder NAS).
Dann läuft ein zusätzlicher Server dauerhaft mit.

1. Codes wie oben in `lampen-homeassistant.yaml` eintragen.
2. In `secrets.yaml` einen `api_encryption_key` erzeugen:
   ```bash
   python3 -c "import secrets,base64;print(base64.b64encode(secrets.token_bytes(32)).decode())"
   ```
3. Flashen: `esphome run lampen-homeassistant.yaml`
4. Home Assistant findet das Gerät automatisch (Einstellungen → Geräte & Dienste). Beim Hinzufügen den
   `api_encryption_key` eingeben.
5. In Home Assistant die Integration **HomeKit Bridge** hinzufügen und die Lampe auswählen.
6. Den angezeigten QR-Code (unter Benachrichtigungen) mit der Home-App auf dem iPhone scannen.

---

## Fehlersuche

| Problem | Lösung |
|---|---|
| `Failed to verify CC1101` oder `FF0F`/`0000`/`FFFF` im Log | SPI-Verdrahtung prüfen: CSN→D5, SCK→D18, MOSI→D23, MISO→D19. VCC an 3V3? |
| Computer erkennt das Board nicht | Anderes USB-C-Kabel (Datenkabel!), CP210x-Treiber installieren |
| Flashen hängt bei „Connecting…“ | **BOOT**-Taste gedrückt halten, bis das Hochladen startet |
| Beim Drücken der Fernbedienung erscheint nichts im Log | Abstand 0,5–2 m, Antenne fest? GDO2→D21 prüfen. Batterie der Fernbedienung? |
| Lampe reagiert nicht auf den ESP32 | GDO0→D4 prüfen, `wiederholungen` erhöhen, Protokollnummer kontrollieren |
| Lampe reagiert nicht, Empfang klappt aber | **GDO0 und GDO2 vertauscht?** Beide Pins geben beim Empfangen Daten aus, deshalb fällt ein Vertauschen beim Lernen nicht auf. Senden geht aber nur über GDO0. Test: die Kabel an D4 und D21 tauschen |
| Lampe reagiert immer noch nicht | Knopf „Test: AN mit Frequenzsuche“: sendet AN auf 433,42–434,42 MHz. Bei welcher Frequenz die Lampe angeht, steht im Log; diesen Wert in `common/funk.yaml` bei `frequency` eintragen |
| Kein `RCSwitch`, nur `Raw` | Raw-Werte ins Chat schicken; dann wird die Sende-Konfiguration auf `transmit_raw` umgebaut |
| ESP32 nicht in der Home-App | Selbes WLAN (2,4 GHz)? Kein Gast-WLAN? Router mit „Client-Isolation“ blockiert evtl. mDNS |
| Fernbedienung und Apple Home zeigen unterschiedliche Zustände | Normal: der ESP32 merkt nicht, wenn jemand die Original-Fernbedienung benutzt |

---

## Dateien im Repo

```
esphome/
├── lampen-lernmodus.yaml      Phase 1: Codes empfangen und anzeigen
├── lampen-homekit.yaml        Phase 2, Variante A: Schlafzimmer in Apple Home
├── arbeitszimmer-lernmodus.yaml   Arbeitszimmer-Box: Codes lernen
├── arbeitszimmer-homekit.yaml     Arbeitszimmer-Box in Apple Home
├── lampen-homeassistant.yaml  Phase 2, Variante B: über Home Assistant
├── secrets.yaml.example       Vorlage für deine Zugangsdaten
└── common/
    ├── basis.yaml             ESP32, WLAN, Logging, OTA (gemeinsam)
    ├── funk.yaml              CC1101 + Senden/Empfangen (gemeinsam)
    ├── homekit.yaml           Apple-Home-Anbindung (gemeinsam)
    └── lampen.yaml            Lampen-Logik (Codes senden)
```
