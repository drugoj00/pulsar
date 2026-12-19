[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

<img src="screenshots/icon_200.png" alt="" width="96" align="right">

# Pulsar

The device's pulse on screen: a floating load monitor and live real-time charts, remote/keyboard button bindings, gestures, sensors, AFR, a dock panel and an optional AI assistant - for phones and Android TV boxes.

Pulsar is the device's pulse on screen: a floating load monitor and live real-time charts. Plus - remote buttons, gestures, mouse and sensors turned into quick actions: open an app, change the volume, switch the screen frame rate to match the video, and much more. Works on phones and TV boxes alike: remote, gestures, air mouse. No ads, no purchases.

⭐ If the app is useful, please star this repository: it costs nothing and helps other people find it.

## Download

**Version 18.0.** [Pulsar-18.0.apk](https://github.com/drugoj00/pulsar/releases/latest) (Assets) · [Releases](https://github.com/drugoj00/pulsar/releases)

SHA-256: `9807b6798ea38364461d97226395e5da45bd7ba01c984043cb3374f6c0df7b32`

Not on Google Play: download the APK here. Android may warn about installing from an unknown source.

## What's new in 18.0

Turn on, turn off and toggle actions for bindings  
"Sound off" and "sound on" as separate actions  
"Test now" button for intent, button, HTTP and TCP actions  
HTTP action with method, headers and body; paste from text (cURL, JSON, intent URI, am start)  
Swipe by cursor and cursor hover  
"Press and hold" and "release" a point on the screen  
Shortcuts of other apps as actions  
Custom menus made of buttons: single, long and double press, auto-close timer, colors, list or row  
Export of an action, menu and macro as a cURL command  
Command to another Pulsar, with clear errors if it is unavailable  
Web interface: bindings, actions, macros, menus, test, cURL, ADB pairing  
Silent update installation via root or ADB, by setting  
"Fix permissions" button turns off battery saving  
The monitor shows the open app and the weather  
A prompt to install the Papirus keyboard and a "Switch keyboard" action

**Fixed:**  
Installation via root or ADB (self-update and Papirus) did not read the file on new Android

## Features

- **Monitor.** A floating panel with CPU, RAM, temperature, battery, network, disk - any corner, a row or a column, draggable, your own colour and transparency; it steers clear of the status bar and navigation buttons/bar on any side.
- **Charts.** A separate floating window with live charts of the same readings, movable and resizable.
- **Interval timer.** Chains of timers: each has its own phases (work, rest…) and repeats, e.g. 30 s - 10 s × 15, then 2:10 - 0:15 - 2:00 - 0:10 × 3. Phase times, get-ready and repeats are set with counters (any number of seconds from 1). Every signal switches on and off separately; the program and each timer can have their own sound, volume and countdown beep pitch; sticks any number of seconds before the work ends; voice prompts, vibration, screen stays on. A graph of the program in a floating window and as a tile in the monitor; keeps running after the device reboots.
- **Buttons.** Bind a single, double or long press of any remote, keyboard, air-mouse or mouse button to an action: launch an app, Home, Back, Recents, volume, media keys, a multi-step macro, a shell command (root or ADB), a TCP/HTTP request, a screenshot, reboot, lock the screen and more.
- **Gestures.** Accelerometer gestures (shake, flip, tilt, spin) work without root or ADB. On-screen gestures, air mouse and mouse (right/left button held + move) need root or ADB.
- **Triggers.** Rules "event → action" (boot, idle for a set time, app opened, screen off), 25 ready-made gesture/sensor templates to pick from, fields editable before saving. "Check now", right in the "Triggers" and "Buttons" lists, runs a command, macro or "My action" for real and shows the result. The "Launch the last used app from the list" action has an app whitelist: only an app from the list is remembered and launched (triggers and remote buttons).
- **AFR (frame-rate switching).** The screen switches to the playing video's frame rate on its own and switches back after - for TV boxes.
- **Dock panel.** A strip of favourite apps that follows the screen on its own (shown over Pulsar and the home screen, hidden in other apps), its own background and transparency, icon order and alignment, reorder icons by holding (mouse/finger) or from the remote (hold OK + arrows).
- **App lock.** Chosen apps only open with a PIN code (4-12 digits).
- **Devices.** Connect over root or wireless ADB (Android 11+), reconnects on its own.
- **Console.** A shell terminal with any command right inside the app, voice input (microphone). The "Command log" shows who started each command and what came of it.
- **Assistant (AI, optional).** "Suggest" - describe in words what should happen, the app proposes a binding or rule. "Explain" - paste a ready technical command, the app tells you what it does (nothing is run). Works offline for common cases; for the rest, pick a service and paste your own key (Claude, OpenAI, Gemini, DeepSeek, Groq, OpenRouter, Mistral - Gemini, Groq, DeepSeek and OpenRouter give a free tier) or run it fully free on your own computer (Ollama / LM Studio).
- **Anti-tamper.** A modified copy re-signed with someone else's key disables part of its features on its own (obfuscation + signature check at startup).
- **Error log.** Crashes and failed bindings are logged on their own; send to support with one button, the email with the file attached is ready.
- **App cache and data.** For chosen apps: clean the cache or all data after you leave them and when the device turns on, stop an app, a log that can be cleared (needs root or ADB).
- **Backup.** Export and import all settings to a file with the date and time in its name. The copy is saved to the app folder and to "Downloads" (Android 9 and older asks for the storage permission); restoring offers a list of found copies, newest first, the system file picker is the fallback.
- **App autostart.** Chosen apps launch one by one when the device turns on (through root or ADB): pause before the first and between them, a mode for each app (on screen, in background, skip), a log of launches.
- **Updates.** The app checks GitHub releases itself: a window with "What's new", Install or Later; the downloaded file is checked before installing.
- **Settings.** Theme (auto, light, dark), language (Russian, Ukrainian, English), interface size (scales on its own on car screens with low density), click sound.
- **Free.** No ads.

## Requirements

Android 7.0 or newer. Works on phones and on Android TV / TV boxes (remote, gestures, air mouse). Without root: wireless ADB (Android 11+) unlocks most features; with root, ADB is not needed.

Only one accessibility service can intercept button presses at a time. If another remote/button/gesture app is already installed, Android decides which one actually gets the key events - not always the one enabled last. If buttons or gestures stop working after installing Pulsar (or the other way round), open Settings → Accessibility and turn one of the two services off by hand.

## Screenshots

<p>
<img src="screenshots/01-баннер.png" width="300">
</p>
<p>
<img src="screenshots/02-портрет-телефон-монитор-графики.png" width="200"> <img src="screenshots/03-ландшафт-приставка-монитор-графики.png" width="360">
</p>
<p>
<img src="screenshots/16-таймер-ход.png" width="200"> <img src="screenshots/17-таймер-редактор.png" width="200"> <img src="screenshots/18-таймер-окно-графика.png" width="200"> <img src="screenshots/19-таймер-монитор.png" width="200">
</p>
<p>
<img src="screenshots/04-кнопки.png" width="200"> <img src="screenshots/05-жесты.png" width="200"> <img src="screenshots/06-триггеры.png" width="200"> <img src="screenshots/09-afr.png" width="200"> <img src="screenshots/10-док-панель.png" width="200"> <img src="screenshots/13-консоль.png" width="200">
</p>
