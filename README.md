# CW DECODER for macOS (Apple Silicon) and Windows (x64)

▶️ **Video:** [CW DECODER on YouTube](https://youtu.be/le_3JzxnZ1A)

**CW DECODER** is a desktop app for Mac computers with Apple Silicon (M1–M4) and for 64-bit Windows 10/11 PCs that decodes Morse code (CW) in real time from your radio's USB audio interface. It combines two open-source projects by e04:

- **[DeepCW](https://github.com/e04/web-deep-cw-decoder)** – a neural-network CW decoder
- **[HamNoise](https://github.com/e04/HamNoise)** – a neural-network noise reduction filter for amateur radio audio

The original web apps are packaged in an Electron shell, so everything runs **locally and offline**: no browser and no server. The network is used only to check for updates and to update the Super Check Partial file.

Built by IU6CWS (Damian), JN72ib.

![CW DECODER main window](docs/screenshot.png)

*Main window (1.5.0) decoding the simulated II9P contest with the **Contest** model and a 50 Hz passband: waterfall, live decoded line, decoded text with callsigns highlighted, and the Settings panel with the new **Decoder model** option.*

## Download

Get the latest version from [Releases](https://github.com/iu6cws/CW-DECODER-mac-arm64-windows/releases/latest):

- **macOS Apple Silicon:** `CW-DECODER-1.9.0-mac-arm64.zip`. Unzip and drag `CW DECODER.app` into Applications. See [mac-README.txt](mac-README.txt) / [mac-LEGGIMI.txt](mac-LEGGIMI.txt).
- **Windows 10/11 (64-bit):** `CW-DECODER-1.9.0-win-x64.zip`. Portable: extract the `CW DECODER-win32-x64` folder and run `CW DECODER.exe`. See [win-README.txt](win-README.txt) / [win-LEGGIMI.txt](win-LEGGIMI.txt).

From 1.7.0 on the app tells you at start-up when a newer release is available.

---

## What's new in 1.9.0

- **CAT control of the radio** (*Settings › Radio*): frequency, mode and **S-meter** in the top bar, and **zero-beat** that moves the radio directly.
  - Serial port: **Yaesu** (FTDX101, FTDX10, FT-991A, FT-710…), **Kenwood / Elecraft**, **Icom CI-V** (IC-7300, IC-7610…).
  - Network: **Hamlib rigctld**.
  - On opening the port DTR is lowered at once, so the radio never goes into transmit. RTS stays low unless you choose *RTS line: High* (Yaesu radios with the *CAT RTS* menu on do not answer without it).
  - A port can also be typed by hand (*Other port…*).
  - The CAT port cannot be the same as the keyer port. With CAT off, frequency and zero-beat still come from MacLoggerDX or your logger, as before.
- **New top bar** made of modules: Start/Stop, Normal/Pile-up, frequency with band, mode and CAT tag, S-meter, HamNoise, status, UTC clock, command palette and Settings. It folds up on narrow windows.
- **Signal strip** under the waterfall: tone with AFC lock 🔒, WPM, S/N with a bar, zero-beat, replay/re-decode, copy, clear.
- **Settings in tabs**: Audio, Decoder, Radio, Keyer, Station, Appearance.
- **Waterfall**: Hz scale, passband grips you can drag to widen or narrow the filter, quick controls on the waterfall (bandwidth, window, colours, sharp/classic), **5 colour schemes** (classic, amber, green, viridis, grey), and in Pile-up the **callsign written on each station's trace**.
- **Decoded text**: callsigns shown as chips; uncertain characters dimmed or coloured (yellow/red).
- **QSO area** in fldigi style: messages, typing line and TX on top, the QSO log below.
- **Themes**: Night, Green phosphor, Amber phosphor, Day (light).
- **First-run guide**: language and theme, your station, radio, audio, shortcuts.
- **Command palette ⌘K / Ctrl+K** and shortcuts: ⌘E start/stop, ⌘J zero-beat, ⌘1 / ⌘2 Normal / Pile-up, ⌘, Settings.
- **Session log**: the decoded text is saved with UTC time and frequency in one file a day (`sessioni/YYYY-MM-DD.txt` in the app data folder). You can browse it from the app or turn it off in the *Decoder* tab.

## What's new in 1.8.0

- **Cleaner decoded text.** Words that run together are split and broken callsigns are joined, using CW words, the Super Check Partial database, your own callsign and the callsigns already heard on their own:
  - `F5OKBF5OKB` → `F5OKB F5OKB`
  - `CMTCQDE` → `CMT CQ DE`
  - `IU0OYTK` → `IU0OYT K`
  - `IU0 OYT` → `IU0OYT`
  - `UFBHEREIN` → `UFB HERE IN`
  - `5NN T41` → `5NN 041`

  The rules are conservative: normal words, names and towns (ANTENNA, WINDOM, ANTON, DRANGEDAL…) stay whole. You can turn it off in *Settings › Station and contest*.
- **New line with UTC time when another station starts sending.** Stations are told apart by CW tone, speed and dah/dit weight. A new line also starts after a long pause or a frequency change. Hover over the time to see why. On weak signals a new line starts only after a pause. *Copy text* keeps the lines and the times.
- **Sharp waterfall** (*Settings › Appearance › Waterfall style*). Dits and dahs are drawn as thin, straight lines at the exact tone frequency, with the same brightness as the classic waterfall. The background stays clean with or without HamNoise. Stations 60 Hz apart stay separate. *Classic* is still available.
- **3 s window** in Normal mode: the waterfall moves twice as fast as with 6 s.
- **Realistic S/N.** It is measured on the radio audio before HamNoise, as tone power against the noise 80–300 Hz away, in both Normal and Pile-up mode. With *Monitor + decoder* it used to show 50–90 dB.
- **Pile-up: a station decoded twice** (e.g. at 775 and 1775 Hz, because of a harmonic or distortion in the audio chain) is now recognised and hidden.

## What's new in 1.7.0

- **Uncertain characters dimmed**, so you can see at a glance which letters the decoder is unsure about.
- **WPM and S/N** of the station you are tuned to; in Pile-up, next to every station.
- **Replay / re-decode the last 30 s** through the decoder's filter, with the current model, the other model or a 50 Hz filter.
- **Contest and DX:**
  - callsign, RST and serial number filled in automatically from the decoded text;
  - **Super Check Partial**: callsigns not in the database are underlined, with suggestions; the file can be updated from the app;
  - dupe check per band;
  - country, CQ zone, beam heading and distance from your locator;
  - rotator control via Hamlib rotctld (short path / long path).
- **Radio and keyer:** zero-beat (double-click the waterfall: the radio moves to that station), ESM, automatic CQ, keyer speed that follows the station you hear.
- **Pile-up text history**: a box for each station, at its frequency, with its last words; callsigns are clickable.
- **Update notice** at start-up when a newer release is on GitHub.

## What's new in 1.6.1 (Windows)

- **Windows build named CW DECODER**, like the Mac one. Settings from earlier Windows "DeepCW" builds are kept.
- **Logging program integration over UDP** (*Settings › Logging program*), the Windows counterpart of the MacLoggerDX link:
  - presets for **Log4OM 2**, **HRD Logbook**, **N1MM Logger+** and **Other (UDP)**, with IP address and ports editable (also across the LAN);
  - **Log QSO** (or Ctrl+L) sends the contact as an **ADIF** record over UDP (or as a WSJT-X "Logged ADIF" message): UTC date/time, frequency, band, CW, RST sent/received, note and your callsign;
  - **radio frequency** in the top bar from N1MM-style `RadioInfo` packets (port 12060) sent by N1MM Logger+, DXLab Commander, Logger32 and others;
  - **Log4OM Remote control** (port 2241): frequency, the typed callsign goes straight into Log4OM's entry window, and the app shows whether the station is already in your log (on this band, in CW);
  - a **Test connection** button.
- **Clear audio-input errors:** if Windows blocks the microphone or another program holds the USB audio interface, the reason is shown next to Start/Stop instead of nothing happening. Errors are also written to `%APPDATA%\DeepCW\cw-decoder.log`.

Logger setup (defaults):

| Program | Where | Setting |
|---|---|---|
| Log4OM 2 | Settings › Program Configuration › Software integration › Connections | UDP inbound `ADIF_MESSAGE` on port 2234; Remote control on port 2241 |
| HRD Logbook | Tools › Configure › QSO Forwarding | UDP Receive on port 2333, pick the target log |
| N1MM Logger+ | Config › Configure Ports › Broadcast Data | Radio → 127.0.0.1:12060; QSOs as ADIF on port 2333 |

If decoding does not start on Windows, check *Settings › Privacy & security › Microphone* ("Let desktop apps access your microphone") and, in the Sound control panel, untick "Allow applications to take exclusive control" on the radio's USB audio interface.

![CW DECODER on Windows: decoding and the Logging program panel](docs/screenshot-windows-logger.png)

*Decoding the II9P contest recording, with the Logging program panel (Log4OM preset) in Settings.*

## What's new in 1.5.0

- **Retrained decoder model for contests.** *Settings › Decoder model* switches between:
  - **Original DeepCW**, the model by e04 (default);
  - **Contest (retrained IU6CWS)**, the same network fine-tuned on simulated CW: contests and pile-ups, polar flutter, deep QSB, chirp, drift, QRN, nearby stations, 16–45 WPM, plus plain QSO text so ordinary CW is not forgotten.
- **50 Hz and 75 Hz passbands** added to *Bandwidth* (default still 150 Hz). In a simulated pile-up a 50 Hz passband copied 79 of 117 transmissions exactly, against 68 at 150 Hz, and coped with AFC errors up to about 15 Hz.
- **Training and test tools** in the source archive (`training/`): a corrected contest simulator that writes audio plus an exact transcript, a benchmark that runs the app's own decoding steps, and the fine-tuning script.

Measured on simulated audio never used in training (one II9P scenario and four random contests, 50 Hz passband):

| | Single transmissions copied exactly | Character error rate | Overlapping pile-up calls copied exactly |
|---|---|---|---|
| Original DeepCW | 283 / 334 | 4.6 % | 73 / 174 |
| Contest (retrained) | 293 / 334 | 3.2 % | 75 / 174 |

On clean, strong CW both models copied 195 of 200 test clips exactly, so the retrained model does not lose accuracy there. The biggest gain is on stations with polar flutter. These figures come from simulated audio: try both models on the air and keep the one that copies better for you.

## What's new in 1.4.6

- **CW keyer** from the computer keyboard. It keys the radio by raising the DTR (or RTS) line of a serial port, so on the FTDX101MP it uses the USB **Standard** port and leaves the CAT (Enhanced) port to your logger. It has:
  - a typing line: Enter sends, Esc stops;
  - **F1–F6** messages with `{MYCALL}` `{CALL}` `{RST}` `{NR}` placeholders and prosigns `<SK> <KN> <AR> <BT>`;
  - speed control (5–60 WPM) and a TX line showing what has been sent.
- **MacLoggerDX integration:**
  - the radio frequency, band and mode are shown in the top bar;
  - typing or clicking a callsign opens it in MacLoggerDX automatically;
  - **Log QSO** (or ⌘L) logs the contact with RST sent/received and a note.
- **Pile-up:**
  - the log and keyer bar stays under the waterfall;
  - the waterfall speed is adjustable (window 8/12/16/24 s, default 16 s), so the text stays readable for longer;
  - the decoded letters are easier to read.
- **Decoded text style:** size and colour (9 colours) set separately for Normal and Pile-up, in *Settings › Appearance*.
- **Settings in two columns** (decoder on the left, keyer on the right), identical in Normal and Pile-up.
- **Waterfall** keeps its picture when the window or settings panel is resized.

![CW DECODER with keyer and log bar](docs/screenshot-keyer-log.png)

*Normal mode with the MacLoggerDX frequency in the top bar, the log row (callsign, RST, note, Log QSO) and the keyer (F1–F6, typing line).*

## What's new in 1.2.2

- **Automatic tuning (AFC).** Until a signal is found the decoder reads the whole 400–1200 Hz band, as before. Once it finds a signal it narrows the passband onto it and follows it if it drifts. Click the waterfall to lock onto a different station. Turn it off in *Settings › Decoder › Automatic tuning (AFC)*.
- **Narrower default passband: 150 Hz** (was 800 Hz), applied to existing installs too. A narrow filter keeps adjacent QRM out of the decoder.
- **No lost audio when retuning.** Moving or narrowing the passband used to discard the few seconds of audio waiting to be decoded; now that only happens when you jump to a different station.

Measured on a recorded QSO with QRM at 610 and 870 Hz, fed to the app as its audio input: character error rate went from **27.1 % (v1.2.1) to 4.8 % (v1.2.2)**. In a pile-up recording the two versions decode about the same, since there the errors come from overlapping callers.

## Features

- Real-time CW decoding from any audio input (radio USB sound card, interface, microphone)
- **HamNoise noise reduction** with three modes:
  - **Off** – no noise reduction
  - **Monitor only** – cleans only the audio you listen to (default)
  - **Monitor + decoder** – also feeds the cleaned audio to the waterfall and the decoder
- Separate **monitor output** selection (headphones / speakers)
- **Automatic tuning (AFC)**: finds the CW signal, centres a narrow passband on it and follows it
- **CAT control** (Yaesu, Kenwood/Elecraft, Icom CI-V, Hamlib rigctld): frequency, mode, S-meter, zero-beat
- **CW keyer** on a serial port (DTR/RTS): F1–F6 messages, typing line, speed control
- **MacLoggerDX**: frequency in the top bar, automatic callsign lookup, one-click **Log QSO** with RST and note
- Interactive **waterfall**: click to move the decoding passband, scroll to fine-tune
- **Pileup mode** to decode several signals at the same time, with adjustable waterfall speed
- Choice of decoder model: **Original DeepCW** or **Contest** (retrained on simulated contest CW)
- **Automatic text correction** and a **new line with UTC time** for each station
- **Sharp** or **classic** waterfall
- **Contest and DX tools**: auto-filled exchange, Super Check Partial, dupes, country/beam heading, rotator control
- **Windows: Log4OM, HRD Logbook, N1MM Logger+** and other loggers over UDP
- Choice of inference engine: **WASM** or **WebGPU**
- Modern UI with **4 themes** (Night, Green phosphor, Amber phosphor, Day), tabbed settings, command palette ⌘K and a first-run guide
  - **A- / A+** and **9 colours** for the decoded text (*Settings › Appearance*)
  - **Copy text** to the clipboard, **Clear** to empty the window
  - Callsigns automatically highlighted in amber
  - Collapsible Settings side panel
- **Bilingual interface (Italian / English)** – both the app and the macOS menu bar. On first launch it follows the system language; change it in *Settings › Appearance* or in the *Language* menu.

## Requirements

- Mac with Apple Silicon (arm64), recent macOS, or Windows 10/11 64-bit
- An audio input carrying the receiver audio (e.g. the radio's built-in USB audio codec)

## Installation

1. Unzip the archive and drag **`CW DECODER.app`** into the **Applications** folder.
2. Open the app. It is signed ad hoc, not with an Apple Developer certificate, so on first launch macOS says it cannot verify the developer. Close the warning, go to *System Settings › Privacy & Security*, scroll down and click **Open Anyway**. You only need to do this once.
   If you downloaded an older zip and macOS says the app is "damaged", run this in Terminal:
   ```bash
   xattr -cr "/Applications/CW DECODER.app"
   ```
3. On first launch, **allow microphone access** – it is required to read the USB audio input.

## Usage

1. Press **Start**.
2. Open **Settings** and select your radio's USB audio interface under **Input**.
3. Choose where to hear the audio under **Monitor output**.
4. Set the **noise reduction** mode you prefer.
5. With automatic tuning on (default) the passband locks onto the signal by itself. Click another signal in the waterfall to switch station. With AFC off, click the signal to centre the passband on it.

Decoded text appears in the main window; callsigns are highlighted and clickable.

### CW keyer (Yaesu FTDX101MP example)

1. In the radio menu set **PC KEYING = DTR** and turn **BK-IN** on.
2. In *Settings › CW keyer* pick the radio's USB **Standard** port (the Enhanced port stays with MacLoggerDX for CAT), line **DTR**, then **Connect**.
3. Use **F1–F6** for the stored messages, type in the keyer line and press **Enter** to send, **Esc** to stop at once.
4. Click a callsign in the decoded text to put it in the *Callsign* field used by `{CALL}`.

Timing is generated by the Mac (PARIS standard). It is steady up to about 30–35 WPM.

### CAT control

Open *Settings › Radio* and choose the connection.

- **Serial port (direct)**: pick the protocol, the radio's CAT port and the same speed as in the radio menu.
  - **Icom IC-7300**: protocol Icom, port `cu.SLAB_USBtoUART…` (Silicon Labs), CI-V address **94**. In the radio: *CI-V USB Port* = Unlink from [REMOTE], *CI-V USB Echo Back* = OFF.
  - **Yaesu FTDX101**: protocol Yaesu, USB **Enhanced** port. If the *CAT RTS* menu is on, set *RTS line* to *High*.
- **Hamlib rigctld (network)**: address and TCP port of a running `rigctld` (default 4532), e.g.
  ```bash
  rigctld -m 1044 -r /dev/cu.usbserial-XXXXXXXX0 -s 38400 -t 4532
  ```

Two programs cannot use the same serial port at the same time. If MacLoggerDX already controls the radio, leave CAT off in CW DECODER: frequency and zero-beat still work through MacLoggerDX, only the S-meter is missing.

### MacLoggerDX

1. In MacLoggerDX *Preferences › Station* tick **UDP Broadcast** (port 9932). The frequency then updates immediately; without it, CW DECODER reads it every 3 s via AppleScript.
2. The first time, macOS asks whether CW DECODER may control MacLoggerDX: click **Allow**. You can change it later in *System Settings › Privacy & Security › Automation*.
3. Type or click a callsign: MacLoggerDX looks it up. Fill in RST received, then **Log QSO**, Enter, or **⌘L**.

CW DECODER never starts MacLoggerDX by itself. If it is closed, you get a message instead.

## How it works

- `main.js` serves the bundled web app from a private secure scheme (`app://deepcw`) with cross-origin isolation headers, so that audio capture, AudioWorklet, WebAssembly threads and WebGPU all work offline.
- Only the bundled app is granted access to audio devices; external links open in the default browser, never inside the app.
- The window keeps decoding even when hidden (background throttling disabled).
- The macOS menu is localized in Italian and English and follows the language selected in the app.

### Folder layout

```
CW DECODER.app/
└── Contents/Resources/app/
    ├── main.js        Electron main process (secure scheme, permissions, menus, IPC)
    ├── keyer.js       CW keyer: text → Morse timing, DTR/RTS keying
    ├── mldx.js        MacLoggerDX: UDP broadcast reader, AppleScript lookup/log
    ├── preload.js     Bridge for the language setting
    ├── package.json
    ├── web/           DeepCW + HamNoise web app (models, WASM, worklets)
    │   └── models/en_contest/   retrained Contest model
    ├── LICENSE-DeepCW.txt
    └── LICENSE-HamNoise.txt
mac-README.txt         Quick guide (English)
mac-LEGGIMI.txt        Quick guide (Italian)
docs/screenshot.png    Screenshot
```

The Windows 64-bit build has the same layout in the `CW DECODER-win32-x64` folder (`resources/app`), with `netlog.js` for the UDP logger link.

## Credits & license

- **DeepCW** – https://github.com/e04/web-deep-cw-decoder – MIT License, © 2026 e04
- **HamNoise** – https://github.com/e04/HamNoise – MIT License, © 2026 e04
- Country data: cty.dat by AD1C (country-files.com). Super Check Partial: supercheckpartial.com
- Some 1.8.0 ideas (word splitting, a new line per station, the S/N measurement) were inspired by **CW Shack** by YO6UI. They were reimplemented from scratch for the neural decoder; no code was copied.
- Desktop packaging, contest/keyer/logging features, the Contest model and Italian/English localization by **IU6CWS**

This project is distributed under the MIT License. See the license files included in the app bundle.

73 de IU6CWS
