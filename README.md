# LOLIN (WEMOS) S2 Mini – KiCad library

Symbol, footprint and 3D model for the **LOLIN / WEMOS S2 Mini** (ESP32-S2FN4R2, 4 MB flash, 2 MB PSRAM, USB-C).
*Italiano più sotto.*

![preview](docs/preview.png)

![3D model](docs/3d.png)

![3D model on pin headers](docs/3d_pinheaders.png)

## Contents

| File | What it is |
|---|---|
| `symbols/LOLIN_S2_Mini.kicad_sym` | Schematic symbol `LOLIN_S2_Mini` (32 pins) |
| `footprints/LOLIN_S2_Mini.pretty/LOLIN_S2_Mini.kicad_mod` | Footprint `LOLIN_S2_Mini` (32 THT pads, 2.54 mm pitch) |
| `footprints/LOLIN_S2_Mini.pretty/LOLIN_S2_Mini_PinHeaders.kicad_mod` | Same footprint, with the 3D model on male pin headers |
| `3dmodels/LOLIN_S2_Mini.3dshapes/LOLIN_S2_Mini.step` | 3D model (STEP, used by the footprint) |
| `3dmodels/LOLIN_S2_Mini.3dshapes/LOLIN_S2_Mini.wrl` | Same 3D model in VRML format |
| `3dmodels/LOLIN_S2_Mini.3dshapes/LOLIN_S2_Mini_PinHeaders.step` / `.wrl` | 3D model on male pin headers |

Files are in KiCad 8 format and are used with KiCad 10 (KiCad 8 and 9 read the same format).

## Footprint

- Outer pin rows are 22.86 mm apart, like the WEMOS D1 mini, so D1 mini shields fit.
- Inner rows are 17.78 mm apart. Pitch is 2.54 mm and the drill is 1.0 mm.
- Board outline is 25.4 × 34.3 mm. Pin 1 (EN) is at the footprint origin.
- A copper keep-out rule area covers the antenna end. Delete it if you don't want it.
- Pads 1–16 use the same numbering as the D1 mini symbol in the KiCad library. Pads 17–32 are the inner rows.

## Installation

1. Download this repository (**Code → Download ZIP**, or `git clone`) and extract it to a permanent folder.
2. KiCad → **Preferences → Configure Paths** → add a variable
   `LOLIN_S2_MINI_DIR` = the folder that contains `symbols/`, `footprints/` and `3dmodels/`.
3. **Preferences → Manage Symbol Libraries** → add a library with
   nickname `LOLIN_S2_Mini` and path `${LOLIN_S2_MINI_DIR}/symbols/LOLIN_S2_Mini.kicad_sym`.
4. **Preferences → Manage Footprint Libraries** → add a library with
   nickname `LOLIN_S2_Mini` and path `${LOLIN_S2_MINI_DIR}/footprints/LOLIN_S2_Mini.pretty`.

Use exactly the nickname `LOLIN_S2_Mini`, otherwise the symbol won't find its footprint.

## 3D model

The footprint uses `${LOLIN_S2_MINI_DIR}/3dmodels/LOLIN_S2_Mini.3dshapes/LOLIN_S2_Mini.step`, which is included.
It is an original model made for this library, not taken from any other model.
It was built from the board dimensions and a top-view photo of the real board.

- It includes the ESP32-S2, crystal, voltage regulator, USB-C connector, RST and 0 buttons, LED, passives, vias and antenna.
- The origin is at pin 1 (EN), so the offset is 0. The module sits flush on your PCB.
- PCB thickness is 1.0 mm, which is a nominal value, not a measured one.
- All faces are flat, so round parts such as holes and the USB shell are made of many small facets.
- `LOLIN_S2_Mini.wrl` has the same geometry, for anyone who prefers VRML.

**Pin header version.** Footprint `LOLIN_S2_Mini_PinHeaders` has the same pads and uses `LOLIN_S2_Mini_PinHeaders.step`.
In that model the module is soldered on four 1x8 male headers (2.54 mm):

