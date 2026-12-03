# TrascriptorForYT

[English version](README.md) · [Wersja polska](README_PL.md)

**From a YouTube link to a plain-text transcript.**

TrascriptorForYT turns a copied YouTube link into a TXT transcript on Windows. It tries the available captions first. If it cannot retrieve usable captions, it downloads the audio and runs speech recognition locally.

[Download TrascriptorForYT](https://github.com/janekfed/TrascriptorForYT/releases/latest)

## Quick Start

1. Download `TrascriptorForYT_v1.1_EN.zip` from **Assets** and extract the entire archive into the folder where you want to keep the app.
2. Run `Create shortcut with icon.cmd`. It creates an **TrascriptorForYT** shortcut in the app folder and on the Desktop, then removes itself.
3. Copy a YouTube video link and open the shortcut. Processing starts automatically.
4. If the app is already waiting for a link, copy the link and press **Enter** in the window.

Results appear in `Downloads\TrascriptorForYT`. The app uses the current location of your Windows Downloads folder, including if you’ve moved it.

## Desktop Window

![TrascriptorForYT desktop window preview in English](docs/screenshots/main-en.png)

*Illustrative preview based on the application layout.*

| What you see | What it shows |
| --- | --- |
| Status | The current stage or a prompt to copy a link. |
| Progress bar | Activity and progress when measurable. |
| Scrollable details | Processing messages and error details you can copy. |

The window always uses a dark theme. It closes after a successful run and opens the results folder. If processing fails, the window stays open so you can read the error.

## Captions and Local Transcription

The app tries both creator-provided and automatically generated captions. If it cannot retrieve usable captions, it runs the Whisper `small` model on your CPU through faster-whisper. The English and Polish editions control the interface language. The output uses the language of the captions or recognized speech.

Each transcript is saved as a UTF-8 TXT file without timestamps. The filename comes from the title of the video. If the filename is already in use, the app adds a number.

## Setup and Requirements

64-bit Windows 10 or 11, Windows PowerShell 5.1, [64-bit Python 3.12 with Tkinter](https://www.python.org/downloads/windows/), and internet access. Install Python before opening the app if it’s missing. TrascriptorForYT automatically sets up its Python environment and installs yt-dlp. It downloads faster-whisper, PyAV, and the Whisper model when local transcription first needs them. Speech recognition runs on your computer, and the TXT file is saved locally.

Keep the `TrascriptorForYT_Data` folder next to the shortcut setup file when you extract the ZIP. If you move the app later, run the versioned CMD file inside `TrascriptorForYT_Data` from the new location to refresh the shortcuts.

## Feedback

Include your Windows and Python versions, the TrascriptorForYT version, and the error text when [opening an issue](https://github.com/janekfed/TrascriptorForYT/issues).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
