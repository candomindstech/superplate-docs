# Spike Plan — Food Recognition APIs

**Created:** 2026-12-03 · **Updated:** 2026-12-03 (split into two rounds)
**Question it answers:** Which API names our foods correctly at least 9/10 times, fast enough for the 4-second target?

Two rounds, because the device camera hasn't arrived and not all 30 foods are at home:

| Round | Photos | When | Goal |
|---|---|---|---|
| **1. Rank** | ~100 public dataset photos | Now (~½ day) | Rank the 3 APIs, drop the weak ones |
| **2. Confirm** | ~50 photos from the OV5640 | When the board arrives (~1 week) | Confirm the winner on real device photos |

---

## The 30 foods

Indian (20): dal tadka, rajma, chana masala, plain rice, jeera rice, chapati, paratha, idli, dosa, sambar, poha, upma, paneer butter masala, chicken curry, egg curry, biryani, curd, khichdi, aloo sabzi, bhindi fry

General (10): banana, apple, boiled egg, bread slice, oats (cooked), pasta, cucumber salad, almonds, grilled chicken breast, cornflakes

Look-alikes on purpose: dal vs sambar, rice vs jeera rice, chapati vs paratha. These are the hard cases.

---

## Round 1: rank the APIs (now, no cooking)

**Dataset: [Food121](https://huggingface.co/datasets/ItsNotRohit/Food121)** (checked 2026-12-03)
- 121 foods: all of Food-101 (global) + 20 Indian dishes. Photos up to 512×512.
- Covers only 7 of our 30 foods (dal, chapati, idli, dosa, paneer butter masala, chicken curry, biryani). No public dataset had rice, rajma, sambar, poha or plain fruits.
- **So round 1 uses a different food list** (below). Our home foods are tested in round 2.
- **Licence:** the card says MIT, but its images come from Food-101 ("scientific fair use" only) and Google-scraped Kaggle sets. **OK for internal testing only.** Never use these photos to train a model we sell.

**Round 1 food list (30 Food121 classes):**
- Indian (15): dal, chapati, naan, idli, dosa, biryani, chicken curry, paneer butter masala, chole bhature, samosa, pav bhaji, dhokla, pakoda, momos, kathi roll
- Global (15): omelette, fried rice, pizza, spaghetti bolognese, mac and cheese, caesar salad, greek salad, hamburger, french fries, pancakes, french toast, grilled salmon, steak, sushi, waffles
- Look-alikes: chapati vs naan, caesar vs greek salad, pancakes vs french toast

**Steps:**
1. **Get photos (~30 min):** a script downloads 3 test photos per food (~90 total). It streams only these, not the full 10 GB.
2. **Menu for the AI = all 121 Food121 names**, not just the 30. A harder test, closer to a real food list.
3. **Resize to 800×600 JPEG**, the size the device will send.
4. **Run and score** (see "Running and scoring" below).

Dataset photos are harder than device photos (random angles, light, plates). An API that does well here should do better on the device.

## Round 2: confirm the winner (when the OV5640 arrives)

1. **Take ~50 photos over 1 week** of whatever you actually eat. Not all 30 foods are needed.
   - Camera ~30 cm above the plate, pointing straight down
   - Same plain plate, LED ring on, one food per photo
   - Same size the device will send (800×600)
   - File name = the correct answer, e.g. `dal-tadka_01.jpg`
2. **Run and score** only the top 1–2 APIs from round 1.

---

## Running and scoring (both rounds)

| API | How |
|---|---|
| Gemini Flash | Photo + prompt below (key ready) |
| Claude Haiku | Same photo + same prompt (key ready) |
| FatSecret Image Recognition | Photo only (it has its own food list). No key yet; add later. |

**Prompt for the general AI models:**

> Which food is on the plate? Answer with exactly one name from this list, or "unknown": [the 30 foods]. Reply as JSON: {"food": "...", "confidence": 0–1}

A small script loops over the photos, calls each API, and writes one row per photo to a CSV:

| photo | correct answer | API | guess | right? | seconds |
|---|---|---|---|---|---|

For each API:
1. **Accuracy:** right guesses ÷ photos
2. **Speed:** median seconds, and slowest 1 in 10

## Decide

| Result | Meaning |
|---|---|
| ≥ 9/10 correct **and** ≤ 3 s | Winner. ~1 s is left for upload and the lookup. |
| ≥ 9/10 but slower | Try a smaller photo or a faster model tier |
| < 9/10 | Check which foods failed. Look-alikes? Improve the prompt, or revisit own-model training (parked) |

Record the winner in `recognition-research.md` and the Decision log in `requirements.md`.

---

## Not tested in this spike

- Mixed plates, packaged foods (not in the MVP)
- Cost per photo (check after the winner is clear)
