# Hardware Shopping List — Prototype v1

**Last updated:** 2026-12-01
**Purpose:** parts to build the first working prototype (bench test), not the final product.

Prices come from Indian seller pages found by web search on 2026-12-01. Prices and stock change, so check the live page before ordering. "Est." means an estimate, not a listing.

---

## Must buy

| # | Part | Why | Pick | Price |
|---|---|---|---|---|
| 1 | **ESP32-S3-DevKitC-1 N16R8 + OV5640 camera** (decided) | Brain + Wi-Fi + camera in one board. Replaces the ESP32-WROOM. 8 MB PSRAM holds photos. OV5640 (5 MP) for better colour. Has 2 × 22-pin headers, so there are free pins for display, scale, touch and LED. | **Pick: [Amazon.in](https://www.amazon.in/ESP32-S3-Resolution-Projects-Surveillance-Compatible/dp/B0HLP1Z85K)** — checked 2026-12-01: in stock, delivered by Amazon, 10-day returns, 4.0★ (2 ratings), sold by TECHVEDA IT CONSULTING LLP. Cheaper backup: [Electroboat](https://electroboat.in/products/details/esp32-s3-devkitc-1-n16r8-development-board-with-ov5640-5mp-camera-module-16mb-flash-8mb-psram-dual-type-c) (no reviews, small store). Headers likely unsoldered either way. | ₹1,499 (Amazon) / ₹1,079 (Electroboat) |
### Everything else: one Robocraze cart

Checked on robocraze.com on 2026-12-01. All in stock, prices include GST.

| # | Part | Why | Price |
|---|---|---|---|
| 2 | **Load cell, 3 kg** ([search "load cell"](https://robocraze.com/search?q=load+cell)) | The scale. Decided: 3 kg gives finer readings and fits a plate + meal. | ₹126 |
| 3 | **7Semi HX711 amplifier** ([page](https://robocraze.com/products/hx711-load-cell-amplifier-module-24-bit-adc-7semi)) | Reads the load cell | ₹93 |
| 4 | **TTP223B touch module** ([page](https://robocraze.com/products/ttp223b-capacitive-touch-sensor-module)) | You have one. Tare + Run need two. | ₹25 |
| 5 | **WS2812 12-LED ring** ([page](https://robocraze.com/products/ws2812-12-bit-rgb-led-round)) | Even light on the food | ₹76 |

**Robocraze cart: ₹320** (added to cart 2026-12-01)

### Not sold by electronics stores

| # | Part | Where | Price |
|---|---|---|---|
| 6 | **500 g reference weight** (stainless steel, M2 class or better) | [iScale India](https://iscaleindia.com/?p=6868) (search result, not checked) or [IndiaMART](https://m.indiamart.com/impcat/calibration-weight.html) | ~₹800 – ₹1,349 |

**Must-buy total: about ₹2,250 – ₹2,800** (board + Robocraze cart + weight)

### Stores checked and why not picked

- **Zbotic:** has the 5 kg load cell, touch module and LED ring, but every HX711 is out of stock.
- **Robu:** has the 5 kg load cell (₹199), but its search didn't show the HX711, touch module or LED ring.

---

## Already have

| Part | Use in this project |
|---|---|
| ESP32-WROOM dev board | Start building the scale + display now, while the camera board ships. Not suited as the final brain: it has no PSRAM for photos, and a camera uses up most of its pins. |
| 2" TFT display | The device display. Big enough for food name, weight and 4 macros. Replaces the 2.4" display from the first draft. |
| Touch module (1) | Tare or Run |

---

## Skip if you already have them (likely, from the previous IoT project)

| Part | Price |
|---|---|
| 5 V 2 A USB-C adapter + cable | Est. ₹300 |
| Breadboard + jumper wires | Est. ₹150 |
| Soldering kit | — |
| Multimeter | — |

---

## Build materials (frame)

| Part | Why | Price |
|---|---|---|
| Two flat plates (acrylic or MDF, about 20×20 cm) | Base and weighing platform. The load cell sits between them. | Est. ₹300 |
| Camera mast (3D printed, acrylic or wood) | Holds the camera above the plate, looking down | Est. ₹200 – ₹500 |
| M4/M5 screws + spacers | Mount the load cell | Est. ₹100 |

**Shortcut:** buy a cheap digital kitchen scale (Est. ₹300 – ₹500) and reuse its body, platform and load cell. This saves building the frame for the first prototype.

---

## Things to check before ordering

1. **Board pins:** confirm the camera board leaves enough free pins for display (about 5), HX711 (2), buttons (2) and LED ring (1).
2. **OV5640 autofocus:** one buyer reports autofocus doesn't work on some ESP32-CAM boards because of how pin 24 is wired. This was reported for the older ESP32-CAM, not the S3. Check reviews for the exact board.
3. **Camera cable length:** the mast puts the camera about 25–35 cm above the plate. The ribbon cables on these boards are short (about 7–8 cm), and I found no reliable Indian seller for a 24-pin extension cable. Easiest fix: mount the whole board at the top of the mast and run wires down to the scale.
4. **Display:** your 2" display uses the ST7789 driver (confirmed). Libraries: TFT_eSPI or LovyanGFX.

---

## Alternative board (considered, not picked)

**Seeed XIAO ESP32S3 Sense** — ₹1,850 – ₹2,250 ([ThinkRobotics](https://thinkrobotics.com/products/esp32s3-sense), [Hubtronics](https://hubtronics.in/communication-modules/wireless-modules/seeed-studio-xiao-esp32s3-sense)). Well documented and very small, but it has only the 2 MP OV2640 camera and few free pins, which is tight for display + scale + buttons + LED.
