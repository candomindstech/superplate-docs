# superplate-docs

Product and design docs for Superplate.io, a kitchen scale with a camera. It recognises the food, weighs it and logs the macros.

| Doc | What it holds |
|---|---|
| [`requirements.md`](requirements.md) | What we build: features 1–19, quality Q1–Q6, decision log |
| [`design.md`](design.md) | How we build it: architecture and design decisions D1–D10 |
| [`openapi.yaml`](openapi.yaml) | The API contract between the device and the server (OpenAPI 3.1) |
| [`recognition-research.md`](recognition-research.md) | Food recognition options and spike results |
| [`spike-plan.md`](spike-plan.md) | How the recognition spike was run |
| [`hardware-shopping-list.md`](hardware-shopping-list.md) | Prototype parts |

**Related repos.** Clone all of them into the same parent folder, because the code repos import these docs by relative path (`../superplate-docs/`):
- `superplate-cloud`: API (TypeScript)
- `superplate-firmware`: device firmware (ESP32-S3)
