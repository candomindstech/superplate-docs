# Food Recognition — Research Notes

**Last updated:** 2026-12-10
**Scope:** only the "photo → food name → macros" part. Targets come from `requirements.md` (Q1: 9/10 correct, Q2: ≤ 4 s, Q4: general + Indian foods).

---

## The big idea: split it into two jobs

```
Photo ──► [1. WHAT is it?] ──► "dal tadka"
                                   │
Weight from scale (180 g) ─────────┤
                                   ▼
                     [2. Look up macros per 100 g] ──► × 1.8 ──► screen
```

- **The AI only names the food.** It never guesses the weight or the macros.
- **The scale gives the weight.** This is the part phone apps get wrong; we measure it.
- **Macros come from a trusted database**, not from the AI.

This split is where the device's accuracy comes from.

---

## Job 1: what is the food? (4 options)

| Option | How it works | Accuracy evidence | Speed | Effort |
|---|---|---|---|---|
| **A. General AI vision model** (Gemini, GPT, Claude) | Send the photo, ask "which food from this list is it?" | Newer models are strong. Gemini led a 2026 food benchmark at ~82% on hard cases; GPT-4o scored ~65%. Not tested on Indian food specifically. | ~3.5–5 s per request in one third-party test (small sample) | Low: no training |
| **B. Food-recognition API** (FatSecret, LogMeal, Calorie Mama) | Send the photo, get food + nutrition entry back | Old 2020 study: best one (Calorie Mama) 63% top-1, 88% top-5. No Indian-food test found. | Not published | Low |
| **C. Our own trained model** | Train a model on food photos, run it on our server | 93–97% on 13 Indian dishes; ~80% on 101 Indian dishes (published fine-tunes) | Fast: typically under 1 s on a server (estimate) | High: needs labelled photos for every food |
| **D. Hybrid (C + A)** | Own model handles common foods fast; when unsure, ask the general AI | Best of both, in theory | Fast for common foods, slower for rare ones | High |

### Things that raise accuracy no matter which option

1. **Give the AI a fixed menu.** It picks from our food list instead of naming freely. Every answer then maps to exactly one database entry.
2. **Our photos are easy photos.** Same camera, same height, same light (LED ring), same plain platform, one food at a time. That is far easier than random phone photos, which is what the published numbers are measured on.
3. **Corrections are already designed in.** Wrong guesses get fixed on the website.
4. **Corrections can become training data later** (opt-in only, see `requirements.md`).

---

## Job 2: macros for that food

