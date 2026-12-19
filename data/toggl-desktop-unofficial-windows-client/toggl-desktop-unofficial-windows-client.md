## Overview

This Toggl Desktop is an unofficial, open-source (MIT) desktop client for Toggl Track on Windows, written in Rust with Microsoft Edge WebView2. It is not made by Toggl and is a separate program from Toggl's own open-source Toggl Desktop. It needs a Toggl Track account: the user signs in inside the app window, and time entries are kept in Toggl Track through its API. Every start, stop, edit or delete is saved first to a local queue and then synced, so the app keeps working offline.

## Features

- A 24-hour day timeline where entries can be placed anywhere, with untracked gaps shown in place and breaks cut out of existing entries
- Quick Entry window (Ctrl+Alt+Space) with @Project autocomplete and durations or time spans such as 40m or 14:00-15:30
- Calendar, Timesheet and History views; History has search, a billable filter, bulk editing and CSV or Markdown export to the clipboard
- Floating mini timer, today's hours on the tray icon, and global hotkeys
- Notices Windows lock, sleep and inactivity, and asks what to do with the time away
- Light and dark themes
- Network calls go only to the Toggl Track API over HTTPS, with no telemetry or analytics

## Pricing

- **Free**, open source (MIT). A Toggl Track account is required.

## Platforms

- Windows 10 and 11 (x64), with the Microsoft Edge WebView2 Runtime

## Links

- Source code: <https://github.com/Piwqust/toggl-desktop>
- Download: <https://github.com/Piwqust/toggl-desktop/releases/latest>
