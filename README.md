# NextGameNavigator — plugins, scripts and guides for game servers

> **Showcase repository.** NextGameNavigator is a live product and its source code is private. This repo documents what it does, how it is built and what it achieved. Technical walkthroughs are available on request.

[![Live site](https://img.shields.io/badge/live-nextgamenavigator.com-1D7CF2?style=for-the-badge)](https://nextgamenavigator.com/en/)
![Status](https://img.shields.io/badge/status-in%20production-2EA043?style=for-the-badge)
![Role](https://img.shields.io/badge/role-founder-555555?style=for-the-badge)

![NextGameNavigator home page](docs/home.png)

## What it does

A bilingual (English and Spanish) catalogue, guides and store for people who run **Minecraft, FiveM and RedM** servers:

- **Resource catalogue** with structured listings: compatibility, dependencies, licence and provenance for every plugin or script.
- **Step-by-step guides**, each one tested in a lab before publishing and dated with its last review.
- **Own store** of FiveM map interiors (MLOs) and a free Christmas map.

## My role

Founder. I designed the product, the catalogue model, the editorial engine and the lab where every guide is tested.

## The editorial engine

Every listing and guide goes through a Python pipeline built to stop invented facts before they reach the site:

```mermaid
flowchart LR
    A[Official sources<br/>repos · author pages · docs] --> B[Evidence file<br/>literal quotes, verified URLs]
    B --> C[Draft<br/>local LLM on llama.cpp]
    C --> D[Automated checks<br/>every fact needs a source]
    D --> E[Independent review<br/>bound to the exact text]
    E -->|approved| F[Publish on the site]
    E -->|rejected| C
    F --> G[Search Console audit<br/>published vs indexed]
```

- A **local LLM** (Qwen on llama.cpp) writes the draft; **Claude** acts as the independent reviewer.
- Every fact must point to a **literal, verified quote** from an official source.
- The engine is covered by **184 automated tests**, one for each way a reviewer found to skip a gate.

## Stack

Next.js 16 · PostgreSQL · Python · nginx · Cloudflare · llama.cpp · Claude · Java (Paper plugins) · Lua (FiveM)

## Highlights

| | |
| --- | --- |
| Editorial engine | 184 automated tests · verified quotes for every fact · review tied to the exact text |
| [TemporadasLifeSteal](https://github.com/MaxiKirCas/TemporadasLifeSteal-releases) | My own Paper plugin: 157 automated tests, a single .jar for 6 game versions (Java 21 and 25) |
| [Corazones (Hearts) pack](https://github.com/MaxiKirCas/nextgame-hearts-lifesteal) | Lifesteal server pack for Paper 26.2: a Windows installer that pins every download by SHA-256 and stops on a mismatch, plus a checker that verifies the install |
| Guides | 4 technical guides tested in the lab (security, file hash checks, server setup) |
| Store | FiveM MLO interiors for sale and a free Christmas map |

## More screenshots

| Guides | Store |
| --- | --- |
| ![Guides](docs/guides.png) | ![Store](docs/store.png) |

---

Built by [Maximilian Kirschberg Castillo](https://github.com/MaxiKirCas) · [LinkedIn](https://www.linkedin.com/in/maximilian-kirschberg-castillo/) · [Portfolio](https://team.kramaru.es/en/maxi/)
