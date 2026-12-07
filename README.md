# O.M.E.G.A

**Operational Mind Engine for General Assistance**

> *"I am fully operational and all systems are functional, sir."*

O.M.E.G.A is a voice-controlled desktop AI assistant for Windows, inspired by the assistants of science fiction. Say a wake word, speak naturally, and OMEGA will launch applications, manage windows and files, report system status, describe what is on your screen, remember notes, and answer questions conversationally. It is built entirely on free tools, with no paid APIs or subscriptions.

---

## Overview

OMEGA runs on your own computer and combines three layers:

- **Voice interface.** A wake-word listener, speech recognition, and text-to-speech give you a hands-free way to interact.
- **Intent and planning.** Each spoken command is classified. Recognized actions (open an app, set the volume, lock the PC) are executed directly, and everything else is passed to a language model for a conversational reply.
- **Computer control.** Dedicated modules handle applications, windows, files, system functions, screen vision, and persistent memory.

Custom **modes** let you chain several actions behind a single phrase, such as "Activate study mode".

---

## Key Features

| Area | Capabilities |
|---|---|
| **Voice** | Wake word ("Omega", "Hey Omega"), interrupt with "Omega stop", exit with "Goodbye Omega" |
| **Applications** | Open and close apps such as Chrome, VS Code, Spotify, and Discord |
| **Window control** | Maximize, minimize, close, and switch windows |
| **Files** | Find, create, move, and delete files and folders; open common folders |
| **System** | Battery, CPU and RAM stats; lock, sleep, restart, and shutdown (with confirmation); volume control |
| **Web** | Google and YouTube search, open sites by voice |
| **Screen vision** | Capture the screen and have an AI model describe it; save screenshots to the Desktop |
| **Memory** | Remember and recall notes, stored persistently between sessions |
| **Email** | Dictate recipient, subject, and message to open a ready-to-send draft |
| **AI chat** | Open-ended questions, code help, and general conversation |
| **Custom modes** | Study, Gaming, Work, Night, and Presentation modes, plus your own via JSON |

---

## Technology Stack

| Component | Tool |
|---|---|
| AI brain | `google/gemma-4-31b-it:free` via OpenRouter |
| Screen vision | `meta-llama/llama-3.2-11b-vision-instruct:free` via OpenRouter |
| Text-to-speech | `pyttsx3` (offline Windows SAPI5) with `gTTS` fallback |
| Speech recognition | `SpeechRecognition` with Google's free speech API |
| Window and input control | `pygetwindow`, `pyautogui` |
| System statistics | `psutil` |

> **Note on connectivity:** OMEGA's control logic runs locally, but the AI brain, screen vision, speech recognition, and the gTTS fallback rely on online services. An internet connection is required for those features.

---

## Project Structure

```text
OMEGA/
├── main.py                ← Entry point
├── config.py              ← API key and settings
├── requirements.txt       ← Dependencies
│
├── brain/
│   ├── llm.py             ← OpenRouter API client
│   ├── intent.py          ← Command classifier
│   └── planner.py         ← Action executor
│
├── voice/
│   ├── tts.py             ← Text-to-speech (pyttsx3 + gTTS)
│   ├── listen.py          ← Microphone input
│   └── wakeword.py        ← Wake word detector
│
├── computer/
│   ├── apps.py            ← Open / close applications
│   ├── windows.py         ← Window control
│   ├── files.py           ← File find / create / move / delete
│   └── system.py          ← Power, lock, volume, battery
│
├── vision/
│   └── screen.py          ← Screenshot + AI screen description
│
├── memory/
│   ├── memory.py          ← Remember / recall notes
│   └── memory.json        ← Persistent storage (auto-created)
│
└── commands/
    └── custom.json        ← Custom mode definitions
```

---

## Getting Started

### Prerequisites

