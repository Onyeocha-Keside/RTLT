# RTLT Team Workstreams

Three parallel workstreams, each producing one contribution to the paper.

---

## Workstream 1: Tonal Accuracy Evaluation

**Goal:** Build the first systematic benchmark for S2ST tonal accuracy in Yoruba.

**Team size:** 1-2 people (must include a Yoruba linguist or native speaker)

### Deliverables

| # | Deliverable | Description |
|---|------------|-------------|
| 1.1 | Tonal minimal pair list | 500+ sentence pairs differing only by tone on a key word |
| 1.2 | Recorded audio | Each sentence recorded by at least 2 native speakers (male + female) |
| 1.3 | Evaluation pipeline | Script that runs each audio through Seamless S2ST and scores tonal accuracy |
| 1.4 | Human evaluation | Native speakers rate output for tonal correctness, semantic accuracy, naturalness |
| 1.5 | Analysis | Accuracy breakdown by tone pattern, word frequency, sentence position |
| 1.6 | Paper section | Section 4 of the paper |

### How to Build

**Step 1: Create minimal pair list**

Work with a Yoruba linguist to identify 500+ tonal minimal pairs in sentence context. Organize by:
- Tone pattern (high vs. low, high vs. mid, etc.)
- Word frequency (common vs. rare)
- Position in sentence (subject, object, verb)

Format:
```
id,sentence_correct,tone_correct,meaning_correct,sentence_wrong_tone,meaning_wrong_tone
001,"Ó ra ọkọ̀ tuntun",low,vehicle,"Ó ra ọkọ́ tuntun",husband
```

**Step 2: Record audio**

Each sentence recorded by 2+ native speakers. Requirements:
- 16kHz, mono, WAV format
- Quiet environment, close microphone
- Natural speaking pace
- Record both tonal variants

**Step 3: Run evaluation pipeline**

```python
# pseudo-code
for pair in minimal_pairs:
    # Run S2ST
    text, audio, sr = translator.predict(
        input=pair.audio_path,
        task_str="s2st",
        tgt_lang="eng",
    )
    
    # Check if translation matches correct meaning
    correct = does_translation_match(text, pair.meaning_correct)
    
    # Also check wrong meaning (does it accidentally match the wrong one?)
    wrong = does_translation_match(text, pair.meaning_wrong_tone)
    
    log_result(pair.id, text, correct, wrong)
```

**Step 4: Human evaluation**

Recruit 5-10 native Yoruba speakers. For each S2ST output:
- Is the tone correct? (yes/no)
- Does the translation preserve the intended meaning? (1-5 scale)
- How natural does the output sound? (1-5 scale)

**Step 5: Analyze**

