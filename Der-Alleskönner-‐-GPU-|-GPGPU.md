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

## Entwicklung
Wie eingangs erwähnt hat die GPU eine starke Entwicklung vollzogen. Während die **ersten dedizierten GPUs reine 3D-Beschleuniger** waren, leisten **aktuelle GPGPUs** erheblich mehr und verfügen über **zahlreiche, komplexe Funktionen** (z.B. Ray Tracing oder spezielle Tensor-Kerne für "Deep-Learning").

### Veranschaulichung
> Eine der ersten dedizierten GPUs: **GeForce 256**. Für den Universal **AGP (Accelerated Graphics Port)** Slot (veraltet).
![GeForce256](https://upload.wikimedia.org/wikipedia/commons/e/e1/VisionTek_GeForce_256.jpg)