# Step 3: Audio Pipeline

**Goal:** Build the audio processing layer — microphone capture, voice activity detection (VAD), buffering, and format conversion. This determines when to send audio to the model for translation.

**Time:** 45 minutes

**Prerequisite:** [Step 2](STEP_02_MODEL.md) completed.

---

## Why VAD Matters

Without VAD, you'd have to choose between:
- **Send everything** — the model processes silence, background noise, wasted GPU time
- **Fixed chunks** — cut sentences in the middle, bad translations

VAD detects when the user starts and stops speaking. It collects a complete utterance, then sends it to Seamless in one shot. This gives the model full context and avoids partial-sentence translations.

```
Audio stream:  [silence][  speaking  ][silence][  speaking  ][silence]
VAD output:             ^─ segment 1 ─^        ^─ segment 2 ─^
                        │                      │
                        └── Send to Seamless   └── Send to Seamless
```

---

## 3.1 Silero VAD Integration

**`src/audio.py`**

```python
"""Audio processing: VAD, buffering, and format conversion."""

from collections import deque
from typing import Optional

import numpy as np
import torch


class VoiceActivityDetector:
    """Silero VAD wrapper for detecting speech segments."""

    def __init__(
        self,
        threshold: float = 0.5,
        sample_rate: int = 16000,
        min_speech_ms: int = 250,
        max_silence_ms: int = 500,
    ):
        self.threshold = threshold
        self.sample_rate = sample_rate
        self.min_speech_ms = min_speech_ms
        self.max_silence_ms = max_silence_ms

        self._model, self._utils = torch.hub.load(
            repo_or_dir="snakers4/silero-vad",
            model="silero_vad",
        )
        self._model.eval()

        self.reset()

    def reset(self):
        """Reset VAD state for a new session."""
        self._is_speaking = False
        self._speech_buffer: list[np.ndarray] = []
        self._silence_samples = 0
        self._speech_samples = 0
        self._min_speech_samples = int(self.sample_rate * self.min_speech_ms / 1000)
        self._max_silence_samples = int(self.sample_rate * self.max_silence_ms / 1000)
        self._model.reset_states()

    def process_chunk(self, audio: np.ndarray) -> Optional[np.ndarray]:
        """
        Process an audio chunk through VAD.

        Args:
            audio: Float32 numpy array, 16kHz, mono, values in [-1, 1]

        Returns:
            Complete speech segment as numpy array when speech ends,
            or None if still collecting.
        """
        tensor = torch.from_numpy(audio).float()
        speech_prob = self._model(tensor, self.sample_rate).item()

        is_speech = speech_prob >= self.threshold

        if is_speech:
            self._silence_samples = 0
            self._speech_samples += len(audio)
            self._speech_buffer.append(audio)

            if not self._is_speaking and self._speech_samples >= self._min_speech_samples:
                self._is_speaking = True

        else:
            if self._is_speaking:
                self._silence_samples += len(audio)
                self._speech_buffer.append(audio)

                if self._silence_samples >= self._max_silence_samples:
                    segment = np.concatenate(self._speech_buffer)
                    self._speech_buffer.clear()
                    self._is_speaking = False
                    self._speech_samples = 0
                    self._silence_samples = 0
                    return segment
            else:
                self._speech_buffer.clear()
                self._speech_samples = 0

        return None

    @property
    def is_speaking(self) -> bool:
        return self._is_speaking


class AudioProcessor:
    """Handles audio format conversion and preprocessing."""

    @staticmethod
    def pcm_int16_to_float32(pcm_bytes: bytes) -> np.ndarray:
        """Convert raw PCM int16 bytes to float32 numpy array."""
        audio = np.frombuffer(pcm_bytes, dtype=np.int16)
        return audio.astype(np.float32) / 32768.0

    @staticmethod
    def float32_to_pcm_int16(audio: np.ndarray) -> bytes:
        """Convert float32 numpy array to PCM int16 bytes."""
        audio = np.clip(audio, -1.0, 1.0)
        pcm = (audio * 32767).astype(np.int16)
        return pcm.tobytes()

    @staticmethod
    def resample(audio: np.ndarray, from_sr: int, to_sr: int) -> np.ndarray:
        """Resample audio to a different sample rate."""
        if from_sr == to_sr:
            return audio
        import torchaudio
        tensor = torch.from_numpy(audio).float().unsqueeze(0)
        resampler = torchaudio.transforms.Resample(from_sr, to_sr)
        resampled = resampler(tensor)
        return resampled.squeeze(0).numpy()

    @staticmethod
    def normalize(audio: np.ndarray) -> np.ndarray:
        """Normalize audio volume to [-1, 1] range."""
        peak = np.max(np.abs(audio))
        if peak > 0:
            return audio / peak
        return audio
```

---

## 3.2 Test VAD

**`tests/test_audio.py`**

