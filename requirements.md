# Food Macro Tracking System — Requirements

**Status:** MVP requirements, draft
**Last updated:** 2026-12-24

This is a living document. Update it whenever a decision changes, and add a line to the Decision log.

---

## What it is

A kitchen scale with a built-in camera. You put food on it, it recognizes the food, weighs it, and logs its macros. No separate weighing, no searching the web.

**Who it's for:** a product to sell.

---

## MVP requirements

### Device

1. Weighs food to the gram
2. Lets you zero out the container (tare)
3. Recognizes the food on the scale when the user starts it (not automatically)
4. Shows the food name, weight, calories, protein, carbs and fat
5. Logs the item automatically after recognition
6. Logs food it can't recognize as "Unknown", with its weight, so the user can name it later on the website
7. Still works as a plain scale (weight only) when there's no Wi-Fi

### Setup

8. First-time setup starts by scanning a QR code on the device
9. Connects the device to home Wi-Fi
10. Asks for the user's email during setup
11. Asks for daily targets during setup (optional)
19. Only real Superplate units can use the server. Each unit proves it is genuine when it registers, then gets its own device token that it sends with every request. The user can remove a device on the website, which cancels its token. *(Added 2026-12-05. Numbered 19 because requirement numbers never change once used.)*

### Website (phone browser)

12. Shows today's log
13. Lets the user edit or delete any logged item
14. Lets the user change the food when it was detected wrongly, or name an "Unknown" item
15. Lets the user change daily targets and email at any time

### Daily report

16. Sends one email per day: everything eaten and the totals
17. Compares the totals to the targets (only if targets are set)
18. The email includes a link to the website

---

## Quality requirements

How well the device must do the things above. Design and architecture must meet these; testing measures them.

| # | Area | Requirement |
|---|---|---|
| Q1 | Recognition accuracy | Top guess is correct at least 9 times out of 10. Aim: 10 out of 10. Measured on a test set of common Indian and general foods. |
| Q2 | Speed | From pressing Run to seeing macros on screen: 4 seconds or less. Aim: faster. (Qalzy claims under 4 seconds; its user reviews report 3–10 seconds, tested mostly on Western foods.) |
| Q3 | Weighing accuracy | Within ±1 g, up to 3 kg |
| Q4 | Food coverage | General foods and Indian foods. First customers are in India. |
| Q5 | Failures | The device always tells the user clearly when it can't connect, can't recognize the food, or the weight is over the limit. Exact behaviour is decided in design. |
| Q6 | Photos | Deleted after recognition. Only the food details are kept. |

### Idea for later: use customer photos to improve recognition

Real customer photos are the best training data, especially the ones the user corrected on the website (wrong guess + the right answer). Possible approach: keep photos only from customers who opt in, and keep the rest deleted per Q6. Needs clear consent under India's data protection law (DPDP Act 2023) before it's built. Not in the MVP.

---

## Not in the MVP

