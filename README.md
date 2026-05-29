# LocalChat

A fully offline LLM chat app for Android. Runs open models on-device with
[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) — no servers, no
accounts, your data never leaves the phone.

Built with Kotlin, Jetpack Compose, Hilt, Room, and Coroutines.

## Features

- **On-device chat** with open LLMs (Gemma, Qwen, DeepSeek, …) via LiteRT-LM,
  with GPU or CPU acceleration and live tok/s.
- **Agent with tools** — the model thinks (when enabled), then decides to call
  tools: `web_research` / `open_url` (DuckDuckGo, no API key) and `search_files`
  over your attached documents. Each tool call/result is shown as a card.
- **Documents & vision** — attach PDF/DOCX/HTML/RTF/txt. Text is extracted and
  the document stays available across the whole chat. For multimodal models,
  pages are rendered (native `PdfRenderer`) and shown to the model so it reads
  layout, tables, figures and formulas directly.
- **Hybrid RAG** — lexical (BM25+ + trigrams) fused with semantic embeddings
  ([EmbeddingGemma](https://huggingface.co/litert-community/embeddinggemma-300m),
  multilingual, 100+ languages) via reciprocal-rank fusion. Embeddings are
  stored per-chat; semantic search is optional and downloaded on demand
  (lexical-only fallback until then).
- **Per-model config**, model manager with resumable Hugging Face downloads,
  thinking timer, incognito chats, multilingual UI.

## Modules

```
:core      Pure-Kotlin logic — search, retrieval/RAG, agent tool dialects,
           PDF page planning. No Android/Compose/Hilt/Room. JVM-testable.
:app       The Android application (Compose UI, runtime, Room, DI).
:harness   Desktop JVM runner that drives the agent loop on real models
           via litertlm-jvm — the same :core logic the app uses, for testing.
```

## Build

Requirements: JDK 21, Android SDK (compileSdk 35, minSdk 31).

```bash
./gradlew :app:assembleDebug          # build the APK
./gradlew :core:test :app:testDebugUnitTest   # run JVM unit tests
```

Some models are gated on Hugging Face (e.g. Gemma): add a token in
**Settings → HuggingFace** and accept the model's license on its HF page.

### Desktop test harness

Exercise the agent/search/RAG logic against a real model on your PC
(JDK 21, a downloaded `.litertlm`/`.task` model):

```bash
./gradlew :harness:run --args="/path/to/model.litertlm [prompt]"
```

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for third-party attribution.
Model weights are downloaded by the user at runtime and are subject to their own
licenses (e.g. the [Gemma Terms of Use](https://ai.google.dev/gemma/terms)).
