# Buzz AI — Multi-Model Smart Chat Assistant

A zero-build, single-file web AI assistant featuring **multi-model chat with automatic fallback**, an **AI Image Studio**, a **Voice Studio (speech input & TTS)**, local chat history, and optional **Bring Your Own Key (BYOK)** support.

🔗 **Live Demo:** https://buzzhvn.github.io/buzz-ai-chatbot/

---

## Features

- **Smart Multi-Model Chat & Auto-Fallback**
  - Supports **Auto Select** mode that switches automatically across configured providers (`Google Gemini`, `OpenRouter`) and falls back to free **Pollinations AI** when no API key is set or a provider is busy.
  - Searchable model dropdown including Gemini (`3.8 Flash`, `3.6 Flash`, `3.7 Flash`, `3.1 Flash Lite`, `Flash Latest`, `Pro Latest`) and OpenRouter models (`Minimax M3.1 Flash`, `Nemotron 3.5 Lightning`, `Liquid LFM 2.5`, `Google Gemma 4 31B`, `Laguna XS 2.1`).
  - Editable **System Prompt**, persistent multi-chat sidebar history in `localStorage`, and live fallback status notices.
- **Image Studio & Hinglish/English Intent Detection**
  - Generates images directly in a dedicated **Image Studio** tab or inline inside Chat using natural prompts in English or Hinglish (e.g., `"ek cat ki photo bana do"`, `"generate image of a futuristic car"`).
  - Multi-engine fallback pipeline: **Pollinations** (`flux` / `sana`), **AI Horde** multi-model cluster (anonymous free access or custom key), plus optional **Pixazo** and **Cloudflare Workers AI** (`flux-1-schnell`).
- **Voice Studio (Speech-to-Text & Text-to-Speech)**
  - Browser microphone dictation using the Web Speech API (`hi-IN` / `en-IN`).
  - Supports **Gemini TTS** (`WAV 24kHz` generation & download when a Gemini key is added) with automatic fallback to browser/fast neural speech synthesis and playback speed control.
- **Zero-Build, Standalone Architecture**
  - Ships as a single self-contained `index.html` with embedded UI assets — open directly in any browser or host instantly on GitHub Pages.
- **Privacy & BYOK Security**
  - Zero hardcoded API keys in the repository.
  - Optional provider keys are entered via the **Settings** modal (`⚙️`) and stored **only in your browser's `localStorage`**, sent directly from your client to the chosen provider.

---

## Quick Start

### Option 1: Live Demo
Open **https://buzzhvn.github.io/buzz-ai-chatbot/** — works out of the box in free mode using Pollinations AI (chat & images), AI Horde anonymous workers, and browser speech synthesis.

### Option 2: Run Locally
```bash
git clone https://github.com/buzzhvn/buzz-ai-chatbot.git
cd buzz-ai-chatbot
```
Open `index.html` in any modern browser.

### Configuring Optional API Keys (BYOK)
Click the **⚙️ Settings** icon in the bottom-left sidebar to optionally add:
- **Google Gemini API Key** — enables direct Gemini chat models and Gemini Studio TTS.
- **OpenRouter API Key** — enables OpenRouter models (`Minimax`, `Nemotron`, `Gemma`, etc.).
- **AI Horde API Key** — optional; uses the public anonymous key (`0000000000`) when left blank.
- **Pixazo Subscription Key / Cloudflare Account ID & Token** — optional additional image engines.

Click **Clear Keys** at any time to remove saved keys from `localStorage`.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3 (glassmorphism dark UI, responsive mobile drawer), ES6+ JavaScript
- **Browser APIs:** `Fetch API` with `AbortController` timeouts, `Web Speech API` (SpeechRecognition & SpeechSynthesis), `Blob` / `ObjectURL`, `localStorage`
- **AI Integrations:** Google Gemini REST API, OpenRouter Chat Completions API, Pollinations AI (text & image), AI Horde async API, Pixazo, Cloudflare Workers AI
- **Hosting:** GitHub Pages

---

## Security Notice

This repository contains **no API keys or credentials**. If you fork or host it, never commit API keys directly into `index.html`; use the built-in browser Settings modal or a server-side proxy for production deployments.

---

## License

MIT License — see [LICENSE](LICENSE).
