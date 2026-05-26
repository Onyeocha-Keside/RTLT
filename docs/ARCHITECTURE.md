# RTLT System Architecture

**Version**: 2.0 — Seamless-based
**Status**: Implementation

---

## 1. Architecture Overview

RTLT is built on Meta's SeamlessM4T v2, a unified multilingual speech translation model. Instead of chaining separate ASR, NMT, and TTS models, a single model handles the full speech-to-speech translation pipeline.

### Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Unified Model** | One model replaces three — less latency, less error propagation |
| **Streaming-First** | WebSocket for real-time bidirectional audio |
| **Stateless Server** | Session state in memory (Redis for scale), services are horizontally scalable |
| **GPU-Optimized** | FP16 inference, batching, model warm-up |
| **Simple Stack** | FastAPI + PyTorch + Seamless — minimal dependencies |

---

## 2. Pipeline Comparison

### Before: Cascaded Pipeline (3 models)

```
Audio ──► Whisper (ASR) ──► NLLB (NMT) ──► VITS (TTS) ──► Audio
           ~200ms              ~100ms          ~150ms
                                                          Total: ~500-600ms

Problems:
  - ASR errors cascade into translation
  - Text bottleneck loses prosody, tone, emotion
  - Three models to load, manage, and optimize
  - Three inference passes on GPU
```

### Now: Unified Pipeline (1 model)

```
Audio ──► SeamlessM4T v2 (S2ST) ──► Audio
                ~250-350ms

Advantages:
  - Single model, single inference pass
  - Preserves speech characteristics through the pipeline
  - Fewer moving parts to break
  - Simpler deployment
```

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              RTLT Platform                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         Client Layer                                 │   │
│   │                                                                      │   │
│   │   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │   │
│   │   │  Web Client  │   │  Mobile App  │   │  API Client  │           │   │
│   │   │  (Browser)   │   │  (Future)    │   │  (REST/WS)   │           │   │
│   │   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘           │   │
│   └──────────┼──────────────────┼──────────────────┼───────────────────┘   │
│              │                  │                  │                       │
│              └──────────────────┼──────────────────┘                       │
│                                 │ WebSocket / REST                         │
│                                 ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        Server Layer                                  │  │
│   │                                                                      │  │
│   │   ┌──────────────────────────────────────────────────────────────┐  │  │
│   │   │                   FastAPI Application                         │  │  │
│   │   │                                                               │  │  │
│   │   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │  │  │
│   │   │   │  WebSocket   │  │    REST      │  │   Health     │      │  │  │
│   │   │   │  Handler     │  │  Endpoints   │  │   Check      │      │  │  │
│   │   │   └──────┬───────┘  └──────┬───────┘  └──────────────┘      │  │  │
│   │   └──────────┼─────────────────┼────────────────────────────────┘  │  │
│   │              │                 │                                    │  │
│   │              ▼                 ▼                                    │  │
│   │   ┌─────────────────────────────────────────────────────────────┐  │  │
│   │   │                 Translation Pipeline                         │  │  │
│   │   │                                                              │  │  │
│   │   │   ┌────────────┐  ┌─────────────────────┐  ┌────────────┐  │  │  │
│   │   │   │   Silero   │  │   SeamlessM4T v2    │  │   Audio    │  │  │  │
│   │   │   │    VAD     │─►│                     │─►│  Encoder   │  │  │  │
│   │   │   │            │  │  S2ST / S2TT / T2ST │  │  (PCM/Opus)│  │  │  │
│   │   │   └────────────┘  └─────────────────────┘  └────────────┘  │  │  │
│   │   └─────────────────────────────────────────────────────────────┘  │  │
│   │                                                                      │  │
│   │   ┌─────────────────────────────────────────────────────────────┐  │  │
│   │   │                  Session Manager                              │  │  │
│   │   │                                                               │  │  │
│   │   │   • Active sessions and their language pairs                 │  │  │
│   │   │   • Conversation context (last N turns)                      │  │  │
│   │   │   • Per-session configuration                                │  │  │
│   │   └─────────────────────────────────────────────────────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                       Model Layer                                     │   │
│   │                                                                       │   │
│   │   ┌─────────────────────────────┐  ┌─────────────────────────────┐  │   │
│   │   │     SeamlessM4T v2 Large    │  │       Vocoder v2            │  │   │
│   │   │                             │  │                             │  │   │
│   │   │  • 2.3B parameters          │  │  • Unit-to-waveform        │  │   │
│   │   │  • Speech encoder (w2vBERT) │  │  • 16kHz output            │  │   │
│   │   │  • Text decoder             │  │  • Natural prosody         │  │   │
│   │   │  • Unit decoder (T2U)       │  │                             │  │   │
│   │   │  • FP16 inference           │  │                             │  │   │
│   │   └─────────────────────────────┘  └─────────────────────────────┘  │   │
│   │                                                                       │   │
│   │   GPU Memory: ~8GB (FP16) for model + vocoder                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Data Flow

