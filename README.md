# RTLT — Real-Time Language Translation

**Streaming voice translation infrastructure for Nigerian languages.**

RTLT is a speech-to-speech translation platform enabling live, bidirectional voice communication between English and Nigerian languages (Yoruba, Igbo, Hausa, Pidgin). Built as API-first infrastructure — not a consumer app — designed for integration into call centers, healthcare platforms, logistics systems, and any product that needs real-time cross-language voice communication.

**Target end-to-end latency: < 600ms.**

---

## The Problem

Nigeria has 500+ languages. Business, healthcare, and government services operate primarily in English, but most Nigerians are more fluent in their native language. Existing translation tools are text-only, batch-oriented, and don't support Nigerian languages as first-class citizens.

RTLT solves this at the infrastructure layer: a streaming pipeline that captures speech, transcribes it, translates it, and synthesizes natural speech output — all in real-time with sub-sentence latency.

---

## How It Works

```
[Audio In] → [VAD] → [ASR] → [Translation] → [TTS] → [Audio Out]
   Stream    Segment  Transcribe  Translate   Synthesize  Stream
   Capture   Speech   to Text     Text        to Speech   Output
```

| Stage | What It Does | Target Latency |
|-------|-------------|----------------|
| Audio Capture | WebSocket/WebRTC ingestion | < 50ms |
| VAD | Silero VAD — detects speech, filters noise | < 20ms |
| ASR | Whisper / Wav2Vec2 — transcribes to text | < 200ms |
| Translation | NLLB / mBART — translates between language pairs | < 100ms |
| TTS | VITS — synthesizes natural speech | < 150ms |
| Network/Buffer | Delivery overhead | < 80ms |
| **End-to-End** | | **< 600ms** |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        RTLT Platform                          │
│                                                               │
│  Clients ──▶ API Gateway ──▶ Session Manager                 │
│  (Web,        (Auth,          (State,                         │
│   Mobile,      Rate Limit,     Language                       │
│   IoT)         Routing)        Pairing)                       │
│                    │                                          │
│                    ▼                                          │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              Translation Pipeline                       │  │
│  │                                                         │  │
│  │  Audio ──▶ ASR ──▶ NMT ──▶ TTS                         │  │
│  │  (VAD,     (Whisper,  (NLLB,    (VITS,                  │  │
│  │   Noise)    Wav2Vec)   mBART)    FastSpeech)            │  │
│  └────────────────────────────────────────────────────────┘  │
│                    │                                          │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Model Serving (Triton) │ Kafka │ Redis │ Prometheus   │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## Supported Languages

| Language | Code | ASR | Translation | TTS |
|----------|------|-----|-------------|-----|
| English | `en` | Whisper | — | VITS |
| Yoruba | `yo` | Fine-tuned Whisper / Wav2Vec2 | NLLB | VITS |
| Igbo | `ig` | Fine-tuned Whisper / Wav2Vec2 | NLLB | VITS |
| Hausa | `ha` | Fine-tuned Whisper / Wav2Vec2 | NLLB | VITS |
| Nigerian Pidgin | `pcm` | Fine-tuned Whisper / Wav2Vec2 | NLLB | VITS |

---

## Use Cases

| Domain | Example |
|--------|---------|
| **Customer Support** | Call center agent speaks English, customer speaks Yoruba — both hear their own language in real-time |
| **Healthcare** | Patient describes symptoms in Igbo to an English-speaking doctor |
| **Logistics** | Delivery driver and customer communicate across language barriers |
| **Financial Services** | Banking support in native languages |
| **Public Services** | Government services accessible in any Nigerian language |
| **Education** | Content delivery and classroom interaction in local languages |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Python 3.11+, PyTorch 2.x, ONNX Runtime |
| **ASR Models** | Whisper, Wav2Vec2, Conformer |
| **Translation** | NLLB, mBART (fine-tuned) |
| **TTS Models** | VITS, FastSpeech2 + HiFi-GAN |
| **Model Serving** | NVIDIA Triton, TorchServe |
| **Streaming** | WebSocket, WebRTC, gRPC |
| **API** | FastAPI |
| **Message Queue** | Apache Kafka, Redis Streams |
| **Orchestration** | Kubernetes, Helm |
| **Monitoring** | Prometheus, Grafana, Jaeger |
| **ML Pipeline** | MLflow, DVC, Weights & Biases |

---

## API

**WebSocket streaming translation:**
```javascript
const ws = new WebSocket('wss://api.rtlt.io/v1/translate/stream');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'config',
    source_language: 'yo',
    target_language: 'en',
    voice: 'en-ng-female-1',
    domain: 'healthcare'
  }));
};

// Send audio chunks
mediaRecorder.ondataavailable = (e) => ws.send(e.data);

// Receive translated audio
ws.onmessage = (event) => {
  if (event.data instanceof Blob) {
    audioContext.decodeAudioData(event.data, playAudio);
  }
};
```

**REST translation:**
```bash
curl -X POST https://api.rtlt.io/v1/translate/speech \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: audio/wav" \
  -H "X-Source-Language: yo" \
  -H "X-Target-Language: en" \
  --data-binary @input.wav \
  -o output.wav
```

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| `WS` | `/v1/translate/stream` | Bidirectional streaming translation |
| `POST` | `/v1/translate/speech` | Single audio file translation |
| `POST` | `/v1/transcribe` | Speech-to-text only |
| `POST` | `/v1/synthesize` | Text-to-speech only |
| `GET` | `/v1/languages` | Supported languages |
| `GET` | `/v1/voices` | Available TTS voices |

---

## Project Structure

```
rtlt/
├── docs/
│   ├── ARCHITECTURE.md      # Detailed system architecture
│   └── PRD.md               # Product requirements document
├── src/
│   ├── api/                 # FastAPI application + WebSocket handlers
│   ├── asr/                 # Speech-to-text (Whisper, Wav2Vec2)
│   ├── translation/         # Neural machine translation (NLLB, mBART)
│   ├── tts/                 # Text-to-speech (VITS, FastSpeech2)
│   ├── audio/               # VAD, noise reduction, audio chunking
│   ├── pipeline/            # Pipeline orchestration + streaming
│   └── common/              # Shared utilities
├── models/                  # Model weights
├── configs/                 # Configuration files
├── tests/                   # Test suite
├── deployments/
│   ├── docker/              # Dockerfiles
│   └── kubernetes/          # Helm charts
└── pyproject.toml
```

---

## Development Roadmap

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **1 — Foundation** | English ↔ Yoruba MVP | End-to-end streaming pipeline, < 800ms latency |
| **2 — Production** | All 4 languages, domain adaptation | Kubernetes deployment, 1000 concurrent sessions |
| **3 — Platform** | SDKs, developer portal, edge deployment | Python/JS/Mobile SDKs, offline-capable |
| **4 — Scale** | 20+ African languages, multi-region | Continental coverage |

---

## Running Locally

```bash
git clone https://github.com/Onyeocha-Keside/RTLT.git
cd rtlt

python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"

# Download minimal models (English + Yoruba)
python scripts/download_models.py --languages en,yo --size small

# Run development server
python -m src.api.main --reload
```

---

## License

Proprietary. All rights reserved.
