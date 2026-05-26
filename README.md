# RTLT — Real-Time Language Translation

**Real-time, bidirectional voice translation between English and Yoruba.**

RTLT is a speech-to-speech translation system powered by Meta's [SeamlessM4T v2](https://github.com/facebookresearch/seamless_communication). A single unified model replaces the traditional cascaded pipeline (ASR + NMT + TTS), delivering translated speech in under 500ms with natural prosody.

This project is also the foundation for a research paper investigating three open problems in Yoruba speech translation: **tonal accuracy**, **code-switching**, and **real-world deployment evaluation**.

---

## The Problem

Over 45 million people speak Yoruba. In Nigeria, language barriers block access to healthcare, financial services, customer support, and government services daily. Existing translation tools are either too slow (batch processing), too inaccurate (not trained on Nigerian languages), or text-only (requiring manual transcription in voice-first contexts).

RTLT addresses this with a voice-native, real-time translation system purpose-built for Yoruba.

---

## What We're Building

### The System

A working speech-to-speech translation platform:

- Speak English into a microphone, hear Yoruba — and vice versa
- Sub-500ms end-to-end latency on GPU
- Browser-based client, no app install needed
- WebSocket streaming API for integration
- Deployable via Docker on any GPU cloud

```
┌──────────────┐      WebSocket       ┌──────────────────────────────────────┐
│              │ ◄──────────────────► │             RTLT Server              │
│  Web Client  │  Binary audio (PCM)  │                                      │
│  (Browser)   │  + JSON metadata     │  Audio ─► VAD ─► SeamlessM4T v2 ─►  │
│              │                      │                   (S2ST, single pass) │
└──────────────┘                      │                         │             │
                                      │              ┌─────────┴──────────┐  │
                                      │              │ Translated audio   │  │
                                      │              │ + transcript       │  │
                                      │              └────────────────────┘  │
                                      └──────────────────────────────────────┘
```

**Before (cascaded):** Audio → Whisper → NLLB → VITS → Audio (~600ms, 3 models, errors compound)
**Now (unified):** Audio → SeamlessM4T v2 → Audio (~300-350ms, 1 model)

### The Research

Three contributions targeting ACL / EMNLP / Interspeech:

| # | Contribution | Why it matters |
|---|-------------|----------------|
| 1 | **Tonal accuracy evaluation** | Yoruba is tonal — "ọkọ́" (husband) vs "ọkọ̀" (vehicle) differ only by tone. Nobody has benchmarked how well S2ST preserves tonal meaning. We build the first evaluation framework with 500+ minimal pair sentences. |
| 2 | **Code-switching pipeline** | Real Nigerian conversations mix Yoruba and English constantly. SeamlessM4T v2 assumes monolingual input and breaks on mixed speech. We build a language detection and routing layer that handles code-switched input. |
| 3 | **Deployment study** | BLEU scores don't tell you if a doctor understood the patient. We deploy RTLT with real users across healthcare, customer service, and general conversation tasks, measuring task completion rates — not just translation metrics. |

---

## Architecture

```
                          ┌───────────────────────────┐
                          │      Audio Input           │
                          └─────────────┬─────────────┘
                                        │
                                        ▼
                          ┌───────────────────────────┐
                          │   Language ID + VAD        │  Detects speech, identifies
                          │   (Silero + Language ID)   │  language and code-switching
                          └─────────────┬─────────────┘
                                        │
                     ┌──────────────────┼──────────────────┐
                     │                  │                   │
                     ▼                  ▼                   ▼
             ┌──────────────┐  ┌──────────────┐   ┌──────────────┐
             │  Monolingual │  │  Monolingual │   │ Code-Switch  │
             │    Yoruba    │  │   English    │   │   Handler    │
             └──────┬───────┘  └──────┬───────┘   └──────┬───────┘
                    │                 │                   │
                    └─────────────────┼───────────────────┘
                                      ▼
                          ┌───────────────────────────┐
                          │    SeamlessM4T v2 (S2ST)   │
                          │    + Vocoder v2             │
                          └─────────────┬─────────────┘
                                        │
                               ┌────────┴────────┐
                               ▼                  ▼
                       Translated Audio     Translated Text
                               │                  │
                       ┌───────┴───────┐   ┌──────┴──────┐
                       │   Playback    │   │  Tonal Eval │
                       │   to User     │   │  Logger     │
                       └───────────────┘   └─────────────┘
```

---

## Team Workstreams

This project is split into three independent workstreams. Each produces a section of the paper.

### Workstream 1 — Tonal Accuracy Evaluation
**Team size:** 1-2 (needs a Yoruba linguist or native speaker)

Build a tonal minimal pair dataset (500+ sentence pairs that differ only by tone), record them with native speakers, run them through SeamlessM4T v2, and measure how often the correct tonal meaning is preserved. Includes human evaluation by native speakers.

**Delivers:** First published S2ST tonal accuracy benchmark for Yoruba. Paper Section 4.

### Workstream 2 — Code-Switching Pipeline
**Team size:** 2-3

Build a language identification module for incoming audio, implement three routing strategies for mixed Yoruba-English input (segment-and-translate, pass-through, transcript-mediated), collect a 200+ utterance code-switched test set, and compare strategy performance.

**Delivers:** A system that handles real Nigerian mixed-language speech. Paper Section 5.

### Workstream 3 — Deployment Study
**Team size:** 2-3

