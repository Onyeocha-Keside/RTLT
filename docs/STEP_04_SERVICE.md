# Step 4: Translation Service

**Goal:** Combine the model wrapper and audio pipeline into a translation service that accepts audio chunks and returns translated audio + text.

**Time:** 30 minutes

**Prerequisite:** [Step 3](STEP_03_AUDIO.md) completed.

---

## 4.1 Configuration

**`src/config.py`**

```python
"""RTLT configuration."""

from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # Device
    device: str = "auto"  # "cuda", "mps", "cpu", or "auto"

    # Model
    model_name: str = "seamlessM4T_v2_large"

    # Default languages
    source_lang: str = "eng"
    target_lang: str = "yor"

    # Audio
    sample_rate: int = 16000
    chunk_duration_ms: int = 100

    # VAD
    vad_threshold: float = 0.5
    min_speech_ms: int = 250
    max_silence_ms: int = 500

    # Server
    host: str = "0.0.0.0"
    port: int = 8000

    model_config = {"env_prefix": "RTLT_"}


settings = Settings()
```

---

## 4.2 Session Management

Each connected client gets a session that tracks its language pair and VAD state.

**`src/session.py`**

```python
"""Translation session management."""

import time
import uuid
from dataclasses import dataclass, field

from src.audio import VoiceActivityDetector
from src.config import settings


@dataclass
class Session:
    id: str = field(default_factory=lambda: str(uuid.uuid4())[:8])
    source_lang: str = settings.source_lang
    target_lang: str = settings.target_lang
    created_at: float = field(default_factory=time.time)
    turn_count: int = 0

    def __post_init__(self):
        self.vad = VoiceActivityDetector(
            threshold=settings.vad_threshold,
            min_speech_ms=settings.min_speech_ms,
            max_silence_ms=settings.max_silence_ms,
        )

    def reset_vad(self):
        self.vad.reset()

    def swap_languages(self):
        self.source_lang, self.target_lang = self.target_lang, self.source_lang


class SessionManager:
    """Manages active translation sessions."""

    def __init__(self):
        self._sessions: dict[str, Session] = {}

    def create(
        self,
        source_lang: str = settings.source_lang,
        target_lang: str = settings.target_lang,
    ) -> Session:
        session = Session(source_lang=source_lang, target_lang=target_lang)
        self._sessions[session.id] = session
        return session

    def get(self, session_id: str) -> Session | None:
        return self._sessions.get(session_id)

    def remove(self, session_id: str):
        self._sessions.pop(session_id, None)

    @property
    def active_count(self) -> int:
        return len(self._sessions)
```

---

## 4.3 Translation Pipeline

The pipeline ties together VAD + Model. It receives raw audio chunks and produces translation results.

**`src/pipeline.py`**

```python
"""Translation pipeline: audio in → translated audio + text out."""

import time
import logging
from dataclasses import dataclass
from typing import Optional

import numpy as np

from src.audio import AudioProcessor, VoiceActivityDetector
from src.config import settings
from src.model import TranslationModel
from src.session import Session

logger = logging.getLogger(__name__)


@dataclass
class TranslationResult:
    source_text: str
    translated_text: str
    translated_audio: bytes  # PCM int16
    source_lang: str
    target_lang: str
    output_sample_rate: int
    inference_time_ms: float


class TranslationPipeline:
    """
    Main translation pipeline.

    Flow:
        1. Receive PCM int16 audio chunks from WebSocket
        2. Convert to float32
        3. Feed to VAD
        4. When VAD detects end of speech → send segment to Seamless
        5. Return translated audio (PCM int16) + text
    """

    def __init__(self, model: Optional[TranslationModel] = None):
        if model is None:
            logger.info("Loading translation model...")
            self.model = TranslationModel(
                model_name=settings.model_name,
                device=settings.device if settings.device != "auto" else None,
            )
            logger.info(f"Model loaded on {self.model.device}")
        else:
            self.model = model

    def process_audio_chunk(
        self,
        pcm_bytes: bytes,
        session: Session,
    ) -> Optional[TranslationResult]:
        """
        Process a chunk of PCM int16 audio.

        Returns a TranslationResult when a complete speech segment
        has been detected and translated, or None if still collecting.
        """
        audio_float = AudioProcessor.pcm_int16_to_float32(pcm_bytes)
        speech_segment = session.vad.process_chunk(audio_float)

        if speech_segment is None:
            return None

        return self._translate_segment(speech_segment, session)

    def translate_audio(
        self,
        audio: np.ndarray,
        sample_rate: int,
        source_lang: str,
        target_lang: str,
    ) -> TranslationResult:
        """Translate a complete audio segment (no VAD)."""
        start = time.perf_counter()

        translated_text, output_audio, output_sr = self.model.translate_speech_to_speech(
            audio=audio,
            sample_rate=sample_rate,
            src_lang=source_lang,
            tgt_lang=target_lang,
        )

        source_text = self.model.transcribe(audio, sample_rate, source_lang)

        elapsed_ms = (time.perf_counter() - start) * 1000

        output_pcm = AudioProcessor.float32_to_pcm_int16(output_audio)

        return TranslationResult(
            source_text=source_text,
            translated_text=translated_text,
            translated_audio=output_pcm,
            source_lang=source_lang,
            target_lang=target_lang,
            output_sample_rate=output_sr,
            inference_time_ms=elapsed_ms,
        )

    def translate_text(
        self,
        text: str,
        source_lang: str,
        target_lang: str,
    ) -> str:
        """Translate text only."""
        return self.model.translate_text_to_text(text, source_lang, target_lang)

    def _translate_segment(
        self,
        segment: np.ndarray,
        session: Session,
    ) -> TranslationResult:
        """Translate a complete speech segment detected by VAD."""
        start = time.perf_counter()

        translated_text, output_audio, output_sr = self.model.translate_speech_to_speech(
            audio=segment,
            sample_rate=settings.sample_rate,
            src_lang=session.source_lang,
            tgt_lang=session.target_lang,
        )

        source_text = self.model.transcribe(
            segment, settings.sample_rate, session.source_lang
        )

        elapsed_ms = (time.perf_counter() - start) * 1000

        session.turn_count += 1
        session.reset_vad()

        output_pcm = AudioProcessor.float32_to_pcm_int16(output_audio)

        logger.info(
            f"[{session.id}] Turn {session.turn_count}: "
            f"'{source_text}' → '{translated_text}' ({elapsed_ms:.0f}ms)"
        )

        return TranslationResult(
            source_text=source_text,
            translated_text=translated_text,
            translated_audio=output_pcm,
            source_lang=session.source_lang,
            target_lang=session.target_lang,
            output_sample_rate=output_sr,
            inference_time_ms=elapsed_ms,
        )
```