### Speech-to-Speech Translation (Primary Flow)

```
Time ──────────────────────────────────────────────────────────────────────►

Client                    Server                              Client
(Speaker)                                                     (Listener)
   │                                                              │
   │  Audio chunk (PCM 16kHz)                                     │
   │──────────────────►│                                          │
   │                   │                                          │
   │                   │  ┌─────────────────────────────────┐    │
   │                   │  │ 1. VAD: Is this speech?          │    │
   │                   │  │    (~10ms, Silero)               │    │
   │                   │  │                                   │    │
   │                   │  │ 2. Buffer until speech segment   │    │
   │                   │  │    complete (silence detected)    │    │
   │                   │  │                                   │    │
   │                   │  │ 3. SeamlessM4T v2 S2ST:          │    │
   │                   │  │    Audio(eng) → Audio(yor)       │    │
   │                   │  │    (~250-350ms, single pass)     │    │
   │                   │  │                                   │    │
   │                   │  │ 4. Return translated audio +     │    │
   │                   │  │    text metadata                  │    │
   │                   │  └─────────────────────────────────┘    │
   │                   │                                          │
   │                   │  JSON: {"text": "Bawo ni?", ...}        │
   │                   │─────────────────────────────────────────►│
   │                   │                                          │
   │                   │  Binary: translated audio (PCM)         │
   │                   │─────────────────────────────────────────►│
   │                                                              │
```

### Data Formats

| Point | Format | Details |
|-------|--------|---------|
| Client → Server | PCM Int16 | 16kHz, mono, little-endian, ~100ms chunks |
| VAD input | Float32 tensor | Normalized to [-1, 1] |
| Seamless input | Float32 tensor | 16kHz, from accumulated speech segment |
| Seamless output (text) | String | Translated text |
| Seamless output (audio) | Float32 tensor | Waveform at model sample rate |
| Server → Client (audio) | PCM Int16 | 16kHz, mono, little-endian |
| Server → Client (meta) | JSON | Transcript, translation, timing |

---

## 5. Component Details

### 5.1 SeamlessM4T v2 Model

The core of RTLT. A single model that handles all translation tasks.

**Internal architecture:**

```
┌────────────────────────────────────────────────────────────────┐
│                     SeamlessM4T v2 Large                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────┐       │
│  │              Speech Encoder (w2v-BERT 2.0)           │       │
│  │                                                      │       │
│  │  Input audio → Speech representations               │       │
│  │  • Self-supervised pre-trained on 4.5M hrs          │       │
│  │  • 600K hrs covering 143 languages                  │       │
│  │  • Yoruba included in pre-training data              │       │
│  └──────────────────────┬──────────────────────────────┘       │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────┐       │
│  │                   Text Decoder                       │       │
│  │                                                      │       │
│  │  Speech representations → Translated text           │       │
│  │  • Autoregressive text generation                   │       │
│  │  • 96 output languages                              │       │
│  └──────────────────────┬──────────────────────────────┘       │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────┐       │
│  │            Text-to-Unit Model (T2U)                  │       │
│  │                                                      │       │
│  │  Translated text → Discrete speech units            │       │
│  │  • Non-autoregressive for speed                     │       │
│  │  • Language-specific unit generation                │       │
│  └──────────────────────┬──────────────────────────────┘       │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────┐       │
│  │                  Vocoder v2                          │       │
│  │                                                      │       │
│  │  Discrete units → Waveform audio                    │       │
│  │  • HiFi-GAN based                                  │       │
│  │  • Natural prosody and intonation                   │       │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.2 Voice Activity Detection (Silero VAD)

Determines when the user is speaking vs. silent. This is critical for knowing when to send a complete utterance to Seamless.

```
Audio stream ──► Silero VAD ──► Speech segments
                    │
                    ├── speech_start: user began talking
                    ├── speech_ongoing: still talking
                    └── speech_end: silence detected → trigger translation