```python
"""Test audio processing and VAD."""

import numpy as np
import pytest
from src.audio import VoiceActivityDetector, AudioProcessor


def generate_sine_wave(freq, duration_ms, sample_rate=16000):
    """Generate a sine wave (simulates speech)."""
    t = np.linspace(0, duration_ms / 1000, int(sample_rate * duration_ms / 1000))
    return (np.sin(2 * np.pi * freq * t) * 0.5).astype(np.float32)


def generate_silence(duration_ms, sample_rate=16000):
    """Generate silence."""
    samples = int(sample_rate * duration_ms / 1000)
    return np.zeros(samples, dtype=np.float32)


class TestAudioProcessor:
    def test_pcm_round_trip(self):
        original = np.array([0.0, 0.5, -0.5, 1.0, -1.0], dtype=np.float32)
        pcm = AudioProcessor.float32_to_pcm_int16(original)
        recovered = AudioProcessor.pcm_int16_to_float32(pcm)
        np.testing.assert_allclose(original, recovered, atol=1e-4)

    def test_normalize(self):
        audio = np.array([0.1, 0.2, -0.3], dtype=np.float32)
        normed = AudioProcessor.normalize(audio)
        assert abs(np.max(np.abs(normed)) - 1.0) < 1e-6

    def test_normalize_silence(self):
        silence = np.zeros(100, dtype=np.float32)
        normed = AudioProcessor.normalize(silence)
        assert np.all(normed == 0)


class TestVAD:
    def test_creates(self):
        vad = VoiceActivityDetector()
        assert not vad.is_speaking

    def test_silence_returns_none(self):
        vad = VoiceActivityDetector()
        silence = generate_silence(100)
        result = vad.process_chunk(silence)
        assert result is None
        assert not vad.is_speaking

    def test_reset(self):
        vad = VoiceActivityDetector()
        vad.reset()
        assert not vad.is_speaking
```

Run tests:

```bash
python -m pytest tests/test_audio.py -v
```

---

## 3.3 Test VAD with Real Audio

Create a script that captures from your microphone and shows VAD in action:

**`scripts/test_vad.py`**

```python
"""Test VAD with microphone input."""

import sys
import time
import numpy as np
import soundfile as sf

from src.audio import VoiceActivityDetector, AudioProcessor

SAMPLE_RATE = 16000
CHUNK_MS = 100  # 100ms chunks
CHUNK_SAMPLES = int(SAMPLE_RATE * CHUNK_MS / 1000)


def test_with_file(filepath: str):
    """Test VAD with an audio file."""
    print(f"Processing: {filepath}")

    audio, sr = sf.read(filepath, dtype="float32")
    if sr != SAMPLE_RATE:
        audio = AudioProcessor.resample(audio, sr, SAMPLE_RATE)

    if audio.ndim > 1:
        audio = audio[:, 0]  # Take first channel

    vad = VoiceActivityDetector(
        threshold=0.5,
        min_speech_ms=250,
        max_silence_ms=500,
    )

    segments = []
    total_chunks = len(audio) // CHUNK_SAMPLES

    for i in range(total_chunks):
        chunk = audio[i * CHUNK_SAMPLES : (i + 1) * CHUNK_SAMPLES]
        segment = vad.process_chunk(chunk)

        status = "SPEECH" if vad.is_speaking else "silence"
        time_ms = i * CHUNK_MS
        print(f"  [{time_ms:6d}ms] {status}")

        if segment is not None:
            duration_s = len(segment) / SAMPLE_RATE
            segments.append(segment)
            print(f"  >>> Speech segment detected: {duration_s:.2f}s")

            # Save segment
            filename = f"vad_segment_{len(segments)}.wav"
            sf.write(filename, segment, SAMPLE_RATE)
            print(f"  >>> Saved to {filename}")

    print(f"\nTotal segments detected: {len(segments)}")


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python scripts/test_vad.py <audio_file.wav>")
        print("\nYou can use one of the test files from Step 2:")
        print("  python scripts/test_vad.py output_t2st.wav")
        sys.exit(1)

    test_with_file(sys.argv[1])
```

Run it with one of the audio files from Step 2:

```bash
python scripts/test_vad.py output_t2st.wav
```

---

## 3.4 Audio Buffer for Streaming

When audio comes in over WebSocket, we receive small chunks (e.g., 100ms). The VAD collects these into complete speech segments. Here's the flow:

```
WebSocket chunks (100ms each)
    │
    ▼
┌──────────────┐
│ AudioBuffer  │  Collects raw PCM chunks
└──────┬───────┘
       │ float32 chunks
       ▼
┌──────────────┐
│     VAD      │  Detects speech start/end
└──────┬───────┘
       │ complete speech segment (when speech ends)
       ▼
┌──────────────┐
│   Seamless   │  Translates the segment
└──────┬───────┘
       │ translated audio + text
       ▼
  Send to client
```

The `AudioProcessor.pcm_int16_to_float32()` method handles the WebSocket binary data (PCM int16) → VAD input (float32) conversion.

The `AudioProcessor.float32_to_pcm_int16()` handles the Seamless output (float32) → WebSocket binary response (PCM int16) conversion.

---

## Expected Output

After completing this step:

- [x] `src/audio.py` — VAD and audio processing utilities
- [x] VAD correctly detects speech segments from audio
- [x] Audio format conversion (PCM int16 ↔ float32) works
- [x] Tests pass for audio processing

---

## Key Parameters to Tune

| Parameter | Default | Effect |
|-----------|---------|--------|
| `threshold` | 0.5 | Higher = fewer false positives, may miss quiet speech |
| `min_speech_ms` | 250 | Ignore very short sounds (clicks, pops) |
| `max_silence_ms` | 500 | How long to wait after speech stops before triggering |

For real-time conversation, `max_silence_ms=500` gives a natural pause. For faster response, try `300`. For more complete sentences, try `700`.

---

## Next Step

→ [Step 4: Translation Service](STEP_04_SERVICE.md) — Combine the model and audio pipeline into a translation service.