Extend the web client with consent flows, task prompts, and rating forms. Deploy on cloud GPU. Run 20-40 participant pairs through healthcare, customer service, and conversation tasks. Measure task completion, not just translation quality.

**Delivers:** Real-world evidence of whether the system works. Paper Section 6.

See [docs/WORKSTREAMS.md](docs/WORKSTREAMS.md) for full details, deliverables, and step-by-step instructions for each workstream.

---

## Quick Start

```bash
# Clone
git clone https://github.com/Onyeocha-Keside/RTLT.git && cd RTLT

# Environment
python3.11 -m venv venv && source venv/bin/activate

# Dependencies
pip install -r requirements.txt

# Download model (~4GB, runs once)
python scripts/download_model.py

# Start server
python -m src.server
```

Open `http://localhost:8000` — speak English, hear Yoruba.

---

## Build Guide

The system is built in 8 steps. Each step has its own guide with working code, tests, and expected output.

| Step | Guide | What You Build |
|------|-------|----------------|
| 1 | [Environment Setup](docs/STEP_01_ENVIRONMENT.md) | Python, CUDA/MPS, dependencies, model download |
| 2 | [Model Integration](docs/STEP_02_MODEL.md) | Load SeamlessM4T v2, test all translation tasks |
| 3 | [Audio Pipeline](docs/STEP_03_AUDIO.md) | Voice activity detection, audio preprocessing |
| 4 | [Translation Service](docs/STEP_04_SERVICE.md) | Core service: VAD + model + session management |
| 5 | [WebSocket Server](docs/STEP_05_SERVER.md) | FastAPI server with real-time streaming API |
| 6 | [Web Client](docs/STEP_06_CLIENT.md) | Browser UI with mic capture and audio playback |
| 7 | [Deployment](docs/STEP_07_DEPLOY.md) | Docker, docker-compose, cloud deployment |
| 8 | [Optimization](docs/STEP_08_OPTIMIZE.md) | FP16, latency tuning, monitoring, scaling |

---

## Project Structure

```
RTLT/
├── README.md
├── requirements.txt
├── Makefile
├── Dockerfile
├── docker-compose.yml
│
├── docs/
│   ├── ARCHITECTURE.md             # System design and data flow
│   ├── RESEARCH.md                 # Paper outline, contributions, methodology
│   ├── WORKSTREAMS.md              # Team assignments and deliverables
│   ├── PRD.md                      # Product requirements
│   └── STEP_01-08_*.md             # Build guides
│
├── src/
│   ├── config.py                   # Configuration
│   ├── model.py                    # SeamlessM4T v2 wrapper
│   ├── audio.py                    # VAD + audio processing
│   ├── pipeline.py                 # Translation pipeline
│   ├── session.py                  # Session management
│   ├── server.py                   # FastAPI + WebSocket server
│   ├── language_id.py              # Language detection (WS2)
│   └── router.py                   # Code-switch routing (WS2)
│
├── static/
│   └── index.html                  # Web client
│
├── scripts/
│   ├── download_model.py           # Model download
│   ├── test_translation.py         # Smoke test
│   └── tonal_eval.py               # Tonal evaluation pipeline (WS1)
│
└── tests/
    ├── test_model.py
    ├── test_audio.py
    └── test_pipeline.py
```

---

## Technology

| Component | Technology |
|-----------|-----------|
| Translation model | SeamlessM4T v2 Large (2.3B params) + vocoder_v2 |
| Speech encoder | w2v-BERT 2.0 (self-supervised, 143 languages) |
| VAD | Silero VAD v5 |
| Server | FastAPI + uvicorn |
| Streaming | WebSocket (binary audio + JSON metadata) |
| Runtime | Python 3.11+, PyTorch 2.x, fairseq2 |
| Deployment | Docker, NVIDIA CUDA 12.x or Apple MPS |

### Hardware

| Environment | GPU | VRAM |
|-------------|-----|------|
| Development | Any CUDA GPU or Apple Silicon | 16GB+ |
| Production | A10G / A100 | 24GB+ |
| CPU-only (testing) | None | 32GB RAM |

### Performance Targets

| Metric | Target |
|--------|--------|
| End-to-end latency (P95) | < 500ms |
| Translation quality (BLEU) | > 20 (eng ↔ yor) |
| Speech quality (MOS) | > 3.5 |
| Concurrent sessions per GPU | ~50-100 |

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | System design, data flow, latency analysis, scaling |
| [Research Plan](docs/RESEARCH.md) | Paper outline, contributions, timeline, related work |
| [Workstreams](docs/WORKSTREAMS.md) | Team assignments, deliverables, step-by-step build instructions |
| [Product Requirements](docs/PRD.md) | Use cases, personas, KPIs |
| [Build Guide](docs/STEP_01_ENVIRONMENT.md) | Start here to build the system |

---

## Research Context

This work builds on [Seamless: Multilingual Expressive and Streaming Speech Translation](https://github.com/facebookresearch/seamless_communication) (Barrault et al., FAIR at Meta). SeamlessM4T v2 provides the foundation model. Our contributions are the tonal evaluation framework, code-switching pipeline, and deployment study — none of which exist in published literature for Yoruba.

Related work: MasakhaNER, AfriSpeech, IrokoBench, YorubaTTS, LinCE benchmark.

---

## License

Proprietary. All rights reserved.

SeamlessM4T v2 is released by Meta under [CC-BY-NC 4.0](https://github.com/facebookresearch/seamless_communication/blob/main/LICENSE).

---

**RTLT** — Breaking language barriers in real-time.
