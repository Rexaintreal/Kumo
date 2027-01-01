<h1 align="center">Kumo</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/CoverImage.png" alt="Kumo - Four-legged walking robot" width="100%">
</p>

Kumo (japanese for spider) is a four-legged walking robot based on the open-source [Sesame Robot](https://github.com/dorianborian/sesame-robot) by Dorian Todd. It adds a machine learning model and text-to-speech so it can listen talk and react plus a custom OLED face (diff from the original), new animations, Hack Club branding and a redesigned 3D-printed body!!!

> Situation rn: BOM, schematic and CAD are done and i have a print quote, firmware is next

## Schematic

Its hand wired on a protoboard so no PCB, just a schematic made in KiCad. PDF is [here](schematics/kumo.pdf)

![Kumo schematic](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema12.png)

Servos use the same ESP32-S2 Mini pins as the Sesame firmware (1 2 4 6 8 10 13 14) and the OLED is on SDA 33 and SCL 35. The battery connector pinout is a guess for now, ill check it with a multimeter when the battery arrives

## BOM

Its in [BOM.csv](BOM.csv), about $48.31 including the 3D prints and delivery. No mic or speaker in v1 so ML and TTS come later

## Journal

Im logging my progress in [JOURNAL.md](JOURNAL.md)

## Credits
- [Sesame Robot](https://github.com/dorianborian/sesame-robot) by Dorian Todd (Apache-2.0), which Kumo is based on

## License
Apache License 2.0, see [LICENSE](LICENSE)