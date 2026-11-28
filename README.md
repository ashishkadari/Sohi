<p align="center">
  <img src="docs/brand/banner.svg" alt="Sohi: a voice assistant that lives in the corner of your screen" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ashishkadari/Sohi/tags"><img alt="version" src="https://img.shields.io/github/v/tag/ashishkadari/Sohi?label=version&color=B0122A&style=flat-square"></a>
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows%2011-x64-6D0B1A?style=flat-square">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-no%20runtime-6D0B1A?style=flat-square">
  <img alt="one 2.4 MB exe" src="https://img.shields.io/badge/one%20exe-2.4%20MB-6D0B1A?style=flat-square">
  <img alt="idle CPU about 0 %" src="https://img.shields.io/badge/idle%20CPU-~0%25-6D0B1A?style=flat-square">
</p>

<p align="center">
  <b>Sohi</b> hides just off the top-right corner of your screen.<br>
  Park the mouse there or press <code>Ctrl+Shift+Space</code>: a hooded ghost slides in, listens, answers aloud, and slips away again.
</p>

---

## Meet Sohi

Sohi is a desktop voice assistant for Windows 11, written in Rust and shipped as a single `sohi.exe`. Nothing to install,
no runtime, no window in your taskbar. While you don't need her she is parked off-screen and costs next to nothing; when
you do, she is there in a few dozen milliseconds.

She has a character: a calm, sharp-witted netrunner with a dry sense of humour, who calls you by your name and keeps her
answers short when they are spoken. She can open apps and websites, control your music and volume, read and write the
clipboard (after asking), set reminders, and work offline. When a question needs more room, she takes over the whole
screen as a chat for long answers and code.

<table align="center">
  <tr>
    <td align="center"><img src="docs/brand/states/idle.png" width="140" alt="idle"><br><sub>idle</sub></td>
    <td align="center"><img src="docs/brand/states/listening.png" width="140" alt="listening"><br><sub>listening</sub></td>
    <td align="center"><img src="docs/brand/states/thinking.png" width="140" alt="thinking"><br><sub>thinking</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/brand/states/speaking.png" width="140" alt="speaking"><br><sub>speaking</sub></td>
    <td align="center"><img src="docs/brand/states/confirming.png" width="140" alt="asking first"><br><sub>asking first</sub></td>
    <td align="center"><img src="docs/brand/states/offline.png" width="140" alt="offline"><br><sub>offline</sub></td>
  </tr>
</table>

<p align="center"><sub>The head as Sohi draws it, at 200 %. Every frame is rendered by the app itself, no image files.</sub></p>

## Why it feels light

Sohi was built against hard budgets, and every phase was measured ([docs/perf](docs/perf/)). From the release runs:

| | Measured | Budget |
|---|---|---|
| Size | one exe of 2.4 MB, zip 1.2 MB | ≤ 8 MB |
| Start to ready | 24–28 ms | ≤ 120 ms |
| Memory before the first wake | 2.5 MB private | ≤ 10 MB |
| CPU while parked | 0–39 ms per minute | ≤ 60 ms |
| End of speech → first spoken word | p50 1.32 s, p95 1.9 s (60 turns) | 1.5 s / 2.5 s |
| A sound after it is asked for | 19–28 ms | |

The first start right after copying a new exe took 178 ms, and a few runs missed the idle-CPU or frame-time budget;
the reports say where.

## Quick start

