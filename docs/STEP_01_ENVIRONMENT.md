# Step 1: Environment Setup

**Goal:** Set up a development environment with Python, GPU support, and all dependencies needed to run SeamlessM4T v2.

**Time:** 30-60 minutes (mostly model download)

---

## Prerequisites

- macOS (Apple Silicon with MPS) or Linux (NVIDIA GPU with CUDA)
- Python 3.11+
- 16GB+ RAM (32GB recommended)
- 10GB+ free disk space (for model weights)
- For GPU: NVIDIA GPU with 16GB+ VRAM and CUDA 12.x, OR Apple Silicon Mac

---

## 1.1 Check Your Hardware

### Linux (NVIDIA GPU)

```bash
# Check NVIDIA driver and CUDA
nvidia-smi

# You should see something like:
# NVIDIA-SMI 535.xx    Driver Version: 535.xx    CUDA Version: 12.x
# GPU: NVIDIA A10G / RTX 4090 / etc.
# Memory: 16GB+
```

### macOS (Apple Silicon)

```bash
# Check chip
sysctl -n machdep.cpu.brand_string
# Should show Apple M1/M2/M3/M4

# Check available memory
sysctl hw.memsize | awk '{print $2/1073741824 " GB"}'
# Should be 16GB+
```

### CPU-Only (Slow but works)

If you have no GPU, everything still works — just slower (~10-30x). Good for testing, not for production.

---

## 1.2 Create Python Environment

```bash
cd /path/to/rtlt

# Create virtual environment with Python 3.11+
python3.11 -m venv venv
source venv/bin/activate

# Verify
python --version
# Python 3.11.x or 3.12.x
```

---

## 1.3 Install PyTorch

Install the correct PyTorch build for your hardware.

### Linux (CUDA 12.x)

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### macOS (Apple Silicon / MPS)

```bash
pip install torch torchaudio
```

### CPU Only

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
```

### Verify PyTorch

```bash
python -c "
import torch
print(f'PyTorch version: {torch.__version__}')
print(f'CUDA available: {torch.cuda.is_available()}')
if torch.cuda.is_available():
    print(f'CUDA device: {torch.cuda.get_device_name(0)}')
    print(f'CUDA memory: {torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB')
elif hasattr(torch.backends, 'mps') and torch.backends.mps.is_available():
    print('MPS (Apple Silicon) available')
else:
    print('CPU only — inference will be slow')
"
```

---

## 1.4 Install Seamless Communication

```bash
# Install fairseq2 (the foundation library)
pip install fairseq2

# Install seamless_communication
pip install seamless_communication
```

If the pip install fails, install from source:

```bash
pip install git+https://github.com/facebookresearch/seamless_communication.git
```

---

## 1.5 Install Application Dependencies

Create the requirements file:

**`requirements.txt`**

```
# Core ML
torch>=2.1.0
torchaudio>=2.1.0
fairseq2>=0.2.0
seamless_communication>=1.0.0

# Server
fastapi>=0.104.0
uvicorn[standard]>=0.24.0
websockets>=12.0
python-multipart>=0.0.6

# Audio processing
silero-vad>=5.0
numpy>=1.24.0
soundfile>=0.12.0
scipy>=1.11.0

# Utilities
pydantic>=2.5.0
pydantic-settings>=2.1.0
python-dotenv>=1.0.0

# Development
pytest>=7.4.0
httpx>=0.25.0
```

Install everything:

```bash
pip install -r requirements.txt
```

---

## 1.6 Install Silero VAD

Silero VAD is loaded via torch.hub. Pre-download it:

```bash
python -c "
import torch
model, utils = torch.hub.load(
    repo_or_dir='snakers4/silero-vad',
    model='silero_vad',
    force_reload=True
)
print('Silero VAD downloaded successfully')
"
```

---

## 1.7 Download SeamlessM4T v2 Model

The model weights are downloaded from HuggingFace on first use (~4GB). Pre-download them:

**`scripts/download_model.py`**

```python
"""Download SeamlessM4T v2 model weights."""

