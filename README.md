---
title: "GalaxyRVR Profi – Firmware-Dokumentation"
file: "README.md"
version: "1.4.0"
author: "Jan Unger"
status: "active"
kanban.board: "Mars Rover"
---

# GalaxyRVR Profi – Firmware-Dokumentation

Diese Dokumentation beschreibt die professionelle Firmware-Architektur für den SunFounder Galaxy RVR.
Das Projekt dient als Referenzimplementierung für Embedded-C++-Entwicklung, mit Fokus auf Modularität, Wartbarkeit und deterministisches Zeitverhalten.

## Links

- [SunFounder Galaxy RVR Kit](https://www.sunfounder.com/products/galaxy-rvr-kit) (Beispiel-Link)
- API-Dokumentation (Doxygen): wird nicht eingecheckt. Lokal mit `doxygen Doxyfile` erzeugen, danach `docs/doxygen/html/index.html` öffnen.
- [Projekt-Board & Roadmap](./docs/steam/Roadmap.md)

---

## 1. Projektphilosophie & Zielsetzung

Herkömmliche Maker-Projekte leiden häufig unter monolithischem „Spaghetti-Code“, der Hardwarezugriffe, Logik und Timing vermischt. Dieses Projekt verfolgt einen industriellen Ansatz:

- **Schichten-Architektur (Layered Architecture):**
  Strikte Trennung von Hardware-Treibern (HAL) und Verhaltenslogik.

- **Deterministisches Timing:**
  Ziel ist eine Hauptschleife ohne lange blockierende `delay()`-Aufrufe. Im aktuellen Stand taktet die Fahrschleife mit `delay(5)`; die 180°-Wende blockiert bewusst, ist aber zeitlich begrenzt (siehe [Sicherheitsverhalten der Wende](#sicherheitsverhalten-der-wende)).

- **Doppelte Legitimation:**
  Der Code ist so geschrieben, dass er fachlich präzise (für Experten) und gleichzeitig didaktisch transparent (für Lernende) ist.

### Ziel-Plattformen

Der Code ist plattformunabhängig konzipiert und unterstützt zwei Targets:

- **Production:** Arduino Uno R3 (ATmega328P) – Ressourcenoptimiert.
- **Experimental:** Seeed Studio XIAO ESP32S3 – Performance & modernes C++20.

---

## 2. Architektur-Konzept

Das System folgt dem Prinzip der **Separation of Concerns**.
Abhängigkeiten verlaufen ausschließlich von oben nach unten
(„High-Level modules should not depend on low-level modules“ – Dependency Inversion Principle).

### Schicht 1: HAL (Hardware Abstraction Layer)

- **Verzeichnis:** `src/hal/`
- **Verantwortung:** Kapselung der physischen Hardware.
- **Details:**
  - Abstraktion von Registerzugriffen, I²C-Kommunikation und PWM-Erzeugung.
  - Beispiel: `HAL::Motor::setSpeed(int speed)` steuert die Motoren an – unabhängig davon, ob dahinter eine H-Brücke per PWM oder ein Bus-System liegt.
  - **Sensor-Fusion:** Rohdaten der IMU (Gyroskop/Accelerometer) werden hier vorverarbeitet (z. B. Komplementärfilter), um stabile Lagewinkel bereitzustellen.

### Schicht 2: Logik & Verhalten (Logic Layer)

- **Verzeichnis:** `src/logic/`
- **Verantwortung:** Reine Algorithmen, Regelungstechnik und Odometrie (plattform-agnostisch).
- **Details:**
  - **Odometrie (Koppelnavigation):** Schätzung der Position $(x, y)$ durch Integration von Geschwindigkeit (mit Spannungskompensation) und Gyroskop-Winkel:
    $$x_{t} = x_{t-1} + v_{t} \cdot \cos(\theta) \cdot \Delta t$$
  - **DriveAssistant:** PID-Regler ($K_p=0.6$) mit statischem Bias-Trim, der die Gierrate (Yaw-Rate) nutzt, um den Rover aktiv auf Kurs zu halten.

### Schicht 3: Anwendung (Application Layer)

- **Verzeichnis:** `src/main.cpp`
- **Verantwortung:** High-Level-Steuerung und Zustandsmanagement.
- **Details:**
  - Verwaltet die Modi:
    - **Cruise:** PID-stabilisierte Geradeausfahrt.
    - **Obstacle Avoidance:** Inertia-kompensierte 180°-Wende, überwacht auf Zeit, Drehfortschritt, Kippen und gültige Messwerte.
    - **Fehlersperre:** Nach einem Abbruch bleiben die Motoren aus, bis der Rover zurückgesetzt wird.
  - Stellt sicher, dass Sicherheitschecks (z. B. Not-Aus bei Kippen) zyklisch durchlaufen werden.

### Sicherheitsverhalten der Wende

`performTurn180()` dreht den Rover auf der Stelle, bis die IMU 177,5° meldet (2,5° Auslauf bis 180°). Während der Drehphase gelten diese Abbruchbedingungen:

| Abbruch | Bedingung | Konstante in `Config.h` |
| --- | --- | --- |
| Kein Drehfortschritt | Drehwinkel wächst 800 ms lang um weniger als 5° (blockierte Räder, IMU-Ausfall) | `TurnStallTimeoutMs`, `TurnMinProgressDeg` |
| Zeitgrenze | Drehphase länger als 5 s | `TurnTimeoutMs` |
| Kippgrenze | Längsneigung über 60° | `TurnMaxPitchDeg` |
| Ungültiger Messwert | Gierrate oder Neigung ist NaN oder unendlich | – |

Bei jedem Abbruch stoppt die Funktion die Motoren und liefert den Grund als `ManeuverResult`. Die `loop()` sperrt daraufhin jede weitere Fahrt und meldet einmal pro Sekunde `[FEHLER] <Grund> | Reset erforderlich` auf der seriellen Schnittstelle. Weiter geht es erst nach einem Reset.

> **Hinweis:** Die Grenzwerte sind vorläufig. In der Simulation dauerte die Drehphase bei 90 °/s rund 2 s. Die tatsächliche Dauer am Rover auf verschiedenen Böden und bei fast leerem Akku messen und die Konstanten danach anpassen.

---

## 3. Ordnerstruktur

Die Struktur ist für PlatformIO optimiert: Zentrale Konfiguration liegt in `include/`, die Module mit Header und Implementierung liegen in `src/`.

```text
mars-rover/
├── docs/                   # Dokumentation
│   ├── archive/            # Ältere Lektions-Sketches
│   ├── datasheets/         # Hardware-Spezifikationen
│   ├── doxygen/            # Generierte HTML-API-Doku (nicht eingecheckt)
│   ├── hardware/           # Hintergrund zu Rover und Hardware
│   ├── images/             # Abbildungen
│   ├── Robotik-Engineering/ # Notizen zum Ausbau: Pi 5, ROS 2, Kamera, Mapping, Chassis
│   └── steam/              # Konzept, Roadmap, Kanban, Phasen-Notizen
├── include/                # Zentrale Konfiguration
│   ├── Config.h            # Systemkonfiguration (constexpr)
│   └── Pins.h              # Hardware-Mapping
├── src/                    # Implementierung (Header und .cpp)
│   ├── hal/                # Treiber (Motor, Sensor, Aktor)
│   ├── logic/              # Algorithmen (PID, Odometrie, Fahrassistent)
│   └── main.cpp            # Einstiegspunkt, Wende und Fehlersperre
├── test/                   # Unit-Tests & Diagnose-Sketches
└── platformio.ini          # Build-Umgebungen
````

-----

## 4\. Hardware-Konfiguration (Mapping)

Die Pin-Belegung ist zentral in `include/Pins.h` definiert.
„Magische Zahlen“ im Code werden vermieden.

| Aktor / Sensor | Arduino-Pin | Signal-Typ       | Anmerkung                          |
| -------------- | ----------: | ---------------- | ---------------------------------- |
| Motor links    |        2, 3 | SoftPWM / HW-PWM | Pin 2 ist Richtung/PWM via SoftPWM |
| Motor rechts   |        4, 5 | SoftPWM / HW-PWM | Pin 4 ist Richtung/PWM via SoftPWM |
| IMU (MPU6050)  |       A4,A5 | I²C              | Standard `Wire`-Library            |
| Ultraschall    |        7, 8 | Digital I/O      | Trigger / Echo                     |
| Servo (Tilt)   |          10 | PWM              | Kamera-Neigung                     |
| IR-Sensoren    |       11,12 | Digital In       | Hinderniserkennung (Links/Rechts)  |

-----

## 5\. Coding Guidelines & Dokumentation

Um die Software wartbar und sicher zu halten, gelten folgende Richtlinien (siehe `CONTRIBUTING.md`).

### 5.1 Dokumentations-Stil (Doxygen)

Doxygen wird mit Custom-Tags genutzt, um nicht nur das **Wie**, sondern auch das **Warum** und Sicherheitsaspekte zu dokumentieren:

  * `@brief` – Kurze Zusammenfassung (Was tut es?).
  * `@details` – Technische Tiefe, Algorithmen, Zustandsdiagramme.
  * `@safety` – Kritische Hinweise, z. B. „Funktion stoppt Motoren bei Verbindungsabbruch“.
  * `@hardware` – Listet physische Abhängigkeiten auf.
  * `@pre` – Vorbedingungen, z. B. „Rover muss stillstehen“.

### 5.2 C++-Standards

  * **`constexpr` statt `#define`:**
    Typ-sichere Konstanten, die zur Compile-Zeit ausgewertet werden.

  * **`enum class`:**
    Verhindert implizite Typumwandlungen und erhöht die Lesbarkeit von Zustandsautomaten.

  * **Non-Blocking-Design:**
    Neue Funktionen steuern Zeit über `millis()`-Vergleiche statt über `delay()`. Bestehende Ausnahmen: der Schleifentakt `delay(5)` und die blockierende 180°-Wende. Jede blockierende Schleife braucht eine Zeitgrenze und muss die Motoren bei einem Fehler selbst stoppen.

-----

## 6\. Build-Umgebungen

Das Projekt nutzt `platformio.ini` zur Verwaltung verschiedener Build-Targets:

  * **`env:uno` (Release):**

      * Optimiert für Speicherplatz (`-Os`).
      * Debug-Logging minimiert.

  * **`env:uno-debug` (Development):**

      * Aktiviertes Serial-Logging (`-DDEBUG`).
      * Detaillierte Sensorausgaben.

  * **`env:xiao_esp32s3` (Feature-Preview):**

      * Nutzung von C++20-Features.
      * Erweitertes Memory-Limit für komplexe Algorithmen.

-----

## 7\. Erweiterungs-Workflow

Beispiel: Neuer Sensor (z. B. IR-Linienfolger) soll hinzugefügt werden.

1.  **Konfiguration:**
    Pin in `include/Pins.h` definieren.

2.  **HAL:**
    Treiberklasse in `src/hal/LineSensor.cpp` erstellen
    (Methoden: `init()`, `read()`).

3.  **Logik:**
    Algorithmus in `src/logic/LineFollower.cpp` schreiben
    (Eingabe: Sensorwerte → Ausgabe: Lenkwinkel).

4.  **Integration:**
    In `main.cpp` instanziieren und in die `loop()` einhängen.

-----

## 8\. Status

  - **Status:** Active Maintenance
  - **Phase:** 2.0 (Interaktion) – Arbeit an Wandverfolgung & Cliff Detection.
  - **Meilenstein:** Phase 1 (Präzision/Odometrie) erfolgreich abgeschlossen (Tag: `v1.4.0`).
  - **Letztes Update:** 19.12.2026 (Wende mit Zeitgrenze und Fehlersperre)

