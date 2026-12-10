# Superplate.io — Design

**Status:** step 1 of 5 (architecture) done. Step 4 (API) started early, one route at a time, for `POST /v1/scans`.
**Last updated:** 2026-12-10
**Inputs:** [`requirements.md`](requirements.md) (features 1–19, quality Q1–Q6), [`recognition-research.md`](recognition-research.md) (spike results), [`hardware-shopping-list.md`](hardware-shopping-list.md)

Design phase steps:
1. **Architecture** ✅ done
2. Device design (screens, errors, parts and wiring)
3. Data design (MongoDB collections)
4. API design (OpenAPI spec): started early, see section 4 below
5. Website and email screens

---

## 1. Architecture

### The parts and how they connect

```
 ┌──────────── DEVICE (ESP32-S3) ─────────────┐
 │ Load cell + HX711 → weight                 │
 │ OV5640 camera     → photo (JPEG, 800×600)  │
 │ 2" display, Tare + Run touch buttons       │
 │ LED ring (even light)                      │
 └───────────────┬────────────────────────────┘
                 │ HTTPS over home Wi-Fi
                 │ (photo + weight + device token)
                 ▼
 ┌──────── OUR SERVER (VPS, TypeScript) ──────┐       ┌─────────────────────────┐
 │ 1. Check device token                      │──────►│ Gemini 3.5 Flash-Lite   │ main
 │ 2. Ask AI: "which food from our list?"     │       │ Claude Haiku 5.5        │ backup
 │ 3. Look up macros per 100 g                │◄──────└─────────────────────────┘
 │    (food table = file in the code, in RAM) │
 │ 4. Macros × weight, save log entry         │
 │ 5. Forget the photo (never saved)          │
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
| Server | Check the device, recognise, look up macros, log, delete the photo | 3–6, 19, Q1, Q2, Q6 |
| Food table | One file of foods with macros per 100 g. Its names are also the AI's menu. | 4, Q1, Q4 |
| Website (PWA) | Setup page, today's log, edit and fix, targets and email | 8–15 |
| Daily email job | One email per user per day. Runs on the same server. | 16–18 |

### One Run press, step by step (example: 180 g of dal)

| # | Where | What | Time budget |
|---|---|---|---|
| 1 | Device | User presses Run. Device reads 180 g, takes a 800×600 JPEG (~60–100 KB). | ~0.3 s (estimate) |
| 2 | Device → server | Sends photo + 180 g + device token over HTTPS. | ~0.5–1 s (estimate, VPS in India) |
| 3 | Server → Gemini | Asks for one food name from the menu. Gets `"dal tadka"`. | 1.4 s typical, 3.4 s slowest (spike) |
| 4 | Server | Looks up dal tadka per 100 g, multiplies by 1.8, saves the log entry, drops the photo. | < 0.2 s (estimate) |
| 5 | Server → device | Returns food, weight, kcal, protein, carbs, fat. Device shows it. | ~0.2 s (estimate) |
| | | **Total** | **~2.6 s typical, under the 4 s target (Q2)** |

Hops most likely to break: **#2** (slow home Wi-Fi), **#3** (AI slow or down), **#1** (photo too dark or blurry).

### Failure rules (detail in step 2)

1. **Gemini fails or takes over 5 s** → ask Claude Haiku once. This case can reach ~10 s (5 s + Haiku), well past the 4 s target (Q2). Accepted for now: accuracy matters more than speed (decision 2026-12-09). Was 2.5 s, which failed too many dev-page tests.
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

### The food list: the AI's menu and the macros

One file in the server code, `foods.csv`. One row per food:

`id, name, aliases, kcal, protein_g, carbs_g, fat_g, source, source_id` (macros per 100 g)

- The **names** are the AI's menu, sent with every photo.
- The **macros** compute the log entry.

**Sources**

| Source | Covers | Use |
|---|---|---|
| INDB (Indian Nutrient Databank) | 1,014 Indian recipes, per 100 g (based on IFCT 2017, India's official tables). The downloadable file has the recipes only, not the 1,095 raw foods. | Indian cooked dishes |
| USDA FNDDS (FoodData Central "survey foods") | ~5,400 foods **as eaten**: cooked dishes, plus fruit, eggs, milk, curd, paneer, nuts, cooked rice and dal. Actively updated. | Everything that isn't an Indian dish |
| Food121 labels (Hugging Face) | 121 popular dish names, **no macros** | A checklist only: each popular dish must be in the list |

Not used for now (decision 2026-12-10): **USDA SR Legacy**. Its extra value is uncooked cooking ingredients (raw rice, atta, raw dal), which only matter for recipes and batch cooking, outside the MVP. If they are needed later, add USDA **Foundation Foods** (SR Legacy's actively updated successor) as one more source.

**Starting list, v1 (~250–300 foods)**

1. Food121's 121 dishes, each matched to an INDB recipe or an FNDDS row.
2. ~100 everyday foods as eaten: fruit, vegetables, eggs, chicken, paneer, milk, curd, nuts, cooked rice and dal.
3. ~50 general foods from FNDDS.

**Food rounding:** a general dish name (e.g. "biryani") maps to one default row, its most common version. FNDDS "NFS" ("not further specified") rows are its own generic versions. Splitting a dish into variants (chicken / veg biryani) is a later accuracy step.

The list is built offline by `superplate-cloud/scripts/foods/` (see its README).

Why not all ~2,100 INDB rows on day one: the menu goes with every photo. A longer menu means more look-alike names for the AI to confuse (many kinds of dal) and a slower prompt. The spike proved 121 names, so grow in steps and re-test each time.

**Growing the list (unknowns become known)**

1. When the AI answers "unknown", it also returns its best-guess name as text. The photo is still deleted (Q6).
2. The user names the item on the website.
3. The server counts names that are not in the list.
4. Weekly review: a name given by 3 or more different users gets a row, with macros from INDB or FNDDS.
5. Re-run the accuracy test set, then deploy the new list.

The same loop records every "AI said X, user changed it to Y". That gives the real-world accuracy number for Q1.

**Why a file and not a database collection**

- About 300 rows, under 100 KB. It fits in memory.
- Speed is a small gain: a database lookup on the same VPS takes about 1–5 ms, against about 1,400 ms for the AI.
- The real gain: the list is reviewed in git like code. Every change can be diffed, tested before release and rolled back.
- Safety rule: each log entry stores a copy of the food name and the computed macros, not only a food id. Fixing a food's macros later does not change past logs.
- Cost: adding a food needs a deploy. That's fine for weekly updates.

**Is INDB + FNDDS enough?** Yes for the MVP. Known limits:
- Recipes assume a standard version. A home dal can differ, mostly in oil or ghee. Hidden fats are outside the MVP.
- Branded packaged foods are missing. Barcode scanning is outside the MVP.
- Rare regional dishes are missing. The growth loop covers them.
- Some Food121 dishes are in neither source (cannoli, takoyaki, jalebi, momos, dabeli). They get the closest substitute row until a better source is found.
- Uncooked cooking ingredients are missing (see "Not used for now" above).
- **INDB's deep-fried recipes are unusable** (found 2026-12-10): pakora, samosa, vada, kofta curry, bhatura and similar show 550–830 kcal and 55–90 g fat per 100 g, which is close to pure oil. The frying oil seems counted as eaten. For those dishes the FNDDS row is used, or a substitute. Some other INDB rows look low (thin dal, kulfi, pav bhaji) and are checked one by one.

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
| D4 | Backend language | **Decided** | TypeScript (Node.js), the same as Mausam Robu. Python only for one-off offline data scripts, such as building `foods.csv`. |
| D5 | Photo storage | **Decided** | None. The photo is deleted after recognition (Q6). |
| D6 | Food table | **Decided** | `foods.csv` in the server code, loaded into memory. Log entries copy the food name and macros. |
| D7 | Device auth | **Decided** | Factory secret + device token, as described above. |
| D8 | Website type | **Decided** | PWA |

---

## 4. API (started early, route by route)

The API is being built before steps 2–3 so recognition can be tested end to end. This section grows one route at a time.

- **The contract is [`openapi.yaml`](openapi.yaml)** (OpenAPI 3.1). Each route's spec is written before its code. Anything not built yet is marked **Planned** there.
- **Errors are always JSON** `{ "error": "<code>" }`, never HTML, so the firmware never parses a web page.

### Decisions for step 4

| # | Decision | Status | Final |
|---|---|---|---|
| D9 | How the device sends the photo | **Decided** | `multipart/form-data`: the photo as raw JPEG bytes plus `weight_g`. Never JSON with base64, prototypes included. Base64 makes the upload ~33% bigger and the ESP32 has to encode it in RAM. |
| D10 | Where the API contract lives | **Decided** | `openapi.yaml` in this repo, next to the design, because the firmware and the cloud both build against it. |
