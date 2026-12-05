# Instant Translate 即時翻譯

Live captions translated into Traditional Chinese, in one HTML file. Nothing to install and no
server: open `index.html` in Chrome or Edge.

## What it listens to

| Source | Use it for |
|---|---|
| Computer audio | an online meeting, a video or a live stream playing on this computer |
| Microphone | people talking in the room |
| Media file | a video or a recording, captioned once at normal speed, with `.srt` export |
| Text | pasted text; pasted Chinese is translated into English |

The caption plate can float above other windows. A glossary keeps company, product and personal
names from being translated and corrects words that are often misheard. Sixteen target languages
are available; Traditional Chinese is the default.

## Requirements

A recent Chrome or Edge on a desktop (built and tested on Chrome 158). One spoken language is
recognised at a time.

## Where the data goes

- Speech recognition uses the browser's speech service, so sound goes to Google.
- With **Automatic** or **Cloud only**, text goes to Google Translate. With **On-device only**
  it stays on the computer, for language pairs whose model is already installed.
- The transcript, the glossary and the settings are stored in the browser only.

## What has been tested

Tested on Chrome 158: media file, text, glossary, export, floating captions, settings, both
interface languages. Capturing a shared tab or system audio, the microphone, and Edge have not
been tested yet.