- Totals or history on the device
- Food photos in the log (Qalzy shows them; ours keeps only the details)
- A phone app
- Mixed plates (several foods at once)
- Raw vs cooked detection
- Hidden fats (oil, ghee)
- Recipes and batch cooking
- Leftovers (weighing what wasn't eaten)
- Barcode or label scanning
- Offline recognition (on the device)
- Storing scans on the device to send later
- Bluetooth, battery power and sounds on the device
- Over-the-air firmware updates (may come later)

---

## Hardware notes (early draft, not final)

Carried over from the first notes. Hardware is decided after the features above.

- Scale: load cell, 1 g resolution, 3 kg capacity (decided in [`hardware-shopping-list.md`](hardware-shopping-list.md); matches Q3)
- Tare button: resets for the container weight
- Run button: starts recognition (see requirement 3)
- Camera
- Display
- API for food recognition and macro lookup
- Database

---

## Decision log

| Date | Decision | Why |
|---|---|---|
| 2026-11-30 | Product to sell, not a personal tool | — |
| 2026-11-30 | Cloud recognition for the MVP | On-device needs a custom-trained model and a more expensive chip. Revisit later. |
| 2026-11-30 | No phone app in the MVP. Editing happens on a website. | Keeps the MVP small. Qalzy, Ultrean and COSORI all correct detections afterwards on the phone, not on the device. |
| 2026-11-30 | No touchscreen. The device does not take corrections. | Corrections happen on the website, so the device doesn't need a rich input method. |
| 2026-11-30 | The device shows only the current item, not totals | Totals are on the website and in the email. This avoids showing wrong totals before edits are made. |
| 2026-11-30 | QR code only for first setup | Keeps the screen clean |
| 2026-11-30 | Features first, hardware decided afterwards | Don't cut features to fit a button count |
| 2026-11-30 | Daily targets are optional. Email is required. | Some users want only a measuring device. The daily report is sent either way. |
| 2026-11-30 | The user starts recognition, not the device | Lets the user arrange the food on the platform first, or quickly add another unit of the same food. |
| 2026-12-02 | Recognition: at least 9/10 correct, aim 10/10 | Accuracy is the reason this device exists |
| 2026-12-02 | Speed: 4 seconds or less from Run to macros | Matches Qalzy's claimed speed |
| 2026-12-02 | Food coverage: general + Indian foods | First customers are in India |
| 2026-12-02 | Photos deleted after recognition | Saves server storage; only details are needed |
| 2026-12-02 | No Wi-Fi: works as a plain scale | Weighing doesn't need the internet; only macro tracking does |
| 2026-12-02 | Unrecognized food is logged as "Unknown" with its weight | Nothing eaten is lost; the user names it on the website |
| 2026-12-04 | Recognition model: Gemini 3.5 Flash-Lite (main), Claude Haiku 5.5 (backup) | Spike round 1: Flash-Lite 94% correct at 1.37 s typical; Haiku 88% at 1.20 s. See `recognition-research.md`. Round 2 on device photos still to confirm. |
| 2026-12-05 | Server runs on our own VPS (India region) | Team choice over Google Cloud Run. We own HTTPS, backups and updates. |
| 2026-12-05 | Database: MongoDB (self-hosted on the VPS) | Same speed as Postgres at our size; the team already runs and backs it up. Schemas + indexes enforced. No later migration planned. |
| 2026-12-05 | Backend in TypeScript (Node.js) | Team knows it from previous IoT project; one language for website and server. Python only for offline data scripts. |
| 2026-12-05 | Website login without a password: 6-digit code by email (no magic link) | Email is already collected at setup. A code works inside the installed iOS PWA and on any device, can't be used up by email scanners, and keeps one login path. |
| 2026-12-05 | Food table is a file in the server code (`foods.csv`), loaded into memory | Reviewed and versioned in git; log entries keep their own copy of macros |
| 2026-12-05 | Only real units can use the server (req 19): a factory secret flashed into each unit, exchanged for a device token at setup | Stops anyone from calling the API and spending AI credits |
| 2026-12-05 | The website is a PWA (installable to the home screen) | Feels like an app with no app store and no separate phone app |
| 2026-12-07 | Separate repos: `superplate-docs`, `superplate-cloud`, `superplate-firmware`, cloned side by side | Matches the setup of the previous IoT project; firmware and cloud release on their own schedules. Code repos import the docs by relative path. |
| 2026-12-07 | The device sends the photo as a multipart upload (raw JPEG), never base64 (design D9) | ~33% smaller upload and less memory work on the ESP32. Applies to prototypes too. |
| 2026-12-07 | The API contract is `openapi.yaml` in `superplate-docs`, written route by route before the code (design D10) | Firmware and cloud build against the same file. |
| 2026-12-09 | Gemini gets 5 s before it counts as failed (was 2.5 s; design failure rule 1) | 2.5 s failed too many dev-page tests. Accuracy matters more than speed: a slow right answer beats a fast "Unknown". The failure case can now take ~10 s, past Q2. |
| 2026-12-10 | Food table sources: INDB (Indian dishes) + USDA FNDDS (everything else, as eaten). USDA SR Legacy dropped for now. | People weigh food as eaten, mostly cooked; FNDDS covers that and is actively updated. SR Legacy only adds uncooked cooking ingredients (raw rice, atta, raw dal), which belong to recipes and batch cooking, outside the MVP. If needed later, add USDA Foundation Foods. |
| 2026-12-10 | "Food rounding": a general dish name maps to one default row (its most common version) | Keeps the first full list simple. Splitting dishes into variants (chicken / veg biryani) comes later, to improve accuracy. |
| 2026-12-12 | No food table: the AI names the food freely and estimates its macros per 100 g; the server multiplies by the weight. Replaces the `foods.csv` decisions of 2026-12-05 and 2026-12-10. Claude Haiku stays the backup with the same prompt (its macros to be tested later). | Gemini-only experiment: more specific foods, kcal within ±7% of USDA values on 15 Nutrition5k plates, same speed and cost, and no list to maintain. Accepted limits: hidden cooking fat, small drift between scans, occasional confident wrong answers. |
| 2026-12-14 | Data design started early with one collection, `log_entries` (design D11, D12): one document per scan with the current values, the per-100 g values and the AI's original answer; the day is a local `YYYY-MM-DD` date (Asia/Kolkata for now) | Saving a scan is the next step of the happy path. Per-100 g values let a weight edit recompute the macros after the photo is gone; the untouched AI answer measures real-world accuracy (Q1). |
| 2026-12-14 | API field names are camelCase (the request field `weight_g` becomes `weightG`); error codes stay snake_case values. `POST /v1/scans` answers `201` with a flat body: status, food name, weight and macros (design D13). | One naming style across API, code and database, chosen before any firmware sends requests. The body holds exactly what the device shows (req 4); a `2xx` always means the scan was saved. |
| 2026-12-15 | Device scope for the MVP, and its build order: core first (weigh, Run button, photo, send, read the response, show), then tare, failure messages and the plain scale, then QR setup (design D14) | A clear boundary stops new ideas from growing the MVP. The core is the reason the device exists; setup only matters once it works. |
| 2026-12-16 | Tare moves into phase 1, the core. Phase 1 has five screens: Idle, Weighing, Tare done, Recognizing, Result. The result stays until new food is placed (design D14, D15) | Without tare, the plate's weight counts as food. A timer could clear the result before the user has read it. |
| 2026-12-23 | The camera moves to its own board: an ESP32-CAM (OV3660), wired to the ESP32-S3, with its Wi-Fi and Bluetooth off (design D16) | The camera sits above the plate, but the first camera's ribbon is too short to reach there from the main board. |
| 2026-12-23 | Five failure screens for the MVP: no food on the scale, too heavy, no Wi-Fi, something went wrong, unknown food. A Wi-Fi icon is always visible (design D17) | Covers the failures in Q5 without designing every edge case. Wi-Fi can drop at any time, so it must not block weighing. |
| 2026-12-24 | Firmware: PlatformIO with Arduino, one folder per part, one state machine from the start, a test for every part. Work goes in small changes, each fully reviewed before commit (design D18) | Lessons from the previous IoT project: its planned state machine was never built, because the project grew too fast to review every change. Pins were set in several files, and there were no tests. |
