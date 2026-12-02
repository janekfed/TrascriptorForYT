# TrascriptorForYT

[English version](README.md) · [Wersja polska](README_PL.md)

**From a YouTube link to a plain-text transcript.**

TrascriptorForYT is a Windows app that creates TXT transcripts from YouTube videos. Copy a video link and launch the app. It uses available captions first and runs local speech recognition if it cannot retrieve them.

[Download TrascriptorForYT](https://github.com/janekfed/TrascriptorForYT/releases/latest)

## Quick Start

1. Download `TrascriptorForYT_v1.0_EN.zip` or `TrascriptorForYT_v1.0_PL.zip` from **Assets** and extract the entire archive.
2. Copy the YouTube video link to your clipboard.
3. Run `TrascriptorForYT_v1.0_EN.cmd` for English or `TrascriptorForYT_v1.0_PL.cmd` for Polish from the extracted folder.
4. Transcription starts automatically. If the clipboard has no valid link, copy one and press **Enter** in the app window.

Find the transcripts in `Downloads\TrascriptorForYT`. If you moved or redirected your Windows Downloads folder, the application uses its current location.

## Key Features

- Start automatically from a video link on the clipboard.
- Use available captions or generate a transcript with local speech recognition.
- Save transcripts as plain-text TXT files.
- Find the Windows Downloads folder automatically and add a number to the filename if it is already in use.
- Follow progress in a resizable window and see details if an error occurs.
- Use the application in English or Polish.

## How It Works

TrascriptorForYT uses yt-dlp to retrieve captions and, if needed, audio. On first use, the application sets up a Python environment for its dependencies. If it cannot retrieve captions, it downloads the audio and transcribes it locally with faster-whisper. The Whisper model downloads when first needed and is kept for future runs.

After saving the TXT file, the application opens the results folder and closes. If processing fails, the window stays open so you can read the error.

## Privacy and Transcription Quality

The application connects to YouTube to fetch captions or audio and uses the internet to download dependencies and the model when needed. Speech recognition runs on your computer. The TXT file is saved locally.

Transcript quality depends on the available captions or the clarity of the audio. The TXT file contains the transcript without timestamps. The English and Polish editions control the interface language. The application does not translate transcripts.

## Requirements

- 64-bit Windows 10 or Windows 11.
- 64-bit [Python 3.12](https://www.python.org/downloads/windows/) with Tkinter.
- Internet access for retrieving captions or audio and for first-time dependency and model downloads.

## Third-Party Software

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) retrieves captions and audio.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) performs local speech recognition.
- Python’s Tkinter provides the desktop interface.

## Feedback

If transcription fails, include your Windows version, TrascriptorForYT version, and the error text when [opening an issue](https://github.com/janekfed/TrascriptorForYT/issues/new).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