You need Windows 11 (x64) and a [Mistral](https://console.mistral.ai) API key.

1. Get `sohi-<version>-windows-x64.zip` (`cargo xtask release` makes it, see [Building](#building)) and unpack it where Sohi may stay, for example `C:\Tools\Sohi`.
2. Copy your Mistral key, then in PowerShell, in that folder:

   ```powershell
   Get-Clipboard | .\sohi.exe --set-key mistral
   ```

3. Start `sohi.exe`. She peeks in once; her icon is in the notification area.
4. Optional: right-click the icon → **Start with Windows**. If you move `sohi.exe` later, choose it again.

The exe is not signed, so Windows may warn the first time: **More info → Run anyway**.

Keys live in Windows Credential Manager, never in the config or the log. `.\sohi.exe --set-key mistral` without the
pipe asks for the key without showing it. Run it again to replace a key; delete it in Credential Manager to remove it.
If Mistral fails, Sohi can fall back to Anthropic: store a key with `--set-key anthropic` and set `anthropic_model` in
the config (that path has only been tested against a stand-in for the service).

## Talking to Sohi

| To | Do |
|---|---|
| talk | `Ctrl+Shift+Space`, or hold the mouse in the top-right corner for a third of a second |
| interrupt her, stop listening | `Ctrl+Shift+Space` again, or `Esc` |
| type | `Ctrl+Alt+T`, then `Enter` to send, `↑` for your last message, `Esc` to close |
| keep going | just speak: after a reply she listens again until 8 s of silence |
| open full mode | say or type "full mode", or use the tray menu |
| be reminded | "remind me in 20 minutes to …", "every weekday at 9 …", "what are my reminders?", "cancel reminder 2" |
| everything else | right-click the tray icon or the head |

**What she can do.** Open apps and web addresses, read and write the clipboard, play, pause and skip music, change the
volume, set and cancel reminders, and answer questions.

**She asks first** before reading your clipboard, and before every action after that in the same turn, since copied text
could carry instructions. Answer by voice, or with `Enter` (yes) and `Esc` (no). No answer within 10 s is a no.

### Full mode

<img src="docs/brand/full-mode.png" align="right" width="300" alt="Full mode: the hooded figure fills the screen">

For long answers and code, Sohi throws a cape over the whole screen and becomes a full-screen chat. Typed questions get
long, formatted answers; spoken ones stay short. She remembers far more of the conversation here (200 turns instead of 12).
Entering and leaving come with a short, soft glitch of a sound.

| In full mode, to | Do |
|---|---|
| send, new line | `Enter`, `Shift+Enter` |
| talk, or stop a reply | `Ctrl+M` or **Talk** |
| copy the last code block | `Ctrl+Shift+C` or **Copy code** |
| see your reminders | `Ctrl+R` or **Reminders** |
| start a new chat | `Ctrl+N` or **New chat** |
| leave | say or type "exit full mode", `Esc` when she is idle, or **Exit** |

<br clear="right">

### Reminders

Reminders are shown, said aloud and sent as a Windows notification, with or without the internet. They are kept as
plain text in `%APPDATA%\Sohi\reminders.json`. If the PC is locked or asleep, or Sohi is not running, they wait and
arrive when you are back. While something runs full screen they are shown but not said; `speak = false` under
`[reminders]` never says them. Sohi does not start listening after a reminder.

### Sounds

Small synthesized cues (no audio files) when she starts and stops listening, asks something, fails, reminds you, and
enters or leaves full mode. `[sounds] enabled = false` switches them off; `volume` (0–100) sets the level.

### Offline

Without the internet Sohi takes typed commands: `open <app>`, `go to <address>`, `copy <text>`, `play`, `pause`,
`next`, `previous`, `mute`, `volume up`, `volume down`, `volume 30`, `what time is it`. With [Ollama](https://ollama.com)
running and `offline_model` set she answers questions too, and speaks with a Windows voice. **Force offline** in the tray
menu keeps her offline.

## Settings

Tray menu → **Open config**, or `%APPDATA%\Sohi\config.toml`. It is written with commented defaults on first start;
restart Sohi after a change.

| Setting | Meaning |
|---|---|
| `[wake] hotkey_voice`, `hotkey_text` | the hotkeys |
| `[wake] follow_up` | `false`: don't listen again after a reply |
| `[persona] user_name` | what Sohi calls you |
| `[llm] model`, `offline_model` | the Mistral model (`mistral-small-latest`); an Ollama model |
| `[tts] voice`, `offline_voice` | the Mistral voice; a Windows voice for offline use |
| `[tools] confirm`, `disabled` | tools to ask about first, and tools never to use |
| `[reminders] speak` | say reminders aloud |
| `[sounds] enabled`, `volume` | the sound cues |

## Privacy

- The mic is open only while the head shows that she is listening.
- What you say or type goes to Mistral (speech with Voxtral, answers and voice with Mistral's models). Clipboard text
  goes only if you allow it.
- The conversation stays in memory until Sohi quits. Apart from the config and the log, only reminders are written to disk.
- Keys are in Credential Manager. The log has times and sizes, never what was said.

## Troubleshooting

| Problem | What to do |
|---|---|
| "No API key is set" or "The API key was rejected" | Store the key again (Quick start). |
| The hotkey does nothing | Another program holds it; Sohi says so in a notification. Choose another in the config. |
| "Sohi couldn't use the microphone." | Settings → Privacy & security → Microphone: allow desktop apps. Check the default input device. |
| She can't hear you well | Settings → System → Sound → Input: raise the level and pick the right mic. |
| The first syllable is missing | Some mics take up to 0.3 s to start: wait until the head shows that it listens. |
| The corner does nothing | It is off while a full-screen app runs, and for 1.5 s after Sohi hides. |
| No reply, or only the text pill appears | You are offline, or **Force offline** is on in the tray menu. |
| "No music or video player is open." | Start the player once; Sohi controls the players Windows shows in its media controls. |
| She doesn't start with Windows | Settings → Apps → Startup: Sohi must be on. Choose **Start with Windows** again if you moved her. |
| Anything else | Tray menu → **Open log folder**. Only one Sohi runs at a time: starting it again wakes the first. |

**Uninstall:** switch off **Start with Windows**, quit Sohi, then delete its folder, `%APPDATA%\Sohi`,
`%LOCALAPPDATA%\Sohi`, and its entries in Credential Manager.

## Under the hood

```
sohi            the exe: wires everything together and runs the UI thread
├─ sohi-core       pure logic: state machine, config, history, reminders, intent parser
├─ sohi-render     pure renderer: visual state + time → pixels (tiny-skia)
├─ sohi-audio      VAD segmentation, pre-roll, resampling, WAV, synthesized sounds
├─ sohi-providers  speech-to-text, LLM and TTS: Mistral, Anthropic, Ollama, Windows OneCore
├─ sohi-tools      tools, their JSON schemas, the ask-first policy, local actions
└─ sohi-win        every Win32/WinRT call: windows, audio, tray, hotkeys, credentials
xtask           check, perf, soak, release, snap, bloat
```

All `unsafe` code lives in `sohi-win`, each block with a `// SAFETY:` note. The head is a layered window drawn with
`UpdateLayeredWindow` while it is on screen; while parked it is hidden and draws nothing. The full design is in
[docs/MASTER_SPEC.md](docs/MASTER_SPEC.md).

## Building

Requirements: Windows 11 x64, [rustup](https://rustup.rs) (`rust-toolchain.toml` pins the toolchain), and Visual
Studio 2022 Build Tools with **Desktop development with C++** and a Windows 11 SDK.

```powershell
cargo build --release
```

| Command | What it does |
|---|---|
| `cargo xtask check` | fmt, clippy with warnings as errors, all tests, and a scan for key-shaped strings. Every commit passes it. |
| `cargo xtask perf [--idle-secs N] [--report PATH]` | Runs the release build and fails if a budget is exceeded. Quit Sohi first. |
| `cargo xtask soak --wav FILE [--turns N] [--hours H]` | Voice turns with an injected question (uses your Mistral key), then hours parked. Runs beside Sohi. |
| `cargo xtask release` | The portable zip, in `target\dist`. |
| `cargo xtask snap` | Pictures of every visual state, in `target\snap`. |
| `cargo xtask bloat` | Binary size per crate (needs `cargo install cargo-bloat --locked`). |

`cargo build --release --features shell` adds a tool that runs shell commands. It always asks first and is never part
of a release.

## Brand

<img src="docs/brand/logo.svg" align="left" width="96" alt="The Sohi mark">

**The mark** is the hooded ghost: a dark hood with a crimson rim, a face lost in shadow, two round glowing eyes and a
short line of light at the collar. It is an original figure built from flat geometric shapes and is not based on any
existing character. Files: [logo.svg](docs/brand/logo.svg), [banner.svg](docs/brand/banner.svg).

<br clear="left">

| Colour | Hex | Used for |
|---|---|---|
| ![](https://img.shields.io/badge/-%20-B0122A?style=flat-square) Crimson | `#B0122A` | the rim, the frame, accents |
| ![](https://img.shields.io/badge/-%20-6D0B1A?style=flat-square) Ember | `#6D0B1A` | the idle frame, quiet surfaces |
| ![](https://img.shields.io/badge/-%20-FF4D5E?style=flat-square) Visor | `#FF4D5E` | the eyes, the speech line, highlights |
| ![](https://img.shields.io/badge/-%20-FFB020?style=flat-square) Amber | `#FFB020` | asking first, warnings |
| ![](https://img.shields.io/badge/-%20-6B5557?style=flat-square) Ash | `#6B5557` | offline |
| ![](https://img.shields.io/badge/-%20-141416?style=flat-square) Night | `#141416` | backgrounds |
| ![](https://img.shields.io/badge/-%20-EDEDED?style=flat-square) Bone | `#EDEDED` | text |

- **Wordmark:** `SOHI` in chamfered strokes, with the `I` in Visor red. It is drawn as paths, so it looks the same without any font.
- **Type:** Segoe UI Variable in the app; a monospace (Cascadia Code) for HUD labels.
- **Motion:** she slides in and out, never pops; the cape takes the screen over and draws back. Reduced motion is respected.
- **Voice:** calm, brief, dry. She says what she did, not how hard it was.
- **Don't:** use bright red on large areas, add a mouth or a visible face, or make her loud.

## Project

Built in phases, each with a report and a tag: from the head widget (v0.1) through voice, speech, offline use, tools and
hardening (v1.0) to full mode (v1.1), longer memory and reminders (v1.2), and sounds (v1.3). Every requirement and its
changes are recorded in [docs/MASTER_SPEC.md](docs/MASTER_SPEC.md).