import torch
from seamless_communication.inference import Translator

def main():
    device = torch.device("cpu")  # Download to CPU first

    print("Downloading SeamlessM4T v2 Large model...")
    print("This will download ~4GB of model weights.")
    print("Files are cached locally after first download.\n")

    translator = Translator(
        model_name_or_card="seamlessM4T_v2_large",
        vocoder_name_or_card="vocoder_v2",
        device=device,
        dtype=torch.float32,
    )

    print("\nModel downloaded and loaded successfully!")
    print(f"Device: {device}")

    # Quick test
    text_out, _, _ = translator.predict(
        input="Hello, this is a test.",
        task_str="t2tt",
        tgt_lang="yor",
        src_lang="eng",
    )
    print(f"Test translation (eng→yor): Hello → {text_out}")

if __name__ == "__main__":
    main()
```

Run it:

```bash
mkdir -p scripts
# (create the file above as scripts/download_model.py)
python scripts/download_model.py
```

This takes 5-15 minutes depending on your internet connection. The model is cached in `~/.cache/huggingface/` or `~/.cache/fairseq2/`.

---

## 1.8 Create Configuration

**`.env.example`**

```bash
# Device: "cuda", "mps", or "cpu"
RTLT_DEVICE=cuda

# Model size: "seamlessM4T_v2_large" or "seamlessM4T_medium"
RTLT_MODEL_NAME=seamlessM4T_v2_large

# Default language pair
RTLT_SOURCE_LANG=eng
RTLT_TARGET_LANG=yor

# Server
RTLT_HOST=0.0.0.0
RTLT_PORT=8000

# VAD settings
RTLT_VAD_THRESHOLD=0.5
RTLT_MIN_SPEECH_MS=250
RTLT_MAX_SILENCE_MS=500
```

```bash
cp .env.example .env
# Edit .env for your setup (change RTLT_DEVICE if needed)
```

---

## 1.9 Verify Everything Works

Run this verification script:

```bash
python -c "
import sys
print(f'Python: {sys.version}')

import torch
print(f'PyTorch: {torch.__version__}')

device = 'cpu'
if torch.cuda.is_available():
    device = 'cuda'
    print(f'GPU: {torch.cuda.get_device_name(0)}')
elif hasattr(torch.backends, 'mps') and torch.backends.mps.is_available():
    device = 'mps'
    print('GPU: Apple Silicon (MPS)')

print(f'Device: {device}')

import seamless_communication
print(f'Seamless: installed')

import fastapi
print(f'FastAPI: {fastapi.__version__}')

import numpy
print(f'NumPy: {numpy.__version__}')

print()
print('Environment is ready. Proceed to Step 2.')
"
```

---

## Expected Output

After completing this step, you should have:

- [x] Python 3.11+ virtual environment
- [x] PyTorch with GPU support (CUDA or MPS)
- [x] seamless_communication installed
- [x] SeamlessM4T v2 model weights downloaded (~4GB)
- [x] Silero VAD downloaded
- [x] All dependencies installed
- [x] `.env` configuration file

---

## Troubleshooting

### "No module named fairseq2"

```bash
pip install fairseq2 --upgrade
```

If that fails, fairseq2 may not have a wheel for your platform. Check [fairseq2 releases](https://github.com/facebookresearch/fairseq2/releases).

### CUDA out of memory during download

The download script uses CPU. If you're running other GPU processes, they won't conflict. The model only needs GPU during inference.

### Apple Silicon: "MPS not available"

Update to macOS 13+ and PyTorch 2.1+. MPS support requires both.

### Slow download

The model is ~4GB. If your connection is slow, the download may take 30+ minutes. It only needs to happen once.

---

## Next Step

→ [Step 2: Model Integration](STEP_02_MODEL.md) — Load the model on GPU and test all translation tasks.