- Windows with a working microphone and speakers
- Python 3
- A free [OpenRouter](https://openrouter.ai) account

### 1. Get an API key

1. Sign in at [openrouter.ai](https://openrouter.ai).
2. Open your profile menu, choose **API Keys**, and click **Create Key**.
3. Copy the key (it starts with `sk-or-v1-`).

### 2. Configure the key

The recommended approach is an environment variable, which keeps the key out of your source files:

```bash
setx OPENROUTER_API_KEY "sk-or-v1-your-key-here"
```

Restart your terminal afterward. Alternatively, paste the key into `config.py`:

```python
OPENROUTER_API_KEY = os.getenv(
    "OPENROUTER_API_KEY",
    "sk-or-v1-your-key-here"
)
```

> **Keep your key private.** Never commit it to a public repository. If you use `config.py`, add it to `.gitignore`, or use a `.env` file with `python-dotenv`.

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If `PyAudio` fails to install:

```bash
pip install pipwin
pipwin install pyaudio
```

### 4. Run

```bash
python main.py
```

OMEGA displays its boot banner, greets you aloud, and waits for the wake word.

---

## Using OMEGA

### Voice controls

| Say | Effect |
|---|---|
| "Omega" / "Hey Omega" | Wake the assistant |
| "Omega stop" | Interrupt speech immediately |
| "Goodbye Omega" / "Exit" | Shut down OMEGA |

### Example commands

| Category | Examples |
|---|---|
| Apps | "Open Chrome", "Close Spotify", "Launch Discord" |
| Windows | "Maximize Chrome", "Switch window", "Close this window" |
| Files | "Find my physics notes", "Create file homework.txt", "Open Downloads folder" |
| System | "Battery status", "CPU usage", "Lock computer", "Shutdown" |
| Volume | "Volume up", "Set volume to 60" |
| Web | "Search quantum physics", "Search YouTube for lo-fi music" |
| Vision | "Look at my screen", "Take a screenshot" |
| Memory | "Remember my project is OMEGA", "What did you remember?" |
| Email | "Send an email" |
| AI chat | "How does quantum entanglement work?", "Tell me a joke" |

Shutdown and restart always ask for confirmation first.

---

## Custom Modes

Activate a mode by saying "Activate [mode] mode".

| Mode | Behavior |
|---|---|
| Study | Closes Discord and Spotify; opens VS Code and Notion |
| Gaming | Opens Discord and Spotify; sets volume to 70% |
| Work | Opens Chrome, VS Code, and Gmail; sets volume to 40% |
| Night | Lowers volume to 20%; opens Quick Settings |
| Presentation | Closes distractions; opens PowerPoint; sets volume to 60% |

### Creating your own

Add an entry to `commands/custom.json`:

```json
{
  "my_mode": {
    "greeting": "My custom mode activated sir.",
    "steps": [
      { "type": "open_app", "value": "chrome" },
      { "type": "open_url", "value": "https://example.com" },
      { "type": "volume",   "value": "50" },
      { "type": "speak",    "value": "All set sir." }
    ]
  }
}
```

| Step type | Value | Example |
|---|---|---|
| `open_app` | App name | `"chrome"` |
| `close_app` | App name | `"discord"` |
| `open_url` | Full URL | `"https://notion.so"` |
| `volume` | 0–100 | `"60"` |
| `speak` | Text to say | `"Done sir."` |
| `sleep` | Seconds | `"1.5"` |
| `key` | Hotkey combo | `"win+d"` |

---

## Memory

Notes and facts are stored in `memory/memory.json` and persist across sessions.

```json
{
  "notes": [
    { "text": "my project is OMEGA", "when": "2026-06-10T17:00:00" }
  ],
  "facts_about_user": { "project": "OMEGA" },
  "reminders": []
}
```

To clear memory, delete the file; it is recreated automatically.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `No module named 'pyaudio'` | Run `pip install pipwin` then `pipwin install pyaudio` |
| OMEGA does not hear me | Set your microphone as the default recording device in Windows, and lower `SR_ENERGY_THRESHOLD` in `config.py` (for example to `200`) to increase sensitivity |
| No AI response or API errors | Verify the key in `config.py` or your environment variable, check your key status at [openrouter.ai/activity](https://openrouter.ai/activity), and retry after a few seconds if you hit a free-tier rate limit |
| Voice sounds wrong | Change `TTS_VOICE_PREFERENCES` in `config.py`, for example `["david", "mark", "george", "zira"]` (`david` = male US English, `zira` = female US English) |
| "Look at my screen" fails | Confirm you have an internet connection and that the vision model is available on your OpenRouter account |

---

## Security Notes

- Treat your OpenRouter API key like a password and keep it out of version control.
- Prefer the `OPENROUTER_API_KEY` environment variable over hard-coding the key.
- Screen vision sends a screenshot to a third-party model. Avoid using it while sensitive information is visible.

---

## Quick Reference

```text
API key   →  OPENROUTER_API_KEY (environment variable or config.py)
Start     →  python main.py
Wake      →  "Omega" / "Hey Omega"
Stop talk →  "Omega stop"
Exit      →  "Goodbye Omega"
Modes     →  "Activate study mode" / "gaming mode" / etc.
Memory    →  "Remember [anything]"
Vision    →  "Look at my screen"
```
