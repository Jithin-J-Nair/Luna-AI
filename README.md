# Luna

Local Windows voice assistant. It listens from the microphone, answers with a local Ollama model, and speaks with streaming Qwen3-TTS.

Active development continues in [Luna-AI-v5](https://github.com/Jithin-J-Nair/Luna-AI-v5). This repository is the original version. Focused fixes are still welcome under [CONTRIBUTING.md](CONTRIBUTING.md).

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)

## What it is

Luna is one Python process, `luna_orchestrator.py`, plus a static browser page, `luna_hud.html`.

Speech capture, transcription, the language model, and synthesis run on the machine. The orchestrator keeps faster-whisper in a child process so that process can load its CUDA 12 libraries while the main process keeps the PyTorch build used by Qwen3-TTS. A short list of Windows actions (open, close, type, press a key) is handled in code before Ollama is called.

The module docstring documents the run command as `py -3.12`. `requirements.txt` does not pin a Python version. Text-to-speech raises if CUDA is unavailable, and Whisper is configured with `device="cuda"`.

## Key features

- Continuous microphone capture with WebRTC VAD. Luna starts asleep.
- Wake and sleep are fixed phrases. A repeated wake phrase gets a fixed spoken reply. A few identity questions also get a fixed spoken reply, so that answer does not depend on the model.
- Speech-to-text: faster-whisper `small.en` on CUDA (`int8_float16`), English only, in a child process. Weights go under `E:\luna\model_cache\whisper`.
- Chat model `qwen3.5:4b` through Ollama at `http://127.0.0.1:11434/api/chat`. Phrase switches to coding mode use `ornith:9b`.
- Spoken text is sanitized before synthesis: stage directions and emoji are stripped, and the reply is capped at two sentences and 30 words. That cap also applies to coding mode, and the capped text is what is stored in history.
- Text-to-speech: a local Qwen3-TTS Base checkpoint, cloned from a reference wav, streamed to the speakers with `stream_generate_voice_clone`. While that audio plays, and for 500 ms afterward, captured frames are discarded. F9 stops playback and toggles wake.
- Browser HUD on `ws://localhost:8765`. The page shows pipeline state and the transcript text the orchestrator sends.
- Optional Obsidian tools in chat mode only, and only for a fixed allow-list (list, read, write, append, patch, move, copy, document map, active file, search, tags, open). Vault deletion and arbitrary Obsidian commands are omitted. The connector module is not in this repository (see [Configuration](#configuration)).

## Tech stack

| Piece | In this tree |
| --- | --- |
| Language | Python. Documented launcher: `py -3.12` |
| Audio | `sounddevice`, WebRTC VAD (`webrtcvad-wheels` on Windows) |
| Speech-to-text | `faster-whisper` / CTranslate2, model `small.en` |
| Language model | Ollama: `qwen3.5:4b` (chat), `ornith:9b` (coding) |
| Speech synthesis | `qwen-tts` streaming API, PyTorch, CUDA, `sounddevice` |
| HUD | `luna_hud.html`, WebSocket server in the orchestrator (`websockets`) on port 8765 |
| Optional | `keyboard` for F9. Missing `keyboard` skips the hotkey and the process continues |
| Declared, unused | `soundfile` is listed in `requirements.txt` and is not imported by the current scripts |

Torch is not installed by `requirements.txt`. That file's comment shows an example CUDA 12.1 wheel. The orchestrator comments describe a machine where PyTorch/Qwen3-TTS used CUDA 13.0 and the Whisper child used a separate CUDA 12 runtime. Install the wheel that matches the GPU stack you run.

`pip install qwen-tts` names the package. The orchestrator then requires `stream_generate_voice_clone` and `create_voice_clone_prompt` on the loaded model. Startup raises if those methods are missing. `luna_voice_test.py` is a separate path: it calls `generate_custom_voice` on `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice` (speaker `Ryan`).

If `flash-attn` is importable, TTS uses `flash_attention_2`. Otherwise it uses SDPA, and the log says streaming generation can fall behind playback.

## Quick start

The batch file and the cache path assume the project lives at `E:\luna`. Edit the constants in [Configuration](#configuration) when your folder or model files differ.

### 1. Ollama and local speech files

Ollama must be on `PATH`. The chat model is required. The coding model is required only for coding mode.

```bat
ollama pull qwen3.5:4b
ollama pull ornith:9b
```

Place the streaming Base checkpoint at `E:\TTS\models\Qwen3-TTS-12Hz-0.6B-Base` and a reference wav at `E:\TTS\luna_reference_test.wav`. `TTS_REF_TEXT` in `luna_orchestrator.py` is the transcript of that wav. Startup raises if the wav is missing.

### 2. Python environment

`start_luna.bat` activates `.\venv`.

```bat
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Install a CUDA build of PyTorch before you start the orchestrator. The example in `requirements.txt` is:

```bat
pip install torch --index-url https://download.pytorch.org/whl/cu121
```

On Windows, the Whisper child installs any missing CUDA 12 runtime packages it needs (`nvidia-cuda-runtime-cu12`, `nvidia-cublas-cu12`, `nvidia-cudnn-cu12`, `nvidia-nvjitlink-cu12`) with pip at startup.

### 3. Pick an audio device

```bat
python list_audio_devices.py
python mic_test.py
python speaker_test.py
```

Prefer the WASAPI index when the same device is listed more than once. Set `MIC_DEVICE_INDEX` in `luna_orchestrator.py`. `None` uses the PortAudio default. `mic_test.py` uses `DEVICE_INDEX`. `speaker_test.py` uses `OUTPUT_DEVICE_INDEX` and plays a one-second 440 Hz tone.

### 4. Run

`start_luna.bat` starts `ollama serve`, waits four seconds, then runs the orchestrator in the venv. If Ollama is already running, that first window can report that the port is in use.

```bat
start_luna.bat
```

Or, with Ollama already serving:

```bat
cd /d E:\luna
py -3.12 luna_orchestrator.py
```

When the log prints `Listening continuously. Say "wake up Luna" to begin.`, open `luna_hud.html` in a browser.

A typed check, with no microphone, is `python luna_voice_test.py`. That script uses the CustomVoice model above, not the streaming Base checkpoint. Type `quit` to exit. Its header comments list the Ollama check it expects.

## Voice commands

Wake, sleep, and mode phrases match as substrings of the transcript.

| Intent | Phrases | What the code does |
| --- | --- | --- |
| Wake | `wake up luna`, `wake luna up`, `hey luna wake up`, `luna wake up` | Sets awake and speaks `Yes?`. If she is already awake, she speaks `Already listening, Sir.` |
| Sleep | `mute`, `go to sleep luna`, `goodnight luna`, `luna go to sleep`, `sleep luna`, `shutdown luna`, `shut down luna`, `luna shutdown`, `power down luna` | Returns to sleep and stops playback. The HUD receives `Going to sleep.` |
| Coding mode | `switch to coding mode`, `coding mode`, `switch to code mode` | Next brain turn uses `ornith:9b`. The HUD receives `Switched to coding mode.` |
| Chat mode | `switch to chat mode`, `chat mode`, `switch to conversation mode` | Next brain turn uses `qwen3.5:4b`. |
| Manual | F9 | Toggles wake. Muting also stops current speech. Skipped if `keyboard` is not installed. |

Windows-only commands run before Ollama, and only for this allow-list: Notepad, Calculator, Google Chrome, Microsoft Edge, File Explorer, Command Prompt, PowerShell, Windows Terminal, Paint, WordPad.

| Phrase shape | Effect |
| --- | --- |
| `open` / `launch` / `start` / `run` + app | Starts that executable |
| `close` / `quit` / `exit` + app | `taskkill` of that process image |
| `type` / `write` + text | Types into the focused window (up to 2000 characters) |
| `press` / `hit` + key | Sends a key, including `ctrl`, `shift`, `alt`, and `win` combinations |
| `then` or `and` before another verb | Runs the chain. An unrecognized clause stops the chain |

A leading `luna` or `hey luna` is stripped. Anything outside the allow-list is left for Ollama. On a non-Windows system this block is skipped.

`INTERRUPT_STOP_PHRASES` (`stop`, `luna stop`, `stop talking`, `quiet`, `shush`) is defined and never read. Talking over playback is discarded: `mic_gated` drops frames until speech ends and for `SPEAK_COOLDOWN_MS` (500 ms) after that.

## Browser HUD

`luna_hud.html` is a single file with no build step. It opens in a reduced layout. Click the L.U.N.A mark to show the side panels.

The orchestrator broadcasts `{state, text, mode}` for `sleeping`, `listening`, `thinking`, and `speaking`. The page also has its own `IDLE` and `ERROR` states.

CPU, GPU, and VRAM figures on the page are animated placeholders. RAM uses `performance.memory` when the browser provides it, and a placeholder otherwise. The orchestrator does not send telemetry.

The LISTEN button uses the browser speech API, calls Ollama `qwen3.5:4b` from the page, then sends `{type: "speak_request", text}` to the orchestrator for Qwen3-TTS. That path is separate from the orchestrator's microphone loop. THINK and SPEAK on the page are the same kind of manual triggers.

If the WebSocket never connects, the page cycles display states on a timer. After a link is established, that cycle stops.

## Configuration

The orchestrator reads the process environment. It does not load a `.env` file. Names only:

| Variable | Role |
| --- | --- |
| `LUNA_OBSIDIAN_API_KEY` | Optional. Key for Obsidian's Local REST API. Empty or unset: vault tools stay off, and each chat turn logs a warning. |
| `HF_HOME` | Optional override. If unset, the process sets `E:\luna\model_cache\huggingface`. |
| `TORCH_HOME` | Optional override. If unset, the process sets `E:\luna\model_cache\torch`. |

See `.env.example`. Do not commit a real key.

Paths and switches are constants, not environment variables. The ones you change for a different machine:

| Constant | File | Current value |
| --- | --- | --- |
| `LUNA_DIR` | `start_luna.bat` | `E:\luna` |
| `E_DRIVE_CACHE` | `luna_orchestrator.py` | `E:\luna\model_cache` (created on import) |
| `TTS_MODEL_ID` | `luna_orchestrator.py` | The later assignment wins: `E:\TTS\models\Qwen3-TTS-12Hz-0.6B-Base` |
| `TTS_REF_AUDIO` | `luna_orchestrator.py` | `E:\TTS\luna_reference_test.wav` |
| `TTS_REF_TEXT` | `luna_orchestrator.py` | Transcript that must match the wav |
| `MIC_DEVICE_INDEX` | `luna_orchestrator.py` | `None` (PortAudio default) |
| `MANUAL_MUTE_HOTKEY` | `luna_orchestrator.py` | `f9` |
| `WS_HOST`, `WS_PORT` | `luna_orchestrator.py` | `localhost`, `8765` |
| `CHAT_MODEL`, `CODE_MODEL` | `luna_orchestrator.py` | `qwen3.5:4b`, `ornith:9b` |

An earlier `TTS_MODEL_ID` points at `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`. The assignment in the streaming section replaces it. The voice-test script still uses the CustomVoice id.

Obsidian: with `LUNA_OBSIDIAN_API_KEY` set, the orchestrator imports `luna_obsidian_mcp.ObsidianMCP`. That module is not in this repository. If the import or the connection fails, vault tools stay off and chat continues. Chat history is trimmed to 20 messages. A chat turn runs at most five tool-using passes, then speaks a fixed fallback sentence.

## Project structure

| Path | Role |
| --- | --- |
| `luna_orchestrator.py` | Main pipeline. This is the file to run and to edit. |
| `luna_orchestrator_backup.py` | Older copy of the orchestrator. Not a second entry point. |
| `luna_hud.html` | Browser HUD. |
| `start_luna.bat` | Starts Ollama, then the orchestrator in `.\venv`. |
| `luna_voice_test.py` | Typed text to Ollama to CustomVoice TTS. No microphone. |
| `list_audio_devices.py` | Prints PortAudio host APIs and input devices. |
| `mic_test.py` | Ten-second microphone level meter. |
| `speaker_test.py` | Lists output devices and plays a test tone. |
| `requirements.txt` | Pip dependencies. Torch is commented as a separate install. |

There is no test suite, linter config, or CI workflow.

## Roadmap

Items below are already visible in the source.

- Further computer-use work is described as later phases behind the same PC-control functions. Phase 1 is the allow-list above. There is no arbitrary shell execution.
- `speak()` notes that keyword barge-in would require a mic path that does not hear the speakers. `INTERRUPT_STOP_PHRASES` is unused, and `mic_gated` stays set through playback and the 500 ms cooldown.
- `TTS_ENABLE_STREAMING_OPTIMIZATIONS` is `False`.
- `flash-attn` is optional and is not listed in `requirements.txt`.
- Obsidian calls `luna_obsidian_mcp`, which this tree does not contain.
- New product work continues in [Luna-AI-v5](https://github.com/Jithin-J-Nair/Luna-AI-v5).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before a pull request. Open or claim an issue for anything beyond a typo or one-line doc fix. Behavior is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

Vulnerability reports go through GitHub **Report a vulnerability**, not a public issue. See [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Copyright (c) 2026 Jithin J Nair.

## Author

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).
