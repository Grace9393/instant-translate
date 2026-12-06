# Instant Translate 即時翻譯

Live captions translated into Traditional Chinese.

**Use it:** https://grace9393.github.io/instant-translate/

**Install it as an app:** open that page in Chrome or Edge and press **安裝成 App** in the top
bar (or the install icon in the address bar). It then opens in its own window from the Start
menu or the desktop.

The whole app is `index.html`. It also runs straight from disk, with no server.

## What it listens to

| Source | Use it for |
|---|---|
| Computer audio | an online meeting, a video or a live stream playing on this computer |
| Microphone | people talking in the room; with **朗讀 / Speak** on, each translated line is read aloud |
| Media file | a video or a recording, captioned once at normal speed, with `.srt` export |
| Text | pasted or typed text; pasted Chinese is translated into English; **朗讀 / Speak** reads the translation aloud |

The caption plate can float above other windows. A glossary keeps company, product and personal
names from being translated and corrects words that are often misheard. Seventeen languages
are available, including Egyptian Arabic (shown right to left); Traditional Chinese is the default
target.

## Speak the translation

With the Microphone source, **朗讀 / Speak** (next to the start button) reads each translated
line aloud in the language it was translated into: speak Chinese, the device says it in
Japanese. Listening pauses while the device talks, so it does not caption its own voice, and
carries on when it has finished; words spoken over it are not heard. The voice is the device's
own, so a language is spoken only if the device has a voice for it.

A line can be heard again: tap a finished caption on the plate, or the speak icon on its line
in the transcript. This works whether Speak is on or off, and after listening has stopped.

With the Text source, **朗讀 / Speak** on the translation reads it aloud when pressed, and stops
when pressed again. It needs no speech recognition, so it works in any phone browser: type or
dictate with the keyboard, then press Speak.

## Templates

**範本 / Templates** (top bar) holds lines prepared in advance. Tap a line and the device says it in
the output language, or press **全部播放 / Play all** for the whole set. Each line has a tick box:
untick a line and Play skips it, so you can play just the lines you chose (the choice is
remembered per template); **慢慢唸 / Slowly** reads
at a slower pace. A Japanese self-introduction is built in (eight lines, about 45 seconds read
slowly), with a shorter audiobook opening of lines 1, 2 and 8. Its Japanese is said exactly as
written, with romaji and a Chinese pronunciation guide shown beneath; it has not been checked by a
native speaker. Two more built-in sets: 新竹議題, six Japanese lines about Hsinchu to pick from, and 現場應對,
three lines for when guests arrive.
For any other output language the Chinese lines are translated first.

**我的範本 / My template** is your own set, kept in this browser. Type one sentence per line, or
press **錄音輸入 / Dictate** and say them: each sentence becomes a line, in the spoken language
chosen beside the button. Dictation needs a browser with speech recognition; without it the
button is not shown and typing still works.

## Record and keep

- **錄音 / Record** (next to the start button) records the sound of a Computer audio or
  Microphone session while it is being captioned. It is off until you turn it on.
- **紀錄 / Records** (top bar) lists every session that has ended: its transcript, and its
  recording when Record was on. From there you can play the recording, download it (`.webm`),
  download the transcript as text or as bilingual subtitles timed to the recording, or delete it.
- Records live in this browser's own storage. Nothing is uploaded, and clearing the browser's
  site data deletes them. Recording needs a desktop Chrome or Edge; a phone keeps transcripts
  only.

## Requirements

A recent Chrome or Edge on a desktop (built and tested on Chrome 158) for all four sources. One
spoken language is recognised at a time.

On a phone the same address offers **Microphone** and **Text** only. A phone browser cannot
share another app's sound with a web page, so Computer audio and Media file are not shown. Use
Chrome on Android or Safari on an iPhone; speech on a phone has not been tested on a real device
yet.

## Where the data goes

- Speech recognition uses the browser's speech service, so sound goes to Google.
- With **Automatic** or **Cloud only**, text goes to Google Translate. With **On-device only**
  it stays on the computer, for language pairs whose model is already installed.
- The transcript, the glossary and the settings are stored in the browser only.

## What has been tested

Tested on Chrome 158: media file, text, glossary, export, floating captions, settings, both
interface languages. Capturing a shared tab or system audio, the microphone, Speak with a real
voice, and Edge have not been tested yet.