- The black plastic spacer is 2.5 mm high, so the module bottom is 2.5 mm above your PCB.
- The 0.64 mm square pins stick out 6 mm below the spacer (through your PCB) and 3 mm above it (through the module, with solder joints).

The symbol uses `LOLIN_S2_Mini:LOLIN_S2_Mini` by default.
To use the pin header version, set the symbol's *Footprint* field to `LOLIN_S2_Mini:LOLIN_S2_Mini_PinHeaders`.

## Pin map

| Pad | Name | Row (top view, USB at the bottom) |
|---|---|---|
| 1 | EN | left outer / sinistra esterna |
| 2 | IO3 | left outer / sinistra esterna |
| 3 | IO5 | left outer / sinistra esterna |
| 4 | IO7 | left outer / sinistra esterna |
| 5 | IO9 | left outer / sinistra esterna |
| 6 | IO11 | left outer / sinistra esterna |
| 7 | IO12 | left outer / sinistra esterna |
| 8 | 3V3 | left outer / sinistra esterna |
| 9 | VBUS | right outer / destra esterna |
| 10 | GND | right outer / destra esterna |
| 11 | IO16 | right outer / destra esterna |
| 12 | IO18/DAC2 | right outer / destra esterna |
| 13 | IO33 | right outer / destra esterna |
| 14 | IO35 | right outer / destra esterna |
| 15 | IO37 | right outer / destra esterna |
| 16 | IO39 | right outer / destra esterna |
| 17 | IO1 | left inner / sinistra interna |
| 18 | IO2 | left inner / sinistra interna |
| 19 | IO4 | left inner / sinistra interna |
| 20 | IO6 | left inner / sinistra interna |
| 21 | IO8 | left inner / sinistra interna |
| 22 | IO10 | left inner / sinistra interna |
| 23 | IO13 | left inner / sinistra interna |
| 24 | IO14 | left inner / sinistra interna |
| 25 | IO15/LED | right inner / destra interna |
| 26 | GND | right inner / destra interna |
| 27 | IO17/DAC1 | right inner / destra interna |
| 28 | IO21 | right inner / destra interna |
| 29 | IO34 | right inner / destra interna |
| 30 | IO36 | right inner / destra interna |
| 31 | IO38 | right inner / destra interna |
| 32 | IO40 | right inner / destra interna |

Board details: https://www.wemos.cc/en/latest/s2/s2_mini.html

---

## Italiano

Libreria KiCad con simbolo, footprint e modello 3D della **LOLIN / WEMOS S2 Mini** (ESP32-S2).

**Installazione**
1. Scarica il repository (**Code → Download ZIP**) ed estrailo in una cartella che non sposterai più.
2. KiCad → **Preferenze → Configura percorsi** → aggiungi la variabile `LOLIN_S2_MINI_DIR` con il percorso di quella cartella.
3. **Preferenze → Gestisci librerie simboli** → aggiungi il nome `LOLIN_S2_Mini` con il percorso `${LOLIN_S2_MINI_DIR}/symbols/LOLIN_S2_Mini.kicad_sym`.
4. **Preferenze → Gestisci librerie footprint** → aggiungi il nome `LOLIN_S2_Mini` con il percorso `${LOLIN_S2_MINI_DIR}/footprints/LOLIN_S2_Mini.pretty`.

Il nome della libreria deve essere proprio `LOLIN_S2_Mini`, altrimenti il simbolo non trova il footprint.

**Modello 3D:** lo STEP è incluso e il footprint lo usa già, con offset 0 e il modello appoggiato sul PCB.
È un modello originale, creato da zero per questa libreria e non derivato da altri modelli.
Lo spessore del PCB (1,0 mm) è un valore nominale, non misurato.
Il file `.wrl` contiene la stessa geometria in formato VRML.

**Versione con strip maschio:** il footprint `LOLIN_S2_Mini_PinHeaders` ha gli stessi pad e mostra il modulo saldato su quattro strip maschio 1x8.
Il modulo è rialzato di 2,5 mm e i pin attraversano il tuo PCB.
Per usarlo, nel simbolo imposta il campo *Footprint* a `LOLIN_S2_Mini:LOLIN_S2_Mini_PinHeaders`.