Report:
- Overall tonal accuracy (% correct)
- Accuracy by tone contrast type
- Accuracy by word frequency
- Error patterns (what types of tonal errors does Seamless make?)
- Comparison: S2ST vs. S2TT (is the text correct even when speech isn't?)

---

## Workstream 2: Code-Switching Pipeline

**Goal:** Build and evaluate a system that handles mixed Yoruba-English input.

**Team size:** 2-3 people

### Deliverables

| # | Deliverable | Description |
|---|------------|-------------|
| 2.1 | Language ID module | Frame-level language detection on audio input |
| 2.2 | Code-switch router | Routes monolingual vs. mixed input to appropriate strategy |
| 2.3 | Three routing strategies | Implement segment, pass-through, and transcript-mediated approaches |
| 2.4 | Code-switching test set | 200+ naturally mixed Yoruba-English utterances with reference translations |
| 2.5 | Evaluation | Compare strategies on test set |
| 2.6 | Paper section | Section 5 of the paper |

### How to Build

**Step 1: Language ID module**

Option A — Use Whisper's language detection:
```python
import whisper
model = whisper.load_model("base")

def detect_language(audio_path):
    audio = whisper.load_audio(audio_path)
    audio = whisper.pad_or_trim(audio)
    mel = whisper.log_mel_spectrogram(audio).to(model.device)
    _, probs = model.detect_language(mel)
    return max(probs, key=probs.get), probs
```

Option B — Fine-tune wav2vec2 for frame-level language ID:
- Train on labeled Yoruba and English speech segments
- Classify each 500ms window
- Output: sequence of (language, confidence, timestamp) tuples

Option C — Use SpeechBrain's language ID model as a starting point.

**Step 2: Build the three strategies**

```python
class CodeSwitchRouter:
    def route(self, audio, language_segments):
        mixing_score = self.compute_mixing_score(language_segments)
        
        if mixing_score < 0.1:
            # Monolingual — direct S2ST
            return self.strategy_direct(audio, language_segments)
        elif mixing_score < 0.4:
            # Light mixing — segment and translate
            return self.strategy_segment(audio, language_segments)
        else:
            # Heavy mixing — transcript-mediated
            return self.strategy_transcript(audio, language_segments)
```

**Strategy A: Segment**
- Split audio at language boundaries
- Translate Yoruba segments to English, keep English segments
- Concatenate (for yor→eng direction)

**Strategy B: Pass-through**
- Identify matrix language (dominant language)
- Send entire audio to Seamless as matrix language
- Accept that embedded language words may not translate

**Strategy C: Transcript-mediated**
- ASR with Whisper (handles code-switching better at text level)
- Text translation with Seamless T2TT
- Speech synthesis with Seamless T2ST
- Higher latency but most accurate for mixed input

**Step 3: Collect test data**

Two approaches:
1. **Natural collection:** Record real Yoruba-English conversations (with consent). Annotate language boundaries.
2. **Constructed:** Have native speakers create utterances with varying levels of mixing:
   - Light: 1-2 English words in Yoruba sentence
   - Medium: Alternating phrases
   - Heavy: Interleaved within clauses

Annotate each utterance with:
- Language labels per segment
- Mixing score (0-1)
- Reference English translation
- Reference Yoruba-only version (for baseline comparison)

**Step 4: Evaluate**

| Metric | What it measures |
|--------|-----------------|
| Translation accuracy (BLEU/COMET) | Quality of output vs. reference |
| Accuracy by mixing level | Does performance degrade with more mixing? |
| Strategy comparison | Which routing strategy works best when? |
| Latency per strategy | Speed cost of code-switch handling |
| Language ID accuracy | How well does the detector work? |

---

## Workstream 3: Deployment Study

**Goal:** Deploy RTLT with real users and measure whether it actually enables cross-language communication.

**Team size:** 2-3 people

### Deliverables

| # | Deliverable | Description |
|---|------------|-------------|
| 3.1 | Evaluation UI | Extended web client with consent flow, task prompts, and rating forms |
| 3.2 | Cloud deployment | RTLT on GPU cloud, HTTPS, production-ready |
| 3.3 | Study protocol | Task designs, participant criteria, evaluation rubrics |
| 3.4 | Data collection | Run 20-40 participant pairs through tasks |
| 3.5 | Analysis | Task completion, latency, satisfaction, error analysis |
| 3.6 | Paper section | Section 6 of the paper |

### How to Build

**Step 1: Extend the web client**

Add to the existing `static/index.html`:

1. **Consent screen** — Participants agree to recording and data use
2. **Task prompt** — Shows the current scenario and what the participant should do
3. **Post-task rating** — After each task:
   - "Did you complete the task?" (yes/no)
   - "How well did the translation work?" (1-5)
   - "How natural was the conversation flow?" (1-5)
   - "What went wrong?" (free text)
4. **Session ID** — Links all data for a session pair

**Step 2: Logging infrastructure**

Log everything (with consent):
```python
# In pipeline.py, add logging
class StudyLogger:
    def log_turn(self, session_id, turn_number, source_audio_path, 
                 source_text, translated_text, translated_audio_path,
                 inference_time_ms, source_lang, target_lang,
                 vad_duration_ms, timestamp):
        # Write to structured log file (JSON lines)
        ...
```

**Step 3: Design tasks**

Each task should have:
- A scenario description for each participant
- Hidden information that must be communicated
- A verifiable outcome (correct information transferred or not)
- A time limit

Example — Healthcare task:
- **Patient (Yoruba speaker):** "You have had headaches for 3 days, worse in the morning. You took paracetamol but it didn't help. You are also feeling dizzy."
- **Doctor (English speaker):** "Find out: (1) What symptoms? (2) How long? (3) What medication tried? (4) Any other symptoms?"
- **Success criteria:** Doctor correctly identifies all 4 pieces of information.

**Step 4: Run the study**

- Schedule pairs of participants
- Brief them on the task (not on what to say — that's in the prompt)
- Let them communicate through RTLT
- Record session, collect ratings
- Debrief: what worked, what didn't

**Step 5: Analyze**

| Metric | How to compute |
|--------|---------------|
| Task completion rate | % of tasks where success criteria met |
| Information transfer accuracy | % of information items correctly communicated |
| Time to completion | Seconds from task start to completion |
| Repetition rate | % of turns where speaker had to repeat |
| System Usability Scale (SUS) | Standard survey, 0-100 score |
| Net Promoter Score | "Would you use this again?" |

Compare against baselines:
- Same tasks with bilingual human interpreter
- Same tasks with text-only translation (Google Translate)
- Same tasks with cascaded pipeline (Whisper + NLLB + VITS)

---

## Integration: How the Workstreams Connect

```
                     Workstream 2
                   Code-Switching
                        │
                        ▼
Audio ──► Lang ID ──► Router ──► Seamless ──► Output
                                    │             │
                        ┌───────────┘             │
                        ▼                         ▼
                  Workstream 1              Workstream 3
                 Tonal Eval Logger        Deployment Study
                 (offline analysis)       (online with users)
```

- **Workstreams 1 and 2** produce offline evaluation results
- **Workstream 3** produces online evaluation with real users
- All three run on the same RTLT system
- The paper combines all findings into a unified story

---

## Shared Infrastructure

All workstreams share:

| Component | Location | Used by |
|-----------|----------|---------|
| SeamlessM4T v2 wrapper | `src/model.py` | All |
| Audio pipeline + VAD | `src/audio.py` | All |
| Translation pipeline | `src/pipeline.py` | All |
| WebSocket server | `src/server.py` | WS 3 (deployment) |
| Web client | `static/index.html` | WS 3 (deployment) |
| Cloud deployment | Dockerfile + compose | WS 3 (deployment) |
| Language ID module | `src/language_id.py` | WS 2 (code-switching) |
| Code-switch router | `src/router.py` | WS 2 (code-switching) |
| Tonal eval pipeline | `scripts/tonal_eval.py` | WS 1 (tonal) |
| Study logger | `src/study_logger.py` | WS 3 (deployment) |
| Evaluation UI | `static/study.html` | WS 3 (deployment) |

---

## Ethics and IRB

If conducted at a university, the deployment study likely requires IRB (Institutional Review Board) approval:

- **Data collected:** Audio recordings of participants' speech
- **Consent:** Written informed consent before participation
- **Privacy:** Audio data stored securely, anonymized IDs only
- **Right to withdraw:** Participants can stop at any time
- **Data retention:** Specify retention period (e.g., 2 years after publication)
- **Compensation:** Whether participants are paid and how much

The tonal evaluation and code-switching evaluations use constructed or publicly collected data and may not require IRB, but check with your institution.
