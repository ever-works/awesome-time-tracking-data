## Overview

I built Tick because the trackers I tried either wanted an account before I could even start a timer, or kept the features I cared about behind a paid plan. Some didn't have them at all. So I made my own and put in only what I actually use: a month calendar view, reports for any date range, and export to CSV and PNG. It runs in the browser, there's no sign-up, and the code is open source (MIT).

On the hosted version your entries live in the browser's localStorage and never leave your machine. The flip side: clear your site data and they're gone, so there's a JSON backup in Settings. If you run it locally, it writes to a SQLite file instead.

## Features

- A month calendar where each day is colored by the projects you worked on. Click a day to see its entries.
- Timer (start, pause, stop) that keeps running if you reload the page
- Reports by project or by day, for any date range
- Earnings: hours times your rate, with currency conversion if you need it
- Export to CSV, save reports as PNG, back up and restore as JSON
- Dark and light themes, English and Ukrainian

## Pricing

- **Free**, no paid plan

## Use Cases

- Freelancers who just need to know how many hours to bill this month
- Developers curious where their working time actually goes
