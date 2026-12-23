# Superplate.io — Design

**Status:** step 1 of 5 (architecture) done. Step 2 (device) started: scope, phase 1 screens and hardware tests. Steps 3 (data) and 4 (API) started early, one piece at a time, for `POST /v1/scans`.
**Last updated:** 2026-12-23
**Inputs:** [`requirements.md`](requirements.md) (features 1–19, quality Q1–Q6), [`recognition-research.md`](recognition-research.md) (spike results), [`hardware-shopping-list.md`](hardware-shopping-list.md)

Design phase steps:
1. **Architecture** ✅ done
2. Device design (scope, screens, errors, parts and wiring): scope and phase 1 screens done, hardware tests in progress, see section 2 below
3. Data design (MongoDB collections): started early, see section 3 below
4. API design (OpenAPI spec): started early, see section 4 below
5. Website and email screens

---

## 1. Architecture

### The parts and how they connect

```
 ┌──────────── DEVICE (ESP32-S3) ─────────────┐
 │ Load cell + HX711 → weight                 │
 │ ESP32-CAM (wired) → photo (JPEG, 800×600)  │
 │ 2" display, Tare + Run touch buttons       │
 │ LED ring (even light)                      │
 └───────────────┬────────────────────────────┘
                 │ HTTPS over home Wi-Fi
                 │ (photo + weight + device token)
                 ▼
 ┌──────── OUR SERVER (VPS, TypeScript) ──────┐       ┌─────────────────────────┐
 │ 1. Check device token                      │──────►│ Gemini 3.5 Flash-Lite   │ main
 │ 2. Ask AI: name the food and give its      │       │ Claude Haiku 5.5        │ backup
 │    macros per 100 g (no food table)        │◄──────└─────────────────────────┘
 │ 3. Macros × weight, save log entry         │
 │ 4. Forget the photo (never saved)          │
 │                                            │
 │ Also runs: website API, daily email job    │──────► email provider
 └───────┬────────────────────────▲───────────┘
         │                        │ HTTPS
         ▼                        │
 ┌──────────────────┐    ┌────────┴─────────────────┐
 │ DATABASE         │    │ WEBSITE (PWA, phone)     │
 │ users, devices,  │    │ today's log, edit,       │
 │ log, targets,    │    │ fix food, targets, email │
 │ login codes      │    └──────────────────────────┘
 └──────────────────┘
```

| Part | Job | Requirements it covers |
|---|---|---|
| Device | Weigh, tare, take the photo on Run, show the result, work as a plain scale offline | 1–7 |
| Server | Check the device, have the AI name the food and estimate its macros, log, delete the photo | 3–6, 19, Q1, Q2, Q4, Q6 |
| Website (PWA) | Setup page, today's log, edit and fix, targets and email | 8–15 |
| Daily email job | One email per user per day. Runs on the same server. | 16–18 |

### One Run press, step by step (example: 180 g of dal)

| # | Where | What | Time budget |
|---|---|---|---|
| 1 | Device | User presses Run. Device reads 180 g, takes a 800×600 JPEG (~60–100 KB). | ~0.3 s (estimate) |
| 2 | Device → server | Sends photo + 180 g + device token over HTTPS. | ~0.5–1 s (estimate, VPS in India) |
| 3 | Server → Gemini | Asks for the food name and its macros per 100 g. Gets `"dal", 110 kcal, P 6, C 18, F 2.5`. | ~1.4 s typical, ~3.9 s slowest (Gemini-only tests) |
| 4 | Server | Multiplies by 1.8, saves the log entry, drops the photo. | < 0.2 s (estimate) |
| 5 | Server → device | Returns food, weight, kcal, protein, carbs, fat. Device shows it. | ~0.2 s (estimate) |
| | | **Total** | **~2.6 s typical, under the 4 s target (Q2)** |

Hops most likely to break: **#2** (slow home Wi-Fi), **#3** (AI slow or down), **#1** (photo too dark or blurry).

### Failure rules (detail in step 2)

