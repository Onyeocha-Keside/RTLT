# Step 2: Model Integration

**Goal:** Load SeamlessM4T v2 on GPU, test all four translation tasks with English ↔ Yoruba, and build the model wrapper class.

**Time:** 30 minutes

**Prerequisite:** [Step 1](STEP_01_ENVIRONMENT.md) completed.

---

## 2.1 Test the Model Interactively

Before writing any code, confirm the model works with Yoruba.

```python
import torch
from seamless_communication.inference import Translator

# Select device
if torch.cuda.is_available():
    device = torch.device("cuda:0")
    dtype = torch.float16
elif hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
    device = torch.device("mps")
    dtype = torch.float32  # MPS doesn't fully support float16 for all ops
else:
    device = torch.device("cpu")
    dtype = torch.float32

print(f"Using device: {device}, dtype: {dtype}")

# Load model (uses cached weights from Step 1)
translator = Translator(
    model_name_or_card="seamlessM4T_v2_large",
    vocoder_name_or_card="vocoder_v2",
    device=device,
    dtype=dtype,
)
print("Model loaded.")
```

### Test Text-to-Text (T2TT)

```python
# English → Yoruba
text_out, _, _ = translator.predict(
    input="Hello, how are you today?",
    task_str="t2tt",
    tgt_lang="yor",
    src_lang="eng",
)
print(f"eng→yor: Hello, how are you today? → {text_out}")

# Yoruba → English
text_out, _, _ = translator.predict(
    input="Bawo ni, se daadaa ni?",
    task_str="t2tt",
    tgt_lang="eng",
    src_lang="yor",
)
print(f"yor→eng: Bawo ni, se daadaa ni? → {text_out}")
```

### Test Text-to-Speech (T2ST)

```python
import soundfile as sf

# English text → Yoruba speech
text_out, wav, sr = translator.predict(
    input="Good morning, welcome to our office.",
    task_str="t2st",
    tgt_lang="yor",
    src_lang="eng",
)

# Save output audio
audio_array = wav.audio_wavs[0][0].cpu().numpy()
sf.write("test_t2st_yor.wav", audio_array, sr)
print(f"T2ST output saved to test_t2st_yor.wav (sample rate: {sr})")
print(f"Translated text: {text_out}")
```

### Test Speech-to-Text (S2TT)

You need a test audio file. Record one or use the output from the T2ST test above.

```python
# Translate the Yoruba audio back to English text
text_out, _, _ = translator.predict(
    input="test_t2st_yor.wav",
    task_str="s2tt",
    tgt_lang="eng",
)
print(f"S2TT (yor audio → eng text): {text_out}")
```

### Test Speech-to-Speech (S2ST) — The Main Pipeline

```python
# Translate Yoruba audio → English audio
text_out, wav, sr = translator.predict(
    input="test_t2st_yor.wav",
    task_str="s2st",
    tgt_lang="eng",
)

audio_array = wav.audio_wavs[0][0].cpu().numpy()
sf.write("test_s2st_eng.wav", audio_array, sr)
print(f"S2ST output saved to test_s2st_eng.wav")
print(f"Translated text: {text_out}")
```

### Test ASR (Same-Language Transcription)

```python
text_out, _, _ = translator.predict(
    input="test_s2st_eng.wav",
    task_str="asr",
    tgt_lang="eng",
)
print(f"ASR (eng audio → eng text): {text_out}")
```

---

## 2.2 Measure Inference Latency

```python
import time

def benchmark(translator, input_data, task, tgt_lang, src_lang=None, n=5):
    """Run inference n times and report average latency."""
    times = []
    for i in range(n):
        start = time.perf_counter()
        translator.predict(
            input=input_data,
            task_str=task,
            tgt_lang=tgt_lang,
            src_lang=src_lang,
        )
        elapsed = (time.perf_counter() - start) * 1000
        times.append(elapsed)
        print(f"  Run {i+1}: {elapsed:.0f}ms")

    avg = sum(times) / len(times)
    print(f"  Average: {avg:.0f}ms\n")
    return avg

print("=== Latency Benchmark ===\n")

print("T2TT (eng→yor):")
benchmark(translator, "Hello, how are you?", "t2tt", "yor", "eng")

print("T2ST (eng→yor):")
benchmark(translator, "Hello, how are you?", "t2st", "yor", "eng")

print("S2ST (yor→eng):")
benchmark(translator, "test_t2st_yor.wav", "s2st", "eng")
```

