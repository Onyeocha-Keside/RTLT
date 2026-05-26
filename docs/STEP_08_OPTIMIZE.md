# Step 8: Optimization

**Goal:** Reduce inference latency, optimize GPU memory usage, and prepare RTLT for production scale.

**Time:** Variable — each optimization is independent.

**Prerequisite:** [Step 7](STEP_07_DEPLOY.md) completed. RTLT running and functional.

---

## 8.1 Baseline Measurement

Before optimizing, measure what you have.

**`scripts/benchmark.py`**

```python
"""Benchmark RTLT translation latency."""

import time
import numpy as np
import torch
from src.model import TranslationModel

def benchmark():
    model = TranslationModel()
    print(f"Device: {model.device}, dtype: {model.dtype}")
    print(f"GPU memory allocated: {torch.cuda.memory_allocated() / 1e9:.1f} GB" if torch.cuda.is_available() else "CPU mode")

    # Generate test audio: 3 seconds of speech-like signal
    sr = 16000
    duration_s = 3.0
    t = np.linspace(0, duration_s, int(sr * duration_s))
    test_audio = (np.sin(2 * np.pi * 440 * t) * 0.3).astype(np.float32)

    # Warm up (first run is always slower)
    print("\nWarm-up run...")
    model.translate_text_to_text("Hello", "eng", "yor")

    # Benchmark T2TT
    print("\n--- T2TT (eng→yor) ---")
    sentences = [
        "Hello, how are you?",
        "I would like to schedule an appointment for tomorrow.",
        "The patient is experiencing severe headaches and dizziness.",
    ]
    for s in sentences:
        times = []
        for _ in range(5):
            start = time.perf_counter()
            model.translate_text_to_text(s, "eng", "yor")
            times.append((time.perf_counter() - start) * 1000)
        avg = sum(times) / len(times)
        print(f"  '{s[:40]}...' → {avg:.0f}ms avg (min {min(times):.0f}ms)")

    # Benchmark S2ST with real audio if available
    try:
        import soundfile as sf
        audio, file_sr = sf.read("output_t2st.wav", dtype="float32")
        print(f"\n--- S2ST (file, {len(audio)/file_sr:.1f}s) ---")
        times = []
        for _ in range(5):
            start = time.perf_counter()
            model.translate_speech_to_speech(audio, file_sr, "yor", "eng")
            times.append((time.perf_counter() - start) * 1000)
        avg = sum(times) / len(times)
        print(f"  Average: {avg:.0f}ms (min {min(times):.0f}ms)")
    except FileNotFoundError:
        print("\n  (No test audio file found. Run test_translation.py first.)")

    if torch.cuda.is_available():
        print(f"\nGPU memory used: {torch.cuda.max_memory_allocated() / 1e9:.2f} GB")

if __name__ == "__main__":
    benchmark()
```

```bash
python scripts/benchmark.py
```

Record your baseline numbers. All optimizations below should improve on these.

---

## 8.2 Model Precision (FP16 / BF16)

FP16 inference halves memory usage and typically improves throughput on NVIDIA GPUs.

**Already enabled** in `src/model.py`:
```python
self.dtype = torch.float16 if self.device.type == "cuda" else torch.float32
```

If your GPU supports BF16 (A100, H100, RTX 40 series):

```python
self.dtype = torch.bfloat16 if self.device.type == "cuda" else torch.float32
```

BF16 has better numerical stability than FP16, with the same memory savings.

---

## 8.3 Use the Medium Model for Lower Latency

The large model (2.3B params) gives best quality but the medium model is significantly faster:

| Model | Parameters | VRAM (FP16) | Relative Speed |
|-------|-----------|-------------|----------------|
| `seamlessM4T_v2_large` | 2.3B | ~6GB | 1x (baseline) |
| `seamlessM4T_medium` | 1.2B | ~3GB | ~1.5-2x faster |

To use the medium model:

```bash
# In .env
RTLT_MODEL_NAME=seamlessM4T_medium
```

Trade-off: ~2-3 BLEU points lower quality for ~40-50% lower latency. For real-time conversation, the speed gain often outweighs the quality loss.

---

## 8.4 CUDA Optimizations