1. **Gemini fails or takes over 5 s** → ask Claude Haiku once, with the same prompt (name + macros per 100 g). This case can reach ~10 s (5 s + Haiku), well past the 4 s target (Q2). Accepted for now: accuracy matters more than speed (decision 2026-12-09). Was 2.5 s, which failed too many dev-page tests. Haiku's macro estimates are not tested yet (to do).
2. **Both fail, or the AI says "unknown"** → log "Unknown" with the weight (req 6). The user names it on the website.
3. **No Wi-Fi** → plain scale; Run shows "No Wi-Fi" (req 7, Q5).
4. **Photos** are kept in memory only and never written to disk or storage (Q6).

### Setup (detail in step 2)

1. Device shows a QR code (req 8).
2. Phone scans it, joins the device's own Wi-Fi hotspot and opens a setup page.
3. User picks home Wi-Fi, enters email and optional targets (req 9–11).
4. Device joins home Wi-Fi, registers with the server and gets its device token (req 19, next section).

---

### Device identity: who may call the server (req 19)

Without this, anyone who finds the API address could send photos and spend our AI credits. Each unit carries two secrets with different jobs:

| | Factory secret | Device token |
|---|---|---|
| Created | When we flash each unit, before boxing | At setup, after unboxing |
| Proves | "This is a real unit we made" | "This unit belongs to this user" |
| Used | Once, to register | On every Run press |
| Server keeps | A hash only | A hash only |

1. **Flashing:** each unit gets a serial (e.g. `SP-000123`) and a random factory secret. The server stores the serial and a hash of the secret.
2. **Registration:** the device sends serial + factory secret + the user's email. The server checks them, creates a device token and links the device to the user.
3. **Every Run press:** the device sends `Authorization: Bearer <device token>`.
4. **Removing a device** on the website cancels its token. A factory reset means a new setup and a new token.
5. **Limits:** a rate limit per device caps the damage from one stolen or cloned unit, and that serial can be blocked.

Hashes only: if the database leaks, the stored values can't be used as working tokens. Protecting the secret on the chip (ESP32-S3 flash encryption) is decided in step 2.

---

### Food names and macros: from the AI, no food table (decision 2026-12-12)

The AI names the food freely and gives its macros **per 100 g, as eaten**. The server multiplies by the weight from the scale. There is no food list, menu or lookup table. The AI never sees or guesses the weight.

- **Answer shape** (forced by a JSON schema): `{ food, kcal, protein_g, carbs_g, fat_g }`. If the photo shows no food or the AI can't tell, it answers `"unknown"` with null numbers (failure rule 2).
- **Prompt:** "name the food, give its nutrition per 100 g as shown (cooked, as eaten)", plus one line asking it to include the cooking oil or fat a fried, roasted, grilled or sautéed food typically absorbs. That line lowered the error from ±9% to ±7% in testing.
- **Log entries** copy the name and the computed macros, as before. A later correction never changes past logs.

**Why** (tests in `recognition-research.md`, "Gemini-only experiment"):
1. **More specific foods:** "cauliflower crust pizza" instead of a generic "pizza" whose carbs were 3× too high for that plate.
2. **Accurate on common foods:** against 15 Nutrition5k plates (USDA values), the kcal error averaged **±7%**, 13 of 15 within ±20%.
3. **No list to maintain:** no matching, no picks, no substitutes, no weekly additions.
4. Same speed (~1.4 s) and cost (~$0.0005 per scan) as the table method.

**Known limits, accepted for the MVP:**
- **Hidden cooking fat:** it guesses the lean version when the oil isn't visible (hash browns −36%, chicken −27%). A photo can't show it; a food table has the same problem.
- **Drift:** the same photo can give slightly different numbers. kcal ±3% on average, up to ±16% on fried foods; the protein/carbs/fat split moves more than kcal.
- **Confidently wrong:** a wrong name can be anything, with numbers to match (a corrupted photo became "pasta", then "cheesy maggi"). Failure rule 2 only catches "unknown".
- **Name wording varies** ("roti" / "chapati"). Matters later for history and favourites; not for the MVP.
- **Untested:** Indian dishes against a sourced truth, real home cooking, and Haiku's macros as the backup.
- Branded packaged foods and uncooked cooking ingredients stay outside the MVP.

