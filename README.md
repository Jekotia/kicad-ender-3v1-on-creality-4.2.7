# Overview

The intention of this project is to offer a flexible, graphical way of inspecting the connections between a Creality 4.2.7 Mainboard and the components used with an Ender-3. Kicad was chosen for this project, as it is readily available (FOSS) and, for the purposes of this project, relatively beginner friendly & easy to learn. That being said, this project was not designed with best-practices in mind, as it is using Kicad in a manner for which it was not intended to be used. This should not be used for any PCB projects.

* The schematic view shows all of the connections for a standard Ender-3v1 running on the Creality 4.2.7 mainboard.
* This view includes microcontroller pin names assigned in place of pin numbers on the symbol for the mainboard, and what I hope to be descriptive-enough pin names to understand what the pin in question is.
* If two components are wired to the same pin, that does NOT mean that they can be used together. Unless both components need to receive identical signals (e.g. dual-stepper Z), shared pins should be considered somewhere where a choice must be made

* The PCB view shows the Creality mainboard from above, as well as the components of the printer from a perspective where the pin orientation should be easily discernable for that component.

Contributions are welcome!

# Usage

## kicad version 10+
This was made using kicad's 10.0 release. I haven't followed its development history, so I don't know if this project will break in older versions.

1. Download the repository zip or `git clone https://github.com/jekotia/kicad-ender-3v1-on-creality-4.2.7.git`.
2. Open `ender-3v1-on-creality-4.2.7.kicad_pro` with kicad.
3. Open the Schematic and/or PCB Editor(s) from kicad's project window.

   * In the schematic editor, you can basically ignore everything in the UI except for the Schematic Hierarchy on the left side of the window, and the Highlight Nets button ![kicad's Highlight Net button](https://github.com/user-attachments/assets/7459580a-9215-498a-96ff-9cbf21812399). You can also use the backtick (`) key to highlight the connections for the pin or wire **currently under the cursor** in both Schematic & PCB editors. Esc will clear a highlight.
   * The PCB editor does not have a Highlight button, however, anything selected in it will be highlighted in the Schematic view and vice-versa. Use this to see what connects where, plan wiring changes, etc.

[![mainboard net highlight](https://github.com/user-attachments/assets/e4ab92cd-fe4c-4620-aa42-cf465caab2af)](https://github.com/user-attachments/assets/f9a920a6-f763-4a9c-bd8c-fbc6b08c5714)
[![connected component net highlight](https://github.com/user-attachments/assets/b9f45cd6-51cd-48c1-b1cf-87bd7e3c397c)](https://github.com/user-attachments/assets/fb14cc17-f017-48fd-807f-55d1e271c6f5)
[![pcb pin & connection highlight](https://github.com/user-attachments/assets/55c33b8e-bfb6-4f3b-b639-0627843bcad1)](https://github.com/user-attachments/assets/5b9f154d-bb4a-4007-9f8e-747f162dfa18)

## KiCad-Online
[KiCad-Online](https://github.com/wayri/KiCad-Online) is a browser extension that allows you to easily view kicad projects in public repositories.

## kicanvas
[kicanvas](https://kicanvas.org) is, as of writing, in an alpha stage of development. While it currently lacks features that I would consider to be critical for it to be used as a viewer for this project, I'm including it here because it may still be beneficial for some. [Here](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FJekotia%2Fkicad-ender-3v1-on-creality-4.2.7)'s a link that goes directly to this project, loaded into kicanvas.

# Caveats

* Pin PA1 had to be named _PA1, due to the existence of PA01. When saving the PCB file, kicad would strip the leading zero in the second half of pin name PA01, which would result in two PA1 pins on the same footprint, which would result in a conflict and one of them being removed.
* This is not sound from an electrical engineering standpoint. Everything about how I went about this was done with the intention of it 

# AI Usage

AI was used to assist in research and finding information, but the sources it provided are what was used in all instances. AI had no involvement with ***any*** other aspect of the project.
