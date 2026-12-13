# Voice Typing

Hold a key, speak, release. Your words are typed into the app you are using. Windows 10 or 11, 64-bit. Speech recognition runs on your PC. Your voice never leaves it.

**Download: [Releases](https://github.com/ausiskarn/ausis-voice-typing/releases/latest)**

Made by Aashish. Follow: https://www.instagram.com/ausiskumar/ · Feedback or review: https://ig.me/m/ausiskumar

## Install

1. Open the [Latest release](https://github.com/ausiskarn/ausis-voice-typing/releases/latest) of this repo.
2. Under **Assets**, download `Voice-Typing_x.y.z_x64-setup.exe` and run it.
3. Windows SmartScreen may show "Windows protected your PC". The app is new and not yet widely downloaded. Click **More info**, then **Run anyway**.

## First start

The app downloads its speech model once (about 660 MB) and shows the progress. Keep the PC online until it says Ready. If the network drops, the download continues where it stopped. Every file is checked before use. After that, the app works offline.

A short setup card lets you choose how to start dictating.

## How to use

- Hold **End**, speak, and release. The text is pasted where your cursor is.
- Change the key, or turn on a mouse side button, in **Settings**. The mouse button is off by default.
- Short phrases of one or two words get no final period. Sentences keep it.
- The dashboard has your history, a dictionary for words you want spelled your way, and notes.
- The app lives in the tray. Closing the window does not quit it. Use the tray menu to quit.

## Updates

The app checks once a day and installs new versions by itself. Each update is signed. The app refuses an update that is not signed with the author's key.

## Privacy

- Your speech is processed on your PC. No audio and no text are sent anywhere.
- The app sends anonymous usage counts through Aptabase: that the app started, that a dictation finished, and how many seconds it lasted. The counts include your OS and app version. There is no text, no audio, no name.
- To turn this off, clear **Send anonymous usage counts** in Settings.

## Credits and licenses

- Speech model: **NVIDIA Parakeet TDT 0.6B v2** (https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), licensed under **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/).
- The model files are an **int8 ONNX conversion** made by the sherpa-onnx project (https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8). The conversion changes the original files.
- NVIDIA does not endorse this package or Voice Typing.
- Speech engine: **sherpa-onnx**, Apache-2.0 (https://github.com/k2-fsa/sherpa-onnx).

## License

Voice Typing is not open source. All rights reserved by the author. The installer is free to use.