| Database | Covers | Cost | Notes |
|---|---|---|---|
| **INDB — Indian Nutrient Databank** | 1,095 Indian foods + 1,014 Indian recipes (based on IFCT 2017, India's official tables) | Free, open | Best fit for Indian cooked dishes |
| **USDA FoodData Central** | General / Western foods | Free API (1,000 requests/hour) | Large and well documented |
| **FatSecret Platform API** | 62 countries; Qalzy uses it | Commercial | In one test of 42 Indian staples, 17 first results were the wrong food (text search) |

**Recommendation:** build our own food table from **INDB + USDA**, stored on our server. One table = one list for the AI to choose from, one place for macros, no extra API call (faster).

---

## Speed check against the 4-second target (rough estimate)

| Step | Time |
|---|---|
| Take photo + upload over Wi-Fi | ~0.5–1 s (estimate) |
| Recognition | Option A: ~3.5–5 s · Option C: < 1 s |
| Database lookup + send back to device | < 0.2 s (estimate) |
| **Total** | **Option A: ~4–6 s (tight/over)** · **Option C: ~1.5–2 s** |

---

## Recommendation

1. **Start with Option A** (general AI + fixed menu) and our own INDB + USDA table. Fastest to build, covers every food.
2. **Measure it** on real photos from our own device (see next step).
3. **If it misses 9/10 or 4 s**, move to **Option D**: train our own model on the foods people actually log, keep the general AI as a fallback.

## Decision (2026-12-03)

Own-model training (Options C and D) is parked. **MVP uses external APIs only.**

## API shortlist for the MVP

### Test these in the spike

| API | Type | Why it's on the list | Unknowns |
|---|---|---|---|
| **Gemini (Flash)** | General AI | Led the 2026 food benchmark; Flash models are the fast tier | Speed ~3.5–5 s in one small test |
| **OpenAI GPT** or **Claude (Haiku)** | General AI | Second general model to compare against Gemini | Not tested on Indian food |
| **FatSecret Image Recognition** | Food-specific | Returns a matched food from its verified database directly (Qalzy uses FatSecret) | Weak Indian text-search results in one test; no Indian photo test |
| **LogMeal** (optional) | Food-specific | Image-recognition specialist, 1,300+ dishes, free tier | Weak in the 2020 study; pricing unclear |

### Skipped, and why

| API | Reason |
|---|---|
| Nutritionix | No photo recognition (text/database only); paid plans reported from $499/month |
| Passio | Built around a mobile SDK; pricing not public; no evidence of Indian food coverage |
| Google Cloud Vision, AWS Rekognition, Clarifai | Generic image labels ("food", "curry"), not dish-level names |
| HealthifyMe | Strong on Indian food, but no public API; claims 60–70% accuracy |
| Edamam, USDA, INDB | Nutrition databases only, no photo recognition (USDA + INDB are still our macro source) |

**Likely winner (to confirm in the spike):** a general AI model picking from our own food list, with macros from our INDB + USDA table.

## Spike round 1 results (2026-12-04)

90 Food121 photos (30 foods × 3), the AI picks from all 121 food names. Scripts and raw data: `superplate-files\spike-round1\` (`results.csv`).

### All 5 models at a glance

| Rank | Model | Company / service | Plan | Correct | Typical speed | Slowest call | Verdict |
|---|---|---|---|---|---|---|---|
| 🥇 | **Gemini 3.5 Flash-Lite** (thinking: minimal) | Google | Paid | **85/90 (94%)** | **1.37 s** | 3.39 s | **PASS: main model** |
| 🥈 | Claude Haiku 5.5 (thinking off) | Anthropic | Paid | 79/90 (88%) | 1.20 s | 4.95 s (+1 timeout) | Fails by 1 photo: **backup** |
| 3 | Gemini 3.8 Flash (thinking: low) | Google | Paid | 85/90 (94%) | 4.66 s | 23.85 s | Accurate but too slow |
| 4 | Nemotron 3.5 Super VL | NVIDIA, via OpenRouter | Free | 43/51 (84%)* | 1.28 s | 31.76 s | Less accurate |
| 5 | Qwen 3.8 27B | Alibaba, via Groq | Free | 40/49 (82%)* | **0.49 s** | 1.21 s | Fastest, least accurate |

\* Free daily limits stopped these runs early, so they only answered about half the photos.

### Fair comparison: the same 49 photos (all 5 models answered these)

| Model | Correct on the same 49 |
|---|---|
| Gemini 3.5 Flash-Lite | **47/49 (96%)** |
| Gemini 3.8 Flash | **47/49 (96%)** |
| Claude Haiku 5.5 | 44/49 (90%) |
| Nemotron 3.5 Super VL | 41/49 (84%) |
| Qwen 3.8 27B | 40/49 (82%) |

### What each one is good and bad at

- **Gemini 3.5 Flash-Lite:** as accurate as the bigger Gemini, about 3× faster. The only model to pass both targets.
- **Claude Haiku 5.5:** fast and steady, slightly less accurate. A different company from Google, so it is the safety net if Google is down.
- **Gemini 3.8 Flash:** accurate, but its thinking can't go below "low", so it is too slow (only 7 of 90 under 3 s).
- **Nemotron 3.5 Super VL:** often says "biryani" for other rice and curry dishes. One call took 32 s. Free tier: about 50 calls/day.
- **Qwen 3.8 27B:** the fastest answers (under 0.5 s typical), but mixes up dishes (dosa → chapati, kathi roll → samosa). Free tier: about 110 calls/day.
- **Not tested:** Gemma 4 (26B, 31B) on OpenRouter: the free provider refused every request (429). Qwen-VL on Alibaba: needs ID verification. DeepSeek: no free tier.

**Decision (2026-12-04):** Gemini 3.5 Flash-Lite is the main recognition model. Claude Haiku 5.5 is the backup (different provider, for when Google's servers are down or busy). Free models are not an option for the product: they are less accurate and their daily limits are far too low.

Learned along the way:
- Gemini's **free key** was very slow (one call took 116 s) and often returned 503 "busy" errors. The paid key fixed it.
- Gemini 3.8 Flash doesn't accept "minimal" thinking; "low" is its lowest.
- Thinking must be turned off on Nemotron and Qwen, or they spend their whole reply on thinking and never answer.
- Free tiers: Groq allows 8,000 tokens/minute and 200,000/day (one of our calls is ~1,750 tokens). OpenRouter allows ~50 free calls/day.
- 4 of Flash-Lite's 5 misses were bad dataset photos (mixed plates, very dark). Only 1 real miss (waffles → beignets).
- Not yet tested on device photos: that's round 2, when the OV5640 camera arrives.

## Re-test with the real food table (2026-12-10)

Same 90 spike photos, through the server's own Gemini recognizer (`superplate-cloud`: `npm run eval:recognition`), with the real `data/foods.csv` menu (121 foods from INDB + FNDDS, design.md "The food list"). Gemini 3.5 Flash-Lite only, thinking minimal, 5 s limit.

| | Spike round 1 | Real food table |
|---|---|---|
| Correct | 85/90 (94%) | **86/90 (95.6%)** |
| Typical time | 1.37 s | 1.90 s (median), slowest 3.36 s |
| AI failures | 0 | 0 |
| Input tokens per scan | ~1,750 (estimate) | **1,960** (counted) → about $0.0006 per scan |

- The 4 misses are 4 of the spike's 5: chapati_03 and naan_01 (→ paneer butter masala), steak_02 (→ prime rib), waffles_02 (→ beignets). These are the bad dataset photos the spike already found, plus waffles.
- fried_rice_01 (the spike's 5th miss) was right this time, but in a single run the same day it came back as "dabeli". Answers on a bad photo can change from call to call.
- Slower than the spike: not explained yet (different run, network, or day). Still well under the 4 s target (Q2) for one call.
- Passes Q1 (9/10) on dataset photos. Device photos (round 2) are still the real test.

## Gemini-only experiment (2026-12-11 to 12-12)

**Question:** can Gemini do the food table's job too? It names the food freely (no menu) and gives the macros per 100 g; the server still multiplies by the scale's weight. Script: `superplate-cloud/scripts/try-gemini-only.ts` (branch `experiment/gemini-only-recognition`). Gemini 3.5 Flash-Lite, thinking minimal, 5 s limit. **Result: adopted for the MVP** (decision log 2026-12-12, design "Food names and macros").

### 1. First look: 6 spike photos + 1 non-food photo

- Every answer matched the schema; "unknown" with null numbers came back 9 of 9 times for a photo of an ESP32 board.
- **More specific:** pizza_01 came back as "cauliflower crust pizza", 10 g carbs per 100 g. Checked on the photo: right. The table's generic pizza row says 33 g.
- **Confidently wrong:** fried_rice_01 (a dark, corrupted photo; its dataset label is unreliable) came back as "pasta", then "cheesy maggi". Removed from the test photos.
- Gemini's numbers agreed with FNDDS where INDB looked off: chapati 297 kcal (FNDDS 299, INDB 202), dal ~110 (FNDDS 145, INDB 62).

### 2. Drift: the same photo asked 3 times

| | Thinking minimal | Thinking low |
|---|---|---|
| kcal drift, average | ±0.8% | ±1.4% |
| kcal drift, worst | ±2.3% | ±4.4% |
| Median time | 1.3 s | 1.2 s |

- No gain from "low", so minimal stays.
- kcal is fairly steady (chapati 297 in all 12 calls); the protein/carbs/fat split moves more, fat most (chapati fat 3.7–6.8 g).
- Names vary in wording ("roti" / "chapati", three wordings for the same pizza).

### 3. Accuracy against a known truth: 15 Nutrition5k plates

[Nutrition5k](https://github.com/google-research-datasets/Nutrition5k) (Google, CC BY 4.0): real cafeteria plates, every ingredient weighed, photographed from above. 15 plates with one main food (at least 80% of the weight, at least 50 g), checked to have an overhead photo. Files in `superplate-files/food-data/nutrition5k/` (`photos/`, `truth.csv`).

- **"Truth" means USDA's standard values:** the dataset weighed the ingredients but took the macros from USDA. So the error is "distance from USDA's value for that food", not from the real plate.
- Two dataset rows were wrong and were replaced (photos moved to `rejected/`): "brownies" (both such plates show a tuna salad bowl) and "caesar salad" (the photo is dressed, the truth is the no-dressing value). Replaced with steak and bacon, both checked by eye.

**Base prompt vs "fat" prompt** (fat = one added line: *"If the food looks fried, roasted, grilled or sauteed, include the cooking oil or fat it typically absorbs."*). 3 calls per photo, answers averaged:

| | Base | **Fat** |
|---|---|---|
| Average kcal error | ±9% | **±7%** |
| kcal within ±20% | 12 / 15 | **13 / 15** |
| Average fat error | ±2.9 g | **±2.6 g** |
| kcal drift, average / worst | ±1.5% / ±12% | ±2.7% / ±16% |
| Median time | 1.4 s | 1.4 s |

- **Exact or near (0–3%):** cheese pizza, white rice, oatmeal, bagel, bacon, waffle, lentils, almonds, steak.
- **The weak spot is hidden cooking fat:** hash browns −36%, grilled chicken −27% (always read as lean chicken breast), roasted potatoes −17% (flips between "baked potato" and "roasted potato chunks"). The fat line fixed roasted potatoes partly and nudged scrambled eggs up (+11%).
- One run of each prompt showed the same direction (±8% → ±7%), so the gain is small but real.

### 4. Tokens per scan (measured, dal_01 and pizza_01)

| | Table method | Gemini-only |
|---|---|---|
| Input | 1,507 (photo 1,089 + text 418) | 1,176 (photo 1,089 + text 87) |
| Output | 11 | ~60 |
| Thinking (minimal) | 0 | 0 |
| Cost per scan | ~$0.00048 | ~$0.00050 |

The photo is most of the input, and its count depends on pixel size, not file size. The 1,960 input tokens recorded in the re-test above don't match this measurement (1,507); the cause is not checked yet.

### Still untested

- Indian dishes against a sourced truth (the case that matters most for Q4).
- Real home cooking (oil, ghee, milk vs water): USDA values are generic.
- Claude Haiku's macro estimates as the backup.
- Device photos (round 2).

## Later improvements

- Add the foods users miss most to the food list (feedback loop), and send each user's top foods to the AI as a hint for faster, more accurate guesses.

## Parked option: CLIP-style local model (2026-12-11)

Not tested, not chosen. Noted so it is not forgotten.

**What it is:** OpenAI's CLIP (or a newer model of the same kind, such as Google's SigLIP) turns the photo and each label text ("a photo of dal") into vectors and picks the closest label. A version of option C that needs no training: our menu names are the labels.

| | Gemini (today) | CLIP |
|---|---|---|
| Names the food | Yes | Yes, only from the label list |
| Macros | Only in the Gemini-only experiment | Never: still needs `foods.csv` |
| "Unknown" | Reliable (9/9 on a non-food photo) | No: always picks the closest label. Needs a similarity cut-off tuned by hand |
| Speed | ~1.3 s | ~0.1–1 s on the server CPU, by model size (estimate) |
| Cost per scan | ~$0.0005 | $0 per call; ~1–2 GB more VPS memory |
| Indian dishes | 95.6% (re-test above) | Unknown. Look-alike curries (dal / sambar / rajma) are the likely weak spot |

Accuracy reference, from memory and not checked: the CLIP paper reports roughly 84–94% on Food-101 (Western dishes) with no training, by model size.

**Why parked:**
1. It needs the lookup table even more, while the Gemini-only experiment tests dropping it.
2. The saving is small at our scale: ~$0.22 per user per month (15 scans a day).
3. Speed is not the bottleneck: ~1.3 s against the 4 s target (Q2).
4. No built-in "unknown": a confident wrong label goes straight to the user.

**Worth testing when:** AI cost becomes a real line item (thousands of users), the device must work offline, or as a fast first pass (CLIP answers when very sure, Gemini handles the rest). A first test is free: run our 89 usable spike photos against the menu. It needs one model download (~0.6–1.7 GB).

## Not known yet (honest gaps)

- No option has published results on Indian food photos taken the way our device takes them.
- Speed numbers are from small third-party tests.
- **Only our own test answers this.**

## Next step: proof of concept (industry name: "spike")

1. Take ~100 photos of ~30 common foods (Indian + general) with a phone held at device height under even light.
2. Run them through Option A (2–3 AI models) and, if possible, Option B.
3. Score: correct top guess out of 10, and seconds per photo.

Full plan: [`spike-plan.md`](spike-plan.md)

---

## Sources

- [Vision-language models for food recognition (arXiv, 2025)](https://arxiv.org/html/2504.06925)
- [DiningBench (arXiv, 2026)](https://arxiv.org/html/2604.10425v1)
- [LLMs for nutrition estimation from food images (PubMed)](https://pubmed.ncbi.nlm.nih.gov/41081011/)
- [Food image recognition platforms comparison (JMIR, 2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7752530/)
- [FatSecret image recognition API](https://platform.fatsecret.com/docs/v2/image.recognition)
- [Calorie app accuracy on Indian food](https://www.yourtrainer.in/research/calorie-app-accuracy-indian-foods)
- [Indian food fine-tune, Swin (Hugging Face)](https://huggingface.co/DrishtiSharma/finetuned-SwinT-Indian-Food-Classification-v2)
- [Indian food fine-tune, ViT (Hugging Face)](https://huggingface.co/therealcyberlord/vit-indian-food)
- [Indian food classification multi-model study (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12828019/)
- [INDB — Indian Nutrient Databank (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11277795/)
- [IFCT 2017 (FAO listing)](https://www.fao.org/food-composition/tables-and-databases/detail/(country--date)-title-9/en)
- [USDA FoodData Central API guide](https://fdc.nal.usda.gov/api-guide)
- [Passio Nutrition AI docs](https://passio.gitbook.io/nutrition-ai)
- [LogMeal API (apis.io)](https://apis.io/providers/logmeal/)
- [Nutrition API comparison 2026](https://www.getdietly.com/developers/nutrition-api-comparison/)
- [HealthifyMe Indian food recognition (TechCrunch)](https://techcrunch.com/2023/09/21/khosla-backed-healthifyme-introduces-ai-powered-image-recognition-for-indian-food/)
- [Gemini Flash vision latency benchmark](https://crazyrouter.com/zh/blog/gemini-2-5-flash-vs-gemini-2-5-flash-lite-vision-api-benchmark-2026-en)
