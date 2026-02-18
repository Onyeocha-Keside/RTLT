# RTLT — Real-Time Language Translation

**Real-time, bidirectional voice translation infrastructure for Nigerian languages.**

RTLT is a foundational voice AI platform enabling live speech-to-speech translation between English and Nigerian languages (Yoruba, Igbo, Hausa, Pidgin). Built for low-latency, streaming-first communication at enterprise scale.

---

## Product Overview

RTLT provides core translation infrastructure for real-time voice communication across language barriers. The system captures speech, transcribes it, translates it, and synthesizes natural speech output — all in real-time with minimal latency.

### What RTLT Does

- **Live Voice Translation**: Speaker talks in Yoruba → Listener hears English (and vice versa)
- **Bidirectional Communication**: Seamless two-way conversations across languages
- **Streaming Processing**: No waiting for complete sentences — translation flows continuously
- **Nigerian Language Focus**: Purpose-built for Yoruba, Igbo, Hausa, and Nigerian Pidgin
- **API-First Platform**: Every capability exposed as a developer-consumable API

### What RTLT Is Not

- Not a consumer app (it's infrastructure)
- Not a batch translation service (it's real-time)
- Not English-only (Nigerian languages are first-class citizens)

---

## Use Cases

### Primary Applications

| Domain | Use Case |
|--------|----------|
| **Customer Support** | Call center agents speaking English, customers speaking native languages |
| **Business Communication** | Cross-language meetings, negotiations, and partnerships |
| **Logistics & Delivery** | Drivers and customers communicating across language barriers |
| **Healthcare** | Patients describing symptoms in native language to English-speaking doctors |
| **Public Services** | Government services accessible in any Nigerian language |
| **Education** | Content delivery and interaction in local languages |
| **Financial Services** | Banking and fintech support in native languages |

### Integration Scenarios

- **Telecom Call Centers**: Plug into existing PBX/VoIP infrastructure
- **Mobile Apps**: SDK integration for in-app translation
- **Web Platforms**: WebRTC-based real-time translation
- **Enterprise Telephony**: SIP trunk integration
- **IoT Devices**: Edge deployment for offline-capable translation

---

## System Overview

RTLT operates as a streaming pipeline that processes audio in real-time:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RTLT Translation Pipeline                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [Audio In] → [VAD] → [ASR] → [Translation] → [TTS] → [Audio Out]          │
│       ↓          ↓        ↓          ↓            ↓          ↓               │
│    Stream    Segment  Transcribe  Translate   Synthesize  Stream            │
│    Capture   Speech   to Text     Text        to Speech   Output            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Pipeline Stages

1. **Audio Capture & Streaming**: Real-time audio ingestion via WebSocket/WebRTC
2. **Voice Activity Detection (VAD)**: Identifies speech segments, filters silence/noise
3. **Speech-to-Text (ASR)**: Transcribes audio to text in source language
4. **Neural Machine Translation (NMT)**: Translates text between language pairs
5. **Text-to-Speech (TTS)**: Synthesizes natural speech in target language
6. **Audio Output Streaming**: Delivers translated audio to listener

### Latency Budget

| Stage | Target Latency |
|-------|----------------|
| Audio Capture | < 50ms |
| VAD Processing | < 20ms |
| ASR Inference | < 200ms |
| Translation | < 100ms |
| TTS Synthesis | < 150ms |
| Network/Buffering | < 80ms |
| **End-to-End** | **< 600ms** |

---

## Architecture Summary

### Core Services

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              RTLT Architecture                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────┐     ┌─────────────────────────────────────────────────────┐ │
│  │   Clients   │     │                  API Gateway                        │ │
│  │  (Mobile,   │────▶│  • Authentication    • Rate Limiting                │ │
│  │   Web, IoT) │     │  • Request Routing   • Protocol Translation         │ │
│  └─────────────┘     └─────────────────────────────────────────────────────┘ │
│                                        │                                      │
│         ┌──────────────────────────────┼──────────────────────────────┐      │
│         ▼                              ▼                              ▼      │
│  ┌─────────────┐              ┌─────────────┐              ┌─────────────┐   │
│  │   Session   │              │   Stream    │              │   Model     │   │
│  │   Manager   │              │   Router    │              │   Registry  │   │
│  │             │              │             │              │             │   │
│  │ • Sessions  │              │ • WebSocket │              │ • Versions  │   │
│  │ • State     │              │ • WebRTC    │              │ • Configs   │   │
│  │ • Pairing   │              │ • gRPC      │              │ • A/B Test  │   │
│  └─────────────┘              └─────────────┘              └─────────────┘   │
│                                        │                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                        Translation Pipeline                             │  │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────────┐   ┌─────────┐            │  │
│  │  │  Audio  │   │   ASR   │   │ Translation │   │   TTS   │            │  │
│  │  │ Process │──▶│ Engine  │──▶│   Engine    │──▶│ Engine  │            │  │
│  │  │         │   │         │   │             │   │         │            │  │
│  │  │ • VAD   │   │ • Eng   │   │ • NMT       │   │ • Eng   │            │  │
│  │  │ • Noise │   │ • Yor   │   │ • Context   │   │ • Yor   │            │  │
│  │  │ • Chunk │   │ • Ibo   │   │ • Domain    │   │ • Ibo   │            │  │
│  │  └─────────┘   │ • Hau   │   │             │   │ • Hau   │            │  │
│  │                │ • Pcm   │   │             │   │ • Pcm   │            │  │
│  │                └─────────┘   └─────────────┘   └─────────┘            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                        │                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                         Infrastructure Layer                            │  │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐           │  │
│  │  │   Model   │  │   Queue   │  │   Cache   │  │  Metrics  │           │  │
│  │  │  Serving  │  │  (Kafka)  │  │  (Redis)  │  │  (Prom)   │           │  │
│  │  │ (Triton)  │  │           │  │           │  │           │           │  │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technologies |
|-------|-------------|
| **Runtime** | Python 3.11+, PyTorch 2.x, ONNX Runtime |
| **Model Serving** | NVIDIA Triton, TorchServe, vLLM |
| **Streaming** | WebSocket, WebRTC, gRPC Streaming |
| **Message Queue** | Apache Kafka, Redis Streams |
| **API Gateway** | Kong / Envoy |
| **Orchestration** | Kubernetes, Helm |
| **Monitoring** | Prometheus, Grafana, Jaeger |
| **ML Pipeline** | MLflow, DVC, Weights & Biases |

---

## Core Components

### 1. Audio Processing Module (`/src/audio`)

Handles real-time audio capture, preprocessing, and streaming.

**Capabilities:**
- WebSocket/WebRTC audio ingestion
- Voice Activity Detection (VAD) using Silero VAD
- Noise reduction and audio enhancement
- Audio chunking and buffering
- Sample rate conversion and normalization

**Key Files:**
```
src/audio/
├── capture.py          # Audio stream capture
├── vad.py              # Voice activity detection
├── preprocessing.py    # Noise reduction, normalization
├── chunker.py          # Audio segmentation
└── codecs.py           # Encoding/decoding (Opus, PCM)
```

### 2. ASR Engine (`/src/asr`)

Speech-to-text transcription with support for English and Nigerian languages.

**Capabilities:**
- Streaming ASR with partial results
- Multi-language support (English, Yoruba, Igbo, Hausa, Pidgin)
- Speaker diarization
- Punctuation and capitalization restoration
- Code-switching detection (mixed language handling)

**Models:**
- **English**: Whisper, Conformer-based models
- **Nigerian Languages**: Fine-tuned Whisper, custom Wav2Vec2 models

**Key Files:**
```
src/asr/
├── engine.py           # ASR orchestration
├── streaming.py        # Streaming transcription
├── models/
│   ├── whisper.py      # Whisper integration
│   ├── wav2vec.py      # Wav2Vec2 models
│   └── conformer.py    # Conformer models
├── languages/
│   ├── english.py
│   ├── yoruba.py
│   ├── igbo.py
│   ├── hausa.py
│   └── pidgin.py
└── postprocess.py      # Text normalization
```

### 3. Translation Engine (`/src/translation`)

Neural machine translation between English and Nigerian languages.

**Capabilities:**
- Bidirectional translation (English ↔ Nigerian languages)
- Context-aware translation (conversation history)
- Domain adaptation (healthcare, business, logistics)
- Low-latency inference with batching
- Graceful degradation for unknown terms

**Models:**
- Transformer-based NMT (NLLB, mBART fine-tuned)
- Custom domain-specific models

**Key Files:**
```
src/translation/
├── engine.py           # Translation orchestration
├── nmt.py              # Neural MT inference
├── context.py          # Conversation context handling
├── domain.py           # Domain adaptation
├── models/
│   ├── nllb.py         # NLLB integration
│   ├── mbart.py        # mBART models
│   └── custom.py       # Custom trained models
└── glossary.py         # Domain-specific terminology
```

### 4. TTS Engine (`/src/tts`)

Natural speech synthesis in multiple languages.

**Capabilities:**
- Low-latency speech generation
- Multiple voice options per language
- Prosody and tone control
- Streaming audio output
- SSML support for fine-grained control

**Models:**
- VITS / VITS2 for natural synthesis
- FastSpeech2 + HiFi-GAN for speed
- Custom voices trained on Nigerian language data

**Key Files:**
```
src/tts/
├── engine.py           # TTS orchestration
├── synthesis.py        # Speech generation
├── voices/
│   ├── english.py
│   ├── yoruba.py
│   ├── igbo.py
│   ├── hausa.py
│   └── pidgin.py
├── prosody.py          # Intonation control
└── streaming.py        # Chunked audio output
```

### 5. Pipeline Orchestrator (`/src/pipeline`)

Coordinates the end-to-end translation flow.

**Capabilities:**
- Pipeline stage orchestration
- Streaming data flow management
- Error handling and recovery
- Latency monitoring and optimization
- A/B testing support

**Key Files:**
```
src/pipeline/
├── orchestrator.py     # Pipeline coordination
├── stages.py           # Stage definitions
├── streaming.py        # Stream management
├── routing.py          # Dynamic routing
└── fallback.py         # Error recovery
```

### 6. API Layer (`/src/api`)

RESTful and streaming APIs for all platform capabilities.

**Endpoints:**
- `POST /v1/translate/speech` — Single audio translation
- `WS /v1/translate/stream` — Bidirectional streaming translation
- `POST /v1/transcribe` — Speech-to-text only
- `POST /v1/synthesize` — Text-to-speech only
- `GET /v1/languages` — Supported languages
- `GET /v1/voices` — Available TTS voices

**Key Files:**
```
src/api/
├── main.py             # FastAPI application
├── routes/
│   ├── translate.py    # Translation endpoints
│   ├── transcribe.py   # ASR endpoints
│   ├── synthesize.py   # TTS endpoints
│   └── health.py       # Health checks
├── websocket.py        # WebSocket handlers
├── middleware/
│   ├── auth.py         # Authentication
│   ├── rate_limit.py   # Rate limiting
│   └── logging.py      # Request logging
└── schemas.py          # Pydantic models
```

---

## API Vision

### Design Principles

1. **Streaming-First**: All APIs support streaming for real-time use cases
2. **Language-Agnostic**: Consistent interface regardless of language pair
3. **Graceful Degradation**: Always return something useful, even if partial
4. **Observable**: Every request is traceable end-to-end
5. **Versioned**: Breaking changes only in major versions

### API Examples

**WebSocket Streaming Translation:**
```javascript
const ws = new WebSocket('wss://api.rtlt.io/v1/translate/stream');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'config',
    source_language: 'yo',      // Yoruba
    target_language: 'en',      // English
    voice: 'en-ng-female-1',    // Nigerian English voice
    domain: 'healthcare'
  }));
};

// Send audio chunks
mediaRecorder.ondataavailable = (e) => {
  ws.send(e.data);  // Binary audio data
};

// Receive translated audio
ws.onmessage = (event) => {
  if (event.data instanceof Blob) {
    audioContext.decodeAudioData(event.data, playAudio);
  } else {
    const msg = JSON.parse(event.data);
    // Partial transcription, translation, metadata
  }
};
```

**REST Translation:**
```bash
curl -X POST https://api.rtlt.io/v1/translate/speech \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: audio/wav" \
  -H "X-Source-Language: yo" \
  -H "X-Target-Language: en" \
  --data-binary @input.wav \
  -o output.wav
```

---

## Setup Philosophy

### Development Environment

RTLT is designed to run locally for development with minimal setup:

```bash
# Clone and setup
git clone https://github.com/your-org/rtlt.git
cd rtlt

# Install dependencies
python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"

# Download minimal models (English + Yoruba)
python scripts/download_models.py --languages en,yo --size small

# Run development server
python -m src.api.main --reload
```

### Production Deployment

Production deployments use Kubernetes with GPU node pools:

```bash
# Deploy to Kubernetes
helm install rtlt ./deployments/helm/rtlt \
  --set replicas.asr=3 \
  --set replicas.translation=2 \
  --set replicas.tts=3 \
  --set gpu.enabled=true
```

### Edge Deployment

For low-latency edge scenarios:

```bash
# Build edge container
docker build -f deployments/docker/Dockerfile.edge -t rtlt-edge .

# Deploy with quantized models
docker run -d --gpus all \
  -e MODELS=quantized \
  -e LANGUAGES=en,yo \
  rtlt-edge
```

---

## Development Roadmap

### Phase 1: Foundation (MVP)

**Objective**: Prove core technology works end-to-end

| Component | Deliverable |
|-----------|-------------|
| Audio Pipeline | VAD, streaming capture, Opus codec support |
| ASR | English + Yoruba transcription (Whisper-based) |
| Translation | English ↔ Yoruba NMT (NLLB fine-tuned) |
| TTS | English + Yoruba synthesis (VITS) |
| API | WebSocket streaming endpoint |
| Infrastructure | Docker Compose local stack |

**Success Criteria**:
- End-to-end latency < 800ms
- WER < 25% for Yoruba ASR
- BLEU > 20 for English ↔ Yoruba
- MOS > 3.5 for TTS quality

### Phase 2: Production Ready

**Objective**: Scale to production workloads

| Component | Deliverable |
|-----------|-------------|
| ASR | Add Igbo, Hausa, Pidgin support |
| Translation | Domain-adapted models (healthcare, business) |
| TTS | Multiple voices per language |
| API | REST API, authentication, rate limiting |
| Infrastructure | Kubernetes deployment, GPU autoscaling |
| Monitoring | Metrics, logging, alerting |

**Success Criteria**:
- End-to-end latency < 600ms
- 99.9% uptime
- Support 1000 concurrent sessions
- WER < 20% across all languages

### Phase 3: Platform

**Objective**: Enable third-party developers

| Component | Deliverable |
|-----------|-------------|
| SDK | Python, JavaScript, Mobile SDKs |
| API | Developer portal, API keys, usage analytics |
| Models | Custom model training pipeline |
| Edge | Offline-capable edge deployment |
| Enterprise | SSO, audit logs, SLAs |

**Success Criteria**:
- 100+ active API integrations
- SDK adoption in major frameworks
- Custom model training < 24 hours
- Enterprise certifications (SOC2, ISO 27001)

### Phase 4: Scale

**Objective**: Continental expansion

| Component | Deliverable |
|-----------|-------------|
| Languages | Expand to 20+ African languages |
| Models | State-of-the-art accuracy |
| Infrastructure | Multi-region deployment |
| Platform | Marketplace for voices and domains |

---

## MVP Scope

### In Scope

- **Languages**: English ↔ Yoruba (bidirectional)
- **Audio**: WebSocket streaming, Opus/PCM codecs
- **ASR**: Real-time transcription with partial results
- **Translation**: Sentence-level NMT
- **TTS**: Single voice per language
- **API**: WebSocket streaming endpoint
- **Deployment**: Docker Compose for local, single-node cloud

### Out of Scope (MVP)

- Multiple Nigerian languages (Phase 2)
- REST API (Phase 2)
- Authentication/billing (Phase 2)
- Mobile SDKs (Phase 3)
- Custom voice training (Phase 3)
- Edge deployment (Phase 3)
- Multi-region (Phase 4)

### MVP Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         MVP Stack                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Client (Web)                                                   │
│      │                                                          │
│      ▼ WebSocket                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    FastAPI Server                        │   │
│  │  ┌─────────┐  ┌───────────┐  ┌──────┐  ┌─────────────┐  │   │
│  │  │  Audio  │─▶│    ASR    │─▶│  NMT │─▶│     TTS     │  │   │
│  │  │ Process │  │ (Whisper) │  │(NLLB)│  │   (VITS)    │  │   │
│  │  └─────────┘  └───────────┘  └──────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│      │                                                          │
│      ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   GPU (CUDA/MPS)                         │   │
│  │         Models loaded in memory for inference            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Scaling Vision

### Horizontal Scaling

```
                    Load Balancer
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌─────────┐     ┌─────────┐     ┌─────────┐
    │ Gateway │     │ Gateway │     │ Gateway │
    │   Pod   │     │   Pod   │     │   Pod   │
    └────┬────┘     └────┬────┘     └────┬────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                   Kafka / Redis
                         │
    ┌────────────────────┼────────────────────┐
    │                    │                    │
    ▼                    ▼                    ▼
┌────────┐          ┌────────┐          ┌────────┐
│  ASR   │          │  NMT   │          │  TTS   │
│ Pool   │          │ Pool   │          │ Pool   │
│(GPU×N) │          │(GPU×N) │          │(GPU×N) │
└────────┘          └────────┘          └────────┘
```

### Capacity Planning

| Concurrent Sessions | ASR Pods | NMT Pods | TTS Pods | GPU Count |
|---------------------|----------|----------|----------|-----------|
| 100 | 2 | 1 | 2 | 5 |
| 1,000 | 10 | 5 | 10 | 25 |
| 10,000 | 50 | 25 | 50 | 125 |
| 100,000 | 200 | 100 | 200 | 500 |

### Cost Optimization Strategies

1. **Model Quantization**: INT8/INT4 inference for 2-4x throughput
2. **Batching**: Dynamic batching for efficient GPU utilization
3. **Caching**: Cache common phrases and translations
4. **Spot Instances**: Use spot/preemptible for non-critical workloads
5. **Edge Offload**: Push inference to edge for latency-sensitive deployments

---

## Repository Structure

```
rtlt/
├── README.md                   # This file
├── docs/
│   ├── ARCHITECTURE.md         # Detailed system architecture
│   ├── PRD.md                  # Product requirements document
│   ├── API.md                  # API specification
│   └── DEPLOYMENT.md           # Deployment guide
├── src/
│   ├── api/                    # FastAPI application
│   ├── asr/                    # Speech-to-text engine
│   ├── tts/                    # Text-to-speech engine
│   ├── translation/            # Neural machine translation
│   ├── pipeline/               # Pipeline orchestration
│   ├── audio/                  # Audio processing
│   ├── streaming/              # Streaming infrastructure
│   └── common/                 # Shared utilities
├── models/                     # Model weights (git-lfs or external)
├── configs/                    # Configuration files
├── tests/                      # Test suite
├── scripts/                    # Utility scripts
├── deployments/
│   ├── docker/                 # Dockerfiles
│   └── kubernetes/             # Helm charts
├── pyproject.toml              # Python project config
└── Makefile                    # Common tasks
```

---

## Contributing

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for development guidelines.

## License

Proprietary. All rights reserved.

---

**RTLT** — Breaking language barriers in real-time.