```

**Parameters:**
- Threshold: 0.5 (speech probability)
- Min speech duration: 250ms (ignore clicks/pops)
- Max silence duration: 500ms (pause before triggering)
- Window size: 512 samples (32ms at 16kHz)

### 5.3 Session Manager

Tracks active translation sessions and their state.

```
Session {
    id: "sess_abc123"
    source_lang: "eng"
    target_lang: "yor"
    created_at: timestamp
    audio_buffer: []
    is_speaking: false
    turn_count: 0
}
```

### 5.4 WebSocket Protocol

```
Client → Server:
  Binary frames: Raw PCM audio (16kHz, mono, int16)

Server → Client:
  JSON frames:
    {"type": "transcript", "text": "Hello", "lang": "eng"}
    {"type": "translation", "text": "Bawo ni", "lang": "yor"}
    {"type": "status", "state": "listening" | "translating" | "ready"}
    {"type": "error", "message": "..."}

  Binary frames: Translated audio (PCM 16kHz, mono, int16)
```

---

## 6. Latency Analysis

### Single-Pass Latency Budget

| Component | Time | Notes |
|-----------|------|-------|
| Network (client → server) | ~20ms | WebSocket, local/nearby server |
| Audio buffering | ~50ms | Minimum viable chunk for VAD |
| VAD processing | ~10ms | Silero VAD, very fast |
| Speech accumulation | Variable | Wait for end of utterance |
| SeamlessM4T v2 inference | ~250-350ms | Single pass S2ST, FP16, GPU |
| Audio encoding | ~5ms | Float32 → PCM Int16 |
| Network (server → client) | ~20ms | WebSocket binary frame |
| **Total (excl. speech time)** | **~355-455ms** | **After user stops speaking** |

### Comparison with Cascaded Pipeline

| Stage | Cascaded | Seamless |
|-------|----------|----------|
| ASR (Whisper) | 200ms | — |
| NMT (NLLB) | 100ms | — |
| TTS (VITS) | 150ms | — |
| SeamlessM4T v2 S2ST | — | 300ms |
| Overhead | 50ms | 50ms |
| **Total** | **500ms** | **350ms** |

---

## 7. Scaling Architecture

### Single Server (MVP)

```
┌─────────────────────────────────────┐
│           Single Server              │
│                                      │
│  FastAPI ──► Pipeline ──► Seamless  │
│                                      │
│  GPU: 1x A10G (24GB)               │
│  Concurrent sessions: ~50-100       │
└─────────────────────────────────────┘
```

### Multi-Server (Production)

```
            Load Balancer (nginx)
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐
   │ Server  │ │ Server  │ │ Server  │
   │  + GPU  │ │  + GPU  │ │  + GPU  │
   └─────────┘ └─────────┘ └─────────┘
        │           │           │
        └───────────┼───────────┘
                    │
               Redis (sessions)
```

### GPU Memory Budget

| Component | VRAM (FP16) |
|-----------|-------------|
| SeamlessM4T v2 Large | ~6GB |
| Vocoder v2 | ~500MB |
| Silero VAD | ~50MB (CPU) |
| Inference overhead | ~2-4GB |
| **Total** | **~8-10GB** |

---

## 8. Security

| Concern | Approach |
|---------|----------|
| Audio privacy | No audio stored after processing. Ephemeral in-memory only. |
| Transport | TLS for WebSocket (wss://) in production |
| Authentication | API key in WebSocket handshake headers |
| Rate limiting | Per-key connection limits |
| Input validation | Audio length limits, format validation |

---

## 9. Failure Modes

| Failure | Detection | Recovery |
|---------|-----------|----------|
| Model inference error | Exception in predict() | Return error JSON, keep session alive |
| GPU out of memory | CUDA OOM exception | Reject new sessions, alert |
| WebSocket disconnect | Connection close event | Clean up session state |
| Invalid audio format | Decode failure | Return error, request valid format |
| Model not loaded | Health check fails | Block traffic until warm |

---

## 10. Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Model | SeamlessM4T v2 + vocoder_v2 | Translation |
| ML Runtime | PyTorch 2.x, fairseq2 | Model inference |
| VAD | Silero VAD | Speech detection |
| Server | FastAPI + uvicorn | HTTP + WebSocket |
| Deployment | Docker, docker-compose | Containerization |
| Monitoring | Prometheus + Grafana | Metrics |
| GPU | CUDA 12.x or Apple MPS | Acceleration |
