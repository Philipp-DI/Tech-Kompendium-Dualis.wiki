# Das Gehirn - CPU
![Exemplarische CPU-Einheit](https://imgs.search.brave.com/Vj0KgGPCkq8o86g9Lo6K1kta8Mn7pw_XhK7-lkRdGkw/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly90My5m/dGNkbi5uZXQvanBn/LzAwLzgxLzI0Lzcy/LzM2MF9GXzgxMjQ3/MjEzX09ZdkdUQ241/bW5RUTJjMGdXSjFV/NWl4Y2JtTkJhTU9w/LmpwZw)

## Einleitung

Ohne die **CPU (Central Processing Unit)** läuft nichts. Hier werden zentrale Befehle gesteuert und Operationen berechnet.
### Spielen wir die Analogie des **Gehirns** einmal weiter:
- **Was ist sie**: Die CPU ist das zentrale, wichtigste Teil des Computers. Genau wie das Gehirn alles steuert, ist die CPU das Steuerzentrum des Computers.

- **Was macht sie**: Ihre Hauptaufgabe ist es, Anweisungen zu empfangen, zu verarbeiten und daraufhin Aktionen auszuführen.

    - **Empfangen (Lesen)**: Das Gehirn liest einen Text oder hört eine Frage. Die CPU empfängt Daten und Anweisungen von Programmen (z. B. "Öffne das Programm X" oder "Addiere 2 und 3").

    - **Verarbeiten (Nachdenken)**: Das Gehirn denkt über die Antwort nach oder entscheidet, wie es reagiert. Die CPU führt Berechnungen durch (Addition, Subtraktion, logische Vergleiche) und trifft Entscheidungen basierend auf den Anweisungen.

    - **Ausführen (Handeln)**: Das Gehirn sendet Signale an die Hand, um zu schreiben, oder an den Mund, um zu sprechen. Die CPU sendet Befehle an andere Computerteile (wie Festplatte oder Arbeitsspeicher), um die Ergebnisse anzuzeigen oder Daten zu speichern.

**Kurz gesagt**: Die CPU ist der schnelle Denker und Entscheidungsträger des Computers, der alle Aufgaben koordiniert und sicherstellt, dass alles so funktioniert, wie es die Programme vorgeben.

## Vertiefung

### Grundlegende Design-Philosophien

**CISC (Complex Instruction Set Computer)**: Ziel ist es Aufgaben in so wenigen Befehlen wie möglich abzuschließen. Dafür besitzt die CPU einen großen Satz an sehr mächtigen, aber komplexen Befehlen, die intern in viele kleine Schritte zerlegt werden. _Analogie_: Ein einzelner Befehl "Koche eine Suppe" startet einen komplexen, mehrstufigen Prozess.

**RISC (Reduced Instruction Set Computer)**: Hier wird auf einen kleinen, hochoptimierten Satz von einfachen Befehlen gesetzt. Jeder Befehl ist sehr schnell und in einem Taktzyklus ausführbar. Komplexe Aufgaben werden von einem Compiler in viele einfache Befehle zerlegt. _Analogie_: Die Aufgabe "Koche eine Suppe" wird in simple Befehle zerlegt: "Nimm Zutaten", "Schneiden", "Andünsten", usw.

### Vergleich der CPU-Architekturen
Architektur | CISC/RISC | Wesentliche Merkmale | Vorteile ✅ | Nachteile ❌ | Hersteller & Modelle
-- | -- | -- | -- | -- | --
x86-64 | CISC | Dominante Architektur; hohe Abwärtskompatibilität; komplexe Befehle. | Riesige Softwarebasis, hohe Single-Core-Leistung. | Hohe Komplexität und Leistungsaufnahme, thermische Herausforderungen. | Intel: Core (Desktop), Xeon (Server); AMD: Ryzen (Desktop), Epyc (Server)
ARM | RISC | Fokus auf Energieeffizienz; Lizenzmodell (Hersteller designen eigene Chips). | Sehr geringer Stromverbrauch, gute Leistung pro Watt, hohe Skalierbarkeit. | Geringere maximale Single-Core-Leistung als x86, Software muss oft angepasst werden. | Qualcomm: Snapdragon (Mobil); Apple: A-Series (Mobil), M-Series (Laptop); Ampere: Altra (Server)
MIPS | RISC | Klassische, "reine" RISC-Architektur; war früher einflussreich. | Einfaches, elegantes Design, energieeffizient. | Hat an Marktanteilen verloren, kleinere Software-Unterstützung als ARM/x86. | Broadcom/MediaTek: SoCs in Routern (z.B. AVM Fritz!Box); Microchip: PIC32 (Mikrocontroller)
Power | RISC | Fokus auf hohe Parallelität und Multithreading (SMT). | Sehr hohe Rechenleistung für spezialisierte, parallele Workloads. | Sehr teuer, Nischenmarkt, hoher Stromverbrauch. | IBM: POWER10 (High-End-Server); NXP: PowerQUICC (Netzwerkprozessoren)
SPARC (historisch) | RISC | Offener Standard, für hohe Zuverlässigkeit und Skalierbarkeit konzipiert. | Robustheit, war führend im Server-Bereich. | Weitgehend vom Markt verdrängt, kaum noch Neuentwicklungen. | Oracle/Sun Microsystems: SPARC T-Series (ältere Server)
RISC-V | RISC | Moderner, offener und lizenzkostenfreier Standard (ISA). | Extrem flexibel, anpassbar, keine Lizenzgebühren, hohe Sicherheit möglich. | Junges Ökosystem, noch begrenzte Verfügbarkeit von High-End-Implementierungen. | SiFive: Performance Series (SoCs); Espressif: ESP32-C3 (IoT-Mikrocontroller)

## Beispiele aus dem Leben
### Was ist wo verbaut?
Gerät | CPU | Architektur
-- | -- | --
HTC U23 Pro | Snapdragon 7 Gen 1 | ARM
Redmagic 8 Pro | Snapdragon 8 Gen 2 | ARM
Desktop PC | Intel Core i5-9600K | x86-64
Fritzbox 7690 | Miami @ 1100 MHz - ARM Cortex-A53 - CPU-Cores: 4 | ARM
Lenovo Thinkpad | Intel Core Ultra 5 | x86-64
Steam Deck | AMD Zen 2 | x86-64

### Typische Anwendungsszenarien
Gerät/Art | Einsatzbereich | Wichtigste Anforderung | Typische Architektur
-- | -- | -- | --
Server | Professioneller Bereich → Rendern, Daten, Hosting, Onlineservices, LLMs | Hohe Rechenleistung, Multi-Core, große Caches | x86-64 (CISC), Power (RISC), ARM (RISC) → Ampere: Altra
Desktop PC | Privater & professioneller Bereich → Videos(piele), Internetsurfing, Kreativ- & Officeanwendungen | Leistung für Anwendungen, Kompatibilität | x86-64 (CISC)
Smartphone | Privater Bereich → Überwiegend zum Medienkonsum | Energieeffizienz, hohe Performance pro Watt | ARM (RISC)
IoT-Sensor | Alle Bereiche → WiFi-fähige Endgeräte | Sehr geringer Stromverbrauch, kleine Chipfläche, kostengünstig | ARM, MIPS, RISC-V (RISC)