**Replaced:** the `foods.csv` food table (INDB + USDA FNDDS, 121 foods, "food rounding") and its build script. They are removed from the server code and stay in git history.

**Real-world accuracy (Q1):** every "AI said X, user changed it to Y" on the website is recorded. That gives the real accuracy number, for names and for macros.

---

### Website as a PWA

- The website plus a web manifest and a service worker can be installed to the home screen. It gets its own icon, opens full screen and needs no app store. "No phone app" still holds.
- Offline, it shows the app shell and the last loaded log. Edits need internet.
- **iOS catch:** an installed PWA keeps its login separate from Safari. A link tapped in Mail would open Safari, not the installed app. That's why D3 uses a code instead of a link.

---

## Decisions for step 1

| # | Decision | Status | Final |
|---|---|---|---|
| D1 | Where the server runs | **Decided** | A VPS we set up, in an India region. We own HTTPS (Let's Encrypt), database backups, OS updates, restart on crash and monitoring. The daily email job runs on the same VPS. |
| D2 | Database | **Decided** | MongoDB, self-hosted on the VPS. Speed is the same as Postgres for our load (~1–5 ms per write vs ~1,400 ms for the AI), and the team already runs it. Rules: a Mongoose schema for every collection; index the log on `userId` + `date`; one document per log entry (no ever-growing arrays). No plan to migrate later. |
| D3 | Website login | **Decided** | No password, no magic link: a 6-digit code by email. Works in the iOS PWA, on any device, and email scanners can't use it up. Code valid 10 min, single use, locks after 5 wrong tries; "send code" is rate limited; the code is in the email subject. Login lasts ~90 days. |
| D4 | Backend language | **Decided** | TypeScript (Node.js), the same as Mausam Robu. Python only for one-off offline data scripts. |
| D5 | Photo storage | **Decided** | None. The photo is deleted after recognition (Q6). |
| D6 | Food table | **Replaced** (2026-12-12) | No food table: the AI names the food and estimates its macros per 100 g (see "Food names and macros"). Was `foods.csv` in the server code. Log entries copy the food name and macros. |
| D7 | Device auth | **Decided** | Factory secret + device token, as described above. |
| D8 | Website type | **Decided** | PWA |

---

## 2. Device (started: scope and phase 1 screens)

What the device does and does not do in the MVP, and what the user sees. Errors, parts and wiring come next, inside this boundary.

### The device SHOULD

Built in this order. Each phase works before the next one starts.

**Phase 1: the core**
1. Measure the weight of the food (req 1).
2. Tare: zero out the plate or container (req 2).
3. Start recognition only when the user presses the Run button (req 3).
4. Take a photo of the food.
5. Send the photo and the weight to the server.
6. Read the server's response.
7. Show the result on the display: food name, weight, kcal, protein, carbs, fat (req 4).

**Phase 2: makes the core usable**

8. Say clearly when something fails: no Wi-Fi, food not recognized, over the weight limit (Q5).
9. Keep working as a plain scale without Wi-Fi (req 7).

**Phase 3: first-time setup, after 1–9 work**

10. QR code setup: Wi-Fi, email, targets, registration (req 8–11, 19). Until then, the Wi-Fi details and the test token are preloaded on the device and never go into git.

### The device SHOULD NOT (MVP)

1. **Think:** it never recognizes food or calculates macros. The server does both.
2. **Remember:** no history, daily totals, saved photos, or storing scans to send later.
3. **Edit:** no corrections, typing or touchscreen. Fixes happen on the website.
4. **Handle complex food cases:** no mixed plates, barcodes, recipes, leftovers, or raw vs cooked.
5. **Have extras:** no phone app, Bluetooth, battery or sounds. Over-the-air updates may come later.

**Rule for new ideas:** if items 1–9 work without it, it goes under "Not in the MVP" in [`requirements.md`](requirements.md) and is not built now.

### Screens: phase 1

The sketches show what is on each screen, not the final layout, fonts or colours.

```
0 Idle ──food placed──► 1 Weighing ──Run──► 2 Recognizing ──answer──► 3 Result
  ▲                       │     ▲                                        │
  │                     Tare    └───────────new food placed──────────────┘
  │                       ▼
  └────about 1 s──── 1a Tare done
```

**0. Idle:** nothing on the scale.

```
┌────────────────────────────┐
│                            │
│            0 g             │
│                            │
│           Ready            │
│                            │
└────────────────────────────┘
```

**1. Weighing:** something is on the scale. The weight updates live.

```
┌────────────────────────────┐
│                            │
│           180 g            │
│                            │
│     Press Run to scan      │
│ Press Tare to reset weight │
└────────────────────────────┘
```

**1a. Tare done:** Tare was pressed. Shows for about 1 second, then Idle.

```
┌────────────────────────────┐
│                            │
│            0 g             │
│                            │
│     Weight reset done      │
│                            │
└────────────────────────────┘
```

**2. Recognizing:** Run was pressed. The device waits for the weight to settle, locks it, takes the photo and sends both. More Run presses are ignored.

```
┌────────────────────────────┐
│                            │
│           180 g            │
│                            │
│       Recognizing...       │
│                            │
└────────────────────────────┘
```

**3. Result:** what the server answered. A long food name can use two lines. It stays until new food is placed, never on a timer, so the user can lift the plate and still read it.

```
┌────────────────────────────┐
│  Dal                180 g  │
│                            │
│          189 kcal          │
│                            │
│  Protein   Carbs     Fat   │
│  10.8 g    26.1 g    5.4 g │
└────────────────────────────┘
```

**Left for phase 2:** a `Starting...` screen at power-on while Wi-Fi connects, and the failure screens.

**Decide later:** several foods on the scale at once, such as a second food placed on top of the first. Phase 1 is tested with one food at a time.

### Hardware tests (before the firmware)

Each part is checked with a small throwaway script (`superplate-firmware/spike/`) before the real firmware is written. The final pin map goes here after the last test.

| # | Test | Status |
|---|---|---|
| 1 | Board + camera | ✅ Passed 2026-12-17 |
| 2 | Light ring + camera | ✅ Ring passed 2026-12-18. Photos with the ring move to camera tuning. |
| 3 | Touch buttons (Run, Tare) | ✅ Passed 2026-12-18: one line per touch, none while idle |
| 4 | Scale (HX711 + load cell) | ⏸ Partly passed 2026-12-21: reads and holds steady. Accuracy check parked until the load cell is screwed down. |
| 5 | Camera tuning: light, focus, exposure, colour, orientation | ⏸ Paused 2026-12-23 until the new camera arrives. The first camera got 2 of 3 foods right. |
| 6 | Everything together | To do |

**Notes (from 2026-12-17)**
- **Board:** 8 MB PSRAM, OV5640 camera and Wi-Fi (−52 dBm) all work. The board underlines its 14 camera pins, which leaves exactly 10 free pins for the display, scale, buttons and ring.
- **Photos are not good enough yet:** dark, soft, green and pink edges, mirrored. A phone photo of the same food got a better answer from the AI. Recognition accuracy (Q1) depends on this, so the camera gets its own tuning step (test 5). The AI tests on device photos (decision log 2026-12-04, round 2) wait for it.
- **Light ring:** on the board's 5V pin, driven by GPIO 40's 3.3 V signal, it is bright and steady with no flicker (2026-12-18), so no level shifter is needed. A first try on 3.3 V at low brightness removed the green edges but barely brightened the photo. Photos with the ring need the camera held above the plate, so they wait for camera tuning.
- **Buttons:** the Tare module (HTTM) switches on/off with each touch instead of only while touched. The code counts every change as a press, so the part stays.
- **Scale (2026-12-21):** the HX711 runs on 3.3 V (VIN and VIO). With DATA and SCK swapped it read a constant −1; wired right, a 9 g object read 9.5–9.9 g, varying about 0.5 g within a second. The load cell was only held on a desk edge under books (no screws or plates yet). Still to do once it is mounted: calibrate with about 500 g (9 g is too light: a small error grows with every gram), compare 100 g and 1 kg with the kitchen scale, and check it returns to 0 g.
- **Camera tuning (2026-12-21):** board only, held by hand at about 30 cm, with a settings page (`test5_camera_tuning.cpp`).
  - **Grain comes from too little light.** The exposure was already at its limit (about 980 at this frame rate), so in a normal room the camera raised the gain to about x7, and gain is what adds grain. With good room light (window and tube light) and low gain, the photo was the cleanest so far.
  - **Camera driver bug:** `set_gainceiling()` in the esp32-camera driver writes its menu number (0–6) straight into the OV5640's gain-limit register (0x3A18/0x3A19, in 1/16 steps), which caps the gain near x0.4. Every photo taken after the first settings change had that cap, so the gain-limit comparisons up to now are not valid. The tuning page now writes the register directly. The firmware must not call `set_gainceiling()` on this camera.
  - **Light ring works:** in a dark room with the same camera settings, a packet at 15–20 cm was invisible with the ring off and readable at brightness 120. Light weakens quickly with distance, so it helps less at 30 cm.
  - **Orientation:** still mirrored on 2026-12-22 (packet text reads backwards). The final setting depends on how the camera is mounted.
  - **A pink haze stays on the same edge of the frame** however the camera is turned, so it comes from the camera module (cause not known yet), not the room.
- **AI check, device photo vs phone photo (2026-12-22):** same height and light, camera on a stand.
  - Cake box and biscuit packet: right name from both cameras, calories within 3%. Both have the name printed on them, so the AI may have read it.
  - Cheese puffs in a clear bag (no name visible): the phone photo was right (389 kcal); the device photo gave "tater tots" (151 kcal). It was softer and redder than the phone photo.
  - The light was the same, so the gap comes from the camera. Next: find the distance where it is sharp (the camera driver has no focus control), then fix the colour, then repeat with foods that have no name on them.
- **Camera change (2026-12-23):** the camera must sit away from the main board, and the first one is tied to it by a short ribbon. An ESP32-CAM with a programmer board is ordered and replaces it. Test 5 restarts on that camera (OV3660, 3 MP). Its pixels are the same size as the OV5640's (1.4 µm), so don't expect better low-light photos from the sensor alone. Still to test: sending a photo over the wires (D16).
- **Weight reference:** no 500 g reference weight yet. The tests compare with a kitchen scale, which has its own ±1 g error, so they can't fully prove ±1 g (Q3).

### Decisions for step 2

| # | Decision | Status | Final |
|---|---|---|---|
| D14 | Device scope and build order | **Decided** (2026-12-15, tare moved to phase 1 on 2026-12-16) | The two lists above. Phase 1: the core, including tare and Run. Phase 2: failure messages and the plain scale. Phase 3: QR setup. |
| D15 | Phase 1 screens | **Decided** (2026-12-16) | The five screens above. The weight must settle before it is locked and sent. The result stays until new food is placed. |
| D16 | Camera on its own board | **Decided** (2026-12-23) | An ESP32-CAM takes the photo and sends it to the ESP32-S3 over wires. Its Wi-Fi and Bluetooth stay off. The ESP32-S3 stays the main board: scale, display, buttons and all contact with the server. |

---

## 3. Data (started early, collection by collection)

Only what `POST /v1/scans` needs to save. Users, devices, targets and login codes come with real device auth (D7) and the website.

### `log_entries`: one document per scanned item (D2)

Example: 180 g of dal, scanned at 1:12 pm in India.

| Field | Type | Example | Why |
|---|---|---|---|
| `userId` | ObjectId | `…` | Whose log. Until users exist, one fixed test user, like the device test token. |
| `date` | string `YYYY-MM-DD` | `"2026-12-14"` | The user's **local** date at scan time. "Today's log" (req 12) and the daily email (req 16) read by this, so midnight in India is midnight in the log, whatever the VPS clock says. |
| `status` | `"food"` or `"unknown"` | `"food"` | `"unknown"` = logged with its weight only, for the user to name later (req 6, 14). |
| `foodName` | string or null | `"dal"` | The food's current name. null while unknown. |
| `weightG` | number | `180` | From the scale. The user can edit it (req 13). |
| `per100g` | `{ kcal, proteinG, carbsG, fatG }` or null | `{ 110, 6, 15, 3 }` | The AI's values. Kept so a weight edit can recompute the macros: the photo is gone (Q6), so the AI can't be asked again. |
| `macros` | `{ kcal, proteinG, carbsG, fatG }` or null | `{ 198, 10.8, 27, 5.4 }` | `per100g` × weight, rounded as on the device (whole kcal, 0.1 g). What the screens and the email show. |
| `ai` | `{ foodName, source, ms, reason? }` | `{ "dal", "gemini:gemini-3.5-flash-lite", 2546 }` | What the AI answered, **never changed** by edits. Comparing `ai.foodName` with `foodName` after user fixes gives the real-world accuracy (Q1). `reason` only for unknown: `ai_said_unknown` or `ai_failed`. |
| `createdAt`, `updatedAt` | Date (UTC) | `2026-12-14T07:42:10Z` | Added by Mongoose. `createdAt` = scan time; `updatedAt` ≠ `createdAt` means the user edited it. |

- **Index:** `{ userId: 1, date: 1 }` (D2): "this user's entries for this day" is the main query. Added in code together with the first query that reads entries (today's log or the daily email); nothing reads entries yet.
- **Time zone:** `date` is computed in **Asia/Kolkata** for now (first customers are in India, Q4). A per-user time zone comes with the users collection.
- **Never stored:** the photo (Q6), the AI's raw reply, error details (server log only).
- **Not decided yet:** how a delete works (req 13: removed, or only hidden) and what "fix food" does to the macros (req 14). Both are decided with the website routes.

### Decisions for step 3

| # | Decision | Status | Final |
|---|---|---|---|
| D11 | Log entry shape | **Decided** (2026-12-14) | One `log_entries` document per scan, as above: current values (`foodName`, `weightG`, `per100g`, `macros`) plus the AI's original answer (`ai`), which edits never change. |
| D12 | Which day an entry belongs to | **Decided** (2026-12-14) | A `date` string in the user's local time, computed when the entry is saved. Asia/Kolkata for every user until users have their own time zone. |

---

## 4. API (started early, route by route)

The API is being built before steps 2–3 so recognition can be tested end to end. This section grows one route at a time.

- **The contract is [`openapi.yaml`](openapi.yaml)** (OpenAPI 3.1). Each route's spec is written before its code. Anything not built yet is marked **Planned** there.
- **Errors are always JSON** `{ "error": "<code>" }`, never HTML, so the firmware never parses a web page.

### Decisions for step 4

| # | Decision | Status | Final |
|---|---|---|---|
| D9 | How the device sends the photo | **Decided** | `multipart/form-data`: the photo as raw JPEG bytes plus `weightG`. Never JSON with base64, prototypes included. Base64 makes the upload ~33% bigger and the ESP32 has to encode it in RAM. |
| D10 | Where the API contract lives | **Decided** | `openapi.yaml` in this repo, next to the design, because the firmware and the cloud both build against it. |
| D13 | API naming and the scan response | **Decided** (2026-12-14) | Field names are camelCase everywhere in the API (`weightG`, `foodName`, `proteinG`), like the code and the database. Error codes stay snake_case **values** (`invalid_request`), the same split as Google's APIs. `POST /v1/scans` answers `201` with a flat body the device can show directly: `status`, `foodName`, `weightG`, `kcal`, `proteinG`, `carbsG`, `fatG` (all but `status` and `weightG` null for unknown). No entry id: the device can't edit entries. |
