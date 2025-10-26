# Der Alleskönner - GPU | GPGPU

## Einleitung
Die **GPU (Graphics Processing Unit)** oder inzwischen auch **GPGPU (General Purpose GPU)** genannt ist in der Regel für die grafische Darstellung und die hierzu notwendigen Berechnungen zuständig. Sie sorgt also unter anderem dafür, dass die richtigen Pixel an der richtigen Stelle des Bildschirms (o.ä.) dargestellt werden.

Grundlegend unterscheidet man zwischen 
- **dedizierten _(eigenständig, separat)_** und 
- **integrierten _(in anderer Einheit (z.B. CPU) eingefasst)_ GPUs**.

Dedizierte GPUs finden sich oftmals in leistungsstärkeren Rechnern und Hardware-Servern, während integrierte GPUs meist bei Laptops und Smartphones eingesetzt werden.
In modernen Hardware-Servern kommen GPGPUs als **Rechenbeschleuniger** zum Einsatz und sind besonders wichtig für **KI- und Machine Learning-Prozesse**.

_Beispiel eines solchen Servers:_

![Server GPGPUs](https://www.supermicro.com/sites/default/files/content_resources/2024-01/AS-4125GS-TNRT.JPG)

## Technologische Entwicklung
Wie eingangs erwähnt hat die GPU eine starke Entwicklung vollzogen. Während die **ersten dedizierten GPUs reine 3D-Beschleuniger** waren, leisten **aktuelle GPGPUs** erheblich mehr und verfügen über **zahlreiche, komplexe Funktionen** (z.B. Ray Tracing oder spezielle Tensor-Kerne für "Deep-Learning").

### Veranschaulichung

**_GeForce 256 (1999)_**
> ![GeForce256](https://upload.wikimedia.org/wikipedia/commons/e/e1/VisionTek_GeForce_256.jpg)
Eine der ersten dedizierten GPUs: **GeForce 256**. Für den Universal **AGP (Accelerated Graphics Port)** Slot (veraltet).


**_GeForce RTX 5090 (2025)_**
> ![GeForce RTX 5090](https://cdn.wccftech.com/wp-content/uploads/2025/01/Photo-2025-01-09-13-44-33-1-scaled.jpg)
Aktuelle High-End GPU für den Verbrauchermarkt: **GeForce RTX 5090**. Nutzt **PCIe-Slot (Peripheral Component Interconnect Express)** für erheblich mehr Bandbreite als bspw. AGP. Auf dem Bild zu sehen ist die **gesamte GPU**, wie sie verbaut wird und daneben das **PCB (Printed Circuit Board)**. Das **PCB** stellt im Grunde die **gesamte Recheneinheit** dar, das **restliche Konstrukt** drumherum dient lediglich zur **Kühlung** der Komponenten. Die großen Kühlkörper veranschaulichen die hohe Leistungsaufnahme und Rechenkraft moderner GPGPUs.


## Unterschied zwischen CPU & GPU

Was sind die grundlegenden Unterschiede zwischen CPU und GPU, wenn doch beides "Processing-Units" sind und somit Berechnungen ausführen?

Dazu hier eine kleine **Analogie** aus der Küche:

CPU | GPU
-- | --
Ein sehr talentierter Chefkoch | Eine ganze Menge an Hilfsköchen
Arbeitet sequenziell (Schritt für Schritt) komplexe Aufgaben ab | Arbeitet parallel (gleichzeitig) gleichartige Aufgaben ab

Und nochmal ein wenig präziser:

| | **CPU** | **GPU**
-- | -- | --
**Funktion** | Allgemeine, **zentrale Einheit** zur Ausführung und Kontrolle von Funktionen | **Spezialisierte Komponente** zur Unterstützung des Systems
**Processing / Verarbeitung** | Arbeitet **seriell** (Schritt-für-Schritt) | Arbeitet **parallel** (gleichzeitig)
**Design** | Wenige, leistungsstarke Kerne | Sehr viele, aber leistungsärmere Kerne
**Anwendung** | Weniger, aber komplexe Aufgaben | Viele, aber gleichartige Aufgaben
