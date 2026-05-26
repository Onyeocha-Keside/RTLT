# RTLT Research Plan

**Working Title:** Real-Time Yoruba-English Speech Translation: Tonal Evaluation, Code-Switching, and a Deployment Study

**Target Venue:** ACL, EMNLP, Interspeech, or NAACL (systems + evaluation track)

---

## 1. Thesis

SeamlessM4T v2 enables real-time speech-to-speech translation for Yoruba, but three critical gaps remain unexplored: tonal accuracy in a language where tone changes meaning, handling of mixed-language (code-switched) input common in Nigerian speech, and real-world task completion in deployment. We present RTLT, a system addressing all three, and report findings from each.

---

## 2. Contributions

### Contribution 1: Tonal Accuracy Evaluation Framework

**The problem:** Yoruba is a tonal language with three lexical tones (high, mid, low). The same segmental sequence with different tones produces different words:

| Word | Tone | Meaning |
|------|------|---------|
| ọkọ́ | high | husband |
| ọkọ̀ | low | vehicle |
| ọkọ | mid | hoe |
| igba | mid-mid | calabash |
| ìgbà | low-low | time/era |
| igbá | mid-high | climbing rope |

If S2ST gets the tone wrong in translation, the meaning changes completely. This isn't a quality issue — it's a correctness issue.

**What nobody has done:** No published benchmark systematically evaluates S2ST tonal accuracy for Yoruba. BLEU scores operate on text and ignore tone. MOS scores measure naturalness, not semantic correctness of tonal distinctions.

**What we build:**

1. **Tonal Minimal Pair Dataset**
   - 500+ Yoruba sentence pairs that differ only by tone on a critical word
   - Each pair has opposite meanings
   - Professionally recorded by native speakers (both male and female)
   - Example:
     - "Ó ra ọkọ́ tuntun" (He bought a new husband — wrong tone)
     - "Ó ra ọkọ̀ tuntun" (He bought a new vehicle — correct tone)

2. **Evaluation Pipeline**
   - Run each sentence through Seamless S2ST (Yoruba → English)
   - Check if the English translation reflects the correct tonal meaning
   - Score: % of minimal pairs where the correct meaning is preserved
   - Also run round-trip: Yoruba → English → Yoruba, measure tonal preservation

3. **Human Evaluation Protocol**
   - Native Yoruba speakers listen to S2ST output
   - Rate: (a) tonal correctness, (b) semantic accuracy, (c) naturalness
   - Compare against human translation baseline

**Expected finding:** Seamless likely handles high-frequency tonal distinctions well but fails on rarer words or words where both tonal variants are common. This finding alone is publishable.

**Team assignment:** 1-2 people. Requires a Yoruba linguist or native speaker for dataset creation.

---

### Contribution 2: Code-Switching Detection and Routing

**The problem:** Real Nigerian speech mixes Yoruba and English constantly:

> "Oya, let me tell you, ó ti reach the time wéy we suppose start the meeting, ṣé you understand?"

This sentence has Yoruba, English, and Nigerian Pidgin in a single utterance. SeamlessM4T v2 expects monolingual input. When it receives code-switched input, it either:
- Treats everything as the source language (garbles the other language)
- Picks one language and ignores the other

**What we build:**