Add these to `src/model.py` `__init__`:

```python
if self.device.type == "cuda":
    # Enable TF32 for faster matrix multiplication on Ampere+ GPUs
    torch.backends.cuda.matmul.allow_tf32 = True
    torch.backends.cudnn.allow_tf32 = True

    # Enable cudnn benchmark for consistent input sizes
    torch.backends.cudnn.benchmark = True
```

### torch.compile (PyTorch 2.x)

For PyTorch 2.0+, `torch.compile` can speed up inference:

```python
# In model.py, after loading the translator
if self.device.type == "cuda" and hasattr(torch, "compile"):
    self.translator.model = torch.compile(self.translator.model, mode="reduce-overhead")
```

**Note:** First inference after compile is slow (compilation step). Subsequent inferences are faster. This works best when input shapes are consistent.

---

## 8.5 VAD Tuning

VAD parameters affect perceived latency — the time from when the user stops speaking to when they hear the translation.

| Parameter | Aggressive | Balanced | Conservative |
|-----------|-----------|----------|--------------|
| `max_silence_ms` | 300 | 500 | 700 |
| `min_speech_ms` | 150 | 250 | 400 |
| `threshold` | 0.4 | 0.5 | 0.6 |
| **Effect** | Faster response, may cut off speech | Good default | Waits longer, fewer false triggers |

For fast-paced conversation, use aggressive settings:

```bash
RTLT_MAX_SILENCE_MS=300
RTLT_MIN_SPEECH_MS=150
RTLT_VAD_THRESHOLD=0.45
```

---

## 8.6 Concurrent Session Handling

For multiple simultaneous users, the GPU becomes the bottleneck. Strategies:

### Sequential (Simple — Current Approach)

Each translation request is processed one at a time. Simple but sessions wait in line.

### Asyncio Semaphore (Better)

Limit concurrent GPU operations to prevent OOM:

```python
# In pipeline.py
import asyncio

class TranslationPipeline:
    def __init__(self, max_concurrent: int = 2):
        self._semaphore = asyncio.Semaphore(max_concurrent)

    async def process_audio_chunk_async(self, pcm_bytes, session):
        # VAD runs without GPU - no semaphore needed
        audio_float = AudioProcessor.pcm_int16_to_float32(pcm_bytes)
        speech_segment = session.vad.process_chunk(audio_float)

        if speech_segment is None:
            return None

        # Only lock for GPU inference
        async with self._semaphore:
            loop = asyncio.get_event_loop()
            return await loop.run_in_executor(
                None, self._translate_segment, speech_segment, session
            )
```

### Multiple GPUs

If you have multiple GPUs, load one model per GPU and round-robin:

```python
# Load model on each GPU
models = [
    TranslationModel(device=f"cuda:{i}")
    for i in range(torch.cuda.device_count())
]
```

---

## 8.7 Caching Common Translations

For repeated phrases, cache the translation to skip inference:

```python
from functools import lru_cache

class TranslationPipeline:
    @lru_cache(maxsize=1000)
    def _cached_text_translate(self, text: str, src: str, tgt: str) -> str:
        return self.model.translate_text_to_text(text, src, tgt)
```

Audio caching is harder (different speakers produce different audio for the same words), but text translations are highly cacheable.

---

## 8.8 Monitoring

Add Prometheus metrics to track performance in production.

```python
# In server.py
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from fastapi.responses import PlainTextResponse

TRANSLATIONS = Counter("rtlt_translations_total", "Total translations", ["src", "tgt"])
LATENCY = Histogram("rtlt_inference_seconds", "Inference latency", buckets=[0.1, 0.2, 0.3, 0.5, 0.8, 1.0, 2.0])
ACTIVE_SESSIONS = Gauge("rtlt_active_sessions", "Active WebSocket sessions")

@app.get("/metrics")
async def metrics():
    return PlainTextResponse(generate_latest())
```

Then in the pipeline, record metrics after each translation:

```python
TRANSLATIONS.labels(src=session.source_lang, tgt=session.target_lang).inc()
LATENCY.observe(elapsed_ms / 1000)
ACTIVE_SESSIONS.set(session_manager.active_count)
```

### Grafana Dashboard

