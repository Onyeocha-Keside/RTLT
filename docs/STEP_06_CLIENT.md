# Step 6: Web Client

**Goal:** Build a browser-based client that captures microphone audio, streams it to the RTLT server over WebSocket, and plays back translated audio.

**Time:** 45 minutes

**Prerequisite:** [Step 5](STEP_05_SERVER.md) completed and server running.

---

## 6.1 How It Works

```
┌──────────────────────────────────────────────────────┐
│                    Browser Client                      │
│                                                        │
│  ┌──────────────┐    ┌──────────────┐                 │
│  │  Microphone  │───►│ AudioWorklet │──── PCM chunks  │
│  │  (getUserMedia)   │ (processor)  │    (100ms)      │
│  └──────────────┘    └──────────────┘        │        │
│                                               │        │
│                                               ▼        │
│                                     ┌──────────────┐  │
│  ┌──────────────┐                   │  WebSocket   │  │
│  │ Audio Output │◄──── PCM audio ◄──│  Connection  │  │
│  │ (AudioContext)    + JSON text     │              │  │
│  └──────────────┘                   └──────────────┘  │
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │                    UI                             │  │
│  │  [Source Lang ▼] [Target Lang ▼] [Swap ⇄]       │  │
│  │                                                   │  │
│  │  Transcript: "Hello, how are you?"               │  │
│  │  Translation: "Bawo ni, se daadaa ni?"           │  │
│  │                                                   │  │
│  │  Status: ● Listening / ● Speaking / ● Translating│  │
│  └─────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

---

## 6.2 The Client

Create the web client that the FastAPI server serves at `/`.

**`static/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RTLT — Real-Time Language Translation</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: #0a0a0a;
    color: #e0e0e0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem;
  }

  h1 {
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
    color: #fff;
  }

  .subtitle {
    color: #888;
    margin-bottom: 2rem;
    font-size: 0.9rem;
  }

  .controls {
    display: flex;
    gap: 1rem;
    align-items: center;
    margin-bottom: 2rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  select {
    padding: 0.5rem 1rem;
    border-radius: 8px;
    border: 1px solid #333;
    background: #1a1a1a;
    color: #e0e0e0;
    font-size: 1rem;
    cursor: pointer;
  }

  button {
    padding: 0.6rem 1.5rem;
    border-radius: 8px;
    border: none;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .btn-swap {
    background: #333;
    color: #e0e0e0;
    font-size: 1.2rem;
    padding: 0.5rem 1rem;
  }
  .btn-swap:hover { background: #444; }

  .btn-mic {
    background: #1a6b3c;
    color: white;
    font-size: 1.1rem;
    padding: 0.8rem 2rem;
    min-width: 200px;
  }
  .btn-mic:hover { background: #1e7d44; }
  .btn-mic.active {
    background: #c0392b;
    animation: pulse 1.5s ease-in-out infinite;
  }
  .btn-mic.active:hover { background: #e74c3c; }

  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 0 0 rgba(192, 57, 43, 0.4); }
    50% { box-shadow: 0 0 0 12px rgba(192, 57, 43, 0); }
  }

  .status {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
  }

  .status-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #555;
  }
  .status-dot.listening { background: #2ecc71; }
  .status-dot.speaking { background: #f39c12; }
  .status-dot.translating { background: #3498db; animation: pulse-dot 1s infinite; }

  @keyframes pulse-dot {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }

  .output {
    width: 100%;
    max-width: 600px;
  }

  .output-card {
    background: #1a1a1a;
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1rem;
    border: 1px solid #2a2a2a;
  }

  .output-card h3 {
    font-size: 0.8rem;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 0.75rem;
  }

  .output-card .text {
    font-size: 1.1rem;
    line-height: 1.5;
    min-height: 1.5em;
    color: #fff;
  }

  .output-card .text.empty {
    color: #444;
    font-style: italic;
  }

  .history {
    width: 100%;
    max-width: 600px;
    margin-top: 1rem;
  }

  .history h3 {
    font-size: 0.8rem;
    color: #666;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 0.75rem;
  }

  .history-entry {
    background: #111;
    border-radius: 8px;
    padding: 1rem;
    margin-bottom: 0.5rem;
    border: 1px solid #222;
    font-size: 0.9rem;
  }

  .history-entry .source { color: #999; }
  .history-entry .target { color: #e0e0e0; margin-top: 0.3rem; }
  .history-entry .meta { color: #555; font-size: 0.75rem; margin-top: 0.3rem; }

  .error {
    background: #3c1111;
    border: 1px solid #5c2020;
    border-radius: 8px;
    padding: 1rem;
    margin-bottom: 1rem;
    color: #ff6b6b;
    display: none;
  }
</style>
</head>
<body>

<h1>RTLT</h1>
<p class="subtitle">Real-Time Language Translation</p>

<div class="controls">
  <select id="sourceLang">
    <option value="eng">English</option>
    <option value="yor">Yoruba</option>
  </select>

  <button class="btn-swap" onclick="swapLanguages()" title="Swap languages">&#8644;</button>

  <select id="targetLang">
    <option value="yor">Yoruba</option>
    <option value="eng">English</option>
  </select>
</div>

<button class="btn-mic" id="micBtn" onclick="toggleMic()">Start Listening</button>

<div class="status" id="statusBar">
  <span class="status-dot" id="statusDot"></span>
  <span id="statusText">Ready</span>
</div>

<div id="errorBox" class="error"></div>

<div class="output">
  <div class="output-card">
    <h3>Heard (<span id="srcLangLabel">English</span>)</h3>
    <div class="text empty" id="transcript">Waiting for speech...</div>
  </div>

  <div class="output-card">
    <h3>Translation (<span id="tgtLangLabel">Yoruba</span>)</h3>
    <div class="text empty" id="translation">—</div>
  </div>
</div>

<div class="history" id="historySection" style="display:none">
  <h3>Conversation</h3>
  <div id="historyList"></div>
</div>

<script>
const SAMPLE_RATE = 16000;
const CHUNK_MS = 100;
const CHUNK_SIZE = SAMPLE_RATE * CHUNK_MS / 1000; // 1600 samples

let ws = null;
let audioContext = null;
let mediaStream = null;
let workletNode = null;
let isListening = false;

const langNames = { eng: 'English', yor: 'Yoruba' };

// ── WebSocket ────────────────────────────────────────────

function connectWebSocket() {
  const protocol = location.protocol === 'https:' ? 'wss:' : 'ws:';
  ws = new WebSocket(`${protocol}//${location.host}/ws/translate`);

  ws.binaryType = 'arraybuffer';

  ws.onopen = () => {
    setStatus('listening', 'Connected');
    sendConfig();
  };

  ws.onmessage = (event) => {
    if (event.data instanceof ArrayBuffer) {
      playAudio(event.data);
    } else {
      handleJsonMessage(JSON.parse(event.data));
    }
  };

  ws.onclose = () => {
    setStatus('', 'Disconnected');
    if (isListening) {
      setTimeout(connectWebSocket, 2000);
    }
  };

  ws.onerror = (err) => {
    showError('WebSocket error. Is the server running?');
  };
}

function sendConfig() {
  if (ws && ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({
      type: 'config',
      source_lang: document.getElementById('sourceLang').value,
      target_lang: document.getElementById('targetLang').value,
    }));
  }
}

function handleJsonMessage(data) {
  switch (data.type) {
    case 'session':
      console.log('Session:', data.session_id);
      break;

    case 'status':
      if (data.is_speaking) {
        setStatus('speaking', 'Hearing speech...');
      } else {
        setStatus('listening', 'Listening...');
      }
      break;

    case 'transcript':
      document.getElementById('transcript').textContent = data.text;
      document.getElementById('transcript').classList.remove('empty');
      break;

    case 'translation':
      document.getElementById('translation').textContent = data.text;
      document.getElementById('translation').classList.remove('empty');
      setStatus('translating', `Translated (${data.inference_time_ms}ms)`);
      addHistory(
        document.getElementById('transcript').textContent,
        data.text,
        data.inference_time_ms
      );
      setTimeout(() => setStatus('listening', 'Listening...'), 1500);
      break;

    case 'error':
      showError(data.message);
      break;
  }
}

// ── Audio Capture ────────────────────────────────────────

async function startAudio() {
  audioContext = new AudioContext({ sampleRate: SAMPLE_RATE });

  mediaStream = await navigator.mediaDevices.getUserMedia({
    audio: {
      sampleRate: SAMPLE_RATE,
      channelCount: 1,
      echoCancellation: true,
      noiseSuppression: true,
      autoGainControl: true,
    }
  });

  // Use ScriptProcessor as fallback (AudioWorklet requires HTTPS or localhost)
  const source = audioContext.createMediaStreamSource(mediaStream);
  const processor = audioContext.createScriptProcessor(CHUNK_SIZE, 1, 1);

  processor.onaudioprocess = (e) => {
    if (!ws || ws.readyState !== WebSocket.OPEN) return;

    const float32 = e.inputBuffer.getChannelData(0);
    const int16 = new Int16Array(float32.length);
    for (let i = 0; i < float32.length; i++) {
      int16[i] = Math.max(-32768, Math.min(32767, Math.round(float32[i] * 32768)));
    }
    ws.send(int16.buffer);
  };

  source.connect(processor);
  processor.connect(audioContext.destination);
}

function stopAudio() {
  if (mediaStream) {
    mediaStream.getTracks().forEach(t => t.stop());
    mediaStream = null;
  }
  if (audioContext) {
    audioContext.close();
    audioContext = null;
  }
}

// ── Audio Playback ───────────────────────────────────────

function playAudio(arrayBuffer) {
  if (!audioContext || audioContext.state === 'closed') {
    audioContext = new AudioContext({ sampleRate: SAMPLE_RATE });
  }

  const int16 = new Int16Array(arrayBuffer);
  const float32 = new Float32Array(int16.length);
  for (let i = 0; i < int16.length; i++) {
    float32[i] = int16[i] / 32768;
  }

  const buffer = audioContext.createBuffer(1, float32.length, SAMPLE_RATE);
  buffer.getChannelData(0).set(float32);

  const source = audioContext.createBufferSource();
  source.buffer = buffer;
  source.connect(audioContext.destination);
  source.start();
}

// ── UI Controls ──────────────────────────────────────────

async function toggleMic() {
  const btn = document.getElementById('micBtn');

  if (isListening) {
    isListening = false;
    btn.textContent = 'Start Listening';
    btn.classList.remove('active');
    stopAudio();
    if (ws) ws.close();
    setStatus('', 'Ready');
  } else {
    try {
      isListening = true;
      btn.textContent = 'Stop';
      btn.classList.add('active');
      hideError();
      connectWebSocket();
      await startAudio();
      setStatus('listening', 'Listening...');
    } catch (err) {
      isListening = false;
      btn.textContent = 'Start Listening';
      btn.classList.remove('active');
      showError('Microphone access denied. Please allow microphone access.');
    }
  }
}

function swapLanguages() {
  const src = document.getElementById('sourceLang');
  const tgt = document.getElementById('targetLang');
  const tmp = src.value;
  src.value = tgt.value;
  tgt.value = tmp;
  updateLangLabels();

  if (ws && ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({ type: 'swap' }));
  }
}

function updateLangLabels() {
  const src = document.getElementById('sourceLang').value;
  const tgt = document.getElementById('targetLang').value;
  document.getElementById('srcLangLabel').textContent = langNames[src] || src;
  document.getElementById('tgtLangLabel').textContent = langNames[tgt] || tgt;
}

document.getElementById('sourceLang').addEventListener('change', () => {
  updateLangLabels();
  sendConfig();
});
document.getElementById('targetLang').addEventListener('change', () => {
  updateLangLabels();
  sendConfig();
});

function setStatus(state, text) {
  const dot = document.getElementById('statusDot');
  dot.className = 'status-dot ' + state;
  document.getElementById('statusText').textContent = text;
}

function addHistory(source, target, ms) {
  const section = document.getElementById('historySection');
  section.style.display = 'block';

  const list = document.getElementById('historyList');
  const entry = document.createElement('div');
  entry.className = 'history-entry';
  entry.innerHTML = `
    <div class="source">${source}</div>
    <div class="target">${target}</div>
    <div class="meta">${ms}ms</div>
  `;
  list.prepend(entry);
}

function showError(msg) {
  const box = document.getElementById('errorBox');
  box.textContent = msg;
  box.style.display = 'block';
}

function hideError() {
  document.getElementById('errorBox').style.display = 'none';
}

updateLangLabels();
</script>
</body>
</html>
```

---

## 6.3 Create the Static Directory

```bash
mkdir -p static
# (save index.html above to static/index.html)
```

---

## 6.4 Test the Client

1. Start the server:

```bash
python -m src.server
```

2. Open your browser to `http://localhost:8000`

3. Click **Start Listening**

4. Allow microphone access when prompted

5. Speak in English — you should see:
   - Status changes to "Hearing speech..." while you talk
   - After you stop, transcript appears
   - Translation appears
   - Translated audio plays through your speakers

6. Click the swap button to switch to Yoruba → English

---

## 6.5 Testing Checklist

| Test | Expected |
|------|----------|
| Open page | UI loads, status shows "Ready" |
| Click Start Listening | Mic permission prompt, status shows "Listening" |
| Speak a sentence | Status shows "Hearing speech" during speech |
| Stop speaking | Transcript + translation appear, audio plays |
| Click swap | Languages swap, next speech translates in opposite direction |
| Click Stop | Mic stops, connection closes |
| Refresh page | Clean state, can start again |

---

## 6.6 Browser Requirements

| Browser | Supported | Notes |
|---------|-----------|-------|
| Chrome 80+ | Yes | Best support |
| Firefox 76+ | Yes | Works well |
| Safari 14+ | Yes | Requires HTTPS in production |
| Edge 80+ | Yes | Chromium-based, works like Chrome |

**For HTTPS (production):** Safari and some mobile browsers require HTTPS for microphone access. In development, `localhost` works without HTTPS.

---

## Expected Output

After completing this step:

- [x] `static/index.html` — browser client with mic capture and audio playback
- [x] Client connects to server via WebSocket
- [x] Microphone audio streams to server in real-time
- [x] Translated audio plays back through speakers
- [x] Transcript and translation displayed in UI
- [x] Language swap works
- [x] Conversation history shows all turns

---

## Next Step

→ [Step 7: Deployment](STEP_07_DEPLOY.md) — Package everything in Docker for deployment.
