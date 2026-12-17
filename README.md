# 06 Meeting Assistant (Transcription, Diarization, Minutes)

Use case: AI secretary / meeting intelligence for mixed Urdu/English meetings.

## 1. Problem framing

Pipeline: audio (Teams recording or room mic) -> voice activity detection -> diarization ("who spoke when") -> ASR with code-switching (Urdu/English, some Punjabi) -> speaker naming -> LLM minutes: decisions, action items with owner and due date, open questions, bilingual output (English + Urdu RTL).

Lesson from a Whisper large-v3 trial on a real Urdu/English meeting: product names and people's names were misheard; minutes need a "verify names" warning and a custom vocabulary.

## 2. SOTA summary

- **ASR:** NVIDIA Canary and Parakeet lead English accuracy and speed on the Open ASR Leaderboard; Canary-Qwen-2.5B, IBM Granite-Speech-3.3-8B and Phi-4-Multimodal had the lowest WER in Nov 2025. Whisper large-v3 remains the best broad multilingual open model, including Urdu, but is slow; CTC/TDT models are 40x faster.
- **Diarization:** pyannote 3.x remains the open baseline. Most errors are missed speech and speaker confusion with many speakers. New work uses LLMs to refine diarization and end-to-end multimodal LLMs that do diarization + recognition together (SpeakerLM).
- **Summarization:** LLM summaries partly compensate for ASR errors (CHiME-8 finding). Evaluation is moving to combined scoring of diarization, summary and action items over a series of meetings.

## 3. Recommended approach

1. ASR: Whisper large-v3 (or turbo) fine-tuned on in-house meeting audio for Urdu/English code-switching; compare with a commercial speech API if one is licensed.
2. Diarization: pyannote 3.1 on-prem; map speakers to names via Teams participant list or enrolled voice prints (opt-in).
3. Minutes: mid-size open LLM (Qwen / Llama 70B) with a fixed template; every action item links to a timestamp.
4. Custom vocabulary list: bank products, systems, staff names.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | OSynth: longitudinal, context-sensitive evaluation of meeting understanding, [arXiv 2610.29319](https://arxiv.org/abs/2610.29319) | Scores diarization, summary and action items together | [V] |
| 2026 | MEETINGQA2, speaker-centric QA on meetings, [EMNLP 2026 Findings](https://aclanthology.org/2026.findings-emnlp.1728.pdf) | Benchmark for "what did X say about Y" | [V] |
| 2025 | Open ASR Leaderboard paper, [arXiv 2510.06961](https://arxiv.org/abs/2510.06961); [HF blog](https://huggingface.co/blog/open-asr-leaderboard) | Multilingual and long-form tracks; speed vs WER | [V] |
| 2025 | Review of CHiME-7 and CHiME-8 DASR, [arXiv 2507.18161](https://arxiv.org/abs/2507.18161) | Meeting summarization on NOTSOFAR-1; LLM summaries tolerate imperfect ASR | [V] |
| 2025 | Benchmarking Diarization Models, [arXiv 2509.26177](https://arxiv.org/abs/2509.26177) | 5 systems x 4 datasets; missed speech is the main error | [V] |
| 2025 | Identity-aware LLM refinement of diarization, [arXiv 2509.15082](https://arxiv.org/abs/2509.15082) | Training-free; fixes who-is-who with an LLM | [V] |
| 2025 | SpeakerLM, [arXiv 2508.06372](https://arxiv.org/abs/2508.06372) | End-to-end diarization + recognition in a multimodal LLM | [V] |
| 2025 | Diarization-aware multi-speaker ASR via LLMs, [arXiv 2506.05796](https://arxiv.org/abs/2506.05796) | Joint who-said-what | [V] |
| 2025 | MIMIC / FAME: synthetic meeting transcripts, [arXiv 2502.13001](https://arxiv.org/abs/2502.13001) | Benchmarks LLM meeting summarization | [V] |
| 2025 | Sehar et al., Whisper n-shot on Pashto, Punjabi, Urdu, [CHiPSAL 2025](https://aclanthology.org/2025.chipsal-1.20) | Urdu broadcast WER about 22% after 15 h fine-tune (whisper-small) | [V] |
| 2024 | "WER We Stand: Benchmarking Urdu ASR Models", [arXiv 2409.11252](https://arxiv.org/abs/2409.11252) | Whisper-large best on Urdu conversational speech | [V] |
| 2023 | Plaquet and Bredin, powerset loss for diarization (pyannote 3.x), [arXiv 2310.13025](https://arxiv.org/abs/2310.13025) | Open diarization baseline | [F] |
| 2023 | MeetingBank, [arXiv 2305.17529](https://arxiv.org/abs/2305.17529) | Meeting summarization dataset | [F] |
| 2022 | Radford et al., Whisper, [arXiv 2212.04356](https://arxiv.org/abs/2212.04356) | Multilingual ASR baseline | [F] |

## 5. Case studies

- TU Dresden: local (on-prem) transcription and summarization of meetings with LLMs, [project page](https://tu-dresden.de/zih/vcc/videokonferenzen/forschungsprojekte/lokale-transkription-und-zusammenfassung-von-meetings-per-llms?set_language=en) [V]. Useful precedent for data-sovereign deployment.

## 6. POC metrics

WER and code-switch WER on in-house audio, DER (diarization error rate), action-item recall and owner accuracy (vs human minutes), minutes edit time, processing time per meeting hour.

## 7. Risks and open questions

- Consent and recording policy for board and committee meetings.
- Voice-print enrolment is biometric data; keep opt-in.
- Room audio quality (far-field) raises WER sharply; check meeting-room hardware.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