**Expected results (A10G / RTX 4090):**

| Task | Latency |
|------|---------|
| T2TT | 50-100ms |
| T2ST | 200-400ms |
| S2ST | 250-450ms |

CPU will be 5-20x slower.

---

## 2.3 Build the Model Wrapper

Now create the reusable model class that the rest of RTLT will use.

**`src/model.py`**

```python
"""SeamlessM4T v2 model wrapper for RTLT."""

from pathlib import Path
from typing import Optional

import numpy as np
import torch
import torchaudio
from seamless_communication.inference import Translator


class TranslationModel:
    """Wraps SeamlessM4T v2 for speech and text translation."""

    def __init__(
        self,
        model_name: str = "seamlessM4T_v2_large",
        device: Optional[str] = None,
    ):
        self.device = self._resolve_device(device)
        self.dtype = torch.float16 if self.device.type == "cuda" else torch.float32

        self.translator = Translator(
            model_name_or_card=model_name,
            vocoder_name_or_card="vocoder_v2",
            device=self.device,
            dtype=self.dtype,
        )
        self._sample_rate: Optional[int] = None

    def _resolve_device(self, device: Optional[str]) -> torch.device:
        if device:
            return torch.device(device)
        if torch.cuda.is_available():
            return torch.device("cuda:0")
        if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
            return torch.device("mps")
        return torch.device("cpu")

    def translate_speech_to_speech(
        self,
        audio: np.ndarray,
        sample_rate: int,
        src_lang: str,
        tgt_lang: str,
    ) -> tuple[str, np.ndarray, int]:
        """
        Translate speech audio to speech in the target language.

        Args:
            audio: Input audio as float32 numpy array, shape (samples,)
            sample_rate: Sample rate of input audio
            src_lang: Source language code (e.g., "eng")
            tgt_lang: Target language code (e.g., "yor")

        Returns:
            (translated_text, output_audio, output_sample_rate)
        """
        audio_tensor = self._prepare_audio(audio, sample_rate)
        text_out, wav, sr = self.translator.predict(
            input=audio_tensor,
            task_str="s2st",
            tgt_lang=tgt_lang,
            src_lang=src_lang,
        )
        output_audio = wav.audio_wavs[0][0].cpu().numpy()
        return str(text_out), output_audio, sr

    def translate_speech_to_text(
        self,
        audio: np.ndarray,
        sample_rate: int,
        tgt_lang: str,
        src_lang: Optional[str] = None,
    ) -> str:
        """Translate speech audio to text in the target language."""
        audio_tensor = self._prepare_audio(audio, sample_rate)
        text_out, _, _ = self.translator.predict(
            input=audio_tensor,
            task_str="s2tt",
            tgt_lang=tgt_lang,
            src_lang=src_lang,
        )
        return str(text_out)

    def translate_text_to_speech(
        self,
        text: str,
        src_lang: str,
        tgt_lang: str,
    ) -> tuple[str, np.ndarray, int]:
        """Translate text to speech in the target language."""
        text_out, wav, sr = self.translator.predict(
            input=text,
            task_str="t2st",
            tgt_lang=tgt_lang,
            src_lang=src_lang,
        )
        output_audio = wav.audio_wavs[0][0].cpu().numpy()
        return str(text_out), output_audio, sr

    def translate_text_to_text(
        self,
        text: str,
        src_lang: str,
        tgt_lang: str,
    ) -> str:
        """Translate text to text in the target language."""
        text_out, _, _ = self.translator.predict(
            input=text,
            task_str="t2tt",
            tgt_lang=tgt_lang,
            src_lang=src_lang,
        )
        return str(text_out)

    def transcribe(
        self,
        audio: np.ndarray,
        sample_rate: int,
        lang: str,
    ) -> str:
        """Transcribe speech to text in the same language (ASR)."""
        audio_tensor = self._prepare_audio(audio, sample_rate)
        text_out, _, _ = self.translator.predict(
            input=audio_tensor,
            task_str="asr",
            tgt_lang=lang,
        )
        return str(text_out)

    def _prepare_audio(self, audio: np.ndarray, sample_rate: int) -> torch.Tensor:
        """Convert numpy audio to tensor, resample to 16kHz if needed."""
        tensor = torch.from_numpy(audio).float()
        if tensor.dim() == 1:
            tensor = tensor.unsqueeze(0)  # Add channel dim

        if sample_rate != 16000:
            resampler = torchaudio.transforms.Resample(sample_rate, 16000)
            tensor = resampler(tensor)

        return tensor.squeeze(0)
```

