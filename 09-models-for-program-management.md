# Models for program management work

Which models and tools fit report writing, status reporting, summarization, meeting notes, subtitles, and document reading. Lineups change monthly; each entry links to the vendor page to re-check.

## ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) Best picks right now (use these first)

- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) **Local LLM, overall: Qwen4-35B-A3B** (needs 48 GB+ RAM, 64 GB Mac)
  - Run: `ollama run qwen4:35b-a3b`
  - Why: #1 for Ollama on the Artificial Analysis intelligence index ([modelgrep, Dec 2026](https://modelgrep.com/best-models-for/ollama)). · 📅 ranking checked 12/10/26
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) **Local LLM, 32 GB Mac or 24 GB GPU: Inkling 2 Mini**
  - Run: `ollama run inkling-2-mini:26b-a5b`
  - Why: BenchLM's top Ollama model for a single 24 GB GPU ([BenchLM, Dec 2026](https://benchlm.ai/best/ollama-models)). · 📅 ranking checked 12/11/26
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) **Subtitles and transcripts: Cohere Transcribe 2** (14 languages incl. Korean, 10 ms word timestamps)
  - Use: [model card quick start](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) (transformers or vLLM); Nano version for laptops.
  - Why: at release (12/4/26) the most accurate open model on the Open ASR Leaderboard and #1 on the far-field leaderboard (Cohere's model card).
  - Caveats: no speaker labels (pair with pyannote); word timing evaluated on English, French, and Dutch only so far.
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) **Meeting transcripts with speaker names: VibeVoice-ASR** (60 min in one pass, speakers + timestamps built in)
  - Use: [model card](https://huggingface.co/microsoft/VibeVoice-ASR); needs a GPU or large-memory Mac.
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) **Reading PDFs and scans: PaddleOCR-VL-1.8** (under 1B params, about 1.9 GB)
  - Use: [model card](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8).
  - Why: highest overall score on four public document benchmarks including OmniDocBench v1.6 ([PaddlePaddle blog](https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b)); added to the [OmniDocBench leaderboard](https://github.com/opendatalab/OmniDocBench) 12/7/26. · 📅 12/4/26
  - Digital PDFs (exported from Word/PowerPoint): skip OCR, use [Docling](https://github.com/docling-project/docling) for speed. · 📄 Living doc

Rankings are vendor or third-party claims and change monthly; test on your own files.

## Quick picks by task

- **Weekly status report / executive summary from Jira, Confluence, email**
  - Cloud: Claude Opus 5.5 (default), Claude Sonnet 5.5 or GPT-6.2 Sol for routine weekly runs.
  - Many reports at once (all programs, every week): the same model through the **Batch API at 50% off** (see [08-token-saving.md](08-token-saving.md#7-batch-mode-50-off-use-it-for-every-non-urgent-job)).
- **Hardest synthesis** (multi-source program review, strategy memo, long-horizon agent work): Claude Fable 5.2, GPT-6.2 Astra, or Gemini 4 Carbon.
- **High-volume, simple** (classify tickets, tag risks, one-line summaries): Claude Haiku 5.5, GPT-6 Luna, Gemini 4 Hydrogen, all in batch.
- **Very long inputs** (whole wiki space, quarter of meeting transcripts): Claude and Gemini 4 models take 1M tokens of context; Codex runs with a 272K default context.
- **Meeting notes**: the recap built into your meeting platform (Teams, Meet); local/private: Meetily.
- **Transcripts and subtitles (SRT)**: best accuracy: Cohere Transcribe 2 (plus pyannote for speakers); meetings with speakers in one pass: VibeVoice-ASR; no-code: Subtitle Edit or MacWhisper. Parakeet v3 has no Korean.
- **Reading PDFs, slides, screenshots**: local and fast: Docling or Marker (text layer), PaddleOCR-VL / GLM-OCR / Granite Docling V2 for scans; cloud: Gemini 4 or Claude; Apple apps: Vision `RecognizeDocumentsRequest`.
- **Data must stay on device**: Qwen4 (64 GB Mac), Qwen3.8 or Inkling 2 Mini (32 GB), Gemma 4 (8 to 32 GB) through Ollama; Apple Foundation Models on Apple devices.

## 1. Anthropic Claude (Claude Code)

- [Models overview](https://platform.claude.com/docs/en/models/overview): Anthropic's guidance is to start with **Opus 5.5** for most workloads and use **Fable 5.2** for demanding reasoning and long-horizon agentic work. · 📄 Living doc
  - Lineup: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5; all 1M-token context, 128K max output, text and image input.
  - For PM work: Opus 5.5 for report drafting and synthesis, Sonnet 5.5 for routine summaries, Haiku 5.5 for bulk tagging and lookups.
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing): Batch API and prompt-caching discounts stack. · 📄 Living doc
- In Claude Code: `/model opusplan` (plan on Opus, execute on Sonnet), `/effort` per task; see [08-token-saving.md](08-token-saving.md).

## 2. OpenAI GPT (Codex, ChatGPT)

- [API models](https://developers.openai.com/api/docs/models): **GPT-6.2 Astra** is the flagship for complex reasoning and coding; **GPT-6.2 Sol** balances intelligence and cost; **GPT-6 Luna** is for cost-sensitive, high-volume work. · 📄 Living doc
- [Codex models](https://developers.openai.com/codex/models) · 📄 Living doc
  - GPT-6.1 Terra: fast, efficient choice for writing, visual understanding, and computer use.
  - Luna: focused, repeatable tasks.
  - Default context in Codex: 272,000 tokens; switch with `codex -m gpt-6.2-sol` or `/model`.
- For PM work: Sol for weekly reports, Astra for cross-team investigations, Terra for screenshot-driven work, Luna for repetitive formatting.

## 3. Google Gemini (Antigravity CLI `agy`)

- [Gemini models](https://aistudio.google.com/docs/models): **Gemini 4 Hydrogen**, **Neon**, **Carbon**; all 1M-token context, input of text, images, audio, video, and PDF documents. · 📄 Living doc
  - Hydrogen: fast everyday work; Neon and Carbon: deeper reasoning (Carbon for the hardest work).
  - For PM work: strong fit for long PDFs, slide decks, and recorded meetings (audio and video input).
- [Antigravity CLI reference](https://antigravity.google/docs/cli/reference/): `agy models` lists models, `--model` selects one, `--effort` sets reasoning effort. · 📄 Living doc
- [Introducing Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/): Google's terminal agent, successor to Gemini CLI. · 📅 5/19/26

## 4. Local models (run on your own machine)

Release = first public upload on Hugging Face. Download = default 4-bit Ollama build. RAM = rule of thumb (download size plus room for context, rounded to a common memory size); Macs use unified memory.

- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) [Qwen4-35B-A3B (Alibaba)](https://huggingface.co/Qwen/Qwen4-35B-A3B): newest; strongest local all-rounder for summaries and drafting; text, image, video input.
  - Release 12/3/26 · Apache 2.0 · [Ollama `qwen4`](https://ollama.com/library/qwen4) 36 GB · RAM 48 GB+ (64 GB Mac).
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) [Inkling 2 Mini (Thinking Machines)](https://huggingface.co/thinkingmachines/Inkling-2-Mini): 26B mixture-of-experts, about 5B active.
  - Release 11/17/26 · Apache 2.0 · [Ollama `inkling-2-mini`](https://ollama.com/library/inkling-2-mini) 19 GB · RAM 32 GB.
- [Qwen3.8-27B (Alibaba)](https://huggingface.co/Qwen/Qwen3.8-27B): strong dense model for one GPU or a 32 GB Mac.
  - Release 8/5/26 · Apache 2.0 · [Ollama `qwen3.8`](https://ollama.com/library/qwen3.8) 18 GB (8-bit 30 GB) · RAM 32 GB.
- [Muse Glimmer 30B (Meta)](https://huggingface.co/meta-models/Muse-Glimmer-30B)
  - Release 8/9/26 · Apache 2.0 · [Ollama `muse-glimmer`](https://ollama.com/library/muse-glimmer) 18 GB · RAM 32 GB.
- [Gemma 4 (Google)](https://ollama.com/library/gemma4): best family for laptops; vision and audio input on some sizes.
  - E2B: release 3/2/26 · 4.6 GB · RAM 8 GB.
  - E4B: release 3/2/26 · 6.6 GB · RAM 8 to 16 GB.
  - 12B: release 5/23/26 · 7.7 GB · RAM 16 GB.
  - 26B (A4B mixture-of-experts): release 3/11/26 · 16 GB · RAM 24 GB.
  - 31B: release 3/11/26 · 19 GB · RAM 32 GB.
  - All Apache 2.0.
- When to use local: confidential transcripts or documents, offline work, zero per-token cost; expect lower quality than frontier cloud models on complex synthesis.
- Tip: Ollama tags ending in `cloud` run on Ollama's servers, not locally.

## 5. Apple on-device (Mac, iPhone, iPad)

- [Foundation Models framework](https://developer.apple.com/foundation-models-framework/): Swift API to Apple's on-device model and Private Cloud Compute, plus third-party models (Claude, Gemini, MLX); built for summaries and in-app agents. · 📄 Living doc
- [MLX-VLM](https://github.com/Blaizzy/mlx-vlm): run vision-language models (screenshots, slides, scanned pages) locally on Apple Silicon. · 📄 Living doc

## 6. Speech-to-text and subtitles

**Is there something better than Whisper?** Yes, on accuracy. On the [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) many open models now beat Whisper large-v3. Whisper still wins on language coverage (99) and tool support. For Korean, gains are real but small on read speech; test on your own recordings ([OpenKoASR Korean leaderboard](https://gt-kim.github.io/open-korean-automatic-speech-recognition/)).

Size = model weights at 16-bit (rough memory floor; quantized builds are smaller).

- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) [Microsoft VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR): best fit for meetings.
  - Up to 60 minutes in one pass; outputs who (speaker), when (timestamps), and what; custom hotwords; 50+ languages including Korean.
  - Release 1/21/26 · MIT · 8.7B params, about 17 GB · needs a GPU or a large-memory Mac.
- [Qwen3-ASR-1.7B (Alibaba)](https://huggingface.co/Qwen/Qwen3-ASR-1.7B): 52 languages and dialects including Korean; language ID; timestamps via Qwen3-ForcedAligner.
  - Release 1/28/26 · Apache 2.0 · about 4.7 GB · no speaker labels (add a diarization model).
  - Korean fine-tune: [TeamUNIVA/qwen3_asr_1.7b_ko](https://huggingface.co/TeamUNIVA/qwen3_asr_1.7b_ko) (release 10/12/26).
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0): best for subtitles; most accurate open model on the Open ASR Leaderboard at release (per Cohere); 14 languages including Korean; 10 ms word timestamps.
  - Release 12/4/26 · Apache 2.0 · 2.2B params, about 4.3 GB; Nano version 0.46B, about 0.9 GB · no speaker labels.
- [Mistral Voxtral Mini 4B Realtime](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602): live streaming with under 500 ms delay; 13 languages including Korean.
  - Release 1/21/26 · Apache 2.0 · about 8.9 GB.
- [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3): very fast, with timestamps; 25 European languages only (no Korean).
  - Release 8/4/25 · CC-BY-4.0 · about 1.3 GB.
- [OpenAI Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo): the baseline; 99 languages including Korean.
  - Release 10/1/24 · MIT · about 1.6 GB.
  - Runtimes: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (Apple Silicon first-class), [WhisperX](https://github.com/m-bain/whisperx) (word timestamps, speaker labels, SRT/VTT). · 📄 Living doc

**Subtitle apps (no coding)**
- [Subtitle Edit](https://subtitleedit.github.io/subtitleedit/features/speech-to-text.html): free, Windows/macOS/Linux; Whisper plus Parakeet, Cohere, Qwen3 and more; speaker labels via NVIDIA Sortformer (up to 8 speakers). · 📄 Living doc
- [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper): Mac; Whisper, Qwen, and Parakeet; speaker recognition via NVIDIA Nemotron 3 Diarization. · 📄 Living doc
- [Buzz](https://github.com/chidiwilliams/buzz): free, open source; speaker identification; exports TXT, SRT, VTT. · 📄 Living doc

## 6a. Speaker identification (diarization)

Most speech models write words, not speakers. Add one of these, or use VibeVoice-ASR, which does both.

- [pyannote community-1](https://github.com/pyannote/pyannote-audio): the standard open diarization pipeline (used by WhisperX). · 📄 Living doc
  - Release 4/15/25 (model repo) · CC-BY-4.0 · free Hugging Face token and accepting the model terms required.
- [NVIDIA Streaming Sortformer 4spk v2.1](https://huggingface.co/nvidia/diar_streaming_sortformer_4spk-v2.1): real-time diarization for long recordings.
  - Release 10/22/25 · up to 4 speakers; accuracy drops with 5 or more.
- VibeVoice-ASR (above): speakers, timestamps, and text in one pass for up to 60 minutes.
- Tip: for minutes, map "Speaker 0/1/2" to names once at the start, then let the LLM write the minutes with names.

## 7. Meeting notes and minutes

- [Recap in Microsoft Teams](https://support.microsoft.com/en-us/teams/meetings/recap-in-microsoft-teams): intelligent recap with Teams Premium or a Microsoft 365 Copilot license; summaries, follow-up tasks. · 📄 Living doc
- [Google Meet: Take notes for me](https://support.google.com/meet/answer/14754931): Gemini writes notes into a Google Doc. · 📄 Living doc
- [Zoom AI assistant](https://www.zoom.com/en/products/ai-assistant/): scheduled routines such as daily briefings, weekly action items, and meeting prep summaries. · 📄 Living doc
- [Meetily](https://github.com/Zackriya-Solutions/meetily): open-source (MIT) note taker for Windows, macOS, Linux; on-device Whisper/Parakeet transcription, summaries via local Ollama models. · 📄 Living doc
- Always tell participants when AI notes are on; check your company policy before sending transcripts to any cloud model.

## 8. Reading PDFs locally (fast, private)

Born-digital PDFs (exported from Word or PowerPoint) already contain text: use a parser that reads the text layer and skip OCR entirely; that is the fastest path. Use a document model only for scans, photos, and complex tables. The models below are 0.6B to 3B parameters and run on a laptop.

- [Docling (IBM)](https://github.com/docling-project/docling): MIT; PDF, DOCX, PPTX, XLSX, HTML to Markdown or JSON; CPU-friendly. · 📄 Living doc
  - With [Granite Docling V2](https://huggingface.co/ibm-granite/granite-docling-v2-500m): 500M (about 1.2 GB) and [2B](https://huggingface.co/ibm-granite/granite-docling-v2-2b) (about 5.4 GB) · launched 11/2026 · Apache 2.0.
- [Marker 2 (Datalab)](https://www.datalab.to/blog/marker-2): reads the text layer first and calls its vision model only where needed; CPU-ready; commercial self-hosting needs a license. · 📅 7/20/26
- ![Best](https://img.shields.io/badge/%F0%9F%8F%86-BEST-gold) [PaddleOCR-VL-1.8 (Baidu)](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8): top-tier document parsing accuracy at under 1B params.
  - Release 8/31/26 · Apache 2.0 · about 1.9 GB.
- [MinerU2.5-Pro (OpenDataLab)](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B): strong on complex layouts, formulas, tables; full tool at [MinerU](https://github.com/opendatalab/MinerU).
  - Release 5/20/26 · Apache 2.0 (model) · about 2.3 GB.
- [GLM-OCR (Z.ai)](https://huggingface.co/zai-org/GLM-OCR): small and fast; [Ollama `glm-ocr`](https://ollama.com/library/glm-ocr) 1.8 GB (8-bit).
  - Release 1/30/26 · MIT · RAM 8 GB is enough.
- [DeepSeek-OCR 2](https://huggingface.co/deepseek-ai/DeepSeek-OCR-2): compresses pages into few tokens, cheap on long documents.
  - Release 1/27/26 · Apache 2.0 · 3.4B params, about 6.8 GB.
- [olmOCR-2 (Allen AI)](https://huggingface.co/allenai/olmOCR-2-7B-1025): batch conversion of English archives.
  - Release 10/6/25 · Apache 2.0 · about 16.6 GB (8-bit MLX builds smaller).
- Ask questions about a PDF or slide instead of just extracting it: Gemma 4 or Qwen4 vision via Ollama, or [MLX-VLM](https://github.com/Blaizzy/mlx-vlm) on a Mac. · 📄 Living doc
- Cloud alternative: Gemini 4 and Claude read PDFs natively; best when you need reasoning over the document.


[Back to index](README.md)
