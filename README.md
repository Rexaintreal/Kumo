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

## CAD

![Top cover with the Hack Club h](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad11.png)

Onshape Link: [Link](https://cad.onshape.com/documents/03e0cf6fa3374486ba44bfe0/w/4a8a067075a220b49f64a1fc/e/0f3fcc8fa54b7c56f5f17413?renderMode=0&uiState=6b37904edbfb342b86d87f26)

## Journal

Im logging my progress in [JOURNAL.md](JOURNAL.md)

## Credits
- [Sesame Robot](https://github.com/dorianborian/sesame-robot) by Dorian Todd (Apache-2.0), which Kumo is based on

## License
Apache License 2.0, see [LICENSE](LICENSE)

## BOM

Total: **$51.04 (₹4,776.02)** including 3D prints, known shipping and taxes. Sharvi Electronics shipping is still TBD.

No mic or speaker in V1, so ML and TTS will come later.

| Item | Qty | Unit (₹) | Total (₹) | Link |
|---|---:|---:|---:|---|
| MG90S Servo 180 Degree | 8 | 260.00 | 2,080.00 | [Robu](http://robu.in/product/mg90s-9g-servo-metal-gear/) |
| Lolin S2 Mini | 1 | 306.80 | 306.80 | [Robosap](https://robosap.in/product/esp32-s2-mini-v1-0-0-module-development-board-with-psram/) |
| 0.96" SSD1306 OLED | 1 | 239.00 | 239.00 | [Robu](https://robu.in/product/0-96-inch-ssd1306-white-oled-display-module/) |
| Buck Converter LM2596 (adjustable, 3A) | 1 | 53.00 | 53.00 | [Quartz Components](https://quartzcomponents.com/products/lm2596-buck-converter-power-supply-module) |
| KCD1 Rocker Switch | 10 | 3.30 | 33.00 | [Flyrobo](https://www.flyrobo.in/kcd1-101-2pin-boat-rocker-switch) |
| 22AWG Silicone Wire - Black | 5 | 30.00 | 150.00 | [Robu](https://robu.in/product/high-quality-ultra-flexible-22awg-silicone-wire-1000m-black/) |
| 30AWG Silicone Wire - Black | 5 | 10.00 | 50.00 | [Robu](https://robu.in/product/high-quality-ultra-flexible-30awg-silicone-wire-1000-m-black/) |
| Heat Shrink Assortment | 3 | 11.00 | 33.00 | [Robu](https://robu.in/product/heat-shrink-sleeve-2-5mm-black-industrial-grade-woer-hst/) |
| Nylon Cable Zip Ties 100mm (pack of 100) | 1 | 31.00 | 31.00 | [Robu](https://robu.in/product/nylon-cable-zip-ties-100mm-100pcs-bag-1-bag/) |
| Protoboard 5x7cm | 3 | 25.00 | 75.00 | [Robu](https://robu.in/product/5-x-7-cm-universal-pcb-prototype-board-single-sided-2-54mm-hole-pitch/) |
| Male Pin Header Strip | 3 | 44.87 | 134.61 | [Sharvi Electronics](https://sharvielectronics.com/product/40x1-pin-male-pin-header-single-row-straight-round-pin-2-54mm-pitch/) |
| 26AWG Silicone Wire - Red | 6 | 20.00 | 120.00 | [Robu](https://robu.in/product/high-quality-ultra-flexible-26awg-silicone-wire-1000m-red/) |
| 26AWG Silicone Wire - Black | 1 | 20.00 | 20.00 | [Robu](https://robu.in/product/high-quality-ultra-flexible-26awg-silicone-wire-1000m-black/) |
| 2x8 16-pin Male Double Row Header (Sharvi) | 5 | 8.15 | 40.75 | [Sharvi Electronics](https://sharvielectronics.com/product/2x8-16pin-male-double-row-straight-berg-strip-connector-11mm-height-2-54mm-pitch/) |
| 7.4V 1000mAh 2S 14500 Li-ion Battery Pack (Lipix, USB charging cable included) | 1 | 599.00 | 599.00 | [Amazon](https://www.amazon.in/1000mAh-Rechargeable-Battery-Charging-Connector/dp/B0HGDLCNTK) |
| JST SM 4-pin Connector with 15cm Wire (match gender to battery plug) | 1 | 19.00 | 19.00 | [Robu](https://robu.in/product/sm254mm-4pin-single-head-female-plug-connectorwire-1007-22awg-15cm/) |
| M2 x 5 mm Screws (SS304 Phillips pan head) | 40 | 2.00 | 80.00 | [OnlyScrews](https://onlyscrews.in/products/m2-x-6mm-phillips-pan-head-ss-304-screw) |
| M2.5 x 5 mm Machine Screws (black oxide) | 10 | 4.40 | 44.00 | [OnlyScrews](https://onlyscrews.in/products/m2-5-x-5mm-phillips-round-head-laptop-screw) |
| 3D Printed Parts (set) | 1 | 232.23 | 232.23 | [Kura Prints](https://kuraprints.xyz/print) |
| Shipping - Robu | | | 0.00 | |
| Shipping - OnlyScrews | | | 60.00 | |
| Shipping - Flyrobo | | | 59.00 | |
| Shipping - Quartz Components | | | 50.00 | |
| Shipping - Robosap | | | 100.00 | |
| Shipping - Kura Prints | | | 94.21 | |
| Shipping - Sharvi Electronics | | | TBD | |
| Shipping - Amazon | | | 0.00 | |
| Tax - OnlyScrews | | | 22.32 | |
| Tax - Sharvi Electronics | | | 31.56 | |
| Tax - Quartz Components | | | 18.54 | |
| **Grand Total ($51.04)** | | | **4,776.02** | |

### Grand Total

**₹4,776.02 ($51.04)**

*Note: Sharvi Electronics shipping is not included yet. Robu shipping is listed as free above ₹499, subject to checkout confirmation.*