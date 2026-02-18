# RTLT System Architecture

**Version**: 1.0
**Status**: Design Phase
**Last Updated**: 2024

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [End-to-End Pipeline Flow](#2-end-to-end-pipeline-flow)
3. [Component Architecture](#3-component-architecture)
4. [Streaming Architecture](#4-streaming-architecture)
5. [Data Flow](#5-data-flow)
6. [Service Boundaries](#6-service-boundaries)
7. [Model Serving Architecture](#7-model-serving-architecture)
8. [Latency Optimization](#8-latency-optimization)
9. [Cloud & Edge Deployment](#9-cloud--edge-deployment)
10. [API Gateway Design](#10-api-gateway-design)
11. [Real-Time Communication Layer](#11-real-time-communication-layer)
12. [Security Architecture](#12-security-architecture)
13. [Observability](#13-observability)
14. [Failure Modes & Recovery](#14-failure-modes--recovery)

---

## 1. Architecture Overview

RTLT is designed as a **streaming-first, microservices-based** voice translation platform. The architecture prioritizes:

- **Ultra-low latency** (< 600ms end-to-end)
- **Horizontal scalability** (10K+ concurrent sessions)
- **Language extensibility** (plug-in new languages without core changes)
- **Deployment flexibility** (cloud, edge, hybrid)

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                 RTLT Platform                                     │
├──────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Client Layer                                       │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │ │
│  │  │  Mobile  │  │   Web    │  │   IoT    │  │   SIP    │  │  WebRTC  │       │ │
│  │  │   Apps   │  │  Client  │  │ Devices  │  │  Trunk   │  │  Client  │       │ │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │ │
│  └───────┼─────────────┼─────────────┼─────────────┼─────────────┼─────────────┘ │
│          │             │             │             │             │               │
│          └─────────────┴─────────────┼─────────────┴─────────────┘               │
│                                      ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Edge Layer (Optional)                              │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐    │ │
│  │  │                    Edge Inference Nodes                              │    │ │
│  │  │        (Low-latency, offline-capable, quantized models)             │    │ │
│  │  └─────────────────────────────────────────────────────────────────────┘    │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                            │
│                                      ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Gateway Layer                                      │ │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                    │ │
│  │  │  API Gateway  │  │  WebSocket    │  │   WebRTC      │                    │ │
│  │  │   (REST)      │  │   Gateway     │  │   Gateway     │                    │ │
│  │  │               │  │               │  │   (TURN/STUN) │                    │ │
│  │  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘                    │ │
│  └──────────┼──────────────────┼──────────────────┼────────────────────────────┘ │
│             │                  │                  │                              │
│             └──────────────────┼──────────────────┘                              │
│                                ▼                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                        Orchestration Layer                                   │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │ │
│  │  │   Session    │  │   Pipeline   │  │    Stream    │  │    Model     │     │ │
│  │  │   Manager    │  │ Orchestrator │  │    Router    │  │   Registry   │     │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                            │
│                                      ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                         Processing Layer                                     │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │ │
│  │  │    Audio     │  │     ASR      │  │ Translation  │  │     TTS      │     │ │
│  │  │  Processor   │  │   Service    │  │   Service    │  │   Service    │     │ │
│  │  │              │  │              │  │              │  │              │     │ │
│  │  │  • VAD       │  │  • Whisper   │  │  • NLLB      │  │  • VITS      │     │ │
│  │  │  • Denoise   │  │  • Wav2Vec2  │  │  • mBART     │  │  • FastSpeech│     │ │
│  │  │  • Chunk     │  │  • Custom    │  │  • Custom    │  │  • Custom    │     │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
│                                      │                                            │
│                                      ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │                       Infrastructure Layer                                   │ │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐ │ │
│  │  │   Model   │  │   Event   │  │   State   │  │  Object   │  │  Metrics  │ │ │
│  │  │  Serving  │  │   Stream  │  │   Store   │  │  Storage  │  │  & Logs   │ │ │
│  │  │ (Triton)  │  │  (Kafka)  │  │  (Redis)  │  │   (S3)    │  │ (Prom/ELK)│ │ │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘  └───────────┘ │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Streaming-First** | All components process data as streams, not batches |
| **Stateless Services** | Session state externalized to Redis; services are horizontally scalable |
| **Event-Driven** | Kafka for async communication; enables decoupling and replay |
| **GPU-Optimized** | Batch inference, model parallelism, quantization |
| **Observable** | Every request traced end-to-end with correlation IDs |
| **Graceful Degradation** | Fallback strategies at every layer |

---

## 2. End-to-End Pipeline Flow

### Translation Pipeline Sequence

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           Translation Pipeline Flow                                  │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│  Time ──────────────────────────────────────────────────────────────────────────▶   │
│                                                                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐      │
│  │  Client  │    │  Audio   │    │   ASR    │    │   NMT    │    │   TTS    │      │
│  │          │    │ Process  │    │          │    │          │    │          │      │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘      │
│       │               │               │               │               │             │
│       │ Audio Chunk   │               │               │               │             │
│       │──────────────▶│               │               │               │             │
│       │               │ VAD + Denoise │               │               │             │
│       │               │──────────────▶│               │               │             │
│       │               │               │               │               │             │
│       │               │               │ Partial Text  │               │             │
│       │               │               │ (streaming)   │               │             │
│       │               │               │──────────────▶│               │             │
│       │               │               │               │               │             │
│       │               │               │               │ Translated    │             │
│       │               │               │               │ Text          │             │
│       │               │               │               │──────────────▶│             │
│       │               │               │               │               │             │
│       │               │               │               │               │ Audio       │
│       │◀──────────────┼───────────────┼───────────────┼───────────────│ Stream      │
│       │               │               │               │               │             │
│       │               │               │               │               │             │
│  ┌────┴─────┐    ┌────┴─────┐    ┌────┴─────┐    ┌────┴─────┐    ┌────┴─────┐      │
│  │  ~50ms   │    │  ~70ms   │    │  ~200ms  │    │  ~100ms  │    │  ~150ms  │      │
│  │ (stream) │    │ (process)│    │(inference)│   │(inference)│   │(synthesis)│     │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘      │
│                                                                                      │
│  Total End-to-End Latency Target: < 600ms                                           │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### Detailed Stage Breakdown

#### Stage 1: Audio Ingestion (Target: < 50ms)

```python
# Conceptual flow
async def audio_ingestion(websocket: WebSocket):
    """
    Receives audio chunks from client, buffers, and forwards to processing.
    """
    buffer = AudioBuffer(
        sample_rate=16000,
        chunk_duration_ms=100,  # 100ms chunks
        format='opus'
    )

    async for audio_chunk in websocket.iter_bytes():
        # Decode Opus to PCM
        pcm_data = opus_decode(audio_chunk)

        # Add to buffer
        buffer.append(pcm_data)

        # Forward to VAD when buffer threshold reached
        if buffer.ready():
            await audio_processor.process(buffer.flush())
```

#### Stage 2: Audio Processing (Target: < 70ms)

```python
class AudioProcessor:
    def __init__(self):
        self.vad = SileroVAD(threshold=0.5)
        self.denoiser = DeepFilterNet()
        self.normalizer = AudioNormalizer(target_db=-20)

    async def process(self, audio: np.ndarray) -> ProcessedAudio:
        # Voice Activity Detection
        speech_segments = self.vad.detect(audio)

        if not speech_segments:
            return ProcessedAudio(is_speech=False)

        # Noise reduction
        clean_audio = self.denoiser.enhance(audio)

        # Normalize volume
        normalized = self.normalizer.normalize(clean_audio)

        return ProcessedAudio(
            audio=normalized,
            is_speech=True,
            segments=speech_segments
        )
```

#### Stage 3: ASR Inference (Target: < 200ms)

```python
class ASREngine:
    def __init__(self, language: str):
        self.model = self.load_model(language)
        self.streaming_context = StreamingContext()

    async def transcribe_streaming(
        self,
        audio: ProcessedAudio
    ) -> AsyncIterator[TranscriptionResult]:
        """
        Streaming ASR with partial results.
        """
        # Update streaming context
        self.streaming_context.add_audio(audio.audio)

        # Run inference
        result = await self.model.transcribe(
            self.streaming_context.get_buffer(),
            return_timestamps=True
        )

        # Emit partial result
        yield TranscriptionResult(
            text=result.text,
            is_final=result.is_endpoint,
            confidence=result.confidence,
            timestamps=result.timestamps
        )

        if result.is_endpoint:
            self.streaming_context.commit()
```

#### Stage 4: Translation Inference (Target: < 100ms)

```python
class TranslationEngine:
    def __init__(self, src_lang: str, tgt_lang: str, domain: str = None):
        self.model = self.load_nmt_model(src_lang, tgt_lang)
        self.context_window = ContextWindow(max_turns=5)
        self.domain_adapter = DomainAdapter(domain) if domain else None

    async def translate(
        self,
        text: str,
        context: List[str] = None
    ) -> TranslationResult:
        """
        Context-aware translation.
        """
        # Build input with context
        if context:
            self.context_window.update(context)

        input_with_context = self.context_window.format_input(text)

        # Apply domain adaptation if configured
        if self.domain_adapter:
            input_with_context = self.domain_adapter.adapt(input_with_context)

        # Run translation
        translation = await self.model.translate(
            input_with_context,
            max_length=256,
            num_beams=1  # Greedy for speed
        )

        return TranslationResult(
            source=text,
            translation=translation.text,
            confidence=translation.score
        )
```

#### Stage 5: TTS Synthesis (Target: < 150ms)

```python
class TTSEngine:
    def __init__(self, language: str, voice: str):
        self.model = self.load_tts_model(language, voice)
        self.vocoder = self.load_vocoder()

    async def synthesize_streaming(
        self,
        text: str
    ) -> AsyncIterator[bytes]:
        """
        Streaming TTS with chunked audio output.
        """
        # Generate mel spectrogram
        mel = await self.model.generate_mel(text)

        # Chunk mel for streaming vocoder
        chunk_size = 50  # ~200ms of audio per chunk

        for i in range(0, mel.shape[1], chunk_size):
            mel_chunk = mel[:, i:i+chunk_size]

            # Vocode to audio
            audio_chunk = await self.vocoder.generate(mel_chunk)

            # Encode to Opus for transmission
            opus_data = opus_encode(audio_chunk)

            yield opus_data
```

---

## 3. Component Architecture

### 3.1 Audio Processor Service

**Responsibility**: Capture, preprocess, and segment audio streams.

```
┌────────────────────────────────────────────────────────────────┐
│                    Audio Processor Service                      │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │   Codec     │    │    VAD      │    │  Denoiser   │        │
│  │   Handler   │───▶│   Engine    │───▶│   Engine    │        │
│  │             │    │             │    │             │        │
│  │ • Opus      │    │ • Silero    │    │ • RNNoise   │        │
│  │ • PCM       │    │ • WebRTC    │    │ • DeepFilter│        │
│  │ • AAC       │    │             │    │             │        │
│  └─────────────┘    └─────────────┘    └─────────────┘        │
│         │                  │                  │                │
│         ▼                  ▼                  ▼                │
│  ┌─────────────────────────────────────────────────────┐      │
│  │                 Audio Buffer Manager                 │      │
│  │                                                      │      │
│  │  • Ring buffer for continuous audio                 │      │
│  │  • Chunking with overlap for smooth inference       │      │
│  │  • Jitter buffer for network variance               │      │
│  └─────────────────────────────────────────────────────┘      │
│         │                                                      │
│         ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐      │
│  │              Speech Segment Emitter                  │      │
│  │                                                      │      │
│  │  • Emits complete speech segments                   │      │
│  │  • Handles sentence boundaries                      │      │
│  │  • Manages silence thresholds                       │      │
│  └─────────────────────────────────────────────────────┘      │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

**Configuration**:
```yaml
audio_processor:
  sample_rate: 16000
  channels: 1
  chunk_duration_ms: 100
  vad:
    engine: silero
    threshold: 0.5
    min_speech_duration_ms: 250
    max_silence_duration_ms: 500
  denoiser:
    engine: deepfilter
    aggressiveness: 2
  buffer:
    jitter_buffer_ms: 150
    overlap_ms: 50
```

### 3.2 ASR Service

**Responsibility**: Transcribe audio to text with streaming support.

```
┌────────────────────────────────────────────────────────────────┐
│                        ASR Service                              │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                    Model Router                           │ │
│  │                                                           │ │
│  │   Language Detection ──▶ Model Selection                 │ │
│  │                                                           │ │
│  └────────────────────────────┬─────────────────────────────┘ │
│                               │                                │
│       ┌───────────────────────┼───────────────────────┐       │
│       ▼                       ▼                       ▼       │
│  ┌──────────┐           ┌──────────┐           ┌──────────┐  │
│  │ English  │           │ Yoruba   │           │  Hausa   │  │
│  │  Model   │           │  Model   │           │  Model   │  │
│  │          │           │          │           │          │  │
│  │ Whisper  │           │ Whisper  │           │ Wav2Vec2 │  │
│  │ Large-v3 │           │ Fine-tune│           │ Fine-tune│  │
│  └──────────┘           └──────────┘           └──────────┘  │
│       │                       │                       │       │
│       └───────────────────────┼───────────────────────┘       │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                  Post-Processor                           │ │
│  │                                                           │ │
│  │  • Punctuation restoration                               │ │
│  │  • Capitalization                                        │ │
│  │  • Number normalization                                  │ │
│  │  • Named entity preservation                             │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

**Model Specifications**:

| Language | Model | Parameters | Quantization | Latency (p95) |
|----------|-------|------------|--------------|---------------|
| English | Whisper Large-v3 | 1.5B | INT8 | 180ms |
| Yoruba | Whisper Fine-tuned | 244M | FP16 | 150ms |
| Igbo | Wav2Vec2-XLSR | 300M | FP16 | 160ms |
| Hausa | Wav2Vec2-XLSR | 300M | FP16 | 160ms |
| Pidgin | Whisper Fine-tuned | 244M | FP16 | 150ms |

### 3.3 Translation Service

**Responsibility**: Translate text between language pairs.

```
┌────────────────────────────────────────────────────────────────┐
│                    Translation Service                          │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                  Context Manager                          │ │
│  │                                                           │ │
│  │  • Maintains conversation history                        │ │
│  │  • Resolves pronouns and references                      │ │
│  │  • Tracks speaker turns                                  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                  Domain Adapter                           │ │
│  │                                                           │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐        │ │
│  │  │ Health  │ │ Finance │ │Logistics│ │ General │        │ │
│  │  │  care   │ │         │ │         │ │         │        │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘        │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                    NMT Models                             │ │
│  │                                                           │ │
│  │  ┌─────────────────┐    ┌─────────────────┐              │ │
│  │  │   NLLB-200      │    │  Custom Fine-   │              │ │
│  │  │   (Distilled)   │    │  tuned Models   │              │ │
│  │  │                 │    │                 │              │ │
│  │  │  en ↔ yo        │    │  Domain-specific│              │ │
│  │  │  en ↔ ig        │    │  adaptations    │              │ │
│  │  │  en ↔ ha        │    │                 │              │ │
│  │  │  en ↔ pcm       │    │                 │              │ │
│  │  └─────────────────┘    └─────────────────┘              │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                Glossary & Terminology                     │ │
│  │                                                           │ │
│  │  • Protected terms (names, brands)                       │ │
│  │  • Domain-specific vocabulary                            │ │
│  │  • User-defined translations                             │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

**Language Pair Support**:

| Source | Target | Model | BLEU Score | Notes |
|--------|--------|-------|------------|-------|
| English | Yoruba | NLLB-distilled-600M | 28.5 | Fine-tuned on Nigerian corpus |
| Yoruba | English | NLLB-distilled-600M | 32.1 | Better Yo→En due to more data |
| English | Igbo | NLLB-distilled-600M | 24.2 | Lower resource language |
| English | Hausa | NLLB-distilled-600M | 26.8 | Good coverage |
| English | Pidgin | Custom | 35.4 | Custom-trained for Naija Pidgin |

### 3.4 TTS Service

**Responsibility**: Synthesize natural speech from text.

```
┌────────────────────────────────────────────────────────────────┐
│                         TTS Service                             │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                   Text Processor                          │ │
│  │                                                           │ │
│  │  • Text normalization (numbers, abbreviations)           │ │
│  │  • Phoneme conversion                                    │ │
│  │  • Prosody markers (SSML parsing)                        │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                  Voice Selector                           │ │
│  │                                                           │ │
│  │  ┌────────────────────────────────────────────────┐      │ │
│  │  │              Voice Catalog                      │      │ │
│  │  │                                                 │      │ │
│  │  │  English:  en-ng-male-1, en-ng-female-1        │      │ │
│  │  │  Yoruba:   yo-male-1, yo-female-1, yo-elder-1  │      │ │
│  │  │  Igbo:     ig-male-1, ig-female-1              │      │ │
│  │  │  Hausa:    ha-male-1, ha-female-1              │      │ │
│  │  │  Pidgin:   pcm-male-1, pcm-female-1            │      │ │
│  │  └────────────────────────────────────────────────┘      │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                 Synthesis Models                          │ │
│  │                                                           │ │
│  │  ┌──────────────┐    ┌──────────────┐                    │ │
│  │  │   VITS       │    │  FastSpeech2 │                    │ │
│  │  │              │    │  + HiFi-GAN  │                    │ │
│  │  │ (Quality)    │    │  (Speed)     │                    │ │
│  │  └──────────────┘    └──────────────┘                    │ │
│  └──────────────────────────────────────────────────────────┘ │
│                               │                                │
│                               ▼                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                 Audio Encoder                             │ │
│  │                                                           │ │
│  │  • Opus encoding for streaming                           │ │
│  │  • Sample rate conversion                                │ │
│  │  • Volume normalization                                  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

**Voice Quality Metrics**:

| Voice | MOS Score | RTF (GPU) | RTF (CPU) |
|-------|-----------|-----------|-----------|
| en-ng-female-1 | 4.2 | 0.05 | 0.8 |
| yo-female-1 | 3.9 | 0.06 | 0.9 |
| ha-male-1 | 3.8 | 0.06 | 0.9 |

---

## 4. Streaming Architecture

### WebSocket Streaming Protocol

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      WebSocket Message Flow                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Client                                              Server              │
│    │                                                    │                │
│    │  ──────────── WS Connect ───────────────────▶     │                │
│    │                                                    │                │
│    │  ──────────── Config Message ───────────────▶     │                │
│    │  {                                                 │                │
│    │    "type": "config",                              │                │
│    │    "source_lang": "yo",                           │                │
│    │    "target_lang": "en",                           │                │
│    │    "voice": "en-ng-female-1",                     │                │
│    │    "domain": "healthcare"                         │                │
│    │  }                                                │                │
│    │                                                    │                │
│    │  ◀──────────── Config ACK ────────────────────    │                │
│    │  {"type": "ready", "session_id": "..."}           │                │
│    │                                                    │                │
│    │  ════════════ Audio Chunks (Binary) ══════════▶   │                │
│    │  [Opus encoded audio, ~100ms chunks]              │                │
│    │                                                    │                │
│    │  ◀──────────── Partial Transcription ──────────   │                │
│    │  {"type": "transcript", "text": "...",            │                │
│    │   "is_final": false, "source_lang": "yo"}         │                │
│    │                                                    │                │
│    │  ◀──────────── Translation ────────────────────   │                │
│    │  {"type": "translation", "source": "...",         │                │
│    │   "translation": "...", "target_lang": "en"}      │                │
│    │                                                    │                │
│    │  ◀════════════ Audio Chunks (Binary) ══════════   │                │
│    │  [Opus encoded translated speech]                 │                │
│    │                                                    │                │
│    │  ──────────── End of Speech ──────────────────▶   │                │
│    │  {"type": "end_turn"}                             │                │
│    │                                                    │                │
│    │  ◀──────────── Turn Complete ──────────────────   │                │
│    │  {"type": "turn_complete"}                        │                │
│    │                                                    │                │
└─────────────────────────────────────────────────────────────────────────┘
```

### Message Types

```typescript
// Configuration message
interface ConfigMessage {
  type: "config";
  source_lang: string;        // ISO 639-1 or custom code
  target_lang: string;
  voice?: string;             // TTS voice ID
  domain?: string;            // Domain for translation
  session_id?: string;        // Resume existing session
}

// Audio data (binary)
// - Opus encoded, 16kHz mono
// - ~100ms chunks
// - No JSON wrapper, pure binary

// Partial transcription
interface TranscriptMessage {
  type: "transcript";
  text: string;
  is_final: boolean;
  confidence: number;
  source_lang: string;
  timestamp_start_ms: number;
  timestamp_end_ms: number;
}

// Translation result
interface TranslationMessage {
  type: "translation";
  source: string;
  translation: string;
  source_lang: string;
  target_lang: string;
  confidence: number;
}

// Audio output (binary)
// - Opus encoded, 24kHz mono
// - Chunked for streaming playback

// Error message
interface ErrorMessage {
  type: "error";
  code: string;
  message: string;
  recoverable: boolean;
}
```

### Backpressure Handling

```python
class StreamingPipeline:
    """
    Handles backpressure in streaming pipeline.
    """

    def __init__(self):
        self.input_queue = asyncio.Queue(maxsize=100)
        self.output_queue = asyncio.Queue(maxsize=50)

    async def handle_backpressure(self):
        """
        Strategy for handling slow consumers.
        """
        if self.output_queue.full():
            # Option 1: Drop oldest audio (for real-time)
            try:
                self.output_queue.get_nowait()
                metrics.increment("audio_frames_dropped")
            except asyncio.QueueEmpty:
                pass

            # Option 2: Signal client to slow down
            # await self.websocket.send_json({
            #     "type": "backpressure",
            #     "action": "slow_down"
            # })
```

---

## 5. Data Flow

### Complete Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              Data Flow Architecture                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────┐                                                                │
│  │   Client    │                                                                │
│  │  (Speaker)  │                                                                │
│  └──────┬──────┘                                                                │
│         │ WebSocket                                                              │
│         │ Binary: Opus audio (100ms chunks, ~1.6KB each)                        │
│         ▼                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        WebSocket Gateway                                 │   │
│  │                                                                          │   │
│  │  • TLS termination                                                      │   │
│  │  • Session authentication                                               │   │
│  │  • Connection management                                                 │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│                                   │ Internal Protocol (gRPC Streaming)          │
│                                   │ AudioChunk { bytes data, int64 seq }        │
│                                   ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                       Pipeline Orchestrator                              │   │
│  │                                                                          │   │
│  │  Session: {                                                             │   │
│  │    id: "sess_abc123",                                                   │   │
│  │    source_lang: "yo",                                                   │   │
│  │    target_lang: "en",                                                   │   │
│  │    context: [...],                                                      │   │
│  │    state: "active"                                                      │   │
│  │  }                                                                      │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│         ┌─────────────────────────┼─────────────────────────┐                  │
│         ▼                         ▼                         ▼                  │
│  ┌─────────────┐          ┌─────────────┐          ┌─────────────┐            │
│  │   Audio     │          │   Kafka     │          │   Redis     │            │
│  │  Processor  │          │   Topic     │          │   (State)   │            │
│  │             │          │             │          │             │            │
│  │ Input:      │          │ Events:     │          │ Stored:     │            │
│  │  PCM 16kHz  │─────────▶│  audio.in   │          │  Sessions   │            │
│  │             │          │  asr.out    │          │  Context    │            │
│  │ Output:     │          │  nmt.out    │          │  Metrics    │            │
│  │  Clean PCM  │          │  tts.out    │          │             │            │
│  │  VAD flags  │          │             │          │             │            │
│  └──────┬──────┘          └──────┬──────┘          └─────────────┘            │
│         │                        │                                              │
│         │ ProcessedAudio         │ Async events                                │
│         │ {audio, is_speech,     │                                              │
│         │  segments}             │                                              │
│         ▼                        ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                          ASR Service                                     │   │
│  │                                                                          │   │
│  │  Model Inference:                                                       │   │
│  │    Input:  float32[N] audio samples                                     │   │
│  │    Output: {text, timestamps, confidence}                               │   │
│  │                                                                          │   │
│  │  Streaming Output:                                                      │   │
│  │    TranscriptChunk { text, is_partial, seq }                           │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│                                   │ Text segments                               │
│                                   ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                       Translation Service                                │   │
│  │                                                                          │   │
│  │  Input:                                                                 │   │
│  │    source_text: "Bawo ni, se daadaa?"                                   │   │
│  │    context: ["Previous turns..."]                                       │   │
│  │    domain: "healthcare"                                                 │   │
│  │                                                                          │   │
│  │  Output:                                                                │   │
│  │    translation: "Hello, how are you?"                                   │   │
│  │    confidence: 0.94                                                     │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│                                   │ Translated text                             │
│                                   ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                          TTS Service                                     │   │
│  │                                                                          │   │
│  │  Input:                                                                 │   │
│  │    text: "Hello, how are you?"                                          │   │
│  │    voice: "en-ng-female-1"                                              │   │
│  │                                                                          │   │
│  │  Output:                                                                │   │
│  │    AudioStream { bytes[], sample_rate: 24000, format: "opus" }          │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│                                   │ Opus audio chunks                           │
│                                   ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        WebSocket Gateway                                 │   │
│  │                                                                          │   │
│  │  Interleaved output to client:                                          │   │
│  │    1. JSON: partial transcript                                          │   │
│  │    2. JSON: final transcript                                            │   │
│  │    3. JSON: translation                                                 │   │
│  │    4. Binary: audio chunk 1                                             │   │
│  │    5. Binary: audio chunk 2                                             │   │
│  │    ...                                                                  │   │
│  └────────────────────────────────┬────────────────────────────────────────┘   │
│                                   │                                             │
│                                   ▼                                             │
│  ┌─────────────┐                                                               │
│  │   Client    │                                                               │
│  │ (Listener)  │                                                               │
│  └─────────────┘                                                               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Data Formats at Each Stage

| Stage | Format | Size (typical) | Encoding |
|-------|--------|----------------|----------|
| Client → Gateway | Opus | ~1.6 KB/100ms | Binary WebSocket |
| Gateway → Audio Proc | PCM Float32 | ~6.4 KB/100ms | gRPC |
| Audio Proc → ASR | PCM Float32 | ~6.4 KB/100ms | gRPC |
| ASR → Translation | JSON | ~200 bytes | gRPC |
| Translation → TTS | JSON | ~400 bytes | gRPC |
| TTS → Gateway | Opus | ~2.4 KB/100ms | gRPC |
| Gateway → Client | Opus | ~2.4 KB/100ms | Binary WebSocket |

---

## 6. Service Boundaries

### Service Decomposition

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Service Boundary Map                                   │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        External Boundary                                  │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                      API Gateway Service                             │ │  │
│  │  │                                                                      │ │  │
│  │  │  Responsibilities:                      Technology:                  │ │  │
│  │  │  • TLS termination                      • Kong / Envoy              │ │  │
│  │  │  • Authentication                       • WebSocket proxy           │ │  │
│  │  │  • Rate limiting                        • HTTP/2                    │ │  │
│  │  │  • Request routing                                                  │ │  │
│  │  │  • Protocol translation                                             │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     Orchestration Boundary                                │  │
│  │                                                                           │  │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐       │  │
│  │  │ Session Manager  │  │    Pipeline      │  │  Model Registry  │       │  │
│  │  │                  │  │  Orchestrator    │  │                  │       │  │
│  │  │ • Session state  │  │                  │  │ • Model versions │       │  │
│  │  │ • User pairing   │  │ • Stage routing  │  │ • A/B configs   │       │  │
│  │  │ • Context mgmt   │  │ • Failover       │  │ • Feature flags │       │  │
│  │  │                  │  │ • Metrics        │  │                  │       │  │
│  │  │ Tech: Python +   │  │                  │  │ Tech: Python +  │       │  │
│  │  │       Redis      │  │ Tech: Python     │  │       PostgreSQL │       │  │
│  │  └──────────────────┘  └──────────────────┘  └──────────────────┘       │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                      Processing Boundary                                  │  │
│  │                                                                           │  │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────┐ │  │
│  │  │ Audio Process  │ │  ASR Service   │ │  Translation   │ │    TTS     │ │  │
│  │  │                │ │                │ │    Service     │ │  Service   │ │  │
│  │  │ • VAD          │ │ • Whisper      │ │                │ │            │ │  │
│  │  │ • Denoise      │ │ • Wav2Vec2     │ │ • NLLB         │ │ • VITS     │ │  │
│  │  │ • Chunking     │ │ • Streaming    │ │ • Context      │ │ • FastSpch │ │  │
│  │  │                │ │                │ │ • Domain       │ │ • Voices   │ │  │
│  │  │ Tech: Python   │ │ Tech: Python   │ │                │ │            │ │  │
│  │  │       Silero   │ │       PyTorch  │ │ Tech: Python   │ │ Tech: Py   │ │  │
│  │  │                │ │       Triton   │ │       PyTorch  │ │      Torch │ │  │
│  │  └────────────────┘ └────────────────┘ └────────────────┘ └────────────┘ │  │
│  │         │                  │                   │                │        │  │
│  │         │                  │                   │                │        │  │
│  │         └──────────────────┴───────────────────┴────────────────┘        │  │
│  │                                   │                                       │  │
│  │                                   ▼                                       │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                    Model Serving Layer                               │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │ │  │
│  │  │  │NVIDIA Triton │  │  TorchServe  │  │    ONNX      │              │ │  │
│  │  │  │              │  │              │  │   Runtime    │              │ │  │
│  │  │  │ • Batching   │  │ • PyTorch    │  │              │              │ │  │
│  │  │  │ • Multi-model│  │   native     │  │ • CPU optim  │              │ │  │
│  │  │  │ • GPU mgmt   │  │              │  │ • Edge deploy│              │ │  │
│  │  │  └──────────────┘  └──────────────┘  └──────────────┘              │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                    Infrastructure Boundary                                │  │
│  │                                                                           │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │  │
│  │  │  Kafka   │ │  Redis   │ │PostgreSQL│ │   S3     │ │Prometheus│       │  │
│  │  │          │ │          │ │          │ │          │ │ Grafana  │       │  │
│  │  │ Events   │ │ State    │ │ Configs  │ │ Models   │ │ Metrics  │       │  │
│  │  │ Streaming│ │ Cache    │ │ Metadata │ │ Logs     │ │ Traces   │       │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘       │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Service Communication

| From | To | Protocol | Sync/Async | Notes |
|------|-----|----------|------------|-------|
| Gateway | Orchestrator | gRPC Streaming | Sync | Bidirectional stream |
| Orchestrator | Audio Proc | gRPC Streaming | Sync | Per-session stream |
| Orchestrator | ASR | gRPC Streaming | Sync | Streaming inference |
| ASR | Translation | gRPC Unary | Sync | Sentence-level |
| Translation | TTS | gRPC Streaming | Sync | Chunked synthesis |
| All Services | Kafka | Kafka Protocol | Async | Events, metrics |
| All Services | Redis | Redis Protocol | Sync | State, cache |

### Service Contracts (Proto Definitions)

```protobuf
// pipeline.proto

syntax = "proto3";

package rtlt.pipeline;

service PipelineService {
  // Bidirectional streaming for translation
  rpc TranslateStream(stream AudioChunk) returns (stream TranslationOutput);

  // Session management
  rpc CreateSession(CreateSessionRequest) returns (Session);
  rpc EndSession(EndSessionRequest) returns (EndSessionResponse);
}

message AudioChunk {
  bytes audio_data = 1;
  int64 sequence_number = 2;
  int64 timestamp_ms = 3;
  string session_id = 4;
}

message TranslationOutput {
  oneof output {
    PartialTranscript transcript = 1;
    Translation translation = 2;
    AudioChunk audio = 3;
    EndOfTurn end_of_turn = 4;
    Error error = 5;
  }
}

message PartialTranscript {
  string text = 1;
  bool is_final = 2;
  float confidence = 3;
  string source_language = 4;
}

message Translation {
  string source_text = 1;
  string translated_text = 2;
  string source_language = 3;
  string target_language = 4;
  float confidence = 5;
}
```

---

## 7. Model Serving Architecture

### Model Serving Stack

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          Model Serving Architecture                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        Inference Request Router                           │  │
│  │                                                                           │  │
│  │  • Language-based routing (en → Whisper-en, yo → Whisper-yo)            │  │
│  │  • A/B test routing (model_v1 vs model_v2)                               │  │
│  │  • Load balancing across replicas                                        │  │
│  │  • Failover to backup models                                             │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│         ┌────────────────────────────┼────────────────────────────┐            │
│         ▼                            ▼                            ▼            │
│  ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐    │
│  │  NVIDIA Triton  │        │  NVIDIA Triton  │        │  NVIDIA Triton  │    │
│  │  Server (ASR)   │        │ Server (Trans)  │        │  Server (TTS)   │    │
│  │                 │        │                 │        │                 │    │
│  │  ┌───────────┐ │        │  ┌───────────┐ │        │  ┌───────────┐ │    │
│  │  │Whisper-en │ │        │  │ NLLB-en-yo│ │        │  │ VITS-en   │ │    │
│  │  │Whisper-yo │ │        │  │ NLLB-en-ig│ │        │  │ VITS-yo   │ │    │
│  │  │Wav2Vec-ig │ │        │  │ NLLB-en-ha│ │        │  │ VITS-ig   │ │    │
│  │  │Wav2Vec-ha │ │        │  │ Custom-pcm│ │        │  │ VITS-ha   │ │    │
│  │  └───────────┘ │        │  └───────────┘ │        │  └───────────┘ │    │
│  │                 │        │                 │        │                 │    │
│  │  GPU: A10G×2   │        │  GPU: A10G×1   │        │  GPU: A10G×2   │    │
│  └─────────────────┘        └─────────────────┘        └─────────────────┘    │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                         Model Management                                  │  │
│  │                                                                           │  │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐              │  │
│  │  │ Model Registry │  │  Model Cache   │  │ Model Lifecycle│              │  │
│  │  │                │  │                │  │                │              │  │
│  │  │ • Versions     │  │ • Pre-loaded   │  │ • Hot reload   │              │  │
│  │  │ • Metadata     │  │ • LRU eviction │  │ • Canary deploy│              │  │
│  │  │ • Lineage      │  │ • Warm standby │  │ • Rollback     │              │  │
│  │  └────────────────┘  └────────────────┘  └────────────────┘              │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Triton Configuration

```python
# model_repository/whisper_yoruba/config.pbtxt

name: "whisper_yoruba"
platform: "pytorch_libtorch"
max_batch_size: 8

input [
  {
    name: "audio"
    data_type: TYPE_FP32
    dims: [-1]  # Variable length audio
  }
]

output [
  {
    name: "transcription"
    data_type: TYPE_STRING
    dims: [1]
  },
  {
    name: "timestamps"
    data_type: TYPE_FP32
    dims: [-1, 2]
  }
]

instance_group [
  {
    count: 2
    kind: KIND_GPU
    gpus: [0, 1]
  }
]

dynamic_batching {
  preferred_batch_size: [4, 8]
  max_queue_delay_microseconds: 50000  # 50ms max wait
}

optimization {
  execution_accelerators {
    gpu_execution_accelerator: [
      {
        name: "tensorrt"
        parameters {
          key: "precision_mode"
          value: "FP16"
        }
      }
    ]
  }
}
```

### Model Quantization Strategy

| Model | Original Size | Quantized Size | Technique | Accuracy Drop |
|-------|---------------|----------------|-----------|---------------|
| Whisper Large-v3 | 3.1 GB | 800 MB | INT8 + Dynamic | < 1% WER |
| NLLB-600M | 2.4 GB | 600 MB | INT8 | < 0.5 BLEU |
| VITS | 450 MB | 120 MB | INT8 | < 0.1 MOS |

---

## 8. Latency Optimization

### Latency Budget Breakdown

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          Latency Budget (Target: < 600ms)                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Component              │ Target  │ Optimizations                               │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Network (Client→GW)    │  30ms   │ • Edge PoP                                  │
│                         │         │ • WebSocket keepalive                        │
│                         │         │ • TCP fast open                              │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Audio Buffering        │  50ms   │ • 50ms chunk size (min viable)              │
│                         │         │ • Jitter buffer tuning                       │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Audio Processing       │  20ms   │ • VAD: Silero (10ms inference)              │
│  (VAD + Denoise)        │         │ • Denoise: RNNoise (CPU, <10ms)             │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  ASR Inference          │ 180ms   │ • Streaming ASR                              │
│                         │         │ • INT8 quantization                          │
│                         │         │ • Speculative decoding                       │
│                         │         │ • Smaller model for partial results          │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Translation            │  80ms   │ • Greedy decoding (no beam search)          │
│                         │         │ • KV cache                                   │
│                         │         │ • Distilled models                           │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  TTS Synthesis          │ 120ms   │ • Streaming vocoder                          │
│                         │         │ • Mel spectrogram chunking                   │
│                         │         │ • FastSpeech2 (non-autoregressive)           │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Network (GW→Client)    │  30ms   │ • Opus streaming                             │
│                         │         │ • Audio chunk pipelining                     │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Buffer (Playback)      │  90ms   │ • Minimal playback buffer                    │
│                         │         │ • Adaptive jitter buffer                     │
│  ─────────────────────────────────────────────────────────────────────────────  │
│                                                                                  │
│  TOTAL                  │ 600ms   │                                              │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Optimization Techniques

#### 1. Streaming Inference
```python
class StreamingASR:
    """
    Emit partial results as audio streams in.
    """

    def __init__(self):
        self.context_buffer = []
        self.committed_text = ""

    async def process_chunk(self, audio_chunk: np.ndarray) -> List[str]:
        self.context_buffer.append(audio_chunk)

        # Run inference on accumulated audio
        full_audio = np.concatenate(self.context_buffer)
        result = await self.model.transcribe(full_audio)

        # Emit stable prefix (already confident about these words)
        stable_text = self.get_stable_prefix(result.text)

        if stable_text != self.committed_text:
            new_words = stable_text[len(self.committed_text):]
            self.committed_text = stable_text
            yield new_words  # Emit incremental transcription
```

#### 2. Pipeline Parallelism
```python
async def parallel_pipeline(audio_stream):
    """
    Overlap inference stages for lower latency.
    """
    asr_queue = asyncio.Queue()
    translation_queue = asyncio.Queue()

    async def asr_worker():
        async for audio in audio_stream:
            text = await asr_engine.transcribe(audio)
            await asr_queue.put(text)

    async def translation_worker():
        while True:
            text = await asr_queue.get()
            # Start translating while ASR continues
            translation = await nmt_engine.translate(text)
            await translation_queue.put(translation)

    async def tts_worker():
        while True:
            translation = await translation_queue.get()
            # Start synthesizing while translation continues
            async for audio_chunk in tts_engine.synthesize(translation):
                yield audio_chunk

    # Run all workers in parallel
    await asyncio.gather(
        asr_worker(),
        translation_worker(),
        tts_worker()
    )
```

#### 3. Speculative Execution
```python
class SpeculativeTranslation:
    """
    Predict and pre-compute likely translations.
    """

    def __init__(self):
        self.prediction_cache = LRUCache(1000)
        self.common_phrases = self.load_common_phrases()

    async def translate_speculative(self, partial_text: str) -> str:
        # Check if we have a cached prediction
        if partial_text in self.prediction_cache:
            return self.prediction_cache[partial_text]

        # Check common phrases
        for phrase, translation in self.common_phrases.items():
            if partial_text.startswith(phrase):
                return translation

        # Fall back to full translation
        return await self.nmt_model.translate(partial_text)
```

---

## 9. Cloud & Edge Deployment

### Cloud Architecture (AWS)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            AWS Cloud Architecture                                │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                          Region: eu-west-1                                │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        CloudFront + WAF                              │ │  │
│  │  │                     (WebSocket, REST, Edge caching)                  │ │  │
│  │  └─────────────────────────────────┬───────────────────────────────────┘ │  │
│  │                                    │                                      │  │
│  │  ┌─────────────────────────────────┴───────────────────────────────────┐ │  │
│  │  │                      Application Load Balancer                       │ │  │
│  │  │                    (WebSocket sticky sessions)                       │ │  │
│  │  └─────────────────────────────────┬───────────────────────────────────┘ │  │
│  │                                    │                                      │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                           EKS Cluster                                │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌─────────────────────────────────────────────────────────────┐    │ │  │
│  │  │  │                    CPU Node Group                           │    │ │  │
│  │  │  │                    (m6i.xlarge × 5)                         │    │ │  │
│  │  │  │                                                             │    │ │  │
│  │  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │    │ │  │
│  │  │  │  │   Gateway   │ │ Orchestrator│ │   Audio     │           │    │ │  │
│  │  │  │  │   Pods ×3   │ │   Pods ×2   │ │ Process ×3  │           │    │ │  │
│  │  │  │  └─────────────┘ └─────────────┘ └─────────────┘           │    │ │  │
│  │  │  └─────────────────────────────────────────────────────────────┘    │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌─────────────────────────────────────────────────────────────┐    │ │  │
│  │  │  │                    GPU Node Group                            │    │ │  │
│  │  │  │                    (g5.2xlarge × 6)                          │    │ │  │
│  │  │  │                                                              │    │ │  │
│  │  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐            │    │ │  │
│  │  │  │  │  ASR Pods   │ │Translation  │ │  TTS Pods   │            │    │ │  │
│  │  │  │  │    ×3       │ │  Pods ×2    │ │    ×3       │            │    │ │  │
│  │  │  │  │  (Triton)   │ │  (Triton)   │ │  (Triton)   │            │    │ │  │
│  │  │  │  └─────────────┘ └─────────────┘ └─────────────┘            │    │ │  │
│  │  │  └─────────────────────────────────────────────────────────────┘    │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                    │                                      │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        Data Services                                 │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐              │ │  │
│  │  │  │ ElastiCache   │ │     MSK       │ │     RDS       │              │ │  │
│  │  │  │   (Redis)     │ │   (Kafka)     │ │ (PostgreSQL)  │              │ │  │
│  │  │  │               │ │               │ │               │              │ │  │
│  │  │  │ Sessions,     │ │ Events,       │ │ Configs,      │              │ │  │
│  │  │  │ Cache         │ │ Streaming     │ │ Metadata      │              │ │  │
│  │  │  └───────────────┘ └───────────────┘ └───────────────┘              │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                    │                                      │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        Storage & ML                                  │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐              │ │  │
│  │  │  │      S3       │ │   SageMaker   │ │  CloudWatch   │              │ │  │
│  │  │  │               │ │               │ │               │              │ │  │
│  │  │  │ Models, Logs  │ │ Training,     │ │ Metrics,      │              │ │  │
│  │  │  │ Audio Archive │ │ Experiments   │ │ Logs, Alarms  │              │ │  │
│  │  │  └───────────────┘ └───────────────┘ └───────────────┘              │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                                                           │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Edge Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            Edge Deployment Architecture                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                         Edge Node (On-Premise)                            │  │
│  │                                                                           │  │
│  │  Hardware: NVIDIA Jetson AGX Orin / x86 + T4 GPU                        │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                      K3s Cluster (Lightweight K8s)                   │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌───────────────────────────────────────────────────────────────┐  │ │  │
│  │  │  │                    RTLT Edge Stack                             │  │ │  │
│  │  │  │                                                                │  │ │  │
│  │  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐              │  │ │  │
│  │  │  │  │   Gateway   │ │   Pipeline  │ │    Models   │              │  │ │  │
│  │  │  │  │   (Local)   │ │  (All-in-1) │ │  (Quantized)│              │  │ │  │
│  │  │  │  │             │ │             │ │             │              │  │ │  │
│  │  │  │  │ • WebSocket │ │ • ASR       │ │ • Whisper   │              │  │ │  │
│  │  │  │  │ • Auth cache│ │ • NMT       │ │   (INT8)    │              │  │ │  │
│  │  │  │  │             │ │ • TTS       │ │ • NLLB-400M │              │  │ │  │
│  │  │  │  │             │ │             │ │ • VITS      │              │  │ │  │
│  │  │  │  └─────────────┘ └─────────────┘ └─────────────┘              │  │ │  │
│  │  │  │                                                                │  │ │  │
│  │  │  └───────────────────────────────────────────────────────────────┘  │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌───────────────────────────────────────────────────────────────┐  │ │  │
│  │  │  │                    Local Services                              │  │ │  │
│  │  │  │                                                                │  │ │  │
│  │  │  │  ┌─────────────┐ ┌─────────────┐                              │  │ │  │
│  │  │  │  │   SQLite    │ │   Redis     │                              │  │ │  │
│  │  │  │  │  (Configs)  │ │   (Cache)   │                              │  │ │  │
│  │  │  │  └─────────────┘ └─────────────┘                              │  │ │  │
│  │  │  └───────────────────────────────────────────────────────────────┘  │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                    │                                      │  │
│  │                           Optional │ Sync                                │  │
│  │                                    ▼                                      │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        Cloud Sync Agent                              │ │  │
│  │  │                                                                      │ │  │
│  │  │  • Model updates (daily sync)                                       │ │  │
│  │  │  • Analytics upload (batch)                                         │ │  │
│  │  │  • Config sync                                                      │ │  │
│  │  │  • Offline-first operation                                          │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  Edge Use Cases:                                                                │
│  • Call centers with data residency requirements                                │
│  • Low-connectivity rural deployments                                           │
│  • Latency-critical applications (< 200ms required)                             │
│  • Privacy-sensitive environments                                               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Deployment Configurations

**Cloud (Production)**:
```yaml
# helm values-production.yaml
replicaCount:
  gateway: 3
  orchestrator: 2
  audioProcessor: 3
  asr: 3
  translation: 2
  tts: 3

resources:
  asr:
    requests:
      nvidia.com/gpu: 1
      memory: 8Gi
    limits:
      nvidia.com/gpu: 1
      memory: 16Gi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
  targetGPUUtilizationPercentage: 80
```

**Edge (Compact)**:
```yaml
# helm values-edge.yaml
replicaCount:
  combined: 1  # All-in-one deployment

resources:
  combined:
    requests:
      nvidia.com/gpu: 1
      memory: 4Gi
    limits:
      nvidia.com/gpu: 1
      memory: 8Gi

models:
  quantization: int8
  languages: ["en", "yo"]  # Subset for edge
```

---

## 10. API Gateway Design

### Gateway Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              API Gateway Design                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                           Kong Gateway                                    │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        Plugins Layer                                 │ │  │
│  │  │                                                                      │ │  │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │ │  │
│  │  │  │   JWT    │ │  Rate    │ │   CORS   │ │  Request │ │  Logging │  │ │  │
│  │  │  │   Auth   │ │  Limit   │ │          │ │Transform │ │          │  │ │  │
│  │  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘  │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                        Routes                                        │ │  │
│  │  │                                                                      │ │  │
│  │  │  /v1/translate/stream    → WebSocket upstream (translation)         │ │  │
│  │  │  /v1/translate/speech    → HTTP upstream (batch translation)        │ │  │
│  │  │  /v1/transcribe          → HTTP upstream (ASR only)                 │ │  │
│  │  │  /v1/synthesize          → HTTP upstream (TTS only)                 │ │  │
│  │  │  /v1/languages           → HTTP upstream (metadata)                 │ │  │
│  │  │  /v1/voices              → HTTP upstream (metadata)                 │ │  │
│  │  │  /health                 → Health check                              │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                      Upstreams                                       │ │  │
│  │  │                                                                      │ │  │
│  │  │  translation-ws:  gateway-service:8080  (WebSocket, sticky)         │ │  │
│  │  │  translation-http: gateway-service:8080 (HTTP/2)                    │ │  │
│  │  │  asr-http:        asr-service:8080      (HTTP/2)                    │ │  │
│  │  │  tts-http:        tts-service:8080      (HTTP/2)                    │ │  │
│  │  │  metadata:        metadata-service:8080 (HTTP)                      │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  │                                                                           │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Rate Limiting Strategy

```yaml
# Kong rate limiting configuration
plugins:
  - name: rate-limiting
    config:
      minute: 100              # Requests per minute
      hour: 5000               # Requests per hour
      policy: redis
      redis_host: redis
      redis_port: 6379

  - name: rate-limiting-advanced
    config:
      # Per-endpoint limits
      limits:
        - name: streaming_translation
          path: /v1/translate/stream
          per_minute: 10       # Concurrent streams

        - name: batch_translation
          path: /v1/translate/speech
          per_minute: 60       # Audio files per minute

        - name: transcribe
          path: /v1/transcribe
          per_minute: 100      # ASR requests per minute
```

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Authentication Flow                                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Client    │    │   Gateway   │    │    Auth     │    │   Service   │      │
│  │             │    │             │    │   Service   │    │             │      │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘    └──────┬──────┘      │
│         │                  │                  │                  │              │
│         │  API Key         │                  │                  │              │
│         │  (Header)        │                  │                  │              │
│         │─────────────────▶│                  │                  │              │
│         │                  │                  │                  │              │
│         │                  │  Validate Key    │                  │              │
│         │                  │─────────────────▶│                  │              │
│         │                  │                  │                  │              │
│         │                  │  Key Valid +     │                  │              │
│         │                  │  Rate Limit Info │                  │              │
│         │                  │◀─────────────────│                  │              │
│         │                  │                  │                  │              │
│         │                  │  Forward Request │                  │              │
│         │                  │  + User Context  │                  │              │
│         │                  │─────────────────────────────────────▶              │
│         │                  │                  │                  │              │
│         │                  │                  │     Response     │              │
│         │                  │◀─────────────────────────────────────              │
│         │                  │                  │                  │              │
│         │     Response     │                  │                  │              │
│         │◀─────────────────│                  │                  │              │
│         │                  │                  │                  │              │
│                                                                                  │
│  Headers Added by Gateway:                                                      │
│    X-User-Id: usr_123                                                           │
│    X-Organization-Id: org_456                                                   │
│    X-Rate-Limit-Remaining: 95                                                   │
│    X-Request-Id: req_abc                                                        │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Real-Time Communication Layer

### WebRTC Integration (Optional)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          WebRTC Architecture                                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌───────────────┐                                      ┌───────────────┐       │
│  │   Client A    │                                      │   Client B    │       │
│  │  (Speaker)    │                                      │  (Listener)   │       │
│  └───────┬───────┘                                      └───────┬───────┘       │
│          │                                                      │               │
│          │ WebRTC Peer Connection                              │               │
│          │                                                      │               │
│          ▼                                                      ▼               │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        TURN/STUN Servers                                 │   │
│  │                                                                          │   │
│  │  • STUN: Discover public IP                                             │   │
│  │  • TURN: Relay when P2P fails                                           │   │
│  │  • ICE: Connection negotiation                                          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│          │                                                      │               │
│          │ Media Stream (Opus audio)                           │               │
│          ▼                                                      │               │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                     Media Processing Server                              │   │
│  │                                                                          │   │
│  │  ┌───────────────┐    ┌───────────────┐    ┌───────────────┐            │   │
│  │  │ Receive Track │───▶│  Translation  │───▶│  Send Track   │            │   │
│  │  │  (from A)     │    │   Pipeline    │    │   (to B)      │            │   │
│  │  └───────────────┘    └───────────────┘    └───────────────┘            │   │
│  │                                                                          │   │
│  │  Using: mediasoup / Janus / LiveKit                                     │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                      │                          │
│                                                      │ Translated audio        │
│                                                      ▼                          │
│                                              ┌───────────────┐                  │
│                                              │   Client B    │                  │
│                                              │  (Listener)   │                  │
│                                              └───────────────┘                  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Bidirectional Translation Session

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                     Bidirectional Translation Session                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────────┐                              ┌─────────────────┐           │
│  │   Participant A │                              │   Participant B │           │
│  │   (Yoruba)      │                              │   (English)     │           │
│  └────────┬────────┘                              └────────┬────────┘           │
│           │                                                │                    │
│           │                    ┌───────────────────┐       │                    │
│           │                    │  Session Manager  │       │                    │
│           │                    │                   │       │                    │
│           │                    │  Session State:   │       │                    │
│           │                    │  • participants   │       │                    │
│           │                    │  • languages      │       │                    │
│           │                    │  • active speaker │       │                    │
│           │                    │  • context        │       │                    │
│           │                    └─────────┬─────────┘       │                    │
│           │                              │                 │                    │
│           │      ┌───────────────────────┼───────────────────────┐             │
│           │      │                       │                       │             │
│           │      ▼                       ▼                       ▼             │
│           │  ┌─────────┐           ┌─────────┐           ┌─────────┐           │
│           │  │Pipeline │           │Pipeline │           │Pipeline │           │
│           │  │  A→B    │           │  B→A    │           │(standby)│           │
│           │  │  yo→en  │           │  en→yo  │           │         │           │
│           │  └─────────┘           └─────────┘           └─────────┘           │
│           │       │                     │                                       │
│           │       │                     │                                       │
│           ▼       ▼                     ▼                     ▼                │
│  ┌────────────────────┐       ┌────────────────────┐                           │
│  │  A speaks Yoruba   │       │  B speaks English  │                           │
│  │         │          │       │         │          │                           │
│  │         ▼          │       │         ▼          │                           │
│  │  ASR (Yoruba)      │       │  ASR (English)     │                           │
│  │         │          │       │         │          │                           │
│  │         ▼          │       │         ▼          │                           │
│  │  NMT (yo→en)       │       │  NMT (en→yo)       │                           │
│  │         │          │       │         │          │                           │
│  │         ▼          │       │         ▼          │                           │
│  │  TTS (English)     │       │  TTS (Yoruba)      │                           │
│  │         │          │       │         │          │                           │
│  │         ▼          │       │         ▼          │                           │
│  │  B hears English   │       │  A hears Yoruba    │                           │
│  └────────────────────┘       └────────────────────┘                           │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Security Architecture

### Security Layers

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Security Architecture                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        Perimeter Security                                 │  │
│  │                                                                           │  │
│  │  • WAF (OWASP rules, rate limiting, bot protection)                      │  │
│  │  • DDoS protection (CloudFlare / AWS Shield)                             │  │
│  │  • TLS 1.3 termination                                                   │  │
│  │  • Certificate pinning for mobile clients                                │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                       Application Security                                │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    Authentication                                   │  │  │
│  │  │                                                                     │  │  │
│  │  │  • API Keys for server-to-server                                   │  │  │
│  │  │  • JWT for user sessions                                           │  │  │
│  │  │  • OAuth 2.0 for third-party integrations                          │  │  │
│  │  │  • Mutual TLS for enterprise clients                               │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    Authorization                                    │  │  │
│  │  │                                                                     │  │  │
│  │  │  • RBAC for organization access                                    │  │  │
│  │  │  • Per-API-key permissions (languages, domains, features)          │  │  │
│  │  │  • Usage quotas and billing limits                                 │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                         Data Security                                     │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    In Transit                                       │  │  │
│  │  │                                                                     │  │  │
│  │  │  • TLS 1.3 for all external connections                            │  │  │
│  │  │  • mTLS for internal service-to-service                            │  │  │
│  │  │  • Encrypted WebSocket (wss://)                                    │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    At Rest                                          │  │  │
│  │  │                                                                     │  │  │
│  │  │  • AES-256 for stored audio (if retention enabled)                 │  │  │
│  │  │  • Encrypted Redis (TLS + at-rest encryption)                      │  │  │
│  │  │  • KMS for key management                                          │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    Data Handling                                    │  │  │
│  │  │                                                                     │  │  │
│  │  │  • No audio retention by default (streaming only)                  │  │  │
│  │  │  • PII detection and redaction                                     │  │  │
│  │  │  • Data residency controls (region-specific processing)            │  │  │
│  │  │  • Audit logging for all data access                               │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                      Infrastructure Security                              │  │
│  │                                                                           │  │
│  │  • Network segmentation (VPC, private subnets)                           │  │
│  │  • Pod security policies                                                 │  │
│  │  • Secrets management (Vault / AWS Secrets Manager)                      │  │
│  │  • Container image scanning                                              │  │
│  │  • Runtime security (Falco)                                              │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Observability

### Metrics, Logging, and Tracing

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          Observability Stack                                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                           Metrics (Prometheus)                            │  │
│  │                                                                           │  │
│  │  Business Metrics:                     Technical Metrics:                 │  │
│  │  • rtlt_sessions_active                • rtlt_asr_latency_seconds        │  │
│  │  • rtlt_translations_total             • rtlt_nmt_latency_seconds        │  │
│  │  • rtlt_audio_minutes_processed        • rtlt_tts_latency_seconds        │  │
│  │  • rtlt_words_translated               • rtlt_e2e_latency_seconds        │  │
│  │  • rtlt_language_pair_usage            • rtlt_gpu_utilization            │  │
│  │                                        • rtlt_batch_size_histogram       │  │
│  │                                        • rtlt_queue_depth                │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                           Logging (ELK / Loki)                            │  │
│  │                                                                           │  │
│  │  Structured Logging Format:                                              │  │
│  │  {                                                                        │  │
│  │    "timestamp": "2024-01-15T10:30:00Z",                                  │  │
│  │    "level": "info",                                                       │  │
│  │    "service": "asr",                                                      │  │
│  │    "trace_id": "abc123",                                                  │  │
│  │    "session_id": "sess_456",                                             │  │
│  │    "event": "transcription_complete",                                     │  │
│  │    "source_lang": "yo",                                                   │  │
│  │    "latency_ms": 185,                                                     │  │
│  │    "word_count": 12                                                       │  │
│  │  }                                                                        │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                       Distributed Tracing (Jaeger)                        │  │
│  │                                                                           │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐ │  │
│  │  │                    Trace: translate_stream                          │ │  │
│  │  │                                                                      │ │  │
│  │  │  gateway.receive_audio        ├──────┤                              │ │  │
│  │  │  audio.process_vad               ├────┤                             │ │  │
│  │  │  asr.transcribe                     ├──────────────┤                │ │  │
│  │  │  nmt.translate                                      ├──────┤        │ │  │
│  │  │  tts.synthesize                                            ├──────┤ │ │  │
│  │  │  gateway.send_audio                                               ├─┤│ │  │
│  │  │                                                                      │ │  │
│  │  │  0ms        100ms       200ms       300ms       400ms       500ms   │ │  │
│  │  └─────────────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                       Dashboards (Grafana)                                │  │
│  │                                                                           │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐           │  │
│  │  │ System Overview │  │  Latency SLOs   │  │  Model Health   │           │  │
│  │  │                 │  │                 │  │                 │           │  │
│  │  │ • Active sess.  │  │ • P50, P95, P99 │  │ • GPU util.     │           │  │
│  │  │ • Throughput    │  │ • SLO breaches  │  │ • Batch sizes   │           │  │
│  │  │ • Error rate    │  │ • By component  │  │ • Queue depth   │           │  │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘           │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Key SLIs and SLOs

| SLI | SLO Target | Measurement |
|-----|------------|-------------|
| Availability | 99.9% | Successful requests / Total requests |
| E2E Latency (P95) | < 600ms | Time from audio in to audio out |
| ASR WER | < 20% | Word error rate on test set |
| Translation BLEU | > 25 | BLEU score on test set |
| TTS MOS | > 3.8 | Mean opinion score |
| Error Rate | < 0.1% | Failed translations / Total |

---

## 14. Failure Modes & Recovery

### Failure Scenarios

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        Failure Modes and Recovery                                │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        Component Failures                                 │  │
│  │                                                                           │  │
│  │  Failure                    │ Detection        │ Recovery                │  │
│  │  ────────────────────────────────────────────────────────────────────────│  │
│  │  ASR pod crash              │ K8s liveness     │ Auto-restart + retry    │  │
│  │  GPU OOM                    │ CUDA error       │ Request smaller batch   │  │
│  │  Model load failure         │ Health check     │ Fall back to smaller    │  │
│  │  Translation timeout        │ gRPC deadline    │ Return partial result   │  │
│  │  TTS quality degradation    │ MOS monitoring   │ Switch to backup voice  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     Graceful Degradation Strategy                         │  │
│  │                                                                           │  │
│  │                     Full Quality                                          │  │
│  │                         │                                                 │  │
│  │                         ▼                                                 │  │
│  │  ┌─────────────────────────────────────────┐                             │  │
│  │  │ Level 1: High Load                      │                             │  │
│  │  │ • Increase batching (higher latency)   │                             │  │
│  │  │ • Reduce TTS quality (faster synthesis)│                             │  │
│  │  └─────────────────────────────────────────┘                             │  │
│  │                         │                                                 │  │
│  │                         ▼                                                 │  │
│  │  ┌─────────────────────────────────────────┐                             │  │
│  │  │ Level 2: Component Degraded             │                             │  │
│  │  │ • Use smaller ASR model                │                             │  │
│  │  │ • Skip context for translation         │                             │  │
│  │  │ • Use cached common phrases            │                             │  │
│  │  └─────────────────────────────────────────┘                             │  │
│  │                         │                                                 │  │
│  │                         ▼                                                 │  │
│  │  ┌─────────────────────────────────────────┐                             │  │
│  │  │ Level 3: Critical Failure               │                             │  │
│  │  │ • Return text-only (no TTS)            │                             │  │
│  │  │ • Return transcript-only (no NMT)      │                             │  │
│  │  │ • Queue requests for later processing  │                             │  │
│  │  └─────────────────────────────────────────┘                             │  │
│  │                         │                                                 │  │
│  │                         ▼                                                 │  │
│  │                    Service Unavailable                                    │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        Circuit Breaker Pattern                            │  │
│  │                                                                           │  │
│  │              ┌──────────┐                                                │  │
│  │              │  Closed  │◀─────────────────────┐                         │  │
│  │              │ (normal) │                      │                         │  │
│  │              └────┬─────┘                      │                         │  │
│  │                   │                            │                         │  │
│  │       Failures >  │                            │ Success                 │  │
│  │       threshold   │                            │ rate OK                 │  │
│  │                   ▼                            │                         │  │
│  │              ┌──────────┐            ┌──────────┐                        │  │
│  │              │   Open   │───────────▶│Half-Open │                        │  │
│  │              │ (reject) │  timeout   │ (probe)  │                        │  │
│  │              └──────────┘            └────┬─────┘                        │  │
│  │                   ▲                       │                              │  │
│  │                   │      Probe fails      │                              │  │
│  │                   └───────────────────────┘                              │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Recovery Procedures

```python
class ResilienceManager:
    """
    Manages failure recovery and graceful degradation.
    """

    def __init__(self):
        self.circuit_breakers = {
            'asr': CircuitBreaker(failure_threshold=5, recovery_timeout=30),
            'nmt': CircuitBreaker(failure_threshold=3, recovery_timeout=20),
            'tts': CircuitBreaker(failure_threshold=5, recovery_timeout=30),
        }
        self.degradation_level = 0

    async def execute_with_fallback(
        self,
        component: str,
        primary_fn: Callable,
        fallback_fn: Callable
    ):
        """
        Execute with circuit breaker and fallback.
        """
        breaker = self.circuit_breakers[component]

        if breaker.is_open():
            metrics.increment(f"{component}_circuit_open")
            return await fallback_fn()

        try:
            result = await asyncio.wait_for(
                primary_fn(),
                timeout=self.get_timeout(component)
            )
            breaker.record_success()
            return result

        except (asyncio.TimeoutError, ServiceError) as e:
            breaker.record_failure()
            metrics.increment(f"{component}_failure")

            if breaker.is_open():
                logger.warning(f"Circuit breaker opened for {component}")

            return await fallback_fn()

    def get_timeout(self, component: str) -> float:
        """
        Dynamic timeout based on degradation level.
        """
        base_timeouts = {'asr': 0.3, 'nmt': 0.15, 'tts': 0.2}
        # Allow longer timeouts when degraded
        multiplier = 1 + (self.degradation_level * 0.5)
        return base_timeouts[component] * multiplier
```

---

## Appendix: Technology Decisions

### Why These Technologies?

| Component | Choice | Alternatives Considered | Rationale |
|-----------|--------|-------------------------|-----------|
| ASR | Whisper | Wav2Vec2, Conformer | Best multilingual, fine-tunable |
| NMT | NLLB | mBART, M2M-100 | Supports Nigerian languages natively |
| TTS | VITS | Tacotron2, FastSpeech2 | Best quality/speed tradeoff |
| Model Serving | Triton | TorchServe, TF Serving | Dynamic batching, multi-model |
| Streaming | Kafka | RabbitMQ, Redis Streams | Throughput, replay capability |
| Gateway | Kong | Envoy, NGINX | WebSocket support, plugins |

### Future Architecture Considerations

1. **Federated Learning**: Train on-device without centralizing data
2. **Mixture of Experts**: Specialized models for each language pair
3. **Neural Audio Codec**: Replace Opus with learned compression (e.g., Encodec)
4. **Speculative Decoding**: Parallel translation paths for lower latency
5. **Self-Improving Pipeline**: Use translation feedback to fine-tune models

---

*This architecture document is a living document and will be updated as the system evolves.*
