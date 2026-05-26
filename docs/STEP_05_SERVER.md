# Step 5: WebSocket Server

**Goal:** Build a FastAPI server that accepts real-time audio over WebSocket, translates it through the pipeline, and streams back translated audio + text.

**Time:** 45 minutes

**Prerequisite:** [Step 4](STEP_04_SERVICE.md) completed.

---

## 5.1 Server Application

**`src/server.py`**

```python
"""RTLT FastAPI server with WebSocket translation."""

import json
import logging
import time
from contextlib import asynccontextmanager
from pathlib import Path
from typing import Optional

import numpy as np
import uvicorn
from fastapi import FastAPI, WebSocket, WebSocketDisconnect, UploadFile, File, Form
from fastapi.responses import FileResponse, JSONResponse, Response
from fastapi.staticfiles import StaticFiles

from src.config import settings
from src.pipeline import TranslationPipeline
from src.session import SessionManager

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

pipeline: Optional[TranslationPipeline] = None
session_manager = SessionManager()


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Load model on startup."""
    global pipeline
    logger.info("Starting RTLT server...")
    logger.info(f"Loading model: {settings.model_name}")
    pipeline = TranslationPipeline()
    logger.info(f"Model loaded on {pipeline.model.device}")
    logger.info(f"Default: {settings.source_lang} → {settings.target_lang}")
    yield
    logger.info("Shutting down RTLT server.")


app = FastAPI(
    title="RTLT",
    description="Real-Time Language Translation API",
    version="2.0.0",
    lifespan=lifespan,
)

# Serve static files (web client)
static_dir = Path(__file__).parent.parent / "static"
if static_dir.exists():
    app.mount("/static", StaticFiles(directory=str(static_dir)), name="static")


# ─── Health Check ─────────────────────────────────────────────

@app.get("/health")
async def health():
    return {
        "status": "ok",
        "model": settings.model_name,
        "device": str(pipeline.model.device) if pipeline else "not loaded",
        "active_sessions": session_manager.active_count,
    }


# ─── Language Info ────────────────────────────────────────────

@app.get("/v1/languages")
async def list_languages():
    return {
        "languages": [
            {"code": "eng", "name": "English"},
            {"code": "yor", "name": "Yoruba"},
        ]
    }


# ─── REST: Text Translation ──────────────────────────────────

@app.post("/v1/translate/text")
async def translate_text(
    text: str = Form(...),
    source_lang: str = Form(default="eng"),
    target_lang: str = Form(default="yor"),
):
    result = pipeline.translate_text(text, source_lang, target_lang)
    return {"source": text, "translation": result, "source_lang": source_lang, "target_lang": target_lang}


# ─── REST: Speech Translation ────────────────────────────────

@app.post("/v1/translate/speech")
async def translate_speech(
    file: UploadFile = File(...),
    source_lang: str = Form(default="eng"),
    target_lang: str = Form(default="yor"),
):
    import soundfile as sf
    import io

    audio_bytes = await file.read()
    audio, sr = sf.read(io.BytesIO(audio_bytes))
    if audio.ndim > 1:
        audio = audio[:, 0]

    result = pipeline.translate_audio(audio, sr, source_lang, target_lang)

    return {
        "source_text": result.source_text,
        "translated_text": result.translated_text,
        "source_lang": result.source_lang,
        "target_lang": result.target_lang,
        "inference_time_ms": round(result.inference_time_ms),
    }


# ─── WebSocket: Streaming Translation ────────────────────────

@app.websocket("/ws/translate")
async def websocket_translate(ws: WebSocket):
    await ws.accept()
    session = session_manager.create()
    logger.info(f"[{session.id}] WebSocket connected")

    try:
        # Send session info
        await ws.send_json({
            "type": "session",
            "session_id": session.id,
            "source_lang": session.source_lang,
            "target_lang": session.target_lang,
        })

        while True:
            message = await ws.receive()

            # Handle text messages (configuration)
            if "text" in message:
                data = json.loads(message["text"])
                await _handle_control_message(ws, session, data)
                continue

            # Handle binary messages (audio)
            if "bytes" in message:
                pcm_bytes = message["bytes"]
                result = pipeline.process_audio_chunk(pcm_bytes, session)

                # Send VAD status
                await ws.send_json({
                    "type": "status",
                    "is_speaking": session.vad.is_speaking,
                })

                if result is not None:
                    # Send translation results
                    await ws.send_json({
                        "type": "transcript",
                        "text": result.source_text,
                        "lang": result.source_lang,
                    })

                    await ws.send_json({
                        "type": "translation",
                        "text": result.translated_text,
                        "lang": result.target_lang,
                        "inference_time_ms": round(result.inference_time_ms),
                    })

                    # Send translated audio as binary
                    await ws.send_bytes(result.translated_audio)

    except WebSocketDisconnect:
        logger.info(f"[{session.id}] WebSocket disconnected")
    except Exception as e:
        logger.error(f"[{session.id}] Error: {e}")
        try:
            await ws.send_json({"type": "error", "message": str(e)})
        except Exception:
            pass
    finally:
        session_manager.remove(session.id)
        logger.info(f"[{session.id}] Session cleaned up (active: {session_manager.active_count})")


async def _handle_control_message(ws: WebSocket, session, data: dict):
    """Handle JSON control messages from the client."""
    msg_type = data.get("type")

    if msg_type == "config":
        if "source_lang" in data:
            session.source_lang = data["source_lang"]
        if "target_lang" in data:
            session.target_lang = data["target_lang"]

        await ws.send_json({
            "type": "config_ack",
            "source_lang": session.source_lang,
            "target_lang": session.target_lang,
        })
        logger.info(f"[{session.id}] Config: {session.source_lang} → {session.target_lang}")

    elif msg_type == "swap":
        session.swap_languages()
        await ws.send_json({
            "type": "config_ack",
            "source_lang": session.source_lang,
            "target_lang": session.target_lang,
        })
        logger.info(f"[{session.id}] Swapped: {session.source_lang} → {session.target_lang}")

    elif msg_type == "reset":
        session.reset_vad()
        await ws.send_json({"type": "status", "is_speaking": False})


# ─── Web Client ──────────────────────────────────────────────

@app.get("/")
async def root():
    index = static_dir / "index.html"
    if index.exists():
        return FileResponse(str(index))
    return JSONResponse({"message": "RTLT API. Connect via WebSocket at /ws/translate"})


# ─── Entry Point ─────────────────────────────────────────────

def main():
    uvicorn.run(
        "src.server:app",
        host=settings.host,
        port=settings.port,
        reload=False,
        log_level="info",
    )


if __name__ == "__main__":
    main()
```

