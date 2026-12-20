## Overview

Tempro is a free, open-source (MIT) automatic time tracker for Windows, written in Rust and TypeScript with Tauri. It starts from the idea of ActivityWatch: record the active window and idle time, and keep the data on the computer. On top of that, it works out the project, the kind of activity and the working time behind each window. When the user corrects a project once, Tempro saves a rule and recomputes the whole history. It is a separate application, not affiliated with the ActivityWatch project, and it can import an ActivityWatch database.

## Features

- Records the active window through Windows events, plus browser tabs (with an optional extension), Claude Code sessions, audio and microphone
- Five activity states instead of active or away, so a video or a call does not count as absence
- Projects detected from Figma files, editor folders, tab addresses and chats; corrections become rules that re-sort the history
- Work, leisure, personal and utility time kept apart
- Reports for a day, week, month, 3 months and a year, with heat maps and comparisons with the previous period
- Optional summaries of the day from Claude or a local Ollama model, off by default
- SQLCipher (AES-256) encrypted database, an optional password lock, and window titles and addresses wiped after 30 days by default
- CSV export of sessions and hours by day and project
- English and Russian interface

## Pricing

- **Free**, open source (MIT)

## Platforms

- Windows 10 and 11

## Links

- Website: <https://tempro.angleford.co/>
- Source code: <https://github.com/Piwqust/tempro>
- Download: <https://github.com/Piwqust/tempro/releases/latest>