1. **Language Identification Module**
   - Frame-level language ID on incoming audio
   - Classify each ~500ms window as: Yoruba, English, or mixed
   - Use a lightweight model (wav2vec2 fine-tuned for language ID, or Whisper's language detection)
   - Runs in parallel with VAD (not sequential — no added latency)

2. **Code-Switch Routing Strategies** (compare in paper)

   **Strategy A: Segment and translate**
   - Split audio at language boundaries
   - Translate each monolingual segment independently
   - Recombine
   - Pro: Clean input to Seamless. Con: Loses cross-language context.

   **Strategy B: Pass-through for matrix language**
   - Identify the dominant (matrix) language of the utterance
   - Send full audio to Seamless as that language
   - Let embedded language words pass through untranslated
   - Pro: Simple, preserves flow. Con: Embedded words may be garbled.

   **Strategy C: Transcript-mediated**
   - ASR the full mixed utterance (using Whisper, which handles code-switching better)
   - Translate the text (T2TT) — text models handle mixing better than speech models
   - Synthesize the translation (T2ST)
   - Pro: Most accurate for mixed input. Con: Falls back to cascaded pipeline (higher latency).

3. **Code-Switching Test Set**
   - 200+ naturally code-switched Yoruba-English utterances
   - Collected from real conversations (with consent) or constructed by native speakers
   - Annotated with language boundaries and reference translations
   - Measure: translation accuracy for each strategy vs. monolingual baseline

**Expected finding:** No single strategy dominates. Strategy A works best for clear language boundaries. Strategy C works best for heavily mixed speech. A hybrid approach (detect mixing level, choose strategy) is likely optimal.

**Team assignment:** 2-3 people. Requires speech processing expertise + Yoruba speakers for data collection.

---

### Contribution 3: Real-World Deployment Study

**The problem:** Translation quality metrics (BLEU, WER, MOS) measure model output, not whether the system actually helps people communicate. A system with BLEU 25 might enable 90% task completion — or 40%. We don't know until we test it.

**What we do:**

1. **Deployment Setup**
   - RTLT deployed on cloud GPU (A10G), accessible via HTTPS
   - Web client accessible from any browser
   - All sessions logged (with informed consent): audio, translations, timing, user actions

2. **Study Design**

   **Participants:**
   - 20-40 participants in pairs (one Yoruba-speaking, one English-speaking)
   - Recruited from university communities or partner organizations
   - Mix of: general conversation, healthcare scenario, customer service scenario

   **Tasks:**
   - **Task 1: Information exchange** — Person A has information in Yoruba that Person B needs in English (e.g., event details, directions)
   - **Task 2: Healthcare consultation** — Simulated patient (Yoruba) describes symptoms to doctor (English). Doctor asks follow-up questions.
   - **Task 3: Customer service** — Customer (Yoruba) reports a billing issue to agent (English). Agent resolves it.
   - Each task has a predefined "correct" outcome to measure task completion.

   **Metrics:**
   - **Task completion rate:** Did the pair achieve the goal?
   - **Time to completion:** How long vs. a bilingual human?
   - **Error rate:** Miscommunications that required repetition or clarification
   - **User satisfaction:** Post-task survey (SUS, custom questions)
   - **System metrics:** Latency, VAD accuracy, translation confidence

3. **Comparisons**
   - RTLT (Seamless S2ST) vs. cascaded pipeline (Whisper + NLLB + VITS)
   - RTLT vs. human interpreter (gold standard)
   - RTLT vs. text-only translation (Google Translate + typing)

**Expected finding:** RTLT enables 70-85% task completion for general conversation, lower for domain-specific tasks (healthcare). Latency under 500ms is perceived as "natural" by users. Code-switching causes the most failures.

**Team assignment:** 2-3 people. Requires study design experience (IRB if at a university), access to Yoruba speakers, and someone to run the sessions.

---

## 3. System Architecture (Paper Version)

```
┌─────────────────────────────────────────────────────────────────┐
│                         RTLT System                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Audio Input (16kHz PCM via WebSocket)                           │
│       │                                                          │
│       ├──► VAD (Silero) ──► Speech segment                      │
│       │                         │                                │
│       └──► Language ID ──► Language label + mixing score         │
│                                 │                                │
│                    ┌────────────┼────────────┐                   │
│                    │            │            │                   │
│                 mono-yor    mono-eng    code-switched            │
│                    │            │            │                   │
│                    ▼            ▼            ▼                   │
│              ┌──────────────────────────────────────┐            │
│              │         Routing Layer                 │            │
│              │                                       │            │
│              │  mono: direct S2ST                    │            │
│              │  mixed: select strategy (A/B/C)      │            │
│              └──────────────────┬───────────────────┘            │
│                                 │                                │
│                                 ▼                                │
│              ┌──────────────────────────────────────┐            │
│              │       SeamlessM4T v2 (S2ST)          │            │
│              │       + Vocoder v2                    │            │
│              └──────────────────┬───────────────────┘            │
│                                 │                                │
│                    ┌────────────┴────────────┐                   │
│                    │                         │                   │
│              Translated Audio          Translated Text           │
│                    │                         │                   │
│                    ▼                         ▼                   │
│              WebSocket out            Evaluation Logger          │
│              (to listener)            (for paper metrics)        │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Paper Outline

### Abstract (250 words)
- Problem: real-time Yoruba-English speech translation
- Gap: tonal accuracy, code-switching, real-world evaluation
- System: RTLT built on SeamlessM4T v2
- Results: key numbers from each contribution

### 1. Introduction (1.5 pages)
- Nigeria's language diversity, real communication barriers
- SeamlessM4T v2 as foundation — what it enables and what it doesn't address
- Three contributions (tonal eval, code-switching, deployment)
- System available as open-source

### 2. Related Work (1.5 pages)
- Speech translation systems (Seamless, Translatotron, speech-to-speech)
- Tonal language processing (Yoruba NLP, tonal TTS)
- Code-switching in speech (language ID, mixed-language ASR)
- Deployment studies for MT/speech systems
- African language NLP (Masakhane, AfriSpeech, Yoruba-specific work)

### 3. RTLT System Design (2 pages)
- Architecture overview
- SeamlessM4T v2 integration
- Language ID and code-switch routing
- WebSocket streaming protocol
- Deployment infrastructure

### 4. Tonal Accuracy Evaluation (2.5 pages)
- Tonal minimal pair dataset construction
- Evaluation methodology
- Results: accuracy by tone pattern, word frequency, sentence position
- Error analysis: where and why Seamless fails

### 5. Code-Switching Pipeline (2.5 pages)
- Language ID module design
- Three routing strategies (segment, pass-through, transcript-mediated)
- Code-switching test set
- Results: accuracy by mixing level, comparison of strategies

### 6. Deployment Study (2.5 pages)
- Study design (participants, tasks, protocol)
- Quantitative results (task completion, latency, satisfaction)
- Qualitative findings (what worked, what broke)
- Comparison: RTLT vs. cascaded vs. human interpreter

### 7. Discussion (1 page)
- Implications for tonal language S2ST
- Code-switching as a first-class concern
- Gap between metrics and real-world usability
- Limitations

### 8. Conclusion (0.5 page)

### References

### Appendix
- Full tonal minimal pair list
- Study protocol and questionnaire
- System configuration details

---

## 5. Data Requirements

| Dataset | Size | Source | Who Creates |
|---------|------|--------|-------------|
| Tonal minimal pair sentences | 500+ pairs | Constructed by Yoruba linguist | Tonal eval team |
| Tonal pair recordings | 1000+ audio files | Professional recording or team | Tonal eval team |
| Code-switched utterances | 200+ utterances | Natural speech collection or constructed | Code-switch team |
| Code-switch annotations | Language boundaries per utterance | Manual annotation | Code-switch team |
| Deployment study tasks | 3 scenarios with rubrics | Study design | Deployment team |
| User study recordings | All sessions | Collected during study (with consent) | Deployment team |

---

## 6. Timeline (Suggested)

| Week | Tonal Eval | Code-Switching | Deployment Study |
|------|-----------|----------------|------------------|
| 1-2 | Design minimal pair list | Build language ID module | Study protocol + IRB |
| 3-4 | Record audio for pairs | Implement routing strategies | Build evaluation UI |
| 5-6 | Run evaluation pipeline | Collect code-switched test data | Deploy to cloud, pilot test |
| 7-8 | Human evaluation sessions | Run comparisons | Run study sessions |
| 9-10 | Analyze results | Analyze results | Analyze results |
| 11-12 | Write sections 4 | Write section 5 | Write section 6 |
| 13-14 | Paper integration, revision, submission |

---

## 7. What Makes This Publishable

| Test | Answer |
|------|--------|
| Is it novel? | Yes. No published tonal evaluation for S2ST, no code-switching pipeline for Seamless, no deployment study for Yoruba translation. |
| Is it reproducible? | Yes. Open-source system, public datasets, documented methodology. |
| Does it advance understanding? | Yes. We learn where Seamless fails (tones, mixing) and whether it works in practice. |
| Is there a system? | Yes. RTLT is a working, deployable system, not just an analysis. |
| Is it relevant? | Yes. 45M+ Yoruba speakers, growing demand for African language NLP, ACL/EMNLP focus on underrepresented languages. |

---

## 8. Related Work to Read

### Core
- Seamless Communication (Barrault et al., 2023) — the foundation model
- SeamlessM4T (FAIR, 2023) — v1 of the model
- Translatotron 2 (Jia et al., 2022) — alternative direct S2ST approach

### Yoruba / African NLP
- MasakhaNER, MasakhaNEWS — African language benchmarks
- AfriSpeech (Olatunji et al., 2023) — African-accented English speech
- YorubaTTS (Gutkin et al.) — Yoruba text-to-speech
- IrokoBench — evaluation of LLMs on African languages

### Code-Switching
- Language identification in code-switched speech (various authors)
- LinCE benchmark (Aguilar et al., 2020) — code-switching evaluation
- Code-switching in speech recognition (Sitaram et al., 2019)

### Tonal Languages
- Tone in ASR for tonal languages (various)
- Mandarin tone evaluation in TTS (various — adapt methodology to Yoruba)

### Deployment Studies
- Real-world MT evaluation (Way, 2018)
- Task-based evaluation of speech translation (various)