---

## 5.2 WebSocket Protocol

### Client → Server

| Type | Format | Description |
|------|--------|-------------|
| Audio | Binary (bytes) | Raw PCM int16, 16kHz, mono, ~100ms chunks |
| Config | JSON | `{"type": "config", "source_lang": "eng", "target_lang": "yor"}` |
| Swap | JSON | `{"type": "swap"}` — swap source/target languages |
| Reset | JSON | `{"type": "reset"}` — reset VAD state |

### Server → Client

| Type | Format | Description |
|------|--------|-------------|
| Session | JSON | `{"type": "session", "session_id": "abc123", ...}` |
| Status | JSON | `{"type": "status", "is_speaking": true}` |
| Transcript | JSON | `{"type": "transcript", "text": "...", "lang": "eng"}` |
| Translation | JSON | `{"type": "translation", "text": "...", "lang": "yor"}` |
| Audio | Binary (bytes) | Translated audio, PCM int16, 16kHz |
| Error | JSON | `{"type": "error", "message": "..."}` |

### Message Sequence

```
Client                              Server
  │                                    │
  │  ──── WS Connect ─────────────►   │
  │  ◄─── session{id, langs} ──────   │
  │                                    │
  │  ──── config{src, tgt} ───────►   │
  │  ◄─── config_ack{src, tgt} ────   │
  │                                    │
  │  ════ audio chunk (binary) ═══►   │
  │  ◄─── status{is_speaking} ──────  │
  │  ════ audio chunk (binary) ═══►   │
  │  ◄─── status{is_speaking} ──────  │
  │  ...                               │
  │  ════ silence (end of speech) ═►   │
  │  ◄─── transcript{text} ────────   │
  │  ◄─── translation{text} ───────   │
  │  ◄═══ translated audio (bin) ══   │
  │                                    │
```

---

## 5.3 Run the Server

```bash
# Start the server
python -m src.server

# You should see:
# INFO:     Starting RTLT server...
# INFO:     Loading model: seamlessM4T_v2_large
# INFO:     Model loaded on cuda:0
# INFO:     Default: eng → yor
# INFO:     Uvicorn running on http://0.0.0.0:8000
```

### Test Endpoints

In another terminal:

```bash
# Health check
curl http://localhost:8000/health

# List languages
curl http://localhost:8000/v1/languages

# Text translation
curl -X POST http://localhost:8000/v1/translate/text \
  -F "text=Hello, how are you?" \
  -F "source_lang=eng" \
  -F "target_lang=yor"

# Speech translation (with an audio file)
curl -X POST http://localhost:8000/v1/translate/speech \
  -F "file=@output_t2st.wav" \
  -F "source_lang=yor" \
  -F "target_lang=eng"
```

---

## 5.4 Test WebSocket with Python

**`scripts/test_websocket.py`**