---

## 4.4 Test the Pipeline

**`tests/test_pipeline.py`**

```python
"""Test the translation pipeline."""

import numpy as np
import soundfile as sf
import pytest
from src.pipeline import TranslationPipeline
from src.session import Session


@pytest.fixture(scope="module")
def pipeline():
    return TranslationPipeline()


class TestPipeline:
    def test_translate_text(self, pipeline):
        result = pipeline.translate_text("Hello", "eng", "yor")
        assert isinstance(result, str)
        assert len(result) > 0
        print(f"T2TT: Hello → {result}")

    def test_translate_audio_file(self, pipeline):
        # Generate test audio using text-to-speech
        text, audio, sr = pipeline.model.translate_text_to_speech(
            "Good morning", "eng", "yor"
        )

        # Now translate that Yoruba audio back to English
        result = pipeline.translate_audio(
            audio=audio,
            sample_rate=sr,
            source_lang="yor",
            target_lang="eng",
        )

        assert result.translated_text
        assert len(result.translated_audio) > 0
        assert result.inference_time_ms > 0
        print(f"S2ST: Yoruba audio → '{result.translated_text}' ({result.inference_time_ms:.0f}ms)")
```

Run:

```bash
python -m pytest tests/test_pipeline.py -v -s
```

---

## 4.5 End-to-End CLI Test

**`scripts/test_e2e.py`**

```python
"""End-to-end pipeline test: simulate a conversation."""

import numpy as np
import soundfile as sf
from src.pipeline import TranslationPipeline
from src.session import Session

def main():
    print("Loading pipeline...")
    pipeline = TranslationPipeline()
    print(f"Ready on {pipeline.model.device}\n")

    session = Session(source_lang="eng", target_lang="yor")

    # Simulate: English speaker says something
    print("=== Turn 1: English → Yoruba ===")
    text, audio, sr = pipeline.model.translate_text_to_speech(
        "Hello, my name is David. How can I help you today?",
        "eng", "eng"  # Generate English speech
    )
    print(f"  Speaker (eng): Generated speech for test")

    # Translate English speech → Yoruba
    result = pipeline.translate_audio(audio, sr, "eng", "yor")
    print(f"  Heard: '{result.source_text}'")
    print(f"  Translated: '{result.translated_text}'")
    print(f"  Inference: {result.inference_time_ms:.0f}ms")
    sf.write("e2e_turn1_yor.wav", np.frombuffer(result.translated_audio, dtype=np.int16).astype(np.float32) / 32768.0, result.output_sample_rate)

    # Simulate: Yoruba speaker responds
    print("\n=== Turn 2: Yoruba → English ===")
    text, audio, sr = pipeline.model.translate_text_to_speech(
        "Mo nife lati ra oogun.", "yor", "yor"  # Generate Yoruba speech
    )

    # Translate Yoruba speech → English
    result = pipeline.translate_audio(audio, sr, "yor", "eng")
    print(f"  Heard: '{result.source_text}'")
    print(f"  Translated: '{result.translated_text}'")
    print(f"  Inference: {result.inference_time_ms:.0f}ms")
    sf.write("e2e_turn2_eng.wav", np.frombuffer(result.translated_audio, dtype=np.int16).astype(np.float32) / 32768.0, result.output_sample_rate)

    print("\nConversation complete. Check the .wav files.")

if __name__ == "__main__":
    main()
```

```bash
python scripts/test_e2e.py
```

---

## Expected Output

After completing this step:

- [x] `src/config.py` — centralized configuration
- [x] `src/session.py` — per-client session management
- [x] `src/pipeline.py` — complete translation pipeline
- [x] Pipeline processes audio through VAD → Seamless → output
- [x] Text translation works
- [x] End-to-end conversation simulation works

---

## Architecture So Far

```
src/
├── __init__.py
├── config.py      ← Settings (languages, device, VAD params)
├── model.py       ← SeamlessM4T v2 wrapper
├── audio.py       ← VAD + audio format conversion
├── session.py     ← Per-client state
└── pipeline.py    ← Ties it all together
```

The pipeline is the core of RTLT. Everything built from here connects to it:
- Step 5: WebSocket server calls `pipeline.process_audio_chunk()`
- Step 6: Web client sends audio over WebSocket
- Step 7: Docker wraps the whole thing

---

## Next Step

→ [Step 5: WebSocket Server](STEP_05_SERVER.md) — Expose the pipeline as a real-time WebSocket API.