Key metrics to display:

| Panel | Query | Purpose |
|-------|-------|---------|
| Translations/min | `rate(rtlt_translations_total[5m]) * 60` | Throughput |
| P95 latency | `histogram_quantile(0.95, rtlt_inference_seconds)` | Performance |
| Active sessions | `rtlt_active_sessions` | Load |
| GPU utilization | `nvidia_smi_gpu_utilization` | Capacity |
| GPU memory | `nvidia_smi_memory_used / nvidia_smi_memory_total` | Headroom |

---

## 8.9 Load Testing

Test how many concurrent sessions your setup can handle:

```python
"""Load test: simulate N concurrent WebSocket clients."""

import asyncio
import json
import time
import numpy as np
import websockets

SERVER = "ws://localhost:8000/ws/translate"
SAMPLE_RATE = 16000
NUM_CLIENTS = 10
DURATION_S = 5


async def simulate_client(client_id: int):
    async with websockets.connect(SERVER) as ws:
        # Setup
        session = json.loads(await ws.recv())
        await ws.send(json.dumps({"type": "config", "source_lang": "eng", "target_lang": "yor"}))
        await ws.recv()

        # Generate fake audio (sine wave)
        t = np.linspace(0, DURATION_S, SAMPLE_RATE * DURATION_S)
        audio = (np.sin(2 * np.pi * 440 * t) * 0.3).astype(np.float32)
        pcm = (audio * 32767).astype(np.int16).tobytes()

        chunk_size = SAMPLE_RATE * 100 // 1000 * 2  # 100ms of int16

        start = time.perf_counter()
        for i in range(0, len(pcm), chunk_size):
            await ws.send(pcm[i:i + chunk_size])
            await asyncio.sleep(0.1)
        elapsed = time.perf_counter() - start

        print(f"  Client {client_id}: sent {DURATION_S}s audio in {elapsed:.1f}s")


async def main():
    print(f"Starting {NUM_CLIENTS} concurrent clients...")
    start = time.perf_counter()
    await asyncio.gather(*(simulate_client(i) for i in range(NUM_CLIENTS)))
    print(f"\nAll clients done in {time.perf_counter() - start:.1f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 8.10 Optimization Priority

| Optimization | Effort | Impact | When to Apply |
|-------------|--------|--------|---------------|
| FP16 inference | Done | High | Always (already enabled) |
| VAD tuning | Low | Medium | When latency feels too high |
| CUDA TF32/cuDNN | Low | Medium | NVIDIA Ampere+ GPUs |
| Medium model | Low | High | When latency matters more than quality |
| torch.compile | Medium | Medium | Stable input shapes |
| Text caching | Low | Low-Medium | Repeated phrases common |
| Asyncio semaphore | Medium | High | Multiple concurrent users |
| Multiple GPUs | High | High | When one GPU is saturated |
| Monitoring | Medium | — | Always (for visibility) |

---

## Expected Output

After completing this step:

- [x] Baseline latency measured
- [x] FP16/BF16 inference confirmed
- [x] CUDA optimizations enabled
- [x] VAD tuned for your use case
- [x] Monitoring endpoints ready
- [x] Load test run and capacity known

---

## What's Next

With Steps 1-8 complete, you have a working real-time English ↔ Yoruba voice translation system that:

1. Captures speech from a browser microphone
2. Detects speech segments with VAD
3. Translates speech using SeamlessM4T v2
4. Plays translated audio back to the listener
5. Runs in Docker with GPU support
6. Is optimized for production latency

### Future Improvements

| Feature | Description |
|---------|-------------|
| **Add languages** | Igbo, Hausa, Pidgin — just add language codes, no architecture change |
| **Fine-tune for Nigerian English** | Collect Nigerian English audio data, fine-tune Seamless |
| **SeamlessStreaming** | Replace batch S2ST with streaming for even lower latency |
| **Mobile SDK** | Wrap the WebSocket API in iOS/Android SDKs |
| **Authentication** | Add API key middleware for production access control |
| **Domain adaptation** | Fine-tune on healthcare/finance/logistics terminology |
| **Edge deployment** | Quantize to INT8, deploy on Jetson or similar |