```python
"""Test WebSocket translation endpoint."""

import asyncio
import json
import numpy as np
import soundfile as sf
import websockets

from src.audio import AudioProcessor

SERVER_URL = "ws://localhost:8000/ws/translate"
SAMPLE_RATE = 16000
CHUNK_MS = 100
CHUNK_SAMPLES = int(SAMPLE_RATE * CHUNK_MS / 1000)


async def test_websocket():
    async with websockets.connect(SERVER_URL) as ws:
        # Receive session info
        session_msg = json.loads(await ws.recv())
        print(f"Session: {session_msg}")

        # Configure
        await ws.send(json.dumps({
            "type": "config",
            "source_lang": "eng",
            "target_lang": "yor",
        }))
        config_ack = json.loads(await ws.recv())
        print(f"Config: {config_ack}")

        # Load a test audio file
        audio, sr = sf.read("output_s2st.wav", dtype="float32")
        if sr != SAMPLE_RATE:
            audio = AudioProcessor.resample(audio, sr, SAMPLE_RATE)

        # Send audio in chunks
        print(f"\nSending {len(audio)/SAMPLE_RATE:.1f}s of audio in {CHUNK_MS}ms chunks...")

        for i in range(0, len(audio), CHUNK_SAMPLES):
            chunk = audio[i:i + CHUNK_SAMPLES]
            pcm_bytes = AudioProcessor.float32_to_pcm_int16(chunk)
            await ws.send(pcm_bytes)
            await asyncio.sleep(CHUNK_MS / 1000)  # Simulate real-time

            # Check for responses (non-blocking)
            try:
                while True:
                    msg = await asyncio.wait_for(ws.recv(), timeout=0.01)
                    if isinstance(msg, str):
                        data = json.loads(msg)
                        if data["type"] == "status":
                            status = "SPEAKING" if data["is_speaking"] else "listening"
                            print(f"  [{status}]")
                        elif data["type"] == "transcript":
                            print(f"  Transcript: {data['text']}")
                        elif data["type"] == "translation":
                            print(f"  Translation: {data['text']} ({data['inference_time_ms']}ms)")
                    elif isinstance(msg, bytes):
                        print(f"  Audio received: {len(msg)} bytes")
                        # Save the translated audio
                        audio_out = np.frombuffer(msg, dtype=np.int16).astype(np.float32) / 32768.0
                        sf.write("ws_test_output.wav", audio_out, SAMPLE_RATE)
                        print(f"  Saved to ws_test_output.wav")
            except asyncio.TimeoutError:
                pass

        # Send a bit of silence to trigger final VAD
        silence = np.zeros(CHUNK_SAMPLES * 10, dtype=np.float32)
        for i in range(0, len(silence), CHUNK_SAMPLES):
            chunk = silence[i:i + CHUNK_SAMPLES]
            pcm_bytes = AudioProcessor.float32_to_pcm_int16(chunk)
            await ws.send(pcm_bytes)
            await asyncio.sleep(CHUNK_MS / 1000)

            try:
                while True:
                    msg = await asyncio.wait_for(ws.recv(), timeout=0.01)
                    if isinstance(msg, str):
                        data = json.loads(msg)
                        if data["type"] == "transcript":
                            print(f"  Transcript: {data['text']}")
                        elif data["type"] == "translation":
                            print(f"  Translation: {data['text']} ({data['inference_time_ms']}ms)")
                    elif isinstance(msg, bytes):
                        audio_out = np.frombuffer(msg, dtype=np.int16).astype(np.float32) / 32768.0
                        sf.write("ws_test_output.wav", audio_out, SAMPLE_RATE)
                        print(f"  Audio saved: ws_test_output.wav")
            except asyncio.TimeoutError:
                pass

        print("\nDone.")


if __name__ == "__main__":
    asyncio.run(test_websocket())
```

Run with the server running:

```bash
# Terminal 1: server
python -m src.server

# Terminal 2: test client
python scripts/test_websocket.py
```

---

## 5.5 Add Entry Point

Update or create `__main__.py` so `python -m src.server` works:

The server can be run directly:

```bash
# Option 1: Module
python -m src.server

# Option 2: Uvicorn directly
uvicorn src.server:app --host 0.0.0.0 --port 8000

# Option 3: With hot reload (development)
uvicorn src.server:app --host 0.0.0.0 --port 8000 --reload
```

---

## Expected Output

After completing this step:

- [x] `src/server.py` — FastAPI application with WebSocket and REST endpoints
- [x] Health check endpoint works
- [x] Text translation REST endpoint works
- [x] Speech translation REST endpoint works
- [x] WebSocket streaming endpoint accepts audio and returns translations
- [x] Server logs show translation activity

---

## API Summary

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Web client (Step 6) |
| `/health` | GET | Health check |
| `/v1/languages` | GET | List supported languages |
| `/v1/translate/text` | POST | Translate text |
| `/v1/translate/speech` | POST | Translate audio file |
| `/ws/translate` | WebSocket | Real-time streaming translation |

---

## Next Step

→ [Step 6: Web Client](STEP_06_CLIENT.md) — Build a browser UI that captures microphone audio and plays translations.
