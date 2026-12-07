<div align="center">

# Japanese Document AI

**Two LLM pipelines for Japanese business documents. One reads photographed waybills. The other screens product names against a trademark registry.**

[Read the engineering case study →](https://vvhuy298.github.io/japanese-document-ai/)

![Chunker 0.16 ms per string, estimate](https://img.shields.io/badge/chunker-0.16%20ms%2Fstring%20%C2%B7%20estimate-eb6c36?style=flat-square)
![Regression checks 137 of 137, not accuracy](https://img.shields.io/badge/regression%20checks-137%2F137%20%C2%B7%20not%20accuracy-2f6f4e?style=flat-square)
![Registry page loads 92 percent cached, measured locally](https://img.shields.io/badge/page%20loads%20cached-92%25%20%C2%B7%20measured%20local-2d3142?style=flat-square)

</div>

---

**Status:** Built and used on test data. No labelled accuracy set yet; the 98/95/92% figures are targets (Design target).

**My role:** I was the only author of both systems: the design, the model prompts and schemas, the queue and scraping code, the chunker and the screens. The full breakdown is in [My role](https://vvhuy298.github.io/japanese-document-ai/#role).

> This repository is the public write-up of two systems I designed and built alone. It covers the architecture, the design tradeoffs and the numbers I could measure. Source code and client data are private.

## Why these workflows needed help

Most of the code in both systems limits what the model is asked and checks what it says, because a model answers even when it has no evidence. On a handwritten delivery slip that can mean an invented phone number. On a trademark check it can mean an `NG` verdict with no registration behind it.

## Pipeline one: waybill reader

A phone photo of a Japanese delivery slip becomes a database row. A queue job sends the image to a model with a stored prompt and a strict JSON schema in which every field may be null. An operator compares the photo with the extracted fields and approves the row.

<p align="center"><img src="docs/diagrams/waybill-pipeline.png" alt="Waybill pipeline: operator, upload API, queue job and an OCR provider interface that routes to a generative reader or an optional trained extractor, both returning the same JSON shape into a waybills table, then a verify screen and an Excel export." width="100%"></p>

- On 20 January I renamed two schema keys (`zip_code` to `postal_code`, `contents_remarks` to `contents`) to match the stored prompt and mapped them back before storage.
- I raised the HTTP timeout from 60 s to 300 s on 22 January and set one attempt per job. A job-timer line in a 26 January log reports 132.6 s for one call to the generative reader, longer than the old limit, though the log timestamps around it disagree with that figure. The job limit sits above the HTTP timeout at 360 s.
- A provider interface and factory let a trained document extractor run as a second reader. I ran it three times locally on 26 January and never committed it.

## Pipeline two: trademark checker

A CSV of product names is cut into chunks, scored by rules, looked up in a public registry, and only then sent to a model.

<p align="center"><img src="docs/diagrams/trademark-pipeline.png" alt="Trademark pipeline: CSV upload job, chunker, rule scorer, evidence collector with a page cache and a public registry, an answer model with a strict schema, output guards, and an HTML and Excel report. Rows with no registration signal skip the model." width="100%"></p>

| | |
|---|---|
| **Rules first** | Sudachi classes `C2`, `C1`, `O` plus a YAML rule file. Result is the most severe of `NG`, `要確認`, `OK`. A `C2` chunk defaults to `要確認`, a place name relaxes it to `OK`, and a `C1` phrase of six or more characters is flagged. |
| **Evidence before the model** | Registry URLs are built from the katakana reading. At most 8 hints (the longest in my logs had 7, Measured — local), 5 pages (10 in my first version) and 20,000 characters. No registration signal means the model never runs. |
| **NG needs proof** | A registration number plus at least two of class, owner and date. Code demotes an `NG` that cites no registration number, and raises a `C2` chunk to `NG` whenever its own registry page holds a registration number. |
| **Cost control** | Dedupe by reading, 7-day page cache, daily quota of actual requests, batches split in half on failure. |

## The chunker

<p align="center"><img src="docs/diagrams/chunker-flow.png" alt="Chunker flow: normalise, split on brackets and connectors, Sudachi longest-unit mode, score the pieces, then keep them or run a lattice best split, then post-process into chunks." width="100%"></p>

When Sudachi shreds an invented word, a dynamic-programming search scores each candidate split. Known proper nouns score `len² × 300 + 2000`, known common words `len² × 150`, unknown runs `len × 450`. The unknown score is linear on purpose, so a long unknown blob cannot beat a split that contains a known word.

## Why I made these choices

| Decision | Instead of | Why |
|---|---|---|
| Fetched pages are the only evidence | A prompt asking the model to search the web | I never passed a search tool to the call, so the instruction had no effect. |
| No public metasearch fallbacks | Four public metasearch instances | A comment in my first commit already called them unstable and prone to long hangs. |
| Split on brackets first | A per-word dictionary override | One reported string had 100 variants. |
| Latin letters stay full-width | Romaji to kana | The conversion invented readings. |
| NG needs a registration number | Trusting the model's verdict | A wrong NG says a free name is taken. |
| One attempt per waybill job | Queue retries | Retries produced duplicate-id errors and cost another model call. |

## What I could verify

- The two chunking regression scripts pass in a clean copy: 137 of 137 (19 reported strings, 8 linguistic cases, 100 bracket variants, 10 CSV regressions) and 37 of 37 (Regression checks).
- 10 pytest cases cover the guards. 48 of 50 PHPUnit methods for the waybill service pass on the last commit in a clean copy (Test count). The other two need a built frontend and a configured model key.
- 5,000 generated names chunk in 0.81 s (Estimate) with no empty result. The run catches crashes and empty results and cannot tell me whether a split is right.
- A scan of 10,208 strings flagged 19 (Regression checks), all for length. Its only split check is a blacklist of five fragments.

Neither system has a labelled accuracy set. The write-up says so and lists the other limits.

## Stack

`PHP 8.4` · `Laravel 12` · `Vue 3` · `MySQL JSON` · `Redis` · `Python` · `FastAPI` · `Sudachi` · `httpx` · `headless browser fallback` · `hosted LLM Responses API with strict JSON schema`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full engineering case study, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