---

## 2.4 Test the Wrapper

**`scripts/test_translation.py`**

```python
"""Quick test of the RTLT translation model."""

import time
import numpy as np
import soundfile as sf
from src.model import TranslationModel

def main():
    print("Loading model...")
    start = time.perf_counter()
    model = TranslationModel()
    load_time = time.perf_counter() - start
    print(f"Model loaded in {load_time:.1f}s on {model.device}\n")

    # Text-to-text
    print("--- T2TT: English → Yoruba ---")
    result = model.translate_text_to_text("Good morning, how are you?", "eng", "yor")
    print(f"  Result: {result}\n")

    # Text-to-speech
    print("--- T2ST: English text → Yoruba speech ---")
    text, audio, sr = model.translate_text_to_speech(
        "Welcome to our translation service.", "eng", "yor"
    )
    sf.write("output_t2st.wav", audio, sr)
    print(f"  Text: {text}")
    print(f"  Audio: output_t2st.wav ({len(audio)/sr:.1f}s, {sr}Hz)\n")

    # Speech-to-speech (round-trip test)
    print("--- S2ST: Yoruba speech → English speech ---")
    input_audio, input_sr = sf.read("output_t2st.wav")
    text, audio, sr = model.translate_speech_to_speech(
        input_audio, input_sr, "yor", "eng"
    )
    sf.write("output_s2st.wav", audio, sr)
    print(f"  Text: {text}")
    print(f"  Audio: output_s2st.wav ({len(audio)/sr:.1f}s, {sr}Hz)\n")

    # ASR
    print("--- ASR: English speech → English text ---")
    eng_audio, eng_sr = sf.read("output_s2st.wav")
    text = model.transcribe(eng_audio, eng_sr, "eng")
    print(f"  Transcription: {text}\n")

    print("All tests passed. Listen to the .wav files to check quality.")

if __name__ == "__main__":
    main()
```

Run it:

```bash
python scripts/test_translation.py
```

---

## 2.5 Create the Init File

**`src/__init__.py`**

```python
"""RTLT — Real-Time Language Translation."""
```

---

## Expected Output

After completing this step:

- [x] SeamlessM4T v2 loads on your GPU/MPS/CPU
- [x] All 5 translation tasks work with English ↔ Yoruba
- [x] You have `.wav` output files you can listen to
- [x] `src/model.py` — reusable model wrapper ready for the pipeline
- [x] You know your inference latency per task

---

## Yoruba Language Codes

Throughout RTLT, use these language codes (Seamless format):

| Language | Code |
|----------|------|
| English | `eng` |
| Yoruba | `yor` |

If you add more languages later:

| Language | Code |
|----------|------|
| Igbo | `ibo` |
| Hausa | `hau` |
| Nigerian Pidgin | `pcm` (custom — may need fine-tuning) |

---

## Next Step

→ [Step 3: Audio Pipeline](STEP_03_AUDIO.md) — Build real-time audio capture with voice activity detection.
